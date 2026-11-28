# Q2 — Program Charter: PRD Genie

| | |
|---|---|
| **Program** | PRD Genie — AI-powered product documentation assistant |
| **Sponsor** | Head of Product & Innovation, NeuronForge Technologies |
| **Program owner** | AI PM/TPM, Product & Innovation team |
| **Status** | Prototype complete (LangFlow, 4 agents); baseline evaluation complete, 12 / 12 tests passing; 4 / 4 realistic sample inputs passing; cost measured in Langfuse (≈ $0.045 per run) |

## 1. Vision

Every NeuronForge meeting that discusses a product becomes a consistent, traceable PRD and an estimable backlog within minutes. Nothing in the documents is invented, and nothing that was said is lost.

## 2. Objectives

1. **Cut PRD drafting time.** Move PMs from hand-writing PRDs to reviewing an AI draft built from transcripts and notes.
2. **Standardize PRD format.** Every PRD follows the company template, so engineering can estimate consistently.
3. **Stop losing requirements.** Every stated requirement in a transcript is captured and traceable to its source quote.
4. **Surface gaps early.** Ambiguities, contradictions and missing information become stakeholder questions before development starts.
5. **Keep AI output trustworthy.** Hallucination is measured and kept near zero with observability and evaluation.

## 3. Scope

**In scope (v1)**
- Text inputs: meeting transcripts, product briefs, stakeholder notes (paste or file upload)
- Requirement extraction with stated vs ambiguous vs contradictory separation
- PRD generation using `prd_template.md` (10 sections)
- Epic / Feature / User Story breakdown with MoSCoW priority and T-shirt size
- Gap analysis with clarification questions (extended capability)
- Tracing and evaluation with Langfuse; baseline test dataset (T1–T12)

**Out of scope (v1)**
- Live meeting capture or audio transcription
- Auto-publishing to Jira, Confluence or Notion (export is manual copy/Markdown)
- Fine-tuning a custom extraction model
- RAG over past PRDs
- Final priority and estimation decisions (PRD Genie suggests; PMs and engineering decide)

## 4. Success criteria

| Metric | How measured | Target (pilot) |
|---|---|---|
| Extraction completeness | % of stated requirements in a transcript captured by the Extractor (reviewed against a hand-labeled set) | ≥ 95% |
| Hallucination rate | % of PRD/story items **not** traceable to the source input | ≤ 2% (zero on baseline T1–T12) |
| Format compliance | % of generated PRDs containing all 10 template sections | 100% |
| Correct refusal | % of vague/empty inputs (T2, T5, T9 type) that are blocked instead of producing a PRD | 100% |
| PM time saved | PM-reported minutes per PRD, before vs after | ≥ 50% reduction |
| Adoption | % of pilot PMs using PRD Genie for new PRDs after 4 weeks | ≥ 70% |

**Prototype results against these targets** (capstone evaluation, not yet a pilot):

| Metric | Prototype result | Status |
|---|---|---|
| Extraction completeness | 32 / 34 checks met on the four realistic inputs; the two misses were participant roles (S1) and the brief's named author (S3) | Close to target; to be measured on a labeled set in Phase 1 |
| Hallucination rate | 0 invented requirements on T1–T12 and S1–S4; 13 / 13 hallucination traps avoided | On target |
| Format compliance | 10 / 10 template sections in every generated PRD | On target |
| Correct refusal | T2, T5 and T9 blocked in both prompt versions | On target |
| PM time saved | Pipeline runs in 42–120 s; PM review time not yet measured | Pilot metric |
| Adoption | Not measured | Pilot metric |
| Cost per run (added) | $0.029–0.068 on realistic input, ≈ $4 per PM per month | Well within budget |

## 5. Timeline

| Phase | Duration | Exit criteria |
|---|---|---|
| 0. Prototype (capstone) | 3 days | 4-agent pipeline running; T1–T12 executed and documented; Langfuse traces. **Done:** 12 / 12 baseline, 4 / 4 realistic inputs, full traces exported |
| 1. Hardening | 2 weeks | Fixes from trace analysis; all baseline tests pass; a 20-transcript labeled eval set built from real NeuronForge meetings |
| 2. Pilot | 4 weeks | 5–8 PMs/TPMs use it on live work with mandatory human review; weekly metric review |
| 3. Team rollout | 4 weeks | Targets in §4 met in pilot; review UI / HITL approval step; Jira export |
| 4. Org rollout | Ongoing | Monthly eval regression run; cost and quality dashboard |

## 6. Stakeholders

| Stakeholder | Interest | Role in program |
|---|---|---|
| PMs / TPMs | Faster, less repetitive PRD writing | Primary users; review and approve every AI draft |
| Engineering leads | Consistent, estimable PRDs and stories | Validate story quality and sizing; feedback on NFR capture |
| Design | Personas and user needs captured accurately | Review persona and story sections |
| Head of Product (sponsor) | Faster time-to-market, consistent process | Funding, go/no-go at each phase gate |
| Security / IT | Confidential meeting data sent to an LLM API | Approve data handling, API keys, retention |
| Finance | LLM and tooling cost | Approve budget (see cost analysis in Q3) |

## 7. Risks and mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| AI invents requirements, and engineering builds to them | Medium | High | Grounding rules + source quotes; hallucination metric tracked in Langfuse; mandatory PM review before a PRD is shared |
| Vague input produces a confident but empty PRD | Medium | High | Sufficiency gate: PRD and stories blocked for INSUFFICIENT/NONE input; Gap Analyzer produces questions instead |
| Contradictions silently resolved by the model | Medium | Medium | Contradictions listed both-sides, routed to Open Questions; "never pick a side" rule |
| Confidential transcript data leaves the company | Low–Medium | High | Enterprise API terms (no training on data), secrets in env vars, Langfuse access restricted; PII redaction in Phase 1 |
| PMs over-trust the draft and stop reviewing | Medium | High | AI-draft label + version 0.1 on every PRD; "suggested" labels on inferred priorities; review step in rollout |
| Model or prompt changes break quality | Medium | Medium | Re-run the baseline test script on every prompt/model change (regression gate) |
| Guardrails over-correct: noisy flags, vague asks turned into stories (seen in S3, S4) | Medium | Medium | Narrow the tension rule to incompatible asks; route vague asks to Open Questions; keep realistic inputs in the regression set, not only one-line tests |
| Gap list too long to act on (15–28 gaps on long inputs) | High | Low | Cap at the top 8 gaps by impact; keep the top-3 list first |
| Model API configuration errors (HTTP 400 on reasoning-effort setting, seen in S3) | Low | Low | Reasoning effort "none"; alert on Langfuse error-level observations, not just on output quality |
| Low adoption (PMs prefer their own format) | Medium | Medium | Pilot with champions; measure time saved; keep the output editable Markdown |

## 8. Rollout plan

1. **Prototype → hardening.** Fix every baseline failure found in traces; build a labeled eval set from 20 real (anonymized) transcripts.
2. **Pilot with human-in-the-loop.** Pilot PMs run PRD Genie, review the extraction and gap questions, send the questions to stakeholders, then generate the PRD. No AI PRD is shared without a PM sign-off.
3. **Measure weekly.** Track completeness, hallucination rate, format compliance, time saved and cost per PRD from Langfuse plus a short PM survey.
4. **Gate to team rollout** only if the §4 targets hold for 2 consecutive weeks.
5. **Scale.** Add Jira export, an approval step in the UI, and RAG over approved past PRDs, then onboard the remaining PM teams with a 30-minute training session and a prompt/eval owner on the AI PM team.
