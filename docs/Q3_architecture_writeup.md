# Q3 — PRD Genie: Architecture, Implementation & Evaluation

## 1. Problem summary

NeuronForge PMs/TPMs spend hours turning meeting transcripts and notes into PRDs, epics and user stories by hand, and every PM uses a different format. PRD Genie is a multi-agent assistant that extracts requirements from raw text, generates a template-compliant PRD, breaks it into prioritized user stories, and lists the clarifying questions stakeholders still need to answer. The biggest risk is **inventing requirements that were never stated**, so every design choice below favors groundedness over completeness.

## 2. Architecture

![PRD Genie architecture](architecture.png)

**Orchestration pattern: Sequential Pipeline, with one parallel branch.** Every input, whether transcript, brief or notes, goes through the same fixed stages: *extract → generate PRD → break into stories*. Each stage needs the previous stage's output, so a fixed order is the simplest pattern that fits. A **Router** would only help if different input types needed different parsers. They don't: the Extractor handles all three formats, and it classifies the input type itself (Detailed, Vague, Contradictory…) as part of its output. A **Hierarchical** pattern would add an orchestrator agent, more tokens and more failure points, with no benefit for single-document inputs. The **Gap Analyzer** runs in parallel off the Extractor's output because it doesn't depend on the PRD. That means it still produces useful clarification questions when the PRD is blocked for vague input.

**Hallucination control is built into the flow.** The Extractor emits a `SUFFICIENCY` verdict (SUFFICIENT / INSUFFICIENT / NONE). The PRD Generator and Story Breakdown agents check it first and return "NOT GENERATED" plus the missing-information list instead of filling the template. This is how T2, T5 and T9 are handled without extra LangFlow components.

![T9: PRD and stories blocked for empty notes](../screenshots/T9/Screenshot%202026-11-15%20225155.png)

*T9 ("Meeting happened. Notes: none."): the Gap Analyzer's top-3 questions, then "PRD NOT GENERATED" and "STORIES NOT GENERATED". The run finished in 20.7 s.*

## 3. Tool selection

| Category | Choice | Why |
|---|---|---|
| Workflow platform | **LangFlow** | Visual multi-agent builder suited to prompt-heavy pipelines; Prompt Template components cleanly combine multiple inputs (`{extraction}` + `{prd_template}`); one-click JSON export; native Langfuse tracing via env vars |
| LLM | **OpenAI gpt-6.1-terra** (all 4 agents) | Strong instruction-following for strict output formats at mid-tier price ($1 / $5 per 1M input/output tokens). Long context (1M+) handles full transcripts. One model keeps behavior consistent during evaluation; see §6 for a cheaper per-agent split |
| Document ingestion | Chat Input (paste) + template text in Prompt Template | Inputs are plain text; no parsing library or OAuth needed |
| Grounding source | Source transcript + `prd_template.md` | PRD content comes only from the extraction; structure comes only from the template |
| Observability | **Langfuse** | Traces each run with per-agent input/output, tokens, latency and cost; connected with 3 environment variables |
| Output | Markdown in Chat Outputs (one per stage) | Readable in the Playground and copy-ready for Confluence/Jira |
| Auth | API keys in LangFlow global variables / `.env` | No user data APIs, so no OAuth needed; keys stay out of the exported JSON |
| Testing | Manual Playground runs + per-test checklists (`test-results/`) | A new session per test prevents memory leakage; every output is judged against the problem statement's expected-output criteria |

## 4. Agents

