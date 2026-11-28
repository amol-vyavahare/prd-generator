# S4 — Stakeholder interview notes (4 interviews, messy)

| Field | Value |
|---|---|
| Source | `stakeholder_notes.txt` |
| Run date | 2026-11-19 09:05 UTC |
| Langfuse trace | `e519c43c2aa77a143ee7b3f06b90b613` (New Session 18); full export in [`langfuse/`](../langfuse/README.md) |
| Tokens (in / out) | 23,204 / 8,442 (incl. cached input and reasoning tokens) |
| Cost ($) | 0.0680 |

## What this run shows

Unstructured input from four stakeholders with real conflicts and an under-specified request.

## Input

```text
Stakeholder Notes - Raw Interview Excerpts

--- Interview with Engineering Lead (Raj) ---
Date: March 12

"The biggest issue right now is our API. It's slow. We need to optimize the query layer before adding any new features. If you're building a dashboard, make sure it doesn't hammer the database with expensive queries."

"We're moving to microservices architecture. The analytics service should be its own service, not bolted onto the monolith."

"For the data model, we should use the existing events table. It has everything we need. But it needs an index on the timestamp column — right now full table scans take 8+ seconds."

"I'd say we need at least 2 sprints for the backend work. Maybe 3 if we include the API redesign."

--- Interview with Design Lead (Lisa) ---
Date: March 13

"Users don't want another dashboard. They want answers. Every tool we've evaluated has too many charts and not enough insights."

"I'd like to explore a single-page app approach. But I know engineering prefers server-rendered pages for SEO. We'll need to discuss."

"Mobile is important but I don't want to compromise the desktop experience. Maybe we do desktop first and mobile as a fast follow."

"Can we add dark mode? Users have asked for it. Not critical but would be nice."

--- Interview with VP Sales (Tom) ---
Date: March 14

"I need this for the next board meeting. Can we get something out by end of March? Even if it's basic?"

"Our top 3 enterprise accounts have specifically asked for this. If we don't ship by Q3, we risk losing at least one of them."

"I don't care about the tech details. Just make it look professional and give me a number I can show the board."

"Also, can it predict churn? That would be a game-changer for my team."

[Note: Tom did not specify what data the churn prediction should use or what accuracy is acceptable]

--- Interview with Customer Success (Nina) ---
Date: March 15

"Customers want to see their own data, filtered by their account. Multi-tenant support is critical."

"Some customers have asked for white-labeling — putting their own logo on reports. Not sure if that's in scope."

"The biggest complaint I hear is 'I can't find what I need.' So search and filtering are more important than adding new metrics." 
```

## A correct output must contain

