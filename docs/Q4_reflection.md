# Q4 — Reflection

## 1. What the traces and outputs showed

Langfuse gave me per-agent visibility: the full trace for T1 (each agent's input, output, tokens, latency and cost) and token totals for the later runs. Reading the four agents' outputs side by side for every test produced three findings:

- **The failures were the opposite of what I designed against.** Across 11 valid runs, PRD Genie invented **zero** requirements, numbers, personas or dates. All four failures (T4, T6, T8, T10) were *under-extraction*: the Extractor filed acceptance criteria as separate requirements (T4), dropped stated-but-vague needs, "End users need a simplified view" (T8) and "SSO login" (T10), and didn't call competing stakeholder preferences a tension (T6). My anti-hallucination rules made the agent so cautious that it threw away real content. That's a different, quieter failure: an incomplete PRD looks just as clean as a complete one.
- **Errors start in the first agent and are copied downstream.** In every failing test, the per-agent outputs showed the mistake first appearing in the Extractor; the PRD Generator and Story Breakdown faithfully repeated it. Fixing the Story prompt would have treated the symptom. Interestingly, the Gap Analyzer spotted the T8 omission on its own ("end-user requirement omitted from the extraction's functional requirements"), which points to an automatic cross-check as a future guardrail.
- **The sufficiency gate saves money as well as preventing hallucination.** The full T1 run cost $0.0197 (Langfuse, four agent observations). Gated runs cost about $0.006–0.009 (T9, T5, T6, T10, computed from Langfuse token totals), 55–70% less, because the PRD and Story agents return one line. Latency follows the same pattern: a full run took about 54 s (T8) versus 20–35 s for gated runs. The Extractor alone took about 11 s in T1, and the PRD Generator and Gap Analyzer ran in parallel, as designed.

One run (T7) was invalid: the input never reached the agents (the Gap Analyzer reported "the source is empty"). The guardrails did the right thing with an empty input, but this was a test-harness problem, not a model one. The lesson is to check that the input arrived before judging the output.

### What the realistic inputs and full traces added

After the baseline was at 12 / 12, I ran the final flow on the four realistic sample files (two meeting transcripts, the product brief, the stakeholder notes) and exported every Langfuse observation from those runs. Three things came out that the one-line tests could not show:

- **The fix held, and then overshot.** Grounding was perfect on long, messy input (0 invented requirements, 13 / 13 traps avoided), but the new "must keep" rules were now sometimes applied too eagerly: a false tension between team leads and executives (S3), a vague "number I can show the board" turned into a Must-Have story (S4), and engineering tasks written as user stories. The pendulum swung from omission toward noise. Noise is much less dangerous than invention, because the PM can see and delete it, but it still costs review time.
- **Traces show what the Playground hides.** In S3 the Extractor's first model call failed with an HTTP 400 (a reasoning-effort setting the model rejects) and was retried automatically; the Playground showed a normal run. The traces also showed that 26% of output tokens are hidden reasoning and only 9% of input is read from cache, which turned cost optimization from guesswork into a ranked list.
- **Cost is now measured, not estimated:** $0.029–0.068 per run, ≈ $0.045 on average, about $4 per PM per month. Story Breakdown is the most expensive agent (31%), not the Extractor, because it reads both the PRD and the extraction.

The lesson: a test set made only of short, targeted inputs will pass a prompt that still struggles on real documents. The regression set needs both.

## 2. Evaluation loop: what I changed and why

*Failure:* T4. The Extractor listed "PDF must include company logo" and "CSV must preserve formulas" as functional requirements, reworded them ("…include **the** company logo"), and left ACCEPTANCE CRITERIA empty. The PRD said "No acceptance criteria stated" and the stories had no criteria.

*Diagnosis:* the v1 prompt said AC must be copied verbatim, but never defined what counts as an AC. The model had a "don't invent" rule and no "always keep" rule.

*Fix (Extractor v2):* three "must keep" rules. (11) A condition on a stated feature is a verbatim acceptance criterion linked to that feature. (12) Never drop a stated need: record it and flag the vague details. (13) Competing stakeholder preferences are recorded as tensions. Also a sharper SUFFICIENT definition. (A Story Breakdown v2 for persona grammar followed later.)

*Result:* T4 now lists `AC-1: "PDF must include company logo."` and `AC-2: "CSV must preserve formulas."` word for word, and both stories carry them. The same change fixed T8 (End User story), T10 (SSO extracted as a requirement) and T6 (three stakeholder tensions flagged), while T2, T5 and T9 are still refused. **Baseline went from 7/12 to 12/12 with one prompt iteration on one agent, and invented requirements stayed at zero.** One cosmetic issue ("As a Admins") turned out to be a deployment slip: the Story Breakdown fix had been written but not pasted into the flow. Once applied, T8's stories read "As an Admin / End User / Auditor". Lesson: version the prompts *in the flow export*, not just in the files under `agents/`. Every round-2 improvement came from the Extractor change alone. Full before/after: `test-results/before_after.md`.

The broader lesson: guardrails have two sides. A prompt that only says "don't invent" trades hallucination for omission. Every extraction prompt needs both an **"only what's stated"** rule and an **"everything that's stated"** rule, and the test set must contain cases that catch each.

## 3. Improvement plan

1. **Human approval before PRD generation.** Pause after extraction so the PM confirms the requirements and answers the gap questions; this is the highest-value addition.
2. **Automated groundedness scoring.** Add a Langfuse LLM-as-judge evaluator that checks each PRD line against the source quotes, and track the hallucination rate over time instead of only spot-checking.
3. **RAG over approved past PRDs.** Retrieve similar approved PRDs for style and NFR checklists (as questions, never as requirements).
4. **Fine-tune the Extractor** on 50–100 labeled examples of stated vs assumed requirements, especially messy multi-speaker transcripts.
5. **Version comparison.** Diff two transcript versions to show new, modified and dropped requirements between meetings.
6. **Cheaper model where safe.** Move the Gap Analyzer to a smaller model once it passes the same baseline.
7. **Prompt v3 for over-application.** Flag tensions only for incompatible asks, route vague asks to Open Questions, write technical work as "Technical enabler" stories, and capture document metadata and participant roles. Re-run T1–T12 and S1–S4 to confirm nothing regresses.
8. **Shorter gap list.** Cap the Gap Analyzer at the top 8 gaps by impact (it raised 15–28 on realistic input).
9. **Cheaper, more reliable model settings.** Reasoning effort "none" (no agent uses tools), and keep the agent instructions as a stable prompt prefix so cached-input pricing applies.

## 4. Risks of AI-generated PRDs

- **False authority.** A clean, complete-looking PRD gets trusted more than a messy human draft, even when it's wrong. Mitigation: "AI draft v0.1" labeling, source quotes, mandatory PM review.
- **Invented or "helpful" requirements.** Models fill gaps with industry defaults (typical KPIs, security requirements). Mitigation: grounding rules, sufficiency gate, hallucination metric.
- **Silent conflict resolution.** Picking one side of a stakeholder disagreement hides a decision that belongs to people. Mitigation: contradictions always routed to Open Questions.
- **Lost nuance.** Tone, hesitation and politics in a meeting ("John *mentioned something* about real-time") disappear in a structured format. Mitigation: ambiguous items listed separately, with quotes.
- **Confidential data exposure.** Transcripts contain sensitive business information sent to a third-party API and stored in traces. Mitigation: enterprise API terms, restricted Langfuse access, PII redaction.
- **Skill atrophy and over-reliance.** PMs may stop questioning requirements. Mitigation: the Gap Analyzer makes the questions explicit instead of hiding them.

## 5. Connection to evaluation skills

This project used the course's **evaluate → find failure → fix prompt → re-evaluate** loop in practice. The baseline dataset acted as a regression suite: each test probes one failure mode (vague, contradictory, empty, exact numbers, personas, dependencies). A written checklist per test made pass/fail repeatable, and reading each agent's output separately showed *which* agent failed rather than only *that* the pipeline failed. The main takeaway is that for a document-generation agent, the most important metrics aren't about fluency but **traceability in both directions**: can every line be pointed back to something a person actually said (no hallucination), and does every stated item show up (completeness)? Round 1 passed the first test perfectly and failed the second, which I would not have seen without both kinds of test case.