| Agent | Single responsibility | Input → Output | Key prompt rules (guardrails) |
|---|---|---|---|
| **1. Requirement Extractor** | Turn raw text into structured, traceable requirements | Chat Input → labeled sections: FR, NFR, verbatim AC, personas, stakeholders, deadlines, constraints, dependencies, contradictions, ambiguous items, missing info, risks, SUFFICIENCY | Only explicitly stated items; a source quote on each; numbers/versions copied exactly; contradictions recorded both-sides, never resolved; "TBD"/vague phrases go to ambiguous/missing, never filled; **vague-input rule** sets INSUFFICIENT/NONE |
| **2. PRD Generator** | Format the extraction into the company PRD template | Prompt Template `{extraction}` + `{prd_template}` → 10-section Markdown PRD | **Sufficiency gate**; use only extraction content; keep every section ("Not specified in source"); inferred priorities labeled "Suggested"; contradictions → Open Questions |
| **3. Story Breakdown** | Decompose the PRD into an estimable backlog | Prompt Template `{prd}` + `{extraction}` → Epics → Features → "As a [persona]…" stories with AC, MoSCoW priority, T-shirt size, source FR/NFR ID | Gate on "PRD NOT GENERATED"; one story set per persona (no generic "user"); AC verbatim, none added; unknown-ETA dependencies sized ≥ L and flagged |
| **4. Gap Analyzer** *(extended)* | Turn gaps into stakeholder questions | Prompt Template `{source}` + `{extraction}` → READINESS, gap table (type, impact, question, ask whom), top-3 questions | Ask, never answer; no suggested defaults; every gap cites the source; no invented people; "No blocking gaps found" allowed |

The Story Breakdown agent also assigns **T-shirt sizes (S/M/L/XL)** and lists underspecified stories, which partly covers the Scope Estimator extended capability.

**Human in the loop.** The output is designed for a PM review step, not autonomous publishing. Every PRD is marked "Version 0.1 (AI draft)", and gap questions go to the named stakeholders before the PRD is finalized. In production (see Q2), a LangFlow approval step between extraction and PRD generation would make this explicit.

## 5. Implementation & testing

All 12 baseline inputs were run manually in the LangFlow Playground, each in a new chat session so agent memory couldn't leak between tests. Full outputs of all 4 agents, the checklist and the verdict for every test are in [`test-results/`](../test-results/README.md).

| Test | Type | Round 1 (prompts v1) | Round 2 (prompts v2) | Notes |
|---|---|---|---|---|
| T1 | Detailed | **PASS** | — | All 6 expected items; nothing added |
| T2 | Vague | **PASS** | **PASS** | INSUFFICIENT; PRD and stories blocked; 16 clarifying questions |
| T3 | Contradictory | **PASS** (note) | — | C-1 flagged "Needs stakeholder decision"; story agent merged both sides into one story |
| T4 | AC verbatim | **FAIL** | **PASS** | AC filed as FRs and reworded; stories had no criteria |
| T5 | Incomplete | **PASS** | **PASS** | Dashboard, real-time and budget listed as missing; John asked; still refused under v2 |
| T6 | Multi-stakeholder | **FAIL** | **PASS** | 3 viewpoints captured neutrally, but no tension identified |
| T7 | Technical NFRs | **INVALID: re-run** | **PASS** | Input never reached the agents; guardrail correctly refused an empty input |
| T8 | Personas | **FAIL** | **PASS** | 3 personas found; End User need dropped, so no End User story |
| T9 | Empty | **PASS** | **PASS** | NONE; no PRD, no stories |
| T10 | Dependency | **PARTIAL** | **PASS** | Dependency, Team Alpha and unknown-ETA risk flagged; SSO not extracted as an FR |
| T11 | PRD from T1 | **PASS** | — | All 10 template sections; only T1 content |
| T12 | Stories from T11 | **PASS** | — | Epic + "As a user…" story with suggested priority |

**Round 1: 7 / 12 pass, 1 partial, 3 fail, 1 invalid run, and 0 invented requirements across 11 valid runs.** **Round 2 (prompts v2): all 5 failing or invalid tests now pass, and the refusal cases T2, T5 and T9 are unchanged, giving 12 / 12 with still 0 invented requirements.** "—" means not re-run; the round-1 pass stands.

**Realistic inputs.** The final flow was also run on the provided sample files: two meeting transcripts, the product brief and the stakeholder notes ([`examples/`](../examples/README.md)). **4 / 4 passed, with 32 of 34 checks met and 13 of 13 input-specific hallucination traps avoided.** For example, the brief's *suggested* "under 3 seconds" stayed an open question. The runs exposed a new, milder weakness: the v2 rules are sometimes over-applied (a false persona "tension", vague asks written as stories).

