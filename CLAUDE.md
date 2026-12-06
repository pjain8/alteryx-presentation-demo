# alteryx-presentation-demo

Demo project for the Alteryx Forward Deployed Engineer interview. We play a company that checks health insurance claims for mistakes, and we use Alteryx One (Designer Cloud, Ask Alteryx, Auto Insights, MCP Server + Alteryx Skills) to win a new client.

Read `docs/problem-statement.md` first, then `docs/solution-plan.md`, then `docs/spec.md`.

## Guardrails for Claude

1. **Do not build anything without Preeti's go-ahead.** No Alteryx workflows, no datasets, no MCP runs, no fake data, until she says go for that step.
2. **Plain language.** Write so a non-healthcare, non-technical reader understands. Explain healthcare terms the first time they appear. Stay FDE-framed: technically deep, but always tied back to the client's business problem.
3. **Follow VURA** (Visible, Understandable, Repeatable, Auditable). Every step in the plan should say which of the four it serves.
4. **Fake data only.** Never use real patient, provider or client data. Schema (column names) comes from Preeti; data is generated from it.
5. **A person approves each workflow.** AI can draft and build workflows; a person reviews and approves each one before it is scheduled or its numbers are shown to a client. A workflow step counts as done only after a successful run and a checked output.
6. **Governed data only in the cloud.** With the Alteryx MCP Server in cloud mode, use governed datasets and native tools. Code tools need explicit approval.

## Layout

- `docs/problem-statement.md` – the two client problems (approved Dec 6, 2026)
- `docs/solution-plan.md` – how Alteryx tools solve each problem, mapped to VURA
- `docs/spec.md` – schema, rules and MCP prompts (to be filled in once the schema arrives)
- `schema/` – column lists from Preeti
- `data/` – generated fake data (empty until approved)
