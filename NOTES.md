# Text-to-SQL chatbot: design notes

Interview task. Deliverable: 2 Excalidraw diagrams, read by a technical interviewer. No written brief.

## Settled
- Use case: C-level execs ask questions in natural language over a 100+ table DB.
- Diagrams: (a) architecture with cloud components, (b) request flow (question -> table selection -> SQL -> validate -> execute -> report; retry and clarify branches).
- Output to user: a text report (plain-English answer, assumptions stated).
- Data: no PII in scope for this test.
- Files: `architecture.excalidraw`, `flow.excalidraw` in this repo.

## Open (grill next)
- How to handle 100+ tables: schema retrieval vs semantic layer vs hybrid (needs its own grilling).
- Cloud provider (AWS / GCP / Azure) and warehouse (Snowflake / BigQuery / Redshift / Postgres).
- LLM provider and hosting.
- Auth: SSO? Per-exec access to data?
- Safety: read-only, SELECT-only validator, LIMIT, timeout, cost cap.
- Report: in chat only, or also emailed/exported?
- Eval: how to show the SQL is correct (golden question set?).
- Caching, observability.
