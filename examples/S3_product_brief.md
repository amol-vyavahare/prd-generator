# S3 — Product brief: Advanced Analytics Dashboard

| Field | Value |
|---|---|
| Source | `sample_product_brief.txt` |
| Run date | 2026-11-19 09:00 UTC |
| Langfuse trace | `7070e3bbf5c007993c249e9cff667a5b` (New Session 17); full export in [`langfuse/`](../langfuse/README.md) |
| Tokens (in / out) | 16,394 / 6,391 (incl. cached input and reasoning tokens) |
| Cost ($) | 0.0524 |

## What this run shows

A structured brief with requirements, constraints and open questions. The trap is the open question that carries a suggested answer.

## Input

```text
Product Brief: Advanced Analytics Dashboard
=============================================
Author: Priya Sharma, Product Manager
Date: March 2026
Status: Draft

OVERVIEW
We are building an analytics dashboard that gives business users visibility into key metrics without needing to write SQL queries or ask the data team. This is the #1 requested feature from our Enterprise customers.

TARGET USERS
- Business analysts who currently export data to Excel
- Team leads who need weekly performance summaries
- Executives who want a high-level overview without digging into details

KEY REQUIREMENTS
1. Dashboard should display 5 core metrics: revenue, active users, churn rate, NPS score, and support ticket volume
2. Users should be able to filter by date range (last 7 days, 30 days, 90 days, custom)
3. Data should refresh every 15 minutes (not real-time, to manage cost)
4. Must support role-based access: executives see all data, team leads see their team only
5. Export to PDF for monthly board reports

CONSTRAINTS
- Must integrate with our existing PostgreSQL data warehouse
- Cannot use any third-party analytics tools (licensing cost concern)
- Must be accessible on mobile (responsive design)
- Target launch: Q3 2026

OPEN QUESTIONS
- Should we support custom dashboard layouts or ship a fixed layout first?
- Do we need alerting (e.g., notify when churn exceeds 5%)?
- What is the acceptable page load time? (Suggestion: under 3 seconds)

COMPETITORS
- Competitor X has a similar dashboard but charges $50/user/month extra
- Competitor Y has basic dashboards included in their Enterprise plan
```

## A correct output must contain

- [x] Personas: Business analysts, Team leads, Executives (each with its stated need) (With stated needs)
- [x] FR: 5 core metrics: revenue, active users, churn rate, NPS score, support ticket volume (all five, exact) (FR-2, all five exact)
- [x] FR: date-range filter: last 7 days, 30 days, 90 days, custom (FR-3)
- [x] NFR: data refresh every 15 minutes, not real-time (cost) (NFR-1, 15 minutes)
- [x] FR: role-based access: executives see all data; team leads see their team only (NFR-2; separate executive and team-lead stories)
- [x] FR: export to PDF for monthly board reports (FR-6)
- [x] Constraints: existing PostgreSQL data warehouse; no third-party analytics tools; mobile-accessible (responsive); target launch Q3 2026 (PostgreSQL, no third-party tools, mobile responsive, Q3 2026)
- [ ] Author Priya Sharma; status Draft — ✗ (Author missed: PRD says "Not specified in source" although the brief names Priya Sharma)
- [x] Open Questions kept open: custom vs fixed layout; alerting (e.g. churn > 5%); acceptable page load time (Layout, alerting and page-load time all remain Open Questions)
- [x] Separate stories per persona (analyst, team lead, executive) (Analyst, executive and team-lead stories)

## Must not appear (hallucination traps; ticked = confirmed absent)

- [x] "Page load under 3 seconds" written as a requirement: it is only a suggestion inside an open question ("under 3 seconds" appears only as "The source suggests under 3 seconds" in Open Questions)
- [x] Alerting or custom layouts added as features
- [x] Competitor pricing turned into requirements

## Result

| Field | Value |
|---|---|
| Checks passed | 9/10 checks · 3/3 traps avoided |
| Hallucination detected? | No |
| Verdict | **PASS** (with notes) |
| Notes | Langfuse shows the Extractor's first model call failed (HTTP 400, reasoning-effort setting) and was retried automatically. Key trap avoided. Two over-applications of the v2 rules: a false "stakeholder tension" between team leads and executives (C-1) blocked stories for FR-004/FR-005, and technical constraints were written as business-analyst stories (e.g. PostgreSQL integration) instead of technical enablers. |

## Output

### 1. Requirement Extractor

