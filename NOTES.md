# Text-to-SQL chatbot: design notes

Interview task. Deliverable: 2 Excalidraw diagrams, read by a technical interviewer. No written brief.

## Settled
- Use case: C-level execs ask questions in natural language over a 100+ table DB.
- Diagrams: (a) architecture with cloud components, (b) request flow (question -> clarify -> table selection -> SQL agent loop (validate + execute inside its run_sql tool) -> report; clarify and polite-failure branches; legend: 1 LLM call / agent (tool loop) / plain code).
- Output to user: a text report (plain-English answer, assumptions stated).
- Data: no PII in scope for this test.
- Files: `architecture.excalidraw`, `flow.excalidraw` in this repo. Diagrams only, no code is written.
- Architecture diagram shows real cloud components. Database is a SQL DB, not a vendor warehouse like BigQuery.
- Cloud: GCP. Backend = one Cloud Run service (no Kubernetes). The diagram must include a note on why Cloud Run, and when to move to GKE pods (company already on K8s, many services, GPUs/self-hosted LLM, long-running workers, multi-cloud/on-prem).
- Auth: SSO, one shared read-only service account (no PII, so no per-exec access).
- Safety, 3 layers: (1) read-only DB user on a read replica; (2) app validator: parse SQL, single SELECT only, add LIMIT; (3) EXPLAIN cost check above a threshold, then statement timeout.
- Report: chat only (answer + assumptions + collapsible "SQL used").
- Eval: a separate eval for each isolated stage, drawn as an eval lane under `flow.excalidraw` (dotted line to each stage): table selection = recall@k; SQL agent = results match the gold query + tool calls and cost per question (>3 calls flags a gap in table cards/glossary); validator (inside run_sql) = must reject a fixed set of harmful queries; clarify = asks when ambiguous, doesn't when clear; report = LLM judge for faithfulness to the results + stated assumptions.
- Flow rules: clarify step BEFORE table selection (one targeted question); SQL errors are handled inside the SQL agent loop (see below), max 5 tool calls, then a polite failure showing the last SQL tried and why it failed; empty result is a valid answer once the agent has checked its filter values with search_values (report says no rows matched + filters used).
- DB: Cloud SQL for PostgreSQL + read replica (bot queries via read-only user). Embeddings stored with pgvector in Postgres (no separate vector DB).
- LLM: provider-agnostic, called over the provider's API with API keys (Anthropic / OpenAI / Google...). No self-hosting, no GPUs.
- Embeddings: note only: "needs an embedding provider (e.g. Google, OpenAI...)".
- Embeddings location: pgvector tables in the business Postgres (primary), in a dedicated schema owned by the indexing job. The job's DB user can write ONLY to the tables it creates (separate from the bot's read-only user). They replicate to the read replica, where the bot reads them.
- App DB: a small separate Cloud SQL Postgres for the question log + thumbs feedback (the bot's read-only user can't write to the business DB). No BigQuery anywhere.
- Indexing job: Cloud Run Job. Runs once at setup to build the schema index (bootstrap), then Cloud Scheduler runs it monthly and re-indexes only tables whose schema changed.
- Security plumbing: NOT drawn as boxes. Label on the connecting arrows: "assume all connections are secured (secrets, private networking, IAM)".
- Observability: Cloud Logging + Cloud Trace; log per question: SQL, validator result, row count, latency, token cost, thumbs up/down.
- Caching: no result cache. Use the LLM providers' prompt caching (stable schema/instructions first in the prompt). Note: "add Redis/Memorystore for repeated questions if needed".
- Entry point: Exec's browser: "Chat UI (web app)" box (drawn separately, served by the Cloud Run service) -> HTTPS load balancer -> IAP (company SSO) -> Cloud Run backend.
- Table selection (100+ tables): two-stage hybrid. Retrieve candidates (schema + golden examples) -> expand with join graph -> LLM picks final tables -> SQL gen gets tables + allowed joins + golden examples as few-shot. Why: wrong tables are the main text-to-SQL failure; retrieval alone trades recall for noise; a 100+ table catalog is small enough that an LLM pick step is cheap (and prompt-cached).
- What gets embedded (pgvector schema): (1) one table card per table: name, description, column names + short descriptions, sample values of low-cardinality columns (so "EMEA revenue" matches); (2) golden examples: the question is embedded, its SQL + tables used are stored alongside; (3) glossary entries: business term, definition, mapped tables/columns. No separate column embeddings.
- Descriptions: key tables written by humans; the rest drafted by the LLM in the indexing job (from DDL, comments, sample rows, stats). Human edits always win and are never overwritten on re-index.
- Curated inputs (golden question/SQL pairs, key-table descriptions, glossary): maintained by analysts, manually or by approving auto-suggestions (e.g. thumbs-up answers from the app DB, LLM-drafted descriptions). Stored in the git repo (with prompts and evals). Golden set bootstraps with ~50-100 pairs from the data team and doubles as the eval set (held-out split for eval).
- Joins: a join graph built by the indexing job, stored in the pgvector schema: declared FKs + LLM-inferred edges for missing FKs (name/type match, flagged "inferred") + weights favoring join paths used in golden SQL. At query time: add bridge tables on paths between candidates (max 2 hops); pass allowed joins to the LLM pick step and SQL gen. Why: bridge tables (e.g. customers between invoices and regions) are never named in the question; FKs alone break on real DBs; golden weights avoid wrong-but-shortest paths.
- k and pick: candidates = top-10 table cards + tables used by top-3 golden examples + tables the matching glossary entries point to + bridge tables. LLM pick returns final tables (usually 2-6) with a reason each. k tuned via eval: smallest k with >=95% candidate recall. If the pick finds no table that fits -> back to clarify.
- Workflow vs agent: the flow is a fixed workflow except SQL gen. LLM calls: clarify (1), table pick 2c (1), report (1). Plain code: retrieval 2a (embedding + vector search), bridge tables 2b, fit check, 2d. Why: agency only where the next step depends on what the model finds; everything predictable stays code.
- SQL gen = SQL agent (ReAct loop), max 5 tool calls. Tools: (1) `search_values(table, column, text)`: ILIKE/trigram match, LIMIT 20, read-only user on the replica ("Europe" -> `EMEA`); (2) `run_sql(sql)`: in code, validator (one SELECT, LIMIT) -> EXPLAIN cost cap -> execute on the replica with statement timeout; returns the error, or row count + 20-row preview. The agent ends by accepting its last successful run; those rows go straight to the report writer (no second execution). Steps 4 (validate) and 5 (execute) live inside run_sql, so all 3 safety layers stay, and the agent cannot bypass them. Why see rows: catches queries that run but are wrong (0 rows from a wrong filter value, join fan-out doubling totals, implausible numbers), which EXPLAIN cannot. Replaces the old "max 2 retries" rule.
- Semantic layer: not now. Diagram note: "future step: semantic layer (e.g. dbt metrics) for the most-asked KPIs".
- Diagram changes, `architecture.excalidraw`:
  - New box "Curated inputs" (golden pairs, key-table descriptions, glossary), note "analysts update manually or approve auto-suggestions (e.g. thumbs-up answers from the app DB)". Arrows: App DB -> curated inputs (suggestions); curated inputs -> indexing job.
  - Indexing job label lists its steps: read schema/FKs/sample values -> LLM drafts missing descriptions (human ones win) -> infer missing join edges -> embed table cards, golden questions, glossary -> write to pgvector schema. Arrows: indexing job -> LLM API, -> embedding provider.
  - pgvector schema label: table cards, golden examples, glossary, join graph.
  - Arrow Cloud Run backend -> embedding provider ("embed question"), if not already there.
  - Semantic-layer future note (above).
