# PRD Genie — Agents: instructions and LangFlow wiring

Each file holds one agent's **Agent Instructions** (the system prompt: role, output format, rules) and, where the agent has two inputs, the **Prompt Template** that combines them. Earlier versions are kept below the current one to show how the prompts changed during evaluation.

| File | Agent | Inputs | Prompt Template |
|---|---|---|---|
| `01_requirement_extractor.md` | Requirement Extractor | Chat Input | None (single input) |
| `02_prd_generator.md` | PRD Generator | extraction + prd_template | Yes |
| `03_story_breakdown.md` | Story Breakdown | prd + extraction | Yes |
| `04_gap_analyzer.md` | Gap Analyzer (extended) | source + extraction | Yes |

## Canvas (sequential pipeline + parallel Gap Analyzer)

```
                        ┌────────────────────────────┐
 Chat Input ───────────►│ 1. Requirement Extractor    │──► Chat Output (Extraction)
     │                  └─────────────┬──────────────┘
     │                                │ Response
     │          ┌─────────────────────┼─────────────────────────────┐
     │          ▼                     ▼                             ▼
     │   Prompt Template B      Prompt Template A              (to Template C)
     └──►  {source}             {extraction}
           {extraction}         {prd_template} ◄── prd_template.md text
                │                     │
                ▼                     ▼
        4. Gap Analyzer        2. PRD Generator ──► Chat Output (PRD)
                │                     │ Response
                ▼                     ▼
        Chat Output (Gaps)     Prompt Template C {prd} {extraction}
                                      │
                                      ▼
                               3. Story Breakdown ──► Chat Output (Stories)
```

### On the LangFlow canvas

| | |
|---|---|
| Chat Input → Requirement Extractor → its Chat Output and the PRD Generator's Prompt Template | ![Canvas: Extractor](../screenshots/langflow-canvas/Screenshot%202026-11-19%20123526.png) |
| PRD Generator Prompt Template (`{extraction}`, `{prd_template}`) → PRD Generator → Story Breakdown Prompt Template | ![Canvas: PRD Generator](../screenshots/langflow-canvas/Screenshot%202026-11-19%20123556.png) |
| Story Breakdown Prompt Template (`{extraction}`, `{prd}`) → Story Breakdown → Chat Output | ![Canvas: Story Breakdown](../screenshots/langflow-canvas/Screenshot%202026-11-19%20123614.png) |

The full canvas is in the [main README](../README.md#screenshots).

## Agent component settings

- **Agent Instructions:** the current version from the agent's file.
- **Input:** the output of the agent's Prompt Template (the Extractor takes Chat Input directly).
- **Tools:** none. No agent calls tools.
- **Model:** gpt-6.1-terra, temperature 0–0.2.
- **Reasoning effort:** set to "none" where the component exposes it. The agents use no tools and need no multi-step reasoning. With the default setting, one Extractor call in the S3 run returned HTTP 400 ("Function tools with reasoning_effort are not supported for gpt-6.1-terra in /v1/chat/completions") before the Agent retried, and 26% of output tokens across S1–S4 were hidden reasoning.

## Test setup

- Langfuse tracing is enabled with three environment variables (`LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`), set before LangFlow starts.
- Each baseline test runs in a new Playground session, because the Agent component keeps chat history within a session; this prevents one test's content from leaking into the next.
- T11 and T12 are not separate runs: they are the PRD and Story Breakdown outputs of the T1 run.

## Measured cost and latency per agent

Mean of the four realistic runs (S1–S4), from the Langfuse export in [`langfuse/`](../langfuse/README.md):

| Agent | Tokens in | Tokens out | Cost / call | Latency | Share of run cost |
|---|---|---|---|---|---|
| 1. Requirement Extractor | 1,897 | 1,731 | $0.0101 | 32.5 s | 22% |
| 2. PRD Generator | 4,300 | 1,003 | $0.0097 | 16.4 s | 22% |
| 3. Story Breakdown | 5,484 | 1,427 | $0.0140 | 25.2 s | 31% |
| 4. Gap Analyzer | 3,702 | 1,305 | $0.0111 | 29.6 s | 25% |

The PRD Generator and Gap Analyzer start within 50 ms of each other in every trace, so the parallel branch adds no time to the run. The sequential path (Extractor → PRD Generator → Story Breakdown) sets the end-to-end time.

## Status of each agent

| Agent | Current version | Baseline (T1–T12) | Realistic inputs (S1–S4) | Planned next change |
|---|---|---|---|---|
| Requirement Extractor | v2 | All extraction checks pass after v2 (was the source of every round-1 failure) | Exact numbers, dates and quotes; open decisions kept open. Tension rule over-applied (S3, S4); roles and document author missed (S1, S3) | Tension only for incompatible asks; capture roles and document metadata |
| PRD Generator | v1 | All 10 sections in every run; blocked for T2, T5, T9 | All 10 sections; brief author not carried over (S3) | Carry author and owners into Product Overview |
| Story Breakdown | v2 | Verbatim AC (T4); one story set per persona (T8) | Vague ask became a Must-Have story (S4, US-003); technical work written as user stories (S3, S4) | Vague asks → Open Questions; "Technical enabler" stories |
| Gap Analyzer | v1 | Questions for every gated input; no suggested answers | Useful top-3 lists, but 15–28 gaps per run | Cap at the top 8 gaps by impact |

Each agent's file has an **Observed in testing** section with the details.
