# Text-to-SQL chatbot: design notes

Interview task. Deliverable: 2 Excalidraw diagrams, read by a technical interviewer. No written brief.

## Settled
- Use case: C-level execs ask questions in natural language over a 100+ table DB.
- Diagrams: (a) architecture with cloud components, (b) request flow (question -> table selection -> SQL -> validate -> execute -> report; retry and clarify branches).
- Output to user: a text report (plain-English answer, assumptions stated).
- Data: no PII in scope for this test.
- Files: `architecture.excalidraw`, `flow.excalidraw` in this repo. Diagrams only, no code is written.
- Architecture diagram shows real cloud components. Database is a SQL DB, not a vendor warehouse like BigQuery.
- Cloud: GCP. Backend = one Cloud Run service (no Kubernetes). The diagram must include a note on why Cloud Run, and when to move to GKE pods (company already on K8s, many services, GPUs/self-hosted LLM, long-running workers, multi-cloud/on-prem).
- Auth: SSO, one shared read-only service account (no PII, so no per-exec access).
- Safety, 3 layers: (1) read-only DB user on a read replica; (2) app validator: parse SQL, single SELECT only, add LIMIT; (3) EXPLAIN cost check above a threshold, then statement timeout.
- Report: chat only (answer + assumptions + collapsible "SQL used").
- Eval: a separate eval for each isolated stage, drawn as an eval lane under `flow.excalidraw` (dotted line to each stage): table selection = recall@k; SQL gen = results match the gold query; validator = must reject a fixed set of harmful queries; clarify = asks when ambiguous, doesn't when clear; report = LLM judge for faithfulness to the results + stated assumptions.
- Flow rules: clarify step BEFORE table selection (one targeted question); validate/execute failure -> error goes back to SQL gen, max 2 retries, then a polite failure showing what was tried; empty result is a valid answer (report says no rows matched + filters used).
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

## Open (grill next)
- How to handle 100+ tables: DEFERRED to the end, research in a separate session. Leaning hybrid: schema retrieval + golden set of example question/SQL pairs.
