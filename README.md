# PRD Genie — AI-Powered Product Documentation Assistant

Capstone project · Applied Agentic AI for PMs/TPMs · NeuronForge Technologies (case study)

Repository: https://github.com/amol-vyavahare/prd-generator

PRD Genie turns meeting transcripts, product briefs and stakeholder notes into **structured requirements → a template-compliant PRD → epics and user stories**, plus a **gap analysis** with clarifying questions for stakeholders. It's built as a 4-agent **sequential pipeline** in LangFlow, traced with Langfuse, and designed so it **refuses to invent requirements**.

![Architecture](docs/architecture.png)

## Agents

| # | Agent | Does | Prompt |
|---|---|---|---|
| 1 | Requirement Extractor | Extracts stated FRs, NFRs, AC, personas, stakeholders, deadlines, dependencies; flags ambiguity, contradictions, missing info; outputs a SUFFICIENCY verdict | [prompts/01](prompts/01_requirement_extractor.md) |
| 2 | PRD Generator | Fills all 10 sections of `prd_template.md` from the extraction only; blocked for insufficient input | [prompts/02](prompts/02_prd_generator.md) |
| 3 | Story Breakdown | Epics → Features → "As a [persona]…" stories with verbatim AC, MoSCoW priority, T-shirt size | [prompts/03](prompts/03_story_breakdown.md) |
| 4 | Gap Analyzer *(extended)* | Gap table with a clarifying question and who to ask; runs in parallel | [prompts/04](prompts/04_gap_analyzer.md) |

**Orchestration:** sequential pipeline (extract → PRD → stories), because every input follows the same stages. The Gap Analyzer branches off the extraction in parallel. Full rationale: [Q3 writeup](docs/Q3_architecture_writeup.md).

## Repository

```
├── workflow/        PRD Generator-v3-final.json (current flow); earlier exports in workflow/old/
├── prompts/         Agent instructions + Prompt Templates, wiring guide
├── test-results/    T1.md … T12.md + summary README (outputs, checks, review)
├── screenshots/     Canvas, plus Playground runs for T1, T9 and T4 (after fix)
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

## Baseline tests

All 12 baseline tests (T1–T12 from the problem statement) were run manually in the LangFlow Playground, one new session per test, and judged against the expected-output criteria with a per-test checklist ([testing method](test-results/PRD%20Genie%20-%20Manual%20Baseline%20Testing%20Guide.md)).

**Results: 12 / 12 baseline tests pass** after one prompt iteration (7 / 12 on the first run), with **0 invented requirements** in any run. Details: [test-results/README.md](test-results/README.md); the evaluation loop is in [before_after.md](test-results/before_after.md).

## Screenshots

| | |
|---|---|
| LangFlow canvas | ![LangFlow canvas](screenshots/01_langflow_canvas.png) |
| T1, detailed input: requirements extracted with source quotes | ![T1 run](screenshots/T1/Screenshot%202026-11-15%20224750.png) |
| T9, empty notes: no requirements, so no PRD | ![T9 run](screenshots/T9/Screenshot%202026-11-15%20225117.png) |
| T4 after the fix: acceptance criteria copied word for word | ![T4 after fix](screenshots/T4%20AFTER%20FIX/Screenshot%202026-11-15%20225338.png) |

More frames of each run are in the same folders.

## Submission documents

| Item | Link |
|---|---|
| Q1 Ideation | [docs/Q1_ideation.md](docs/Q1_ideation.md) |
| Q2 Program Charter | [docs/Q2_program_charter.md](docs/Q2_program_charter.md) |
| Q3 Architecture, implementation, cost & evaluation | [docs/Q3_architecture_writeup.md](docs/Q3_architecture_writeup.md) |
| Q4 Reflection | [docs/Q4_reflection.md](docs/Q4_reflection.md) |
| Baseline results (T1–T12) | [test-results/README.md](test-results/README.md) |
| Slide deck | [PRD Genie - Capstone Presentation (PowerPoint)](docs/PRD%20Genie%20-%20Capstone%20Presentation-v2.pptx) |
| 5-minute demo video | Not included |

## Tech

LangFlow · OpenAI gpt-6.1-terra · Langfuse
