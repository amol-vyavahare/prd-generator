# Q1 — Ideation: Pain Points in NeuronForge's PM Workflow

**Context.** NeuronForge PMs/TPMs turn meeting discussions into PRDs, epics and user stories by hand. The work is slow, every PM formats it differently, and requirements that were said in a meeting often never reach the document. PRD Genie targets the five steps below. For each one, the table lists the manual step today, the agent that replaces or assists it, its inputs/outputs, and the main risk of automating it.

## Pain point map

| # | Pain point | Manual step today | Agent solution in PRD Genie | Input → Output | Key risk | Mitigation |
|---|---|---|---|---|---|---|
| 1 | **Scope gathering is slow and lossy** | PM re-reads or re-listens to meeting transcripts and notes to find what was actually asked for, who asked, and by when | **Requirement Extractor** pulls out functional reqs, NFRs, acceptance criteria, personas, stakeholders, deadlines, constraints, dependencies — each with a source quote | Transcript / notes / brief → structured extraction with a SUFFICIENCY verdict | Agent **invents** a requirement that was never said, or rounds a number (10,000 → "10K") | "Only what is explicitly stated" rule, a source quote on every item, numbers copied verbatim, low temperature |
| 2 | **Stated vs assumed requirements get blurred** | PM fills gaps from memory or assumption ("they probably meant real-time = 1 sec") without flagging it | Extractor separates **stated** items from **ambiguous items**, **contradictions** and **missing information**; never fills a "TBD" | Same input → separate sections for ambiguity, contradictions, missing info | Agent silently resolves a contradiction (e.g. picks 5-second refresh over "minimize API calls") | Contradictions are recorded both-sides with "NEEDS STAKEHOLDER DECISION"; agent may not choose |
| 3 | **Inconsistent PRD formats** | Each PM writes PRDs in their own structure, so engineering can't compare or estimate them consistently | **PRD Generator** always fills the standard 10-section `prd_template.md`; empty sections say "Not specified in source" rather than being dropped | Extraction + template → Markdown PRD | Model "helpfully" pads empty sections with generic content (typical KPIs, security boilerplate) | Template is injected as grounding; rule: use only extraction content; a **sufficiency gate** blocks PRDs for vague/empty input |
| 4 | **Manual epic / story writing** | PM rewrites PRD features as epics and "As a…" stories, re-typing acceptance criteria and guessing priorities | **Story Breakdown** produces Epics → Features → User Stories with verbatim AC, MoSCoW priority and a T-shirt size, one story set per persona | PRD + extraction → story table + underspecified-story list | Personas merged into a generic "user"; extra AC invented; priorities presented as decided when they're suggestions | One story per persona; AC copied verbatim; inferred priorities labeled "(suggested)"; stories traced to FR/NFR IDs |
| 5 | **Follow-up questions are an afterthought** | Missing info is discovered weeks later during estimation or development, causing rework | **Gap Analyzer** (extended capability) lists every missing, ambiguous, contradictory or risky item with a specific clarifying question and who to ask | Source + extraction → gap table + top-3 questions | Agent answers its own questions with assumed defaults, or manufactures gaps | "Ask, never answer" rule; every gap must cite the source; "No blocking gaps found" allowed |

## Why these five

They follow the PM's actual path from **meeting → requirements → PRD → backlog**. Every handoff on that path today is a manual rewrite, and every rewrite can lose or invent a requirement. Automating each step with a single-responsibility agent, and keeping a source quote on every item, removes the rewriting without removing the PM's judgment. The PM still reviews the extraction and answers the gap questions.

## Biggest overall risk

**A PRD that looks complete but contains requirements nobody stated.** A fluent, well-formatted AI document carries false authority, and engineering may build to it. The whole design therefore puts groundedness ahead of completeness. When the input is thin, PRD Genie is designed to refuse ("PRD NOT GENERATED") and ask questions rather than fill the template.

## What testing confirmed

Each pain point was checked against the built pipeline, on the 12 baseline tests and on the four realistic sample inputs (S1–S4).

| # | Pain point | Evidence from testing |
|---|---|---|
| 1 | Scope gathering is slow and lossy | A full extraction, PRD, story set and gap list in 42–45 s for a three-speaker meeting transcript (S1, S2), and about 2 minutes for four stakeholder interviews (S4). Every number came through exactly, including "10,000", "< 200ms at p95" and "v52" (T7) |
| 2 | Stated vs assumed requirements get blurred | 0 invented requirements in every valid run; 13 / 13 input-specific hallucination traps avoided. A *suggested* load-time target in the brief stayed an open question (S3) |
| 3 | Inconsistent PRD formats | All 10 template sections in every generated PRD; vague and empty inputs blocked instead of padded (T2, T5, T9) |
| 4 | Manual epic / story writing | Stories traced to FR/NFR IDs with verbatim acceptance criteria (T4) and one story set per persona (T8). Open issue: technical work is still written as user stories (S3, S4) |
| 5 | Follow-up questions are an afterthought | Every run ends with a gap table that names who to ask, and a top-3 list. Open issue: 15–28 gaps on long inputs is more than a PM will read |

The risk this design targeted, invented requirements, did not appear. The failures that did appear were the opposite: under-extraction in the first round (fixed), then over-cautious flagging on realistic input. Both are covered in [Q3](Q3_architecture_writeup.md) and [Q4](Q4_reflection.md).

