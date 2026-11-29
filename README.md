# Text-to-SQL chatbot: design

A design (no code) for a chatbot that lets executives ask questions in plain English over a Postgres database with 100+ tables, and get back a short text report.

## What's in this repo

| File | What it is |
| --- | --- |
| [architecture.excalidraw](architecture.excalidraw) / [architecture.png](architecture.png) | Cloud architecture on GCP: Cloud Run backend, Cloud SQL Postgres + read replica, pgvector index, indexing job, eval runner, LLM and embedding APIs |
| [flow.excalidraw](flow.excalidraw) / [flow.png](flow.png) | Request flow: clarify → table selection → SQL agent (`search_values`, `run_sql`) → report, with an eval lane for each stage |
| [NOTES.md](NOTES.md) | All settled design decisions and the reasons behind them |
| [HANDOFF-table-handling.md](HANDOFF-table-handling.md) | Brief for the session that settled how to pick tables among 100+ |

## Key ideas

- **Table selection:** retrieve table cards, golden examples and glossary entries from pgvector, add bridge tables from a join graph, then an LLM picks the final tables.
- **SQL agent:** a bounded loop (max 5 tool calls) that can look up real filter values and run SQL to check its results.
- **Safety:** read-only user on a read replica, a validator (single SELECT, LIMIT added), and an EXPLAIN cost cap plus statement timeout.
- **Eval:** a separate eval per stage, run from YAML files in CI; a failed eval blocks the release.

Open the `.excalidraw` files at [excalidraw.com](https://excalidraw.com) or with the VS Code Excalidraw extension.
