# Evaluation loop — before / after

| Field | Value |
|---|---|
| Test | **T4: Feature request with acceptance criteria** (plus T8, T10 and T6, which share the root cause) |
| Agent changed | Requirement Extractor (v1 → v2), which produced every round-2 fix. Story Breakdown v2 (persona grammar) was applied afterwards and checked on T8 |
| Failure (one line) | Acceptance criteria were filed as separate functional requirements and reworded, so the PRD and stories said "No acceptance criteria stated" |
| Found how | Reading each agent's output for the T4 run: the error starts at the Extractor and is copied by every later agent, so the fix belongs in the Extractor, not the Story agent |

## Before (prompts v1)

**Input:** `Users need to export reports as PDF and CSV. PDF must include company logo. CSV must preserve formulas.`

**Expected:** extract acceptance criteria verbatim; generate stories with these as criteria; add no extra criteria.

**Agent instructions (relevant part, v1):** v1 had a rule that AC must be copied word for word, but nothing told the agent *what counts* as an acceptance criterion:

```text
3. Acceptance criteria must be copied word for word. Do not add criteria that were not stated.
```

**Failing output (Requirement Extractor, v1):**

```markdown
FUNCTIONAL REQUIREMENTS
- FR-1: Users must be able to export reports as PDF and CSV. | Source: "Users need to export reports as PDF and CSV."
- FR-2: PDF exports must include the company logo. | Source: "PDF must include company logo."
- FR-3: CSV exports must preserve formulas. | Source: "CSV must preserve formulas."

ACCEPTANCE CRITERIA (verbatim)
None stated.
```

**Knock-on effect (Story Breakdown, v1):**

```markdown
| US-001 | As a Users, I want to export reports as PDF with the company logo, so that [benefit not specified in source] | None stated | Must Have (suggested) | M | FR-001, FR-002 |
| US-002 | As a Users, I want to export reports as CSV with formulas preserved, so that [benefit not specified in source] | None stated | Must Have (suggested) | M | FR-001, FR-003 |
```

Problems: (1) AC reworded ("PDF exports must include **the** company logo"); (2) AC section empty; (3) stories carry no criteria; (4) "As a Users".

Langfuse trace links were not recorded for this run.

## Change made

Rules added to the **Requirement Extractor** (v2):

```text
11. ACCEPTANCE CRITERIA: a sentence that sets a condition on a stated feature (e.g. "PDF must include company logo", "CSV must preserve formulas") is an ACCEPTANCE CRITERION of that feature, not a separate requirement. Copy it word for word, inside quotation marks, under ACCEPTANCE CRITERIA as "AC-n (for FR-x)". Do not also list it as its own FR, and never reword it.
12. NEVER DROP A STATED NEED: every capability a person or persona is said to need or want (e.g. "End users need a simplified view", "SSO login") MUST appear as a FUNCTIONAL REQUIREMENT in the speaker's own words, even when it is vague. Put the unclear details in AMBIGUOUS ITEMS and MISSING INFORMATION. Under-specified is not the same as unstated. Every persona listed under USER PERSONAS must have at least one FR.
13. STAKEHOLDER TENSIONS: when different stakeholders state different preferences or priorities (e.g. architecture choice vs design choice vs deadline), list each pair under CONTRADICTIONS / TENSIONS as "Stakeholder tension", even if they are not strictly incompatible, explain in one sentence why they may compete (effort, scope, schedule), and mark NEEDS STAKEHOLDER DECISION. Record preferences ("wants") as viewpoints, not as CONSTRAINTS.
```

Plus a sharper SUFFICIENT definition (a specific capability is stated, even if details are missing). A **Story Breakdown** v2 (singular personas, a story for every persona) was applied later, after the round-2 runs, so it played no part in the results below; see "Follow-up fix".

**Why:** round 1 showed **0 hallucinations but 4 under-extraction failures** (T4, T6, T8, T10). The v1 rules told the agent what *not* to invent, but not what it must *always keep*, so it played safe and dropped or misfiled stated content. v2 adds the "must keep" side without loosening any anti-invention rule.

## After (prompts v2)

**Output after the change (Requirement Extractor + Story Breakdown, T4):**