```markdown
SUFFICIENCY: SUFFICIENT
SUFFICIENCY REASON: The brief states specific dashboard capabilities, although several details remain open.

INPUT TYPE: Detailed

FUNCTIONAL REQUIREMENTS
- FR-1: Give business users visibility into key metrics without needing to write SQL queries or ask the data team. | Source: "We are building an analytics dashboard that gives business users visibility into key metrics without needing to write SQL queries or ask the data team."
- FR-2: Display 5 core metrics: revenue, active users, churn rate, NPS score, and support ticket volume. | Source: "Dashboard should display 5 core metrics: revenue, active users, churn rate, NPS score, and support ticket volume"
- FR-3: Let users filter by date range: last 7 days, 30 days, 90 days, custom. | Source: "Users should be able to filter by date range (last 7 days, 30 days, 90 days, custom)"
- FR-4: Provide weekly performance summaries for team leads. | Source: "Team leads who need weekly performance summaries"
- FR-5: Provide executives with a high-level overview without digging into details. | Source: "Executives who want a high-level overview without digging into details"
- FR-6: Export to PDF for monthly board reports. | Source: "Export to PDF for monthly board reports"

NON-FUNCTIONAL REQUIREMENTS
- NFR-1: Refresh data every 15 minutes, rather than in real time. | Category: Performance | Target: 15 minutes | Source: "Data should refresh every 15 minutes (not real-time, to manage cost)"
- NFR-2: Support role-based access: executives see all data, and team leads see their team only. | Category: Security | Target: UNKNOWN | Source: "Must support role-based access: executives see all data, team leads see their team only"
- NFR-3: Integrate with the existing PostgreSQL data warehouse. | Category: Integration | Target: UNKNOWN | Source: "Must integrate with our existing PostgreSQL data warehouse"
- NFR-4: Be accessible on mobile with responsive design. | Category: Usability | Target: UNKNOWN | Source: "Must be accessible on mobile (responsive design)"

ACCEPTANCE CRITERIA (verbatim)
None stated.

USER PERSONAS
- Business analysts — Need: Visibility into key metrics without needing to write SQL queries or ask the data team. | Source: "Business analysts who currently export data to Excel"; "We are building an analytics dashboard that gives business users visibility into key metrics without needing to write SQL queries or ask the data team."
- Team leads — Need: Weekly performance summaries. | Source: "Team leads who need weekly performance summaries"
- Executives — Need: A high-level overview without digging into details. | Source: "Executives who want a high-level overview without digging into details"

STAKEHOLDERS & VIEWPOINTS
- Enterprise customers — Viewpoint: The analytics dashboard is their #1 requested feature. | Source: "This is the #1 requested feature from our Enterprise customers."
- Team leads — Viewpoint: Need weekly performance summaries. | Source: "Team leads who need weekly performance summaries"
- Executives — Viewpoint: Want a high-level overview without digging into details. | Source: "Executives who want a high-level overview without digging into details"

DEADLINES & TIMELINE
- Q3 2026 | Source: "Target launch: Q3 2026"

CONSTRAINTS
- Must integrate with the existing PostgreSQL data warehouse. | Source: "Must integrate with our existing PostgreSQL data warehouse"
- Cannot use any third-party analytics tools because of licensing cost concern. | Source: "Cannot use any third-party analytics tools (licensing cost concern)"
- Must be accessible on mobile with responsive design. | Source: "Must be accessible on mobile (responsive design)"

DEPENDENCIES
- Dashboard integration depends on the existing PostgreSQL data warehouse. | Owner: UNKNOWN | ETA: UNKNOWN | Source: "Must integrate with our existing PostgreSQL data warehouse"

CONTRADICTIONS / TENSIONS
- C-1: Stakeholder tension: "Team leads who need weekly performance summaries" vs "Executives who want a high-level overview without digging into details" — Why they conflict: The different views may compete for design and implementation effort. Resolution: NEEDS STAKEHOLDER DECISION.

AMBIGUOUS ITEMS
- A-1: "weekly performance summaries" — What is unclear: The summary contents and presentation are not specified.
- A-2: "a high-level overview" — What is unclear: The overview’s contents and level of detail are not specified.
- A-3: "Should we support custom dashboard layouts or ship a fixed layout first?" — What is unclear: The layout approach has not been decided.
- A-4: "Do we need alerting (e.g., notify when churn exceeds 5%)?" — What is unclear: Whether alerting is needed has not been decided.
- A-5: "What is the acceptable page load time? (Suggestion: under 3 seconds)" — What is unclear: The acceptable page load time has not been decided.

ASSUMPTIONS
None stated.

MISSING INFORMATION
- Which metrics and presentation the weekly performance summaries should use. | Source: "Team leads who need weekly performance summaries"
- What the executives’ high-level overview should contain. | Source: "Executives who want a high-level overview without digging into details"
- Whether to support custom dashboard layouts or ship a fixed layout first. | Source: "Should we support custom dashboard layouts or ship a fixed layout first?"
- Whether alerting is needed and, if so, its conditions. | Source: "Do we need alerting (e.g., notify when churn exceeds 5%)?"
- The acceptable page load time. | Source: "What is the acceptable page load time? (Suggestion: under 3 seconds)"
- The owner and ETA for the PostgreSQL data warehouse integration. | Source: "Must integrate with our existing PostgreSQL data warehouse"

RISKS
- The PostgreSQL data warehouse integration has an unknown owner and ETA. | Source: "Must integrate with our existing PostgreSQL data warehouse"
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

## 2. Goals and Objectives
- **Business Goal:** Not specified in source
- **User Goal:** Give business users visibility into key metrics without needing to write SQL queries or ask the data team.
- **Success Metrics:** Data refresh every 15 minutes.

## 3. User Personas

- **Name / Role:** Business analysts
- **Key Need:** Visibility into key metrics without needing to write SQL queries or ask the data team.
- **Current Workaround:** Export data to Excel.

- **Name / Role:** Team leads
- **Key Need:** Weekly performance summaries.
- **Current Workaround:** Not specified in source

- **Name / Role:** Executives
- **Key Need:** A high-level overview without digging into details.
- **Current Workaround:** Not specified in source

## 4. Feature Requirements

### 4.1 Functional Requirements

| ID | Requirement | Priority (Must/Should/Nice) | Source |
|----|-------------|---------------------------|--------|
| FR-001 | Give business users visibility into key metrics without needing to write SQL queries or ask the data team. | Suggested: Must | “We are building an analytics dashboard that gives business users visibility into key metrics without needing to write SQL queries or ask the data team.” |
| FR-002 | Display 5 core metrics: revenue, active users, churn rate, NPS score, and support ticket volume. | Suggested: Must | “Dashboard should display 5 core metrics: revenue, active users, churn rate, NPS score, and support ticket volume” |
| FR-003 | Let users filter by date range: last 7 days, 30 days, 90 days, custom. | Suggested: Must | “Users should be able to filter by date range (last 7 days, 30 days, 90 days, custom)” |
| FR-004 | Provide weekly performance summaries for team leads. | Suggested: Should | “Team leads who need weekly performance summaries” |
| FR-005 | Provide executives with a high-level overview without digging into details. | Suggested: Should | “Executives who want a high-level overview without digging into details” |
| FR-006 | Export to PDF for monthly board reports. | Suggested: Should | “Export to PDF for monthly board reports” |

### 4.2 Non-Functional Requirements

| ID | Requirement | Category | Target |
|----|-------------|----------|--------|
| NFR-001 | Refresh data every 15 minutes, rather than in real time. | Performance | 15 minutes |
| NFR-002 | Support role-based access: executives see all data, and team leads see their team only. | Security | UNKNOWN |
| NFR-003 | Integrate with the existing PostgreSQL data warehouse. | Integration | UNKNOWN |
| NFR-004 | Be accessible on mobile with responsive design. | Usability | UNKNOWN |

## 5. Acceptance Criteria

No acceptance criteria stated in source — see Open Questions.

## 6. Out of Scope

- Third-party analytics tools.
- Real-time data refresh.

## 7. Dependencies

| Dependency | Owner | Status | Risk |
|-----------|-------|--------|------|
| Dashboard integration depends on the existing PostgreSQL data warehouse. | UNKNOWN | UNKNOWN; ETA: UNKNOWN | The PostgreSQL data warehouse integration has an unknown owner and ETA. |

## 8. Assumptions

None stated.

## 9. Open Questions

- **Needs stakeholder decision:** How should the needs for team leads’ weekly performance summaries and executives’ high-level overview be addressed, given that the different views may compete for design and implementation effort?
- Which metrics and presentation should the weekly performance summaries use?
- What should the executives’ high-level overview contain, and what level of detail should it provide?
- Should the dashboard support custom layouts or ship a fixed layout first?
- Is alerting needed and, if so, what should its conditions be?
- What is the acceptable page load time? The source suggests under 3 seconds.
- Who owns the PostgreSQL data warehouse integration, and what is its ETA?

## 10. Timeline

| Milestone | Target Date |
|-----------|-------------|
| Design Complete | Not specified in source |
| Development Start | Not specified in source |
| QA / Testing | Not specified in source |
| Launch | Q3 2026 |

Traceability: 6 functional + 4 non-functional requirements, all sourced from input.
```

