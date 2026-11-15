# PRD Genie — Agent prompts and LangFlow wiring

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

## Agent component settings

- **Agent Instructions:** the current version from the agent's file.
- **Input:** the output of the agent's Prompt Template (the Extractor takes Chat Input directly).
- **Tools:** none. No agent calls tools.
- **Model:** gpt-6.1-terra, temperature 0–0.2.

## Test setup

- Langfuse tracing is enabled with three environment variables (`LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`), set before LangFlow starts.
- Each baseline test runs in a new Playground session, because the Agent component keeps chat history within a session; this prevents one test's content from leaking into the next.
- T11 and T12 are not separate runs: they are the PRD and Story Breakdown outputs of the T1 run.
