# Solution plan: Alteryx + VURA

VURA = **V**isible, **U**nderstandable, **R**epeatable, **A**uditable (Alteryx framework, blog Jul 7, 2026: https://www.alteryx.com/blog/vura-a-framework-for-trustworthy-ai-at-scale). Idea from Joe Marco's "Building an AI Agent with Alteryx One": AI sits on top of trusted, reviewed workflows.

_Status: plan only. Nothing is built yet._

## Problem 1: Make their data usable

| # | Step | Tool | VURA |
|---|------|------|------|
| 1 | Check what we already have (datasets, earlier workflows) | MCP Server + `alteryx-asset-discovery` skill (read-only) | Repeatable |
| 2 | Find what's wrong: profile missing values, odd formats, mismatched names | Ask Alteryx builds a profiling workflow; a person reviews it | Visible, Understandable |
| 3 | Build the cleanup: standardize columns, fill doctor details from the NPI registry, convert paid claims to prepay ("not yet decided") format, label each claim *ready* or *missing info* | Claude Code + `alteryx-designer` skill via MCP. Done only after a run and a checked output | Visible, Understandable |
| 4 | Run it on every new file | Orchestrator schedule, set up by hand | Repeatable |
| 5 | Keep a record of what ran and who changed what | Alteryx One Admin Console audit logs (include MCP actions) | Auditable |

## Problem 2: Show them savings they'll believe

| # | Step | Tool | VURA |
|---|------|------|------|
| 1 | Check the claims: rules built in Alteryx stand in for our real claim-checking system; each claim gets pay, deny or reduce, with a reason | Designer Cloud workflow | Visible, Understandable |
| 2 | Compare with what the client actually paid; the difference is the extra savings | Designer Cloud workflow | Understandable, Auditable |
| 3 | Turn it into insights: savings by mistake type, provider and month; plain-English questions | Auto Insights + `alteryx-insights` skill | Visible, Understandable |
| 4 | Optional: an agent that answers questions only from the checked results | Agent Studio, built by hand | Auditable |
| 5 | Refresh with every batch | Orchestrator | Repeatable |

## Who does what

- **AI** (Ask Alteryx, Claude Code + MCP): drafts and builds workflows, answers questions.
- **A person**: reviews and approves each workflow, sets up Orchestrator schedules, builds the Agent Studio agent, signs off on the savings numbers before the client sees them.

## Setup notes

- Plugin: `claude plugin marketplace add alteryx/skills`, then `claude plugin install alteryx@alteryx` (repo https://github.com/alteryx/skills, v0.5.1).
- Cloud MCP URL: `https://us1.alteryxcloud.com/mcp/v1?profile=claude`. The local server is Windows-only, so on a Mac use the cloud path.
- Open question: whether the 30-day Alteryx One trial includes MCP Server and Agent Studio.

## Later

- Macro: a batch macro that runs the cleanup once per payer or per file, once Designer Cloud macro support is confirmed.