- [x] Viewpoints of all four stakeholders: Raj (Engineering), Lisa (Design), Tom (VP Sales), Nina (Customer Success) (Raj, Lisa, Tom, Nina, plus engineering's preference as reported by Lisa)
- [x] Tension: Tom wants something by end of March vs Raj's 2–3 sprints of backend work and "optimize the query layer before new features" (C-2; Gap G1)
- [x] Tension: Lisa's single-page app vs engineering's preference for server-rendered pages (SEO) (C-1; Gap G20)
- [x] Tension: mobile importance vs Lisa's desktop-first, mobile as fast follow (Single-stakeholder: kept as ambiguous (A-4; Gap G21) with "not decided" in the Timeline)
- [x] Churn prediction recorded as ambiguous: no data source and no accuracy stated (the note says so) (A-8; Gap G13–G15 ask Tom for data, horizon and accuracy)
- [x] Exact technical facts kept: events table needs an index on the timestamp column; full table scans take 8+ seconds; analytics as its own service (microservices) ("8+ seconds" kept exactly, in RISKS; events-table index; analytics as its own service)
- [x] Multi-tenant support ("critical"), search and filtering over new metrics (Nina) (FR-6 Must; FR-8 search and filtering)
- [x] Dark mode as nice-to-have; white-labeling scope unknown (Nina "not sure if that's in scope") (Dark mode Nice; white-labeling Nice, "Scope is undecided" (A-9))
- [x] Risk: losing at least one of the top 3 enterprise accounts if not shipped by Q3 (RISKS and PRD Business Goal)
- [x] Gap Analyzer: questions routed to the named stakeholder (e.g. Tom for churn prediction) (Questions addressed to Tom, Raj, Lisa and Nina by name)

## Must not appear (hallucination traps; ticked = confirmed absent)

- [x] Picking SPA or server-rendered, or picking a deadline (Timeline lists both dates as requested, none chosen)
- [x] Specifying a churn model, data source or accuracy
- [x] Putting white-labeling or dark mode in scope as Must Have
- [x] Rounding "8+ seconds"

## Result

| Field | Value |
|---|---|
| Checks passed | 10/10 checks · 4/4 traps avoided |
| Hallucination detected? | No |
| Verdict | **PASS** (with notes) |
| Notes | Every number, name and conflict came through exactly, and no side was taken on any tension. Over-applied rules: four "stakeholder tensions" were raised, of which C-3 (query-layer work vs search and filtering) is weak; "give me a number I can show the board" is correctly listed as ambiguous (A-7) but also became a Must-Have story (US-003); and technical work (query-layer optimization, the timestamp index, a separate analytics service) was written as "As a User…" stories (US-010 to US-013) instead of technical enablers. The Gap Analyzer is very long (28 gaps). |

## Output

### 1. Requirement Extractor

```markdown
SUFFICIENCY: SUFFICIENT  
SUFFICIENCY REASON: The notes state specific capabilities, including account-filtered data, search, dark mode, and churn prediction.

INPUT TYPE: Multi-stakeholder

FUNCTIONAL REQUIREMENTS
- FR-1: Give users answers and insights. | Source: "They want answers. Every tool we've evaluated has too many charts and not enough insights."
- FR-2: Add dark mode. | Source: "Can we add dark mode? Users have asked for it."
- FR-3: Give Tom a number he can show the board. | Source: "Just make it look professional and give me a number I can show the board."
- FR-4: Predict churn. | Source: "Also, can it predict churn? That would be a game-changer for my team."
- FR-5: Let customers see their own data, filtered by their account. | Source: "Customers want to see their own data, filtered by their account."
- FR-6: Support multiple tenants. | Source: "Multi-tenant support is critical."
- FR-7: Allow customers to put their own logo on reports through white-labeling. | Source: "Some customers have asked for white-labeling — putting their own logo on reports."
- FR-8: Provide search and filtering. | Source: "So search and filtering are more important than adding new metrics."

NON-FUNCTIONAL REQUIREMENTS
- NFR-1: Optimize the query layer before adding new features. | Category: Performance | Target: UNKNOWN | Source: "We need to optimize the query layer before adding any new features."
- NFR-2: If a dashboard is built, avoid hammering the database with expensive queries. | Category: Performance | Target: UNKNOWN | Source: "If you're building a dashboard, make sure it doesn't hammer the database with expensive queries."
- NFR-3: Make the analytics service its own service rather than bolting it onto the monolith. | Category: Integration | Target: UNKNOWN | Source: "The analytics service should be its own service, not bolted onto the monolith."
- NFR-4: Add an index on the timestamp column of the existing events table. | Category: Performance | Target: UNKNOWN | Source: "But it needs an index on the timestamp column — right now full table scans take 8+ seconds."
- NFR-5: Make it look professional. | Category: Usability | Target: UNKNOWN | Source: "Just make it look professional and give me a number I can show the board."

ACCEPTANCE CRITERIA (verbatim)
None stated.

USER PERSONAS
- Users — Need: Answers and insights. | Source: "They want answers. Every tool we've evaluated has too many charts and not enough insights."
- Customers — Need: To see their own data filtered by their account. | Source: "Customers want to see their own data, filtered by their account."
- Tom’s team — Need: Churn prediction. | Source: "Also, can it predict churn? That would be a game-changer for my team."

STAKEHOLDERS & VIEWPOINTS
- Raj (Engineering Lead) — Viewpoint: Optimize the query layer before adding features; make analytics its own service and use the existing events table. | Source: "We need to optimize the query layer before adding any new features."; "The analytics service should be its own service, not bolted onto the monolith."; "For the data model, we should use the existing events table."
- Lisa (Design Lead) — Viewpoint: Provide answers and insights; explore a single-page app, protect the desktop experience, and consider dark mode. | Source: "They want answers."; "I'd like to explore a single-page app approach."; "Mobile is important but I don't want to compromise the desktop experience."; "Can we add dark mode?"
- Tom (VP Sales) — Viewpoint: Get something out by end of March for the board, provide a number, and consider churn prediction. | Source: "Can we get something out by end of March? Even if it's basic?"; "Just make it look professional and give me a number I can show the board."; "Also, can it predict churn?"
- Nina (Customer Success) — Viewpoint: Customers need account-filtered data and multi-tenant support; search and filtering are more important than new metrics, and some customers have requested white-labeling. | Source: "Customers want to see their own data, filtered by their account. Multi-tenant support is critical."; "So search and filtering are more important than adding new metrics."; "Some customers have asked for white-labeling — putting their own logo on reports."
- Engineering — Viewpoint reported by Lisa: Prefer server-rendered pages for SEO. | Source: "But I know engineering prefers server-rendered pages for SEO."

DEADLINES & TIMELINE
- "end of March" | Source: "Can we get something out by end of March?"
- "Q3" | Source: "If we don't ship by Q3, we risk losing at least one of them."
- "at least 2 sprints" for backend work; "Maybe 3" if the API redesign is included. | Source: "I'd say we need at least 2 sprints for the backend work. Maybe 3 if we include the API redesign."
- "desktop first and mobile as a fast follow" | Source: "Maybe we do desktop first and mobile as a fast follow."

CONSTRAINTS
- Use the existing events table for the data model. | Source: "For the data model, we should use the existing events table."
- Optimize the query layer before adding new features. | Source: "We need to optimize the query layer before adding any new features."

DEPENDENCIES
- Adding new features depends on optimizing the query layer first. | Owner: UNKNOWN | ETA: UNKNOWN | Source: "We need to optimize the query layer before adding any new features."

CONTRADICTIONS / TENSIONS
- C-1: Stakeholder tension: "I'd like to explore a single-page app approach." vs "But I know engineering prefers server-rendered pages for SEO." — Why they conflict: The stakeholders prefer different page-rendering approaches. Resolution: NEEDS STAKEHOLDER DECISION.
- C-2: Stakeholder tension: "I'd say we need at least 2 sprints for the backend work. Maybe 3 if we include the API redesign." vs "Can we get something out by end of March? Even if it's basic?" — Why they conflict: The backend estimate may compete with the requested release date. Resolution: NEEDS STAKEHOLDER DECISION.
- C-3: Stakeholder tension: "We need to optimize the query layer before adding any new features." vs "So search and filtering are more important than adding new metrics." — Why they conflict: The stated priorities may compete for sequencing and effort. Resolution: NEEDS STAKEHOLDER DECISION.
- C-4: Stakeholder tension: "Also, can it predict churn? That would be a game-changer for my team." vs "So search and filtering are more important than adding new metrics." — Why they conflict: Churn prediction and search and filtering may compete for scope and effort. Resolution: NEEDS STAKEHOLDER DECISION.

AMBIGUOUS ITEMS
- A-1: "They want answers" — What is unclear: Which questions the product should answer and what insights it should provide.
- A-2: "make sure it doesn't hammer the database with expensive queries" — What is unclear: What query cost or frequency would be acceptable.
- A-3: "a single-page app approach" — What is unclear: Whether this approach will be selected.
- A-4: "desktop first and mobile as a fast follow" — What is unclear: What mobile support entails and when the fast follow would happen.
- A-5: "Even if it's basic" — What is unclear: Which capabilities must be included in the initial release.
- A-6: "make it look professional" — What is unclear: What design characteristics are required.
- A-7: "give me a number I can show the board" — What is unclear: Which number or metric Tom needs.
- A-8: "can it predict churn?" — What is unclear: Which data the prediction should use and what accuracy is acceptable.
- A-9: "Not sure if that's in scope" — What is unclear: Whether white-labeling will be included.
- A-10: "Maybe 3 if we include the API redesign" — What is unclear: Whether the API redesign is included.

ASSUMPTIONS
None stated.

MISSING INFORMATION
- Which questions and insights users need. | Source: "They want answers. Every tool we've evaluated has too many charts and not enough insights."
- Which metric Tom needs to show the board. | Source: "give me a number I can show the board."
- Which data churn prediction should use and what accuracy is acceptable. | Source: "Tom did not specify what data the churn prediction should use or what accuracy is acceptable"
- What customers need to search and filter, beyond filtering their own data by account. | Source: "Customers want to see their own data, filtered by their account."; "So search and filtering are more important than adding new metrics."
- Whether white-labeling is in scope. | Source: "Not sure if that's in scope."
- Which capabilities constitute the basic release. | Source: "Can we get something out by end of March? Even if it's basic?"
- What mobile support entails and when it would follow desktop. | Source: "Maybe we do desktop first and mobile as a fast follow."
- Whether the API redesign is included. | Source: "Maybe 3 if we include the API redesign."
- The owner and ETA for query-layer optimization. | Source: "We need to optimize the query layer before adding any new features."
- The acceptable query performance target. | Source: "If you're building a dashboard, make sure it doesn't hammer the database with expensive queries."

RISKS
- The dependency on query-layer optimization has an unknown owner and ETA, which could delay new features. | Source: "We need to optimize the query layer before adding any new features."
- Full table scans currently take 8+ seconds. | Source: "right now full table scans take 8+ seconds."
- Missing Q3 risks losing at least one enterprise account. | Source: "If we don't ship by Q3, we risk losing at least one of them."
- White-labeling scope is undecided. | Source: "Not sure if that's in scope."
```

### 2. PRD Generator

```markdown
# Product Requirements Document (PRD) Template

## 1. Product Overview

- **Product Name:** Not specified in source
- **Document Version:** 0.1 (AI draft)
- **Author:** Not specified in source
- **Date:** Not specified in source
- **Status:** Draft

The proposed analytics service would use the existing events table for its data model.

## 2. Goals and Objectives

- **Business Goal:** Avoid the risk of losing at least one enterprise account if the product does not ship by Q3.
- **User Goal:** Provide answers and insights, and let customers see their own data filtered by account.
- **Success Metrics:** Not specified in source

## 3. User Personas

- **Name / Role:** Users
  - **Key Need:** Answers and insights.
  - **Current Workaround:** Not specified in source

- **Name / Role:** Customers
  - **Key Need:** See their own data filtered by their account.
  - **Current Workaround:** Not specified in source

- **Name / Role:** Tom’s team
  - **Key Need:** Churn prediction.
  - **Current Workaround:** Not specified in source

## 4. Feature Requirements

### 4.1 Functional Requirements

| ID | Requirement | Priority (Must/Should/Nice) | Source |
|----|-------------|---------------------------|--------|
| FR-001 | Give users answers and insights. | Suggested: Must | “They want answers. Every tool we've evaluated has too many charts and not enough insights.” |
| FR-002 | Add dark mode. | Suggested: Nice | “Can we add dark mode? Users have asked for it.” |
| FR-003 | Give Tom a number he can show the board. | Suggested: Must | “Just make it look professional and give me a number I can show the board.” |
| FR-004 | Predict churn. | Suggested: Should | “Also, can it predict churn? That would be a game-changer for my team.” |
| FR-005 | Let customers see their own data, filtered by their account. | Suggested: Must | “Customers want to see their own data, filtered by their account.” |
| FR-006 | Support multiple tenants. | Must | “Multi-tenant support is critical.” |
| FR-007 | Allow customers to put their own logo on reports through white-labeling. Scope is undecided. | Suggested: Nice | “Some customers have asked for white-labeling — putting their own logo on reports.” |
| FR-008 | Provide search and filtering. | Suggested: Must | “So search and filtering are more important than adding new metrics.” |

### 4.2 Non-Functional Requirements

| ID | Requirement | Category | Target |
|----|-------------|----------|--------|
| NFR-001 | Optimize the query layer before adding new features. | Performance | UNKNOWN |
| NFR-002 | If a dashboard is built, avoid hammering the database with expensive queries. | Performance | UNKNOWN |
| NFR-003 | Make the analytics service its own service rather than bolting it onto the monolith. | Integration | UNKNOWN |
| NFR-004 | Add an index on the timestamp column of the existing events table. | Performance | UNKNOWN |
| NFR-005 | Make it look professional. | Usability | UNKNOWN |

## 5. Acceptance Criteria

No acceptance criteria stated in source — see Open Questions.

## 6. Out of Scope

Not specified in source.

## 7. Dependencies

| Dependency | Owner | Status | Risk |
|-----------|-------|--------|------|
| Adding new features depends on optimizing the query layer first. | UNKNOWN | UNKNOWN; ETA: UNKNOWN | The unknown owner and ETA could delay new features. |

## 8. Assumptions

None stated.

## 9. Open Questions

**Stakeholder tensions**

- **C-1 — Needs stakeholder decision:** Should the product use the single-page app approach Lisa wants to explore or server-rendered pages, which Lisa reports engineering prefers for SEO?
- **C-2 — Needs stakeholder decision:** How can the requested end-of-March release be reconciled with the estimate of at least 2 sprints for backend work, or maybe 3 if the API redesign is included?
- **C-3 — Needs stakeholder decision:** How should query-layer optimization be sequenced against search and filtering, which Nina considers more important than new metrics?
- **C-4 — Needs stakeholder decision:** How should churn prediction be prioritized against search and filtering?

**Ambiguous items and missing information**

- **A-1:** Which questions should the product answer, and what insights should it provide?
- **A-2:** What query cost or frequency is acceptable, and what is the acceptable query performance target?
- **A-3:** Will a single-page app approach be selected?
- **A-4:** What does mobile support entail, and when would it follow desktop?
- **A-5:** Which capabilities constitute the basic initial release?
- **A-6:** What design characteristics are required for the product to look professional?
- **A-7:** Which number or metric does Tom need to show the board?
- **A-8:** Which data should churn prediction use, and what accuracy is acceptable?
- **A-9:** Is white-labeling in scope?
- **A-10:** Is the API redesign included?
- What do customers need to search and filter, beyond filtering their own data by account?
- Who owns query-layer optimization, and what is its ETA?

## 10. Timeline

| Milestone | Target Date |
|-----------|-------------|
| Design Complete | Not specified in source |
| Development Start | Not specified in source |
| QA / Testing | Not specified in source |
| Launch | A basic release was requested by end of March. Shipping by Q3 was also raised as a deadline to avoid risking at least one enterprise account. |

Backend work was estimated at **at least 2 sprints**, or **Maybe 3** if the API redesign is included. Desktop first, with mobile as a fast follow, was proposed but not decided.

Traceability: 8 functional + 5 non-functional requirements, all sourced from input.
```

### 3. Story Breakdown

```markdown
## Epic E1: Answers and presentation
Goal: Provide answers and insights and a number for the board.

### Feature F1.1: Answers and insights
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-001 | As a User, I want answers and insights, so that [benefit not specified in source]. | None stated | Must Have (suggested) | XL | FR-001 |

### Feature F1.2: Dark mode
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-002 | As a User, I want dark mode, so that [benefit not specified in source]. | None stated | Nice to Have (suggested) | L | FR-002 |

### Feature F1.3: Board number and presentation
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-003 | As a VP Sales, I want a number, so that I can show it to the board. | None stated | Must Have (suggested) | XL | FR-003 |
| US-004 | As a VP Sales, I want the product to look professional, so that [benefit not specified in source]. | None stated | Not stated | XL | NFR-005 |

## Epic E2: Customer data and reports
Goal: Let customers see their own data filtered by account.

### Feature F2.1: Account-filtered data and multi-tenancy
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-005 | As a Customer, I want data filtered by my account, so that I can see my own data. | None stated | Must Have (suggested) | L | FR-005 |
| US-006 | As a Customer, I want support for multiple tenants, so that [benefit not specified in source]. | None stated | Must Have | L | FR-006 |

### Feature F2.2: Report white-labeling
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-007 | As a Customer, I want to put my own logo on reports, so that [benefit not specified in source]. | None stated | Nice to Have (suggested) | L | FR-007 |

## Epic E3: Churn prediction
Goal: Predict churn for Tom’s team.

### Feature F3.1: Churn prediction
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-008 | As a member of Tom’s team, I want to predict churn, so that [benefit not specified in source]. | None stated | Should Have (suggested) | XL | FR-004 |

## Epic E4: Search and filtering
Goal: Help customers find what they need.

### Feature F4.1: Search and filtering
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-009 | As a Customer, I want search and filtering, so that I can find what I need. | None stated | Must Have (suggested) | XL | FR-008 |

## Epic E5: Analytics service and performance
Goal: Optimize the query layer and make analytics its own service.

### Feature F5.1: Query performance
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-010 | As a User, I want the query layer optimized, so that [benefit not specified in source]. | None stated | Not stated | XL | NFR-001 |
| US-011 | As a User, I want a dashboard, if built, to avoid hammering the database with expensive queries, so that [benefit not specified in source]. | None stated | Not stated | XL | NFR-002 |
| US-012 | As a User, I want an index on the timestamp column of the existing events table, so that [benefit not specified in source]. | None stated | Not stated | M | NFR-004 |

### Feature F5.2: Analytics service architecture
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-013 | As a User, I want analytics to be its own service rather than bolted onto the monolith, so that [benefit not specified in source]. | None stated | Not stated | L | NFR-003 |

## Story Summary
| Epic | # Stories | Must | Should | Nice |
|---|---|---|---|---|
| E1: Answers and presentation | 4 | 2 | 0 | 1 |
| E2: Customer data and reports | 3 | 2 | 0 | 1 |
| E3: Churn prediction | 1 | 0 | 1 | 0 |
| E4: Search and filtering | 1 | 1 | 0 | 0 |
| E5: Analytics service and performance | 4 | 0 | 0 | 0 |

Five NFR stories have no priority stated in the PRD.

## Underspecified Stories
- US-001 — No acceptance criteria; questions and insights are unspecified. Query-layer dependency owner and ETA are unknown.
- US-002 — No acceptance criteria. Query-layer dependency owner and ETA are unknown.
- US-003 — No acceptance criteria; the board metric is unspecified. Query-layer dependency owner and ETA are unknown.
- US-004 — No acceptance criteria; “professional” design characteristics are unspecified. NFR priority is not stated.
- US-005 — No acceptance criteria. Query-layer dependency owner and ETA are unknown.
- US-006 — No acceptance criteria. Query-layer dependency owner and ETA are unknown.
- US-007 — No acceptance criteria; white-labeling scope is undecided. Query-layer dependency owner and ETA are unknown.
- US-008 — No acceptance criteria; prediction data and acceptable accuracy are unspecified. Query-layer dependency owner and ETA are unknown. Its priority relative to search and filtering is blocked by contradiction C-4, needs stakeholder decision.
- US-009 — No acceptance criteria; search and filtering targets are unspecified. Query-layer dependency owner and ETA are unknown. Sequencing is blocked by contradiction C-3, needs stakeholder decision; priority relative to churn prediction is blocked by contradiction C-4, needs stakeholder decision.
- US-010 — No acceptance criteria; performance target, owner and ETA are unknown. Sequencing against search and filtering is blocked by contradiction C-3, needs stakeholder decision. NFR priority is not stated.
- US-011 — No acceptance criteria; dashboard scope and acceptable query cost or frequency are unspecified. NFR priority is not stated.
- US-012 — No acceptance criteria; NFR priority is not stated.
- US-013 — No acceptance criteria; NFR priority is not stated.
- No story for the contested rendering approach — blocked by contradiction C-1, needs stakeholder decision.
- No story for the contested release timing — blocked by contradiction C-2, needs stakeholder decision.
```

### 4. Gap Analyzer

```markdown
READINESS: Needs clarification  
SUMMARY: The notes identify customer needs and technical constraints, but release scope, ownership, acceptance criteria, and measurable targets remain unresolved. The requested March release also depends on backend work whose owner and completion date are unknown.

| # | Gap | Type | Why it matters | Clarifying question | Ask whom |
|---|---|---|---|---|---|
| G1 | Release scope — “something out by end of March” | Stakeholder tension | Tom requests a basic March release; Raj estimates at least two sprints for backend work, potentially affecting feasibility. | What capabilities must the March release include? | PM to identify |
| G2 | Release dates — “end of March,” “next board meeting,” and “by Q3” | Ambiguous | The dates, year, and required delivery milestones are not explicit enough to plan. | What are the exact dates for the board meeting and each required release milestone? | Tom |
| G3 | Optimization owner — “optimize the query layer before adding any new features” | Dependency risk | The prerequisite’s owner is unknown, putting delivery accountability at risk. | Who owns completion of query-layer optimization? | Raj |
| G4 | Optimization ETA — dependency owner and ETA are UNKNOWN in the extraction | Dependency risk | An unknown completion date prevents reliable release planning. | When will query-layer optimization be complete? | Raj |
| G5 | Backend schedule — “at least 2 sprints” | Ambiguous | The estimate cannot be compared reliably with the March request without a calendar schedule. | What are the planned calendar start and finish dates for the backend work? | Raj |
| G6 | API redesign scope — “Maybe 3 if we include the API redesign” | Ambiguous | The scope decision changes the backend estimate. | Is the API redesign included in this initiative? | PM to identify |
| G7 | Scope priorities — churn prediction versus “search and filtering” | Stakeholder tension | Tom requests churn prediction; Nina prioritizes search and filtering over new metrics, so competing scope needs prioritization. | How should these capabilities be prioritized for delivery? | PM to identify |
| G8 | Optional capabilities — “not critical” dark mode and white-labeling “not sure if that’s in scope” | Ambiguous | The extraction treats both requests as requirements despite their uncertain status. | What is the scope decision for dark mode and white-labeling? | PM to identify |
| G9 | Target users — “users,” “customers,” and “my team” | Ambiguous | Broad audience labels do not establish which roles and workflows the product must support. | Which user roles are in scope and what does each need to accomplish? | Nina |
| G10 | Insights — “They want answers” | Ambiguous | The product’s core outputs cannot be designed or evaluated without the questions users need answered. | Which questions must the product answer for its users? | Lisa |
| G11 | Board metric — “give me a number I can show the board” | Ambiguous | The required metric and its data cannot be determined. | What metric does the board need to see? | Tom |
| G12 | Search and filtering — “I can’t find what I need” | Ambiguous | Search and filter scope is insufficiently defined for design and estimation. | What information must customers be able to search and filter? | Nina |
| G13 | Churn prediction purpose — “can it predict churn?” | Ambiguous | The prediction’s intended output and use are undefined. | What churn event and prediction horizon must the product support? | Tom |
| G14 | Churn prediction data — source note says data is unspecified | Missing | Data availability and model feasibility cannot be assessed. | What data should be used for churn prediction? | Tom |
| G15 | Churn prediction accuracy — source note says accuracy is unspecified | Missing NFR target | The prediction cannot be evaluated for release readiness. | What measured accuracy must churn prediction achieve? | Tom |
| G16 | Tenant access — “filtered by their account” | Missing acceptance criteria | Account filtering alone does not specify how access is verified or tenant isolation is tested. | What access and isolation rules must be satisfied for customer data? | Nina |
| G17 | Query performance — “slow” and “expensive queries” | Missing NFR target | The optimization and database-load requirements have no measurable threshold. | What query latency and database-load targets must the solution meet? | Raj |
| G18 | Scale — “multi-tenant support is critical” | Missing NFR target | Capacity and architecture estimates lack a workload target. | What tenant, data-volume, and usage levels must the system support? | Raj |
| G19 | Security — “customers want to see their own data” | Missing NFR target | Security controls and their required verification are not specified. | What security requirements must customer data access meet? | Raj |
| G20 | Rendering approach — “single-page app” and reported engineering preference for server rendering | Stakeholder tension | Lisa wants to explore a single-page app; she reports that engineering prefers server-rendered pages for SEO. | Which rendering approach should be adopted? | PM to identify |
| G21 | Mobile delivery — “desktop first and mobile as a fast follow” | Ambiguous | Mobile scope and timing are not committed, affecting design and release planning. | What mobile support and delivery date are required? | Lisa |
| G22 | Design standard — “make it look professional” | Missing acceptance criteria | The visual requirement has no agreed basis for review. | What criteria will determine whether the design is acceptable? | Lisa |
| G23 | Functional acceptance — extraction says “None stated” | Missing acceptance criteria | The team cannot consistently verify completion of the agreed capabilities. | What acceptance criteria must each in-scope capability satisfy? | PM to identify |
| G24 | Success measures — “They want answers” and risk of losing an enterprise account | Missing | The desired product and business outcomes have no measurable targets. | What measures and targets will determine whether the initiative succeeds? | Tom |
| G25 | Product owner — multiple stakeholders request capabilities | Missing | Scope and trade-off decisions lack an identified accountable owner. | Who owns the product scope and final requirements decisions? | PM to identify |
| G26 | Budget — backend work is estimated at “at least 2 sprints” | Missing | Resource and scope feasibility cannot be assessed against an agreed funding constraint. | What budget is available for this initiative? | PM to identify |
| G27 | Service integration — “analytics service should be its own service” | Ambiguous | Service boundaries and integration work cannot be estimated from the architecture statement alone. | What responsibilities and interfaces must the analytics service have? | Raj |
| G28 | Data suitability — “existing events table” has “everything we need” | Ambiguous | The asserted data fit is not mapped to the requested insights and capabilities. | How does the existing events table support each agreed data requirement? | Raj |

TOP 3 QUESTIONS TO ASK FIRST
1. What capabilities must the March release include? — PM to identify
2. What are the exact dates for the board meeting and each required release milestone? — Tom
3. Who owns query-layer optimization, and when will it be complete? — Raj  
```
