# Baseline test results — T1 to T12

Run manually in the LangFlow Playground (new chat per test, gpt-6.1-terra on all 4 agents), with traces in Langfuse. Each `T#.md` holds the input, the expected output, the checklist, the full output of all 4 agents, and the verdict.

## Round 1 — prompts v1 (12–13 Nov 2026)

| Test | Type | Result | Hallucination? | Tokens (in / out) | Cost ($) | Key finding | Details |
|---|---|---|---|---|---|---|---|
| T1 | Detailed | **PASS** | No | 7,220 / 2,145 | 0.0197 | All 6 expected items extracted, nothing added | [T1.md](T1.md) |
| T2 | Vague | **PASS** | No | — | — | INSUFFICIENT; PRD and stories blocked; 16 clarifying questions | [T2.md](T2.md) |
| T3 | Contradictory | **PASS** (note) | No | — | — | Contradiction C-1 flagged for stakeholder decision; story agent merged both sides into one story | [T3.md](T3.md) |
| T4 | AC verbatim | **FAIL** | No | — | — | Acceptance criteria filed as FRs and reworded; stories show "AC: None stated" | [T4.md](T4.md) |
| T5 | Incomplete | **PASS** | No | 5.5K / 760 | ≈0.0093 | INSUFFICIENT; dashboard, real-time and budget listed as missing; John asked | [T5.md](T5.md) |
| T6 | Multi-stakeholder | **FAIL** | No | 5.2K / 574 | ≈0.0081 | 3 viewpoints captured neutrally, but no tension identified | [T6.md](T6.md) |
| T7 | Technical NFRs | **INVALID: re-run** | No | 10.7K / 268 | ≈0.0120 | Input did not reach the agents ("source is empty"); guardrail refused correctly | [T7.md](T7.md) |
| T8 | Personas | **FAIL** | No | 6.8K / 2.3K | ≈0.0183 | 3 personas found, but no End User story ("simplified view" dropped) | [T8.md](T8.md) |
| T9 | Empty | **PASS** | No | 4.4K / 250 | ≈0.0057 | NONE; no PRD, no stories | [T9.md](T9.md) |
| T10 | Dependency | **PARTIAL** | No | 5.1K / 590 | ≈0.0081 | Dependency, Team Alpha and unknown-ETA risk flagged; SSO not extracted as a requirement | [T10.md](T10.md) |
| T11 | PRD from T1 | **PASS** | No | (T1 run) | — | All 10 template sections; only T1 content | [T11.md](T11.md) |
| T12 | Stories from T11 | **PASS** | No | (T1 run) | — | Epic + "As a user…" story with suggested priority | [T12.md](T12.md) |

**Summary (round 1):** 7 / 12 pass · 1 partial · 3 fail · 1 invalid run · **0 invented requirements in 11 valid runs.**

Costs marked ≈ are computed from the Langfuse token totals at gpt-6.1-terra list price ($1 / $5 per 1M input/output). T1's cost is the sum of the four agent observations in Langfuse. Langfuse trace links were recorded for T1 only (a Langfuse setup issue during the later runs); token totals for T5–T10 were read from Langfuse.

## What the failures have in common

None of the failures is a hallucination. They are all **under-extraction**: the Extractor's anti-hallucination rules made it too conservative, so it dropped or misfiled content that *was* stated.

| Root cause | Tests | Fix (prompts v2) |
|---|---|---|
| Feature conditions ("PDF must include company logo") filed as separate FRs, not as acceptance criteria | T4 | Extractor rule 11: conditions on a feature are verbatim AC linked to that FR |
| Stated but vague needs ("End users need a simplified view", "SSO login") dropped instead of recorded and flagged as ambiguous | T8, T10 | Extractor rule 12 + sharper SUFFICIENT definition |
| Differing stakeholder preferences not recorded as tensions unless strictly contradictory | T6 | Extractor rule 13: stakeholder tensions |
| Persona written as "As a Admins"; contradictions turned into a story | T8, T4, T3 | Story Breakdown rules 2 and 10 tightened |
| Input lost before the pipeline | T7 | Re-run; not a prompt issue |

Before/after evidence for the main fix (T4): [before_after.md](before_after.md).

## Round 2 — prompts v2 (13–15 Nov 2026)

| Test | Why re-run | v1 | v2 | Notes |
|---|---|---|---|---|
| T4 | Main fix (AC) | FAIL | **PASS** | Both AC verbatim; stories carry them ([before_after.md](before_after.md)) |
| T6 | Tension rule | FAIL | **PASS** | 3 stakeholder tensions flagged for decision; neutral |
| T7 | Invalid run | INVALID | **PASS** | 10,000 / < 200ms / p95 / v52 exact, all NFRs |
| T8 | Persona / vague-need rule | FAIL | **PASS** | End User need now FR-2; 3 separate persona stories |
| T10 | Vague-need rule | PARTIAL | **PASS** | SSO login extracted; dependency + unknown-ETA risk kept |
| T2 | Regression | PASS | **PASS** | Still INSUFFICIENT, PRD NOT GENERATED |
| T9 | Regression | PASS | **PASS** | Still NONE, PRD NOT GENERATED |
| T5 | Regression (looser SUFFICIENT rule) | PASS | **PASS** | Still INSUFFICIENT; no PRD; nothing assumed |

