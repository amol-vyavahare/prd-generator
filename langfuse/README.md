# Langfuse traces

`1795087478873-lf-events-export-cmvde2d0h000fad0en729kifu.csv` is a Langfuse export of every observation (140 events, 17 model calls) from the four runs on the sample inputs ([`examples/`](../examples/README.md)), recorded on 19 Nov 2026. The Langfuse project public key has been replaced with `pk-lf-REDACTED`.

| Run | Input | Langfuse session | Trace ID | Tokens in / out | Cost | End-to-end time |
|---|---|---|---|---|---|---|
| S1 | Transcript 1: Reporting feature | New Session 15 | `c351ffac5ceaa27fa699fb841ae43da4` | 10,947 / 3,428 | $0.0308 | 42 s |
| S2 | Transcript 4: Data export | New Session 16 | `37e8d3ae61146ad8c014ec33b1601aac` | 10,981 / 3,601 | $0.0285 | 45 s |
| S3 | Product brief | New Session 17 | `7070e3bbf5c007993c249e9cff667a5b` | 16,394 / 6,391 | $0.0524 | 120 s |
| S4 | Stakeholder notes | New Session 18 | `e519c43c2aa77a143ee7b3f06b90b613` | 23,204 / 8,442 | $0.0680 | 119 s |

Tokens in include cached input; tokens out include hidden reasoning tokens. Cost is Langfuse's per-call cost, summed per run.

## Per agent (mean of S1–S4)

| Agent | Tokens in | Tokens out | Cost / call | Latency | Share of cost |
|---|---|---|---|---|---|
| Requirement Extractor | 1,897 | 1,731 | $0.0101 | 32.5 s | 22% |
| PRD Generator | 4,300 | 1,003 | $0.0097 | 16.4 s | 22% |
| Story Breakdown | 5,484 | 1,427 | $0.0140 | 25.2 s | 31% |
| Gap Analyzer | 3,702 | 1,305 | $0.0111 | 29.6 s | 25% |

## What the traces show

- **Each trace shows every component as its own span** (Chat Input, Prompt Templates, Agents, model calls, Chat Outputs). The PRD Generator and Gap Analyzer start within 50 ms of each other in every run, confirming they run in parallel.
- **The sequential path sets the run time:** Extractor → PRD Generator → Story Breakdown. The Gap Analyzer finished inside that window in S2–S4; in S1 it finished about 1 s after Story Breakdown.
- **26% of output tokens are reasoning tokens** that never appear in the outputs.
- **Prompt caching barely helped:** 91% of input tokens were billed as new cache writes and 9% were read from cache (Extractor and PRD Generator only).
- **One error was caught:** in S3, the Extractor's first call returned HTTP 400 ("Function tools with reasoning_effort are not supported for gpt-6.1-terra in /v1/chat/completions"). The LangFlow Agent component retried and the run completed (about 2 s lost). Fix: set reasoning effort to "none", or use plain model components, since no agent uses tools.

## Screenshots

| | |
|---|---|
| Tracing view: the four runs as 4 root traces and 136 child observations, including 17 ChatOpenAI model calls and 16 Agent spans | ![Langfuse trace table](../screenshots/langfuse/Screenshot%202026-11-20%20154555.png) |
| S4 trace (`e519c43c…`): 1 min 59 s, $0.068, 32K tokens; each LangFlow component is its own span with latency and cost | ![Langfuse S4 trace](../screenshots/langfuse/Screenshot%202026-11-20%20154712.png) |
| S4, Extractor model call: 28.25 s, time to first token 1.79 s, $0.014; output SUFFICIENT, Multi-stakeholder, FRs with source quotes | ![Langfuse S4 Extractor output](../screenshots/langfuse/Screenshot%202026-11-20%20154750.png) |
| S4, Extractor model call input: the raw stakeholder notes, exactly as pasted | ![Langfuse S4 Extractor input](../screenshots/langfuse/Screenshot%202026-11-20%20154904.png) |

## How these numbers are used

- **Cost model:** the mean of S1–S4 (≈ $0.045 per run) is the basis of the cost projection in [Q3 §6](../docs/Q3_architecture_writeup.md#6-cost-analysis): ≈ $0.18 per PM per day and ≈ $4 per PM per month.
- **Optimizations:** the per-agent table drives the cost plan. Story Breakdown (31%) and the Gap Analyzer (25%) are the largest shares; the Gap Analyzer is the first candidate for a cheaper model, and reasoning effort "none" targets the 26% of output that is hidden reasoning.
- **Reliability:** the S3 HTTP 400 was visible only in the trace; the Playground showed a normal run. Reviewing traces for errors, not just outputs, is part of the regression check.
