# PRD Genie — Runs on the sample inputs

The baseline tests (`test-results/`) use one-line inputs. These runs put the final pipeline (`workflow/PRD Generator-v3-final.json`) through the realistic sample files provided with the problem statement: multi-speaker transcripts, a structured product brief and messy stakeholder interviews. Each file holds the exact input, what a correct output must contain, the hallucination traps specific to that input, the full output of all four agents and the verdict.

| Run | Input | What it shows | Checks | Verdict |
|---|---|---|---|---|
| [S1](S1_transcript_reporting.md) | Transcript 1: Reporting feature | Full PRD from a 3-speaker meeting; an open decision stays open | 6/7 · traps 3/3 | **PASS** (note) |
| [S2](S2_transcript_export.md) | Transcript 4: Data export | Acceptance criteria in speech; a requirement changed mid-meeting | 7/7 · traps 3/3 | **PASS** |
| [S3](S3_product_brief.md) | Product brief | Structured brief; a suggested answer must not become a requirement | 9/10 · traps 3/3 | **PASS** (notes) |
| [S4](S4_stakeholder_notes.md) | Stakeholder notes | Four stakeholders, real conflicts, an under-specified request | 10/10 · traps 4/4 | **PASS** (notes) |

**Result: 4 / 4 pass, 32 of 34 checks met, 13 of 13 hallucination traps avoided, no invented requirements.** All four runs are traced in Langfuse ([`langfuse/`](../langfuse/README.md)): $0.029–0.068 and 42–120 s per run.

## Cost and time per run (Langfuse)

| Run | Tokens in / out | Cost | End-to-end time | Gaps raised |
|---|---|---|---|---|
| S1 | 10,947 / 3,428 | $0.0308 | 42 s | 17 |
| S2 | 10,981 / 3,601 | $0.0285 | 45 s | 15 |
| S3 | 16,394 / 6,391 | $0.0524 | 120 s | 21 |
| S4 | 23,204 / 8,442 | $0.0680 | 119 s | 28 |

Cost and time grow with input length: the four-stakeholder notes (S4) cost about twice as much as a meeting transcript. Per-agent figures and trace IDs are in [`langfuse/`](../langfuse/README.md).

## What the realistic inputs showed

- **Grounding held on long, messy input.** Every number, date and name came through exactly ("under 2 seconds", "every 15 minutes", "8+ seconds", "Q3 2026"). Open decisions stayed open: the data source (S1), the page-load target the brief only *suggested* (S3), and the deadline and rendering approach the stakeholders disagree on (S4).
- **The v2 rules generalised.** Acceptance criteria inside conversational speech were copied word for word (S2), and real stakeholder tensions were flagged for a decision without taking sides (S4).
- **New weakness: the v2 rules are sometimes over-applied.** The tension rule produced a false conflict between two personas with different needs (S3) and a weak one between engineering's query-layer work and search (S4). The "never drop a stated need" rule turned a vague ask into a Must-Have story ("give me a number I can show the board", S4). None of these is a hallucination, since all are quoted from the source, but they add noise for the PM.
- **Technical work written as user stories.** In both S3 and S4, engineering items (PostgreSQL integration, query-layer optimization, a timestamp index, a separate analytics service) became "As a User…" or "As a business analyst…" stories instead of technical enablers.
- **The Gap Analyzer is verbose on long inputs:** 15–21 gaps for S1–S3 and 28 for S4. The top-3 list keeps it usable, but a cap would help.
- **Small misses:** document metadata and roles. The brief's named author (S3) and two meeting participants' roles (S1) were not carried into the PRD.

Next prompt iteration: limit the tension rule to stakeholders who want *incompatible* things; route vague asks to Open Questions instead of stories; write technical constraints as "Technical enabler" stories; carry document metadata (author, owners) into the PRD.

Transcripts 2, 3 and 5 are longer versions of baseline tests T2 (vague), T3 (contradictory) and T5 (incomplete) and are covered there.

## Screenshots

S4 (stakeholder notes) in the LangFlow Playground, New Session 18:

| | |
|---|---|
| Gap Analyzer: READINESS "Needs clarification". G1 is the release-scope tension (Tom wants a basic March release; Raj estimates at least two sprints of backend work) | ![S4 Gap Analyzer readiness](../screenshots/examples/Screenshot%202026-11-19%20163608.png) |
| Gap Analyzer: each gap routed to a named stakeholder (Tom, Raj), then the top-3 questions to ask first | ![S4 top questions](../screenshots/examples/Screenshot%202026-11-19%20163643.png) |
| Langfuse, S4 trace: the Extractor's model call (28.25 s, $0.014) returning SUFFICIENT with a source quote on every FR | ![S4 Extractor in Langfuse](../screenshots/langfuse/Screenshot%202026-11-20%20154750.png) |