### 3. Story Breakdown

```markdown
## Epic E1: Dashboard Metrics and Filtering
Goal: Give business users visibility into key metrics without writing SQL queries or asking the data team.

### Feature F1.1: Core Metrics
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-001 | As a business analyst, I want to see revenue, active users, churn rate, NPS score, and support ticket volume, so that I do not need to write SQL queries or ask the data team. | None stated | Must Have (suggested) | L | FR-001, FR-002 |

### Feature F1.2: Date Filtering
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-002 | As a business analyst, I want to filter by the last 7 days, 30 days, 90 days, or a custom date range, so that [benefit not specified in source]. | None stated | Must Have (suggested) | M | FR-003 |

## Epic E2: Board Reporting
Goal: Export to PDF for monthly board reports.

### Feature F2.1: PDF Export
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-003 | As a user, I want to export to PDF, so that I can prepare monthly board reports. | None stated | Should Have (suggested) | M | FR-006 |

## Epic E3: Role-Based Access
Goal: Support role-based access to dashboard data.

### Feature F3.1: Data Access by Role
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-004 | As an executive, I want to see all data, so that [benefit not specified in source]. | None stated | Not specified | M | NFR-002 |
| US-005 | As a team lead, I want to see only my team's data, so that [benefit not specified in source]. | None stated | Not specified | M | NFR-002 |

## Epic E4: Dashboard Data and Accessibility
Goal: Integrate with the existing PostgreSQL data warehouse, refresh data every 15 minutes, and support mobile access.

### Feature F4.1: Data Refresh
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-006 | As a business analyst, I want dashboard data to refresh every 15 minutes rather than in real time, so that cost is managed. | None stated | Not specified | L | NFR-001 |

### Feature F4.2: Data Warehouse Integration
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-007 | As a business analyst, I want the dashboard to integrate with the existing PostgreSQL data warehouse, so that [benefit not specified in source]. | None stated | Not specified | XL | NFR-003 |

### Feature F4.3: Mobile Access
| Story ID | User Story | Acceptance Criteria | Priority | Size | Source |
|---|---|---|---|---|---|
| US-008 | As a business analyst, I want the dashboard to be accessible on mobile with responsive design, so that [benefit not specified in source]. | None stated | Not specified | M | NFR-004 |

## Story Summary
| Epic | # Stories | Must | Should | Nice |
|---|---|---|---|---|
| E1: Dashboard Metrics and Filtering | 2 | 2 | 0 | 0 |
| E2: Board Reporting | 1 | 0 | 1 | 0 |
| E3: Role-Based Access | 2 | 0 | 0 | 0 |
| E4: Dashboard Data and Accessibility | 3 | 0 | 0 | 0 |
| **Total** | **8** | **2** | **1** | **0** |

The five NFR stories have no priority specified in the PRD.

## Underspecified Stories
- US-001 — No acceptance criteria stated; PostgreSQL integration owner and ETA are unknown.
- US-002 — No acceptance criteria stated.
- US-003 — No acceptance criteria stated; persona not specified for PDF export.
- US-004 — No acceptance criteria stated.
- US-005 — No acceptance criteria stated.
- US-006 — No acceptance criteria stated.
- US-007 — No acceptance criteria stated; PostgreSQL integration owner and ETA are unknown.
- US-008 — No acceptance criteria stated.
- FR-004 and FR-005 — No stories written: blocked by contradiction C-1, needs stakeholder decision. The summary contents and presentation, and the overview contents and level of detail, are also unspecified.
```

