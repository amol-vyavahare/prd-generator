# PRD Genie — AI-Powered Product Documentation Assistant

Capstone project · Applied Agentic AI for PMs/TPMs · NeuronForge Technologies (case study)

Repository: https://github.com/amol-vyavahare/prd-generator

PRD Genie turns meeting transcripts, product briefs and stakeholder notes into **structured requirements → a template-compliant PRD → epics and user stories**, plus a **gap analysis** with clarifying questions for stakeholders. It's built as a 4-agent **sequential pipeline** in LangFlow, traced with Langfuse, and designed so it **refuses to invent requirements**.

![Architecture](docs/architecture.png)

## Results at a glance

| Measure | Result | Evidence |
|---|---|---|
| Baseline tests (T1–T12) | **12 / 12 pass** (7 / 12 before one prompt iteration) | [test-results/](test-results/README.md) |
| Realistic inputs (sample transcripts, brief, stakeholder notes) | **4 / 4 pass**, 32 / 34 checks, 13 / 13 hallucination traps avoided | [examples/](examples/README.md) |
| Invented requirements | **0** in every valid run | Per-test checklists |
| Vague or empty input | PRD and stories blocked in every case (T2, T5, T9); clarifying questions returned instead | [T2](test-results/T2.md), [T9](test-results/T9.md) |
| Cost per run (Langfuse, measured) | $0.029–0.068 on realistic input (mean ≈ $0.045); $0.006–0.009 when the sufficiency gate blocks | [langfuse/](langfuse/README.md) |
| End-to-end time | 42–45 s for a meeting transcript; ≈ 120 s for long briefs and notes | [langfuse/](langfuse/README.md) |
| Projected run cost | ≈ $4 per PM per month (4 runs a day) | [Q3 §6](docs/Q3_architecture_writeup.md#6-cost-analysis) |

## Agents

| # | Agent | Does | Prompt |
|---|---|---|---|
| 1 | Requirement Extractor | Extracts stated FRs, NFRs, AC, personas, stakeholders, deadlines, dependencies; flags ambiguity, contradictions, missing info; outputs a SUFFICIENCY verdict | [agents/01](agents/01_requirement_extractor.md) |
| 2 | PRD Generator | Fills all 10 sections of `prd_template.md` from the extraction only; blocked for insufficient input | [agents/02](agents/02_prd_generator.md) |
| 3 | Story Breakdown | Epics → Features → "As a [persona]…" stories with verbatim AC, MoSCoW priority, T-shirt size | [agents/03](agents/03_story_breakdown.md) |
| 4 | Gap Analyzer *(extended)* | Gap table with a clarifying question and who to ask; runs in parallel | [agents/04](agents/04_gap_analyzer.md) |

**Orchestration:** sequential pipeline (extract → PRD → stories), because every input follows the same stages. The Gap Analyzer branches off the extraction in parallel. Full rationale: [Q3 writeup](docs/Q3_architecture_writeup.md).

## Repository

```
├── workflow/        PRD Generator-v3-final.json (current flow); earlier exports in workflow/old/
├── agents/          Agent instructions + Prompt Templates, wiring guide
├── langfuse/       Langfuse trace export for the S1–S4 runs, with a per-run and per-agent summary
├── examples/       Full runs on the sample transcripts, product brief and stakeholder notes (S1–S4)
├── test-results/    T1.md … T12.md + summary README (outputs, checks, review)
├── screenshots/     LangFlow canvas, Playground runs (T1, T9, T4 after fix, S4) and Langfuse traces
└── docs/            Architecture diagram, Q1–Q4 answers, slide deck (PowerPoint)
```

## Setup

1. **LangFlow:** `pip install langflow` → `langflow run` (or LangFlow cloud). Import `workflow/PRD Generator-v3-final.json` (Projects → Import); it contains the current (v2) agent instructions.
2. **Model key:** add your OpenAI API key as a LangFlow global variable and select it in each Agent's Language Model.
3. **Langfuse tracing:** create a Langfuse project, then set these before starting LangFlow:
   ```
   LANGFUSE_PUBLIC_KEY=pk-lf-...
   LANGFUSE_SECRET_KEY=sk-lf-...
   LANGFUSE_HOST=https://cloud.langfuse.com
   ```
4. **Try it:** open the Playground and paste a transcript (e.g. from `project-details/PRD Genie/Resources/sample_meeting_transcripts.txt`). Four outputs appear: Extraction, PRD, Stories, Gaps.
5. **Use a new Playground session for each input.** The Agent component keeps chat history within a session, so a second input in the same session can pick up content from the first.
6. **Model setting:** no agent uses tools, so set the model's reasoning effort to "none" where the Agent component exposes it. With the default, Langfuse recorded one HTTP 400 from the model API ("Function tools with reasoning_effort are not supported"); the Agent retried and the run completed, but the setting avoids the error and most hidden reasoning tokens.

## Baseline tests

All 12 baseline tests (T1–T12 from the problem statement) were run manually in the LangFlow Playground, one new session per test, and judged against the expected-output criteria with a per-test checklist ([testing method](test-results/PRD%20Genie%20-%20Manual%20Baseline%20Testing%20Guide.md)).

**Results: 12 / 12 baseline tests pass** after one prompt iteration (7 / 12 on the first run), with **0 invented requirements** in any run. Details: [test-results/README.md](test-results/README.md); the evaluation loop is in [before_after.md](test-results/before_after.md).

**Realistic inputs: 4 / 4 pass** on the sample transcripts, product brief and stakeholder notes, with 13 / 13 input-specific hallucination traps avoided ([examples/](examples/README.md)). Every agent call in those runs is traced in Langfuse ([langfuse/](langfuse/README.md)): $0.029–0.068 per run.

## Known limitations and next iteration

The realistic runs and the Langfuse traces surfaced issues the one-line baseline tests could not. None of them is a hallucination: every item is quoted from the source. They add noise for the PM, so they are the scope of the next prompt iteration.

| Finding | Where seen | Next change |
|---|---|---|
| The tension rule is over-applied: differing needs are flagged as stakeholder conflicts | S3 (team leads vs executives), S4 (C-3, query-layer work vs search) | Flag a tension only when stakeholders want *incompatible* things |
| Vague asks become Must-Have stories | S4: "give me a number I can show the board" → US-003 | Route vague asks to Open Questions, not stories |
| Technical work written as user stories | S3 (PostgreSQL integration), S4 (query-layer optimization, timestamp index, analytics service) | Write technical constraints as "Technical enabler" stories |
| The Gap Analyzer is verbose | 15–21 gaps (S1–S3), 28 gaps (S4) | Cap at the top 8 gaps by impact; the top-3 list stays |
| Document metadata and roles dropped | S3 (brief author), S1 (Raj's and Lisa's roles) | Carry author, owners and roles into the PRD |
| Hidden reasoning tokens and low cache use | 26% of output tokens are reasoning; 9% of input read from cache | Reasoning effort "none"; keep agent instructions as a stable prompt prefix |

## Screenshots

**LangFlow canvas** (final flow, with per-component run times)

![LangFlow canvas: full flow](screenshots/langflow-canvas/Screenshot%202026-11-19%20123803.png)

| | |
|---|---|
| Chat Input → **Requirement Extractor** (2.1K tokens, 19 s) → its Chat Output and the PRD Generator's Prompt Template (`{extraction}` + `{prd_template}`) | ![Canvas: Extractor](screenshots/langflow-canvas/Screenshot%202026-11-19%20123526.png) |
| **PRD Generator** (3.0K tokens, 8 s), fed by its Prompt Template; its response goes to its Chat Output and the Story Breakdown's Prompt Template (`{extraction}` + `{prd}`) | ![Canvas: PRD Generator](screenshots/langflow-canvas/Screenshot%202026-11-19%20123556.png) |
| **Story Breakdown** (3.5K tokens, 7.7 s) → Story Breakdown Chat Output; every agent runs gpt-6.1-terra with no tools | ![Canvas: Story Breakdown](screenshots/langflow-canvas/Screenshot%202026-11-19%20123614.png) |

More views of the canvas are in [`screenshots/langflow-canvas/`](screenshots/langflow-canvas/).

**PRD Genie in action**

| | |
|---|---|
| T1, detailed input: requirements extracted with source quotes | ![T1 run](screenshots/T1/Screenshot%202026-11-15%20224750.png) |
| T9, empty notes: no requirements, so no PRD | ![T9 run](screenshots/T9/Screenshot%202026-11-15%20225117.png) |
| T4 after the fix: acceptance criteria copied word for word | ![T4 after fix](screenshots/T4%20AFTER%20FIX/Screenshot%202026-11-15%20225338.png) |
| S4, stakeholder notes: Gap Analyzer questions routed to named stakeholders | ![S4 Gap Analyzer](screenshots/examples/Screenshot%202026-11-19%20163643.png) |
| S4, stakeholder notes: READINESS "Needs clarification"; the March-release tension between Tom and Raj is gap G1 | ![S4 Gap Analyzer readiness](screenshots/examples/Screenshot%202026-11-19%20163608.png) |
| T9, empty notes: "PRD NOT GENERATED" and "STORIES NOT GENERATED", with the top-3 questions to ask first | ![T9 gated outputs](screenshots/T9/Screenshot%202026-11-15%20225155.png) |

**One run, every stage (T1, detailed input)**

| | |
|---|---|
| Gap Analyzer: READINESS "Needs clarification"; each gap has a type, why it matters, a question and who to ask (Sarah) | ![T1 Gap Analyzer](screenshots/T1/Screenshot%202026-11-15%20224823.png) |
| PRD Generator: the 10-section template; Author is Sarah, and anything not in the input reads "Not specified in source" | ![T1 PRD](screenshots/T1/Screenshot%202026-11-15%20224840.png) |
| Story Breakdown: Epic E1 Report Filtering, US-001 traced to FR-001 and NFR-001, benefit left as "[benefit not specified in source]"; full run 47.6 s | ![T1 stories](screenshots/T1/Screenshot%202026-11-15%20224855.png) |

More stage-by-stage screenshots for T1, T4 and T9 are in [test-results/](test-results/README.md#screenshots), and for S4 in [examples/](examples/README.md#screenshots).

**Langfuse tracing**

| | |
|---|---|
| Trace table: every component and model call from the sample runs | ![Langfuse trace table](screenshots/langfuse/Screenshot%202026-11-20%20154555.png) |
| S4 trace: 1 min 59 s, $0.068, 32K tokens; each component is a span with its own latency and cost | ![Langfuse S4 trace](screenshots/langfuse/Screenshot%202026-11-20%20154712.png) |
| S4 trace: the Extractor's model call (28.25 s, $0.014) and its output: SUFFICIENT, Multi-stakeholder, each FR with its source quote | ![Langfuse S4 Extractor output](screenshots/langfuse/Screenshot%202026-11-20%20154750.png) |
| S4 trace: the Extractor's model call, with the raw stakeholder notes as input | ![Langfuse S4 Extractor call](screenshots/langfuse/Screenshot%202026-11-20%20154904.png) |

The full trace export is in [`langfuse/`](langfuse/README.md).

## Submission documents

| Item | Link |
|---|---|
| Q1 Ideation | [docs/Q1_ideation.md](docs/Q1_ideation.md) |
| Q2 Program Charter | [docs/Q2_program_charter.md](docs/Q2_program_charter.md) |
| Q3 Architecture, implementation, cost & evaluation | [docs/Q3_architecture_writeup.md](docs/Q3_architecture_writeup.md) |
| Q4 Reflection | [docs/Q4_reflection.md](docs/Q4_reflection.md) |
| Baseline results (T1–T12) | [test-results/README.md](test-results/README.md) |
| Runs on the sample inputs (S1–S4) | [examples/README.md](examples/README.md) |
| Langfuse traces | [langfuse/README.md](langfuse/README.md) |
| Slide deck | [PRD Genie - Capstone Presentation (PowerPoint)](docs/PRD%20Genie%20-%20Capstone%20Presentation-v3.pptx) |
| 5-minute demo video | Not included |

## Tech

LangFlow · OpenAI gpt-6.1-terra · Langfuse
