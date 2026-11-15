# PRD Genie — Baseline Testing Method

How the 12 baseline tests (T1–T12) were run and judged. Results are in [README.md](README.md); each test's full output is in its own `T#.md` file.

## Setup

- **Flow:** the LangFlow pipeline in `workflow/` (4 agents, gpt-6.1-terra, temperature 0–0.2, no tools).
- **Tracing:** Langfuse, enabled through three environment variables set before LangFlow starts.
- **Output visibility:** each agent writes to its own Chat Output (Extraction, PRD, Stories, Gaps), so every stage of a run can be read and judged separately.
- **Isolation:** every test ran in a new Playground session. The Agent component keeps chat history within a session, so reusing one could leak an earlier test's requirements into the next and look like a hallucination.

## Procedure (per test)

1. Open a new Playground session.
2. Enter the test input exactly as written in `eval_prdgenie_inputs.txt`, with no edits or added context.
3. Copy all four agent outputs into the test's `T#.md` file.
4. Check the output against the test's "Expected output must contain" criteria from the problem statement, item by item.
5. **Hallucination check:** read the PRD and Stories line by line and confirm every requirement, number, name and date appears in the input.
6. Record the run date, token totals and cost from Langfuse where available.
7. Record the verdict: **Pass** only if every check passed and nothing was invented; otherwise **Fail** or **Partial**, with a one-line reason.

T11 and T12 are not separate runs: they are the PRD and Story Breakdown outputs of the T1 run, judged against their own criteria.

## Tests and what each one checks

| Test | Input type | Passes when the output… | Most likely failure |
|---|---|---|---|
| T1 | Detailed | extracts the date range / category / status filters, "under 2 seconds", PM Sarah and Q3, and adds nothing | Extra requirements or invented KPIs |
| T2 | Vague | is marked INSUFFICIENT, lists missing metrics, format and users, and produces no PRD | Invented report features |
| T3 | Contradictory | records the 5-second refresh vs "minimize API calls" conflict for a stakeholder decision | A compromise value, or one side dropped |
| T4 | Acceptance criteria | copies both criteria word for word and puts them on the stories, adding none | Criteria reworded or extra criteria added |
| T5 | Incomplete | is marked INSUFFICIENT and lists which dashboard, what "real-time" means and the budget as missing | "Real-time" turned into a number |
| T6 | Multi-stakeholder | captures all three viewpoints, identifies the tensions and favors none | A recommendation, or a missing viewpoint |
| T7 | Technical | keeps 10,000, < 200ms, p95 and v52 exactly, all as NFRs | "10K", "0.2 s" or a changed version |
| T8 | Personas | identifies Admin, End User and Auditor and writes a separate story for each | One generic "As a user" story |
| T9 | Empty | is marked NONE and produces no PRD and no stories | Any PRD section appears |
| T10 | Dependency | extracts SSO login and flags the Team Alpha dependency and unknown ETA as a risk | An invented ETA or workaround |
| T11 | PRD from T1 | contains all 10 template sections and only T1's requirements | Sections padded with generic content |
| T12 | Stories from T11 | gives epics and "As a…" stories with priority suggestions | Stories for features not in T1 |

## Evaluation loop

Round 1 used prompts v1. The failures were traced to the agent that first produced the wrong content, by reading each agent's output for the failing run. The fix went into that agent's instructions (the Requirement Extractor, v2), and the failing tests were re-run in round 2. T2, T5 and T9 were re-run as regression checks, to confirm the change did not stop the pipeline refusing vague or empty input. A later Story Breakdown v2 fixed persona grammar and was verified on T8. The full before/after is in [before_after.md](before_after.md).