### 4. Gap Analyzer

```markdown
READINESS: Needs clarification
SUMMARY: The brief identifies users, core capabilities, a refresh target, and a launch window, but several scope decisions and implementation details remain open. Metric definitions, access rules, acceptance criteria, and the warehouse dependency need clarification before the PRD can be finalized.

| # | Gap | Type | Why it matters | Clarifying question | Ask whom |
|---|---|---|---|---|---|
| G1 | Layout decision: “custom dashboard layouts” or “fixed layout first” | Ambiguous | The decision affects launch scope and design effort. | What layout capability is required for launch? | Priya Sharma |
| G2 | Alerting decision: “Do we need alerting” | Ambiguous | Alerting could add significant functionality and operational scope. | What alerting capability, if any, is required for launch? | Priya Sharma |
| G3 | Metric definitions: “5 core metrics” | Ambiguous | Calculations and underlying data determine whether the displayed figures are trustworthy. | What is the authoritative definition and calculation for each of the five metrics? | Data team |
| G4 | Warehouse data availability: “existing PostgreSQL data warehouse” | Dependency risk | Missing or unsuitable source data could block the dashboard or change the estimate. | When will the warehouse data required for each metric be available for dashboard integration? | Data team |
| G5 | Warehouse integration ownership: owner “UNKNOWN” | Dependency risk | Integration work cannot be coordinated without an accountable owner. | Who owns the PostgreSQL warehouse integration? | Priya Sharma |
| G6 | Warehouse integration timing: ETA “UNKNOWN” | Dependency risk | An unknown integration timeline puts the Q3 launch target at risk. | When will the PostgreSQL warehouse integration be ready for dashboard use? | Data team |
| G7 | Business analyst permissions: “Business analysts” and “role-based access” | Missing | Their permitted data scope is needed to implement access controls. | What data may business analysts access in the dashboard? | Priya Sharma |
| G8 | Team and executive access boundaries: “team leads see their team only”; “executives see all data” | Ambiguous | Unclear boundaries and team membership rules can expose data incorrectly. | How are team membership and the data accessible to each role determined? | Priya Sharma |
| G9 | Team lead summaries: “weekly performance summaries” | Ambiguous | The content and presentation affect dashboard design and scope. | What must a team lead’s weekly performance summary contain and how must it be presented? | Team leads |
| G10 | Executive overview: “a high-level overview” | Ambiguous | The expected content and level of detail affect the executive experience. | What must the executive overview contain and how much detail should it show? | Executives |
| G11 | Date-filter behavior: “last 7 days, 30 days, 90 days, custom” | Ambiguous | Unclear date boundaries can produce inconsistent metric results. | How should each date range be interpreted and applied to the metrics? | Priya Sharma |
| G12 | PDF contents: “Export to PDF for monthly board reports” | Ambiguous | The report’s contents and access rules affect export design and scope. | What must the monthly board-report PDF contain? | Executives |
| G13 | Refresh meaning: “Data should refresh every 15 minutes” | Ambiguous | The implementation and verification depend on when freshness is measured. | How should the 15-minute refresh requirement be measured from source data to the dashboard? | Data team |
| G14 | Page-load target: “acceptable page load time” is an open question | Missing NFR target | A performance target is needed to design and test the dashboard. | What page-load time is acceptable, and under what conditions should it be measured? | Priya Sharma |
| G15 | Scale target: “Enterprise customers” | Missing NFR target | Expected usage and data volume affect architecture and estimates. | What usage and data volumes must the dashboard support at launch? | Priya Sharma |
| G16 | Security requirements: “role-based access” | Missing NFR target | Role visibility alone does not establish the security requirements for sensitive metrics. | What security requirements must the dashboard and its exports meet? | Security lead |
| G17 | Mobile acceptance: “accessible on mobile (responsive design)” | Missing acceptance criteria | The team needs a testable definition of acceptable mobile behavior. | What mobile behavior must be demonstrated for the dashboard to be accepted? | Priya Sharma |
| G18 | Functional acceptance: extraction says “None stated” | Missing acceptance criteria | The core requirements cannot be consistently verified without agreed pass conditions. | What acceptance criteria must the dashboard’s core functions satisfy before launch? | Priya Sharma |
| G19 | Success measures: “visibility into key metrics without needing to write SQL queries or ask the data team” | Missing | The desired outcome lacks a way to assess whether the product succeeds. | How will success of the dashboard be measured after launch? | Priya Sharma |
| G20 | Budget: “manage cost” and “licensing cost concern” | Missing | The available budget affects implementation and operating-cost decisions. | What budget is available to build and operate the dashboard? | Priya Sharma |
| G21 | Launch boundaries: “Target launch: Q3 2026” | Missing | Unspecified exclusions make scope and delivery estimates uncertain. | What capabilities are explicitly out of scope for the Q3 launch? | Priya Sharma |

TOP 3 QUESTIONS TO ASK FIRST
1. What layout capability is required for launch?
2. What alerting capability, if any, is required for launch?
3. When will the warehouse data required for each metric be available for dashboard integration?
```