**Testing observations.**
- **What worked:** the grounding rules held everywhere. No run added a requirement, number, persona or date that wasn't in the input. The sufficiency gate blocked PRD and story generation for every vague or empty input (T2, T5, T9), and the Gap Analyzer turned each of those into a specific question list instead of a dead end. Contradictions (T3) went to Open Questions without a side being picked, and the PRD always kept all 10 template sections.
- **Where it failed:** in the opposite direction from the risk the design targeted. The Extractor *under-extracted*. It filed feature conditions as separate requirements instead of acceptance criteria (T4). It dropped stated-but-vague needs, "End users need a simplified view" (T8) and "SSO login" (T10). And it recorded differing stakeholder preferences without calling them tensions (T6). Each mistake started in the Extractor and was copied by every later agent. The Gap Analyzer even noticed the T8 omission ("end-user requirement omitted from the extraction's functional requirements"), which suggests a cross-check between the two agents would catch this class of error automatically.
- **Evaluation loop (before → after):** v1 told the Extractor what *not* to invent, but not what it must *always keep*. v2 adds three "must keep" rules: conditions on a feature are verbatim acceptance criteria; never drop a stated need, flag it as ambiguous instead; and stakeholder preferences that compete are recorded as tensions. It also adds a sharper SUFFICIENT definition, plus a Story Breakdown v2 (singular personas), applied afterwards and verified on T8. Before/after for T4 is in [`before_after.md`](../test-results/before_after.md). Re-run result: T4 FAIL → PASS (both criteria verbatim and on the stories), T6 FAIL → PASS (3 stakeholder tensions flagged for decision), T8 FAIL → PASS (End User need is now FR-2, with 3 separate persona stories), T10 PARTIAL → PASS (SSO login extracted; dependency and risk kept); regressions T2, T5 and T9 still refused. One prompt iteration on one agent fixed four failures.
- **Test-harness lesson (T7):** the first T7 run never received its input (the Gap Analyzer reported "the source is empty"). The guardrails refused correctly, but the result was meaningless. On re-run with the input delivered, every number came through exactly (10,000 / < 200ms / p95 / v52). Checking that the input arrived is now step one of reading a result.
- **Caught by tracing:** in the S3 run, the Extractor's first model call failed (HTTP 400: the LangFlow Agent component sends a reasoning-effort setting together with tool support, which gpt-6.1-terra rejects on this API). The run retried automatically and finished, losing about 2 seconds. The fix is to set reasoning effort to "none", or to use plain model components, since no agent uses tools.
- **Follow-up fix:** round 2 left plural personas ("As a Admins") in the stories, because the Story Breakdown v2 instructions had been written but not applied in the flow. Once applied, the T8 re-run produced "As an Admin / As an End User / As an Auditor". Every round-2 result above came from the Extractor change alone.
- **Other notes:** the Gap Analyzer is verbose, raising 14–18 gaps even for detailed inputs, many of them generic (budget, security, scale). This is noise rather than hallucination; capping it at the top 8 gaps by impact would make the output easier for a PM to act on. On the realistic inputs it grew to 15–21 gaps (S1–S3) and 28 (S4).
- **Realistic-input findings (S1–S4):** the v2 "must keep" rules generalised (acceptance criteria inside conversational speech were copied word for word in S2), but they are now sometimes over-applied. The tension rule flagged team leads vs executives as a conflict when they simply need different things (S3, C-1), and that false tension blocked two stories downstream. "Give me a number I can show the board" became a Must-Have story (S4, US-003) as well as an ambiguous item. Technical work (query-layer optimization, a timestamp index, a separate analytics service, PostgreSQL integration) was written as user stories. Two small misses were metadata: the brief's author (S3) and two participants' roles (S1). None of these is a hallucination; each is quoted from the source. The next iteration narrows the tension rule to incompatible asks, routes vague asks to Open Questions, and adds "Technical enabler" stories.

## 6. Cost analysis

