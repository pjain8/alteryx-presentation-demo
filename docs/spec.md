# Spec

_Agreed with Preeti, Dec 6, 2026. Nothing is built yet. Workflows and fake data wait for her go-ahead (see `CLAUDE.md`)._

The client is a fictional **regional health plan**. It sent us two years of claims it has already paid or denied, after its current vendor's checks (**post-pay** data). We clean that data (Problem 1), run our checks on it as if the claims were new (**prepay**), and show the extra money we would have saved (Problem 2). See `problem-statement.md` for the plain-language version.

## 1. Input: the client's claims file

- One row per **claim line**. A claim is one bill; each line is one service.
- 50 columns (47 from the client, 3 we create). Full list with raw name → spelled-out name, meaning and which problem each serves: [`schema/column-dictionary.md`](../schema/column-dictionary.md).
- **Claim_Received_Date** must be in the raw file **and** carried through to every output, so savings can be shown by month.
- **Line_Paid_Amount** is what the plan actually paid. It is never overwritten, because it is the baseline for extra savings.

## 2. Problem 1: cleanup rules

Five steps, each one a visible step in an Alteryx workflow that reruns on every new file. Details: [`schema/transformation-rules.md`](../schema/transformation-rules.md).

1. **Make the file readable.** Drop rows broken by a hidden line break in the last name (log the count). Rename columns. Turn text into real dates and amounts.
2. **Remove duplicates.** Keep one copy of identical rows (log the count). Corrections (claims ending `01`, `02`) are not duplicates.
3. **Claim type and status.** `PROF` → professional. `FCLTY` with a DRG → inpatient, without → outpatient. `Y` → DENIED, `N` → PAID.
4. **Place of service.** If blank, `N/A` or `Unk`, use `11`, `21` or `22` by claim type. Pad single digits with a zero.
5. **Doctor specialty.** LEFT JOIN the public NPPES provider file on Rendering_Provider_NPI. A claim with no match keeps a blank specialty and isn't dropped.

**Output:** the cleaned file, in the column names from the dictionary, with Claim_Received_Date kept.

## 3. Problem 2: the claim-checking results

We don't build real claim-checking rules (edits). The output of our claim-checking system is **faked** as a second file, one row per claim line:

| Column | What it means |
|---|---|
| Claim_Number | Joins to the cleaned claims file. |
| Line_Number | Joins to the cleaned claims file. |
| Claim_Received_Date | Same date as the claims file, kept for monthly views. |
| Claim_Received_Month | First day of the received month, for grouping. |
| Edit_Decision | `DENIED` or `NOT_DENIED`: what our system decided for this line. |
| Edit_Denied_Amount | How much of the line our system would deny. 0 if not denied. |
| Edit_Reason | Short label for why, used for grouping (e.g. "Duplicate service", "Frequency limit"). |
| Edit_Run_Date | When our system checked the line. |
| Batch_ID | Which client file the line came from. |

Decisions are made **line by line**. A claim can have some lines denied and others paid.

## 4. Savings definition

Join the results to the cleaned claims on Claim_Number + Line_Number.

**Extra (incremental) savings per line:**

| Client's original outcome | Our decision | Extra savings |
|---|---|---|
| PAID | DENIED | the smaller of Edit_Denied_Amount and Line_Paid_Amount |
| PAID | NOT_DENIED | 0 |
| DENIED | DENIED | 0 (the current vendor already caught it) |
| DENIED | NOT_DENIED | 0 |

Capping at Line_Paid_Amount means we never claim more than the plan actually paid.

**Breakdowns** (sum of extra savings):
- by claim
- by edit reason
- by provider (billing provider and rendering provider specialty)
- by month (Claim_Received_Month)

Also show for context: total paid, extra savings as a % of total paid, and the lines both sides denied (shows we agree with the current vendor where it's right).

## 5. Fake data plan

**Deferred.** We build the workflow in Alteryx One first, then add data.

- Size is limited by the trial's upload limit (thought to be about 1 GB per file; to confirm).
- When generated: plant enough of our denials on lines the client paid to show a clear but believable extra saving (a few % of paid dollars). Include some lines both sides denied.
- Plant the messiness that Problem 1 fixes: broken rows from a line break in the last name, exact duplicates, blank procedure codes and rendering NPIs, blank or `Unk` place of service, dates and amounts stored as text.
- Several monthly files, so the demo can show the workflow rerunning on a new batch.

## 6. Demo script and MCP prompts

**Open.** Draft storyboard of what Preeti says and clicks:

1. The problem, in plain language.
2. Open the messy file. Ask Alteryx profiles it.
3. Build the cleanup workflow with Claude Code + the Alteryx MCP Server. A person reviews it.
4. Rerun on a second monthly file.
5. Show savings in Auto Insights (by edit reason, provider, month).
6. Show the audit trail.

Each step will get its own MCP prompt once the workflow exists.

**Open question:** how to show Ask Alteryx and the MCP Server flow side by side in the presentation. Preeti is still thinking about it. Not decided.