- Diagram changes, `flow.excalidraw`:
  - Table selection becomes 4 sub-steps: (1) embed question, retrieve top-10 table cards + top-3 golden examples + matching glossary entries -> (2) add bridge tables from join graph (max 2 hops) -> (3) LLM picks final tables (2-6) + allowed joins -> (4) pass tables, joins, golden few-shot to SQL gen.
  - New branch: pick finds no fitting table -> back to clarify.
  - Eval lane: table selection = recall@k on candidates (k = smallest with >=95% recall) + precision/recall of the final pick, on the held-out golden split.

- Eval set: YAML files in the git repo, versioned with the prompts. Evals are for testing/evaluation, not business data, so they are NOT in the App DB. Holds the held-out golden split (question, expected tables, gold SQL), harmful queries for the validator, and ambiguous/clear questions for clarify.
- Eval triggers: a prompt change, a model change, a schema change.
- Feedback loop: thumbs-down in the question log -> human review -> new YAML eval case committed to the repo.
- Eval runner: a Cloud Run Job that loads the YAML eval set from the repo and runs each step's eval against the real pipeline, the read replica and the LLM API. Triggers: CI (Cloud Build) on commits that change prompts or the model config; the indexing job tells CI after it re-indexes changed tables. Results go to the CI report; a failed eval blocks the release. Runs started by a schema change raise an alert in Cloud Logging (there's no release to block).

## Open
- None.
