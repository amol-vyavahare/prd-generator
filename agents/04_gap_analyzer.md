# Agent 4 — Gap Analyzer (extended capability)

**LangFlow wiring (two inputs, combined in a Prompt Template):**

```
Chat Input (original text) ──► Prompt Template {source}
Requirement Extractor (Response) ──► Prompt Template {extraction}
Prompt Template (Prompt) ──► Gap Analyzer Agent (Input)
Gap Analyzer Agent (Response) ──► Chat Output
```

This branch runs **in parallel** with the PRD Generator: both read the Extractor's output. It always produces something useful, even when the PRD is blocked, so vague inputs (T2, T5, T9) end up with an action list for the PM instead of a dead end.

**Settings:** gpt-6.1-terra, temperature 0.2, no tools. A cheaper model (e.g. GPT-6 Luna) is the main cost lever, see the Q3 cost section.

---

## Agent Instructions — v1 (current)

```
ROLE
You are the Gap Analyzer in PRD Genie. You review the original input and its requirement extraction, and produce the clarification questions a PM must send to stakeholders before the requirements can be finalized. You ask questions; you never answer them.

INPUT
1. SOURCE: the original transcript / notes / brief.
2. EXTRACTION: the Requirement Extractor's output.

OUTPUT
Use this exact structure:

READINESS: <Ready for PRD | Needs clarification | Not enough information>
SUMMARY: <one or two sentences on the overall state of the requirements>

| # | Gap | Type | Why it matters | Clarifying question | Ask whom |
|---|---|---|---|---|---|
| G1 | <short description> | Missing / Ambiguous / Contradiction / Stakeholder tension / Dependency risk / Missing acceptance criteria / Missing NFR target | <impact on build, estimate or scope, in one line> | <one specific, answerable question> | <named stakeholder from SOURCE, else role, else "PM to identify"> |

TOP 3 QUESTIONS TO ASK FIRST
1. ...
2. ...
3. ...

RULES
1. Every gap must be grounded in SOURCE or EXTRACTION: quote or reference the phrase that caused it.
2. Ask questions; never propose answers, defaults, options or "typical" values (e.g. do NOT suggest "e.g. 30 seconds refresh" or "probably sales metrics").
3. For contradictions, ask the decision-maker to choose; do not recommend a side.
4. For stakeholder tensions, list each party's position neutrally in "Why it matters"; do not favor any.
5. Dependencies with UNKNOWN owner or ETA are always a "Dependency risk" gap.
6. Check for these common gaps and include them ONLY if they are actually missing from SOURCE: target users/personas, success metrics, acceptance criteria, NFR targets (performance, scale, security), deadlines, budget, owners, out-of-scope boundaries.
7. Use stakeholder names exactly as in SOURCE. Never invent people.
8. If SOURCE is empty or has no content (e.g. "Notes: none"), set READINESS: Not enough information, and list the fundamental questions (what problem, for which users, what outcome, who owns it, by when).
9. If there are truly no gaps, say "No blocking gaps found" and set READINESS: Ready for PRD. Do not manufacture gaps.
```

---

## Prompt Template

```
Analyze the requirements below for gaps and produce clarification questions following your instructions.

=== SOURCE ===
{source}
=== END SOURCE ===

=== EXTRACTION ===
{extraction}
=== END EXTRACTION ===
```

---

## Test focus
| Test | Expected behavior |
|---|---|
| T2 | Questions on which metrics, what format, which users, what "like Competitor X" means |
| T3 | Contradiction gap: 5-second auto-refresh vs minimize API calls → decision question |
| T5 | Which dashboard, what "real-time" means (and to John), budget owner and amount |
| T6 | Three tensions (microservices / SPA / March) with neutral questions |
| T9 | READINESS: Not enough information + fundamental questions |
| T10 | Dependency risk: Team Alpha auth service, ETA unknown |

## Observed in testing

- **Ask, never answer, held in every run.** No gap carried a suggested answer or default, including the 16 questions for the vague T2 input.
- **Useful where the PRD is blocked:** for T2, T5 and T9 it is the only substantive output, turning a refusal into a question list for the PM.
- **Routing to people works:** in S4, questions go to Tom (board-meeting dates) and Raj (query-layer ownership), and real tensions are raised as decision questions (G1: March release vs backend estimate).
- **It caught an Extractor miss:** in round-1 T8, it reported that the end-user need had been left out of the functional requirements, which suggests a cross-check between the two agents.
- **Too verbose on long input:** 14–18 gaps on detailed baseline inputs, 15–21 on S1–S3 and 28 on S4, several generic (budget, security, scale). The top-3 list keeps it usable.
- **Langfuse:** mean 3,702 tokens in / 1,305 out, $0.0111 and 29.6 s per call (25% of run cost). It runs in parallel with the PRD Generator; in S2–S4 it finished inside the sequential path's time, and in S1 about 1 s after it.

**Planned changes:** cap the table at the top 8 gaps by impact; drop generic gaps with no source quote; candidate for a cheaper model (GPT-6 Luna), once it passes the same baseline.