Pricing: gpt-6.1-terra at **$1.00 per 1M input tokens and $5.00 per 1M output tokens** ([OpenAI pricing, via pricepertoken.com](https://pricepertoken.com/pricing-page/model/openai-gpt-6.1-terra)).

**Measured in Langfuse.** Costs below are Langfuse's per-call costs, summed per run. The full trace export for the four realistic runs is in [`langfuse/`](../langfuse/README.md).

![Langfuse: S4 trace](../screenshots/langfuse/Screenshot%202026-11-20%20154712.png)

*Langfuse trace for S4 (stakeholder notes): 1 min 59 s, $0.068, 32K tokens. Each LangFlow component is its own span with latency and cost.*

| Run | Input | Tokens in / out | Cost / run | End-to-end time |
|---|---|---|---|---|
| T1 | One-line baseline input, full PRD + stories | 7.2K / 2.1K | $0.020 | — |
| T5, T6, T10 | Baseline input stopped by the sufficiency gate | 5.1K–5.5K / 0.6K–0.8K | $0.008–0.009 | 25–35 s |
| S1, S2 | Real meeting transcripts | 11.0K / 3.4K–3.6K | $0.029–0.031 | 42–45 s |
| S3, S4 | Product brief; four stakeholder interviews | 16.4K–23.2K / 6.4K–8.4K | $0.052–0.068 | ≈ 120 s |

Findings: **runs stopped by the gate cost 55–70% less**, because the PRD and Story agents return one line. On realistic input, cost grows with input length, and **26% of output tokens are hidden reasoning tokens**, paid for but never shown. Story Breakdown is the most expensive agent (31% of cost), because it reads both the PRD and the extraction.

| Agent (mean of S1–S4) | Tokens in / out | Cost / call | Latency | Share of cost |
|---|---|---|---|---|
| Requirement Extractor | 1,897 / 1,731 | $0.0101 | 32.5 s | 22% |
| PRD Generator | 4,300 / 1,003 | $0.0097 | 16.4 s | 22% |
| Story Breakdown | 5,484 / 1,427 | $0.0140 | 25.2 s | 31% |
| Gap Analyzer | 3,702 / 1,305 | $0.0111 | 29.6 s | 25% |

| Cost item | Value |
|---|---|
| Cost per run on realistic input (mean of S1–S4, measured) | **≈ $0.045** |
| Runs per PM per day | 4 (≈2 meetings, each run once plus once after clarifications) |
| Cost per PM per day | 4 × $0.045 ≈ **$0.18** |
| Cost per PM per month (22 working days) | ≈ **$4** |
| 50 PMs / month | ≈ $200 |
| Langfuse | Free tier is enough for evaluation and a pilot |
| Value comparison | A PM's monthly LLM cost (≈ $4) is far below the value of a single hour of PM time saved. |

**Optimizations, if volume grows:**
1. Move the Gap Analyzer to a cheaper model such as GPT-6 Luna (listed at $0.10 / $0.50 per 1M), roughly a 22% saving per run (the Gap Analyzer is 25% of measured cost, cut by 90%), after checking it still passes the baseline. Keep the Extractor on the stronger model: round 1 showed every failure starts there.
2. Keep agent instructions as a stable prompt prefix so cached-input pricing applies. In the traces only 9% of input tokens were read from cache; 91% were billed as new cache writes.
3. Set reasoning effort to "none" (the agents use no tools and no multi-step reasoning), which removes most of the 26% hidden reasoning output. This also fixes the one model error the traces caught (see section 5).
4. Cap the Gap Analyzer at the top 8 gaps: less output, less PM reading.

## 7. Evaluation strategy (production metrics)

| Metric | Question it answers | How it's measured |
|---|---|---|
| **Extraction completeness** | Is it accurate? | % of stated requirements in a labeled transcript set that appear in the extraction (weekly sample of 20 transcripts, PM-labeled) |
| **Hallucination rate** | Is it trustworthy? | % of PRD/story items **not traceable** to a source quote. Checked with a Langfuse LLM-as-judge evaluator (groundedness: "is every requirement supported by the source?") plus a weekly human spot-check |
| **Format compliance** | Is it consistent? | % of PRDs with all 10 template sections (automatic check, same as T11) |
| **Correct refusal rate** | Does it refuse safely? | % of vague/empty inputs blocked instead of producing a PRD (T2/T5/T9-style regression set) |
| **PM time saved & adoption** | Is it useful? | Minutes per PRD before vs after (survey), and the share of new PRDs started in PRD Genie |

**Regression gate:** re-run the 12 baseline tests after every prompt or model change (in production, automated through the LangFlow REST API), and ship only if every test that passed before still passes.