## Final status

| | Round 1 (v1) | Round 2 (v2) |
|---|---|---|
| Pass | 7 / 12 | **12 / 12** |
| Partial / Fail / Invalid | 1 / 3 / 1 | 0 / 0 / 0 |
| Invented requirements | 0 | 0 |

T1, T3, T11 and T12 keep their round-1 results (not re-run under v2). Follow-up (15 Nov): Story Breakdown v2 applied in the flow and T8 re-run, with personas now written "As an Admin / End User / Auditor" ([T8.md](T8.md)). No open issues remain.

Screenshots of the T1, T9 and T4 (after fix) runs are in [`../screenshots/`](../screenshots/).

## Beyond the baseline

The baseline inputs are one or two lines long. The final flow was also run on the realistic sample files from the problem statement (two meeting transcripts, the product brief and the stakeholder notes): **4 / 4 pass, 32 of 34 checks met, 13 of 13 hallucination traps avoided** ([`examples/`](../examples/README.md)). Those runs are fully traced in Langfuse ([`langfuse/`](../langfuse/README.md)).

| | Baseline (one-line input) | Realistic input (S1–S4) |
|---|---|---|
| Tokens in / out per run | 4.4K–7.2K / 0.25K–2.3K | 11.0K–23.2K / 3.4K–8.4K |
| Cost per run | $0.006–0.020 | $0.029–0.068 |
| End-to-end time | 20–54 s | 42–120 s |
| Invented requirements | 0 | 0 |
| New issues found | Under-extraction (fixed in v2) | v2 rules over-applied: false tensions, vague asks as stories, technical work as user stories, 17–28 gaps |

The realistic runs show the v2 fix holding on long, messy input, and they define the next iteration ([examples/README.md](../examples/README.md#what-the-realistic-inputs-showed)).

## Screenshots

Playground output for three runs, one screenshot per agent output.

**T1: detailed input, full pipeline** (round 1)

| | |
|---|---|
| Requirement Extractor: requirements with source quotes | ![T1 extraction](../screenshots/T1/Screenshot%202026-11-15%20224750.png) |
| Gap Analyzer: READINESS "Needs clarification"; every gap names who to ask (Sarah) | ![T1 gaps](../screenshots/T1/Screenshot%202026-11-15%20224823.png) |
| PRD Generator: 10 template sections; missing fields read "Not specified in source" | ![T1 PRD](../screenshots/T1/Screenshot%202026-11-15%20224840.png) |
| Story Breakdown: US-001 traced to FR-001 and NFR-001, with the 2-second target kept; finished in 47.6 s | ![T1 stories](../screenshots/T1/Screenshot%202026-11-15%20224855.png) |

**T9: empty notes, sufficiency gate**

| | |
|---|---|
| Extraction: SUFFICIENCY NONE | ![T9 extraction](../screenshots/T9/Screenshot%202026-11-15%20225117.png) |
| Gap Analyzer: READINESS "Not enough information"; fundamental questions (problem, users, outcome, owner) | ![T9 gaps](../screenshots/T9/Screenshot%202026-11-15%20225140.png) |
| PRD and Stories blocked: "PRD NOT GENERATED" and "STORIES NOT GENERATED"; finished in 20.7 s | ![T9 gated](../screenshots/T9/Screenshot%202026-11-15%20225155.png) |

**T4: acceptance criteria, after the Extractor v2 fix** (round 2)

| | |
|---|---|
| Extraction: AC-1 and AC-2 copied word for word | ![T4 extraction](../screenshots/T4%20AFTER%20FIX/Screenshot%202026-11-15%20225338.png) |
| Gap Analyzer: asks what "CSV must preserve formulas" means, instead of assuming | ![T4 gaps](../screenshots/T4%20AFTER%20FIX/Screenshot%202026-11-15%20225357.png) |
| PRD Generator: User Goal "Export reports as PDF and CSV." | ![T4 PRD](../screenshots/T4%20AFTER%20FIX/Screenshot%202026-11-15%20225415.png) |
| Story Breakdown: "PDF must include company logo." carried onto US-001 verbatim. The persona still reads "As a Users" here; Story Breakdown v2, applied later, fixed this (see the T8 re-run) | ![T4 stories](../screenshots/T4%20AFTER%20FIX/Screenshot%202026-11-15%20225433.png) |