### 1. Requirement Extractor
```markdown
SUFFICIENCY: SUFFICIENT
SUFFICIENCY REASON: The input states specific report export capabilities.

INPUT TYPE: Detailed

FUNCTIONAL REQUIREMENTS
- FR-1: Users need to export reports as PDF. | Source: "Users need to export reports as PDF and CSV."
- FR-2: Users need to export reports as CSV. | Source: "Users need to export reports as PDF and CSV."

NON-FUNCTIONAL REQUIREMENTS
None stated.

ACCEPTANCE CRITERIA (verbatim)
- AC-1 (for FR-1): "PDF must include company logo."
- AC-2 (for FR-2): "CSV must preserve formulas."

USER PERSONAS
- Users — Need: Export reports as PDF and CSV. | Source: "Users need to export reports as PDF and CSV."

STAKEHOLDERS & VIEWPOINTS
None stated.

DEADLINES & TIMELINE
None stated.

CONSTRAINTS
None stated.

DEPENDENCIES
None stated.

CONTRADICTIONS / TENSIONS
None stated.

AMBIGUOUS ITEMS
None stated.

ASSUMPTIONS
None stated.

MISSING INFORMATION
None stated.

RISKS
None stated.
```


### 3. Story Breakdown
```markdown
## Epic E1: Report Export
Goal: Export reports as PDF and CSV.

### Feature F1.1: PDF Export
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-001 | As a Users, I want to export reports as PDF, so that [benefit not specified in source] | - PDF must include company logo. | Must Have (suggested) | M | FR-001 |

### Feature F1.2: CSV Export
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-002 | As a Users, I want to export reports as CSV, so that [benefit not specified in source] | - CSV must preserve formulas. | Must Have (suggested) | M | FR-002 |

## Story Summary
| Epic | # Stories | Must | Should | Nice |
|---|---|---|---|---|
| E1: Report Export | 2 | 2 | 0 | 0 |

## Underspecified Stories
None.
```



Screenshots of this run: [`screenshots/T4 AFTER FIX/`](../screenshots/T4%20AFTER%20FIX/). Langfuse trace links were not recorded.

**Verified after (T4):**

| Check | v1 | v2 |
|---|---|---|
| AC copied word for word | ✗ reworded, filed as FR-2 / FR-3 | ✓ `AC-1 (for FR-1): "PDF must include company logo."`, `AC-2 (for FR-2): "CSV must preserve formulas."` |
| ACCEPTANCE CRITERIA section filled | ✗ "None stated." | ✓ 2 criteria |
| Stories carry the criteria | ✗ "None stated" | ✓ US-001 → logo, US-002 → formulas |
| No extra criteria | ✓ | ✓ |
| Persona grammar | "As a Users" | still "As a Users" (cosmetic, see below) |

**T4: FAIL → PASS.**

## Other re-runs with v2

| Test | v1 result | v2 result | Notes |
|---|---|---|---|
| T6 | FAIL: no tension | **PASS** | C-1/C-2/C-3 "Stakeholder tension… NEEDS STAKEHOLDER DECISION"; preferences now viewpoints, not constraints (rule 13) |
| T7 | INVALID | **PASS** | Input arrived this time; 10,000 / < 200ms / p95 / v52 exact, all NFRs |
| T8 | FAIL: no End User story | **PASS** | "End users need a simplified view" is now FR-2; 3 separate stories (rule 12) |
| T10 | PARTIAL: SSO not an FR | **PASS** | FR-1 "SSO login", SUFFICIENT; Team Alpha dependency + unknown-ETA risk kept; XL story flagged underspecified (rule 12) |

## Regression check (must not change)

- [x] T2 still INSUFFICIENT, PRD NOT GENERATED (the new rules must not turn "better reporting" into a feature)
- [x] T9 still NONE, PRD NOT GENERATED
- [x] T5 still INSUFFICIENT, PRD NOT GENERATED (re-run 15 Nov: "Discussed dashboard" is still a topic, not a capability)

**Result:** one prompt iteration on one agent fixed all four under-extraction failures (T4, T6, T8, T10) with no regressions on the refusal cases (T2, T5, T9) and no new hallucinations. Baseline: **7/12 → 12/12 pass**.

**Still open (known issues):**
- ~~Plural personas ("As a Admins")~~ **Resolved 15 Nov:** see "Follow-up fix" below.
- T1, T3, T11 and T12 were not re-run under v2. T5, the input most at risk from the wider SUFFICIENT definition, was re-run and is still correctly refused.

## Follow-up fix: Story Breakdown v2 (15 Nov 2026)

Round 2 left one cosmetic issue: stories said "As a Admins", "As a Users". The cause was that Story Breakdown v2 had been written in `agents/03_story_breakdown.md` but not applied in LangFlow. After applying it and re-exporting the flow (`workflow/PRD Generator-v3-final.json`), T8 was re-run:

| | Before (Story Breakdown v1) | After (Story Breakdown v2) |
|---|---|---|
| US-001 | As a Admins, I want bulk user management… | As an Admin, I want bulk user management… |
| US-002 | As a End users, I want a simplified view… | As an End User, I want a simplified view… |
| US-003 | As a Auditors, I want read-only access with full history… | As an Auditor, I want read-only access with full history… |

**T8: PASS, no open issues remain.** T4 was not re-run with Story Breakdown v2, so its recorded output still shows "As a Users".

