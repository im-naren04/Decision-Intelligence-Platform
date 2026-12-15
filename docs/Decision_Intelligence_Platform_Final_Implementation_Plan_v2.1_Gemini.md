**SIMPLIFIED  
IMPLEMENTATION PLAN**

Decision Intelligence Platform

Version 2.1 | Simplified first release | Based on PRD v1.3 and System Architecture v1.2

| **Purpose**                 | Reduce the initial build to a realistic, demonstrable core product.                          |
| --------------------------- | -------------------------------------------------------------------------------------------- |
| **Implementation approach** | Five modules, each broken into small tasks that can be implemented and tested one at a time. |
| **Scope decision**          | Build the Phase 1 core decision engine first. Move advanced analysis to later versions.      |

# 1. Executive decision: simplify the product, not just the module names

The original PRD describes three substantial releases. Implementing all three immediately would make the project large for a solo developer. This plan deliberately limits the first build to the useful core: create a decision, compare alternatives using weighted criteria, apply dealbreakers, rank the alternatives, and explain the result.

This is a scope reduction for the implementation roadmap. PRD v1.3 and Architecture v1.2 remain the broader product vision and technical references; this plan does not claim that the deferred features have been implemented.

# 2. What stays and what moves out

| **Decision**                    | **Features**                                                                                                                                                                                                                   | **Reason**                                                                                                |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| **KEEP – first release**        | Registration/login; dashboard; decision CRUD; options and criteria; numeric and manual-score inputs; min-max normalization; weighted-sum scoring; strict dealbreakers; ranking; score breakdown and basic factual explanation. | These form a complete decision-comparison product and match the PRD's Phase 1 objective.                  |
| **DEFER – later release**       | Weight sliders and live sensitivity analysis; tipping-point detection; Pareto dominance/frontier; scenario snapshots, restore and comparison.                                                                                  | Useful differentiators, but they introduce extra calculation states, snapshot rules and UI complexity.    |
| **DEFER – later release**       | Uncertain values; uniform/triangular distributions; Monte Carlo simulation; win probabilities; asynchronous simulation jobs; reverse goal-seek.                                                                                | These are the most mathematically and operationally demanding features.                                   |
| **REMOVE from initial roadmap** | Templates; warning-only dealbreakers; custom scoring-rule builder; advanced explanations; LLM integration; exports; external integrations; collaboration; alternate MCDA methods.                                              | Not necessary to prove the core product. A single weighted-sum model is easier to implement and validate. |

**Important simplification:** For the first release, use exact numeric values for quantitative criteria and a manually entered 0–100 score for qualitative criteria. Do not build uncertainty ranges or multiple scoring algorithms.

# 3. Simplified first-release behavior

1. A user registers/logs in and sees their own decisions on a dashboard.
2. A user creates a decision and adds at least two options.
3. A user adds criteria, chooses whether each criterion is quantitative or qualitative, sets its weight, and selects whether higher or lower values are better for quantitative criteria.
4. The user enters a value for each option/criterion pair. Quantitative values are normalized to 0–100; qualitative criteria use a manual score from 0–100.
5. The backend calculates weighted totals, checks strict dealbreakers, and ranks eligible options.
6. The result page shows the winner (or a tie/no-eligible-winner state), total scores, criterion-level contributions, and a short rule-based explanation.

# 4. Five implementation modules

Modules are delivery milestones, not giant one-shot prompts. Complete the tasks within a module sequentially. Do not begin the next module until the current module's acceptance checks pass.

## M1 – Project setup and user access

Outcome: The application runs locally, connects to PostgreSQL, and users can register, log in and log out.

### Task 1.1 – Create the project skeleton

**Goal:** Set up a React frontend and a single Spring Boot backend connected to PostgreSQL.

**Implementation:**

- Create frontend and backend projects with clear README setup instructions.
- Configure local environment variables and an example configuration file; never commit secrets.
- Configure Spring Data JPA and Flyway database migrations.
- Add one health endpoint and a basic frontend-to-backend API connection.

**Acceptance:** A new developer can start the database, backend and frontend by following the README.

**Tests:** Verify application startup, database connectivity, migration execution and health endpoint.

### Task 1.2 – Add basic authentication

**Goal:** Support account registration, login and logout with protected application routes.

**Implementation:**

- Create the user table/entity and repository.
- Hash passwords using Spring Security's supported password encoder.
- Implement registration and login using a straightforward JWT-based approach.
- Protect private API routes and ensure a user can access only their own resources.
- Keep password reset, refresh-token rotation and email delivery out of this first release.

**Acceptance:** Users can register and log in; unauthenticated requests cannot access private decision data.

**Tests:** Test duplicate email, invalid credentials, missing/invalid token and cross-user access.

## M2 – Decision, options and criteria

Outcome: A logged-in user can create and manage a decision and all the information needed to compare alternatives.

### Task 2.1 – Decision management

**Goal:** Create, list, view, edit and delete a user's decisions.

**Implementation:**

- Create a decision entity with owner, title, description and timestamps.
- Implement owner-scoped CRUD endpoints and simple dashboard queries.
- Add basic frontend pages for the dashboard and decision details.

**Acceptance:** A user can manage their own decisions; another user cannot read, modify or delete them.

**Tests:** Test CRUD, validation, ownership and deletion behavior.

### Task 2.2 – Options and criteria

**Goal:** Allow users to define alternatives and the criteria used to compare them.

**Implementation:**

- Add option CRUD under a decision.
- Add criterion CRUD with name, type (QUANTITATIVE or QUALITATIVE), weight, order and optimization direction for quantitative criteria.
- Validate that there are at least two options and that criterion weights total 100 before evaluation.
- Keep criterion categories, templates and configurable scoring-rule builders out of scope.

**Acceptance:** A decision can contain multiple options and criteria, with valid weights and clear measurement types.

**Tests:** Test minimum option count, invalid weights, invalid directions and parent-child ownership.

### Task 2.3 – Enter option values

**Goal:** Capture one value for every option/criterion pair.

**Implementation:**

- For quantitative criteria, store the raw numeric value and unit/label if needed.
- For qualitative criteria, store a manual score constrained to 0–100.
- Represent missing values explicitly; never convert missing input to zero.
- Provide a straightforward comparison-matrix form in React.

**Acceptance:** The user can enter and edit all values; incomplete data is clearly identified and cannot silently produce a misleading ranking.

**Tests:** Test zero versus missing, negative/decimal numeric values where allowed, manual-score bounds and incomplete matrices.

## M3 – Core decision calculation

Outcome: The backend calculates normalized scores, weighted totals, dealbreaker eligibility and ranking.

### Task 3.1 – Normalize and score

**Goal:** Implement one transparent weighted-sum calculation model.

**Implementation:**

- Normalize quantitative values to a 0–100 scale using the PRD's agreed min-max policy and optimization direction.
- Use qualitative manual scores directly as 0–100 criterion scores.
- Calculate each option's weighted total using criterion weights.
- Keep calculation code independent of controllers, repositories and React.

**Acceptance:** The same inputs always produce the same normalized criterion scores and weighted totals.

**Tests:** Add unit tests for benefit/cost direction, equal values, minimum/maximum values, weight totals and decimal precision.

### Task 3.2 – Strict dealbreakers and ranking

**Goal:** Prevent an option that violates a strict dealbreaker from being selected as the winner.

**Implementation:**

- Implement only strict dealbreakers in the first release.
- Evaluate eligibility before selecting the winner.
- Rank eligible options by weighted total and represent ties explicitly.
- Return a clear no-eligible-option result when all options are disqualified.

**Acceptance:** A disqualified option never wins, and ties/no-winner outcomes are represented correctly.

**Tests:** Test strict violation, non-violation, multiple dealbreakers, ties and no eligible options.

### Task 3.3 – Basic explanation

**Goal:** Explain the result using facts already produced by the calculation engine.

**Implementation:**

- Show each option's total score and criterion-level weighted contribution.
- Identify the highest-scoring eligible option or explain why there is no unique winner.
- Generate simple deterministic text from structured result fields; do not use an LLM.

**Acceptance:** Every displayed explanation agrees with the actual scores and eligibility result.

**Tests:** Test explanation output for a clear winner, tie and no-eligible-winner case.

## M4 – Frontend experience and integration

Outcome: A user can complete the full decision journey through the UI without using API tools directly.

### Task 4.1 – Build the main user journey

**Goal:** Connect the dashboard, decision setup, comparison matrix and results page.

**Implementation:**

- Implement registration/login screens and protected routes.
- Implement dashboard and create/edit decision flow.
- Implement option and criterion management and the value-entry matrix.
- Implement a results page with ranking, score breakdown and explanation.
- Use one centralized API client and display loading, validation and error states.

**Acceptance:** A user can go from registration to a completed comparison using the frontend.

**Tests:** Run an end-to-end manual test for create, edit, evaluate and delete; verify empty, loading and error states.

## M5 – Verification and deployment

Outcome: The simplified product is stable, documented and deployable.

### Task 5.1 – End-to-end verification

**Goal:** Verify the complete first-release scope and fix integration defects.

**Implementation:**

- Run backend unit and integration tests and frontend lint/build checks.
- Test user ownership and authentication across all private endpoints.
- Test calculation edge cases, including ties, missing values and dealbreakers.
- Add a small set of realistic sample decisions for demonstration.

**Acceptance:** The full primary journey works from a clean database and all critical tests pass.

**Tests:** Run the complete test suite and repeat the main journey with two separate users.

### Task 5.2 – Basic deployment and documentation

**Goal:** Make the application accessible in a simple hosted setup.

**Implementation:**

- Deploy the React build as static assets, the Spring Boot backend as one service, and PostgreSQL as a separate database.
- Configure production secrets through environment variables and enable HTTPS at the hosting layer.
- Document deployment, database migration and backup basics.
- Do not add Kubernetes, Redis, Kafka, microservices or a complex CI/CD pipeline.

**Acceptance:** The deployed application can be used with separate production configuration and no secrets committed to source control.

**Tests:** Verify health endpoint, database connectivity, migrations, authentication and a complete decision comparison in production.

# 5. Explicitly deferred features

| **Deferred area**                    | **Not part of the first release**                                                                                    |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| **Interactive sensitivity analysis** | Weight sliders, automatic redistribution, tipping-point detection and sensitivity charts.                            |
| **Pareto analysis**                  | Dominance relationships and Pareto frontier.                                                                         |
| **Scenario management**              | Immutable snapshots, restore-to-working-state and side-by-side comparison.                                           |
| **Uncertainty and Monte Carlo**      | Uniform/triangular distributions, asynchronous runs, reproducible seeds and win probabilities.                       |
| **Reverse goal-seek**                | Searching for the minimum single-variable change that makes another option win.                                      |
| **Advanced platform capabilities**   | Templates, warning-only constraints, LLM summaries, exports, external data, collaboration and alternate MCDA models. |

# 6. Technical guardrails – keep the implementation boring

- Frontend: React. Backend: one Spring Boot application. Database: PostgreSQL.
- Use a modular monolith; do not create microservices.
- Keep all authoritative validation, scoring and ranking on the backend.
- Use REST/JSON APIs and one centralized frontend API client.
- Use Spring Data JPA and Flyway; do not introduce extra infrastructure without a concrete need.
- Do not add paid LLM APIs or a local LLM runtime. Explanations are deterministic and rule-based.
- Do not build abstractions for features that are explicitly deferred.
- Prefer readable code and tests over complex generic frameworks.

# 7. Instructions for Gemini (coding agent)

7. Treat this plan as the exact scope for the first release. PRD v1.3 remains authoritative for core product behavior and mathematical rules; Architecture v1.2 remains the technical reference, except where this plan explicitly defers a feature.
8. Use Gemini as the coding agent. Before making changes, inspect the repository, identify the existing stack and conventions, and summarize the files and approach you intend to use. Do not overwrite or restructure existing work without explaining why.
9. Implement exactly one task at a time. Do not attempt an entire module or the whole application in one prompt.
10. At the start of each task, read IMPLEMENTATION_STATUS.md and TECHNICAL_DECISIONS.md. Check dependencies and confirm the task is ready before coding.
11. Before coding, state the task objective, planned changes, relevant API/database impact, and tests. If a requirement conflicts with the PRD, architecture or existing code, stop and explain the conflict instead of guessing.
12. After coding, run the relevant backend/frontend tests, lint checks and build checks. Fix failures caused by the change before marking the task complete.
13. At the end of each task, report files changed, behavior implemented, commands run, test results, unresolved issues and the next task that is unblocked.
14. Update IMPLEMENTATION_STATUS.md after every task. Mark a task complete only when its acceptance criteria pass; otherwise mark it blocked or in progress and record the reason.
15. Record every non-obvious implementation choice not explicitly settled by the source documents in TECHNICAL_DECISIONS.md, including the options considered and the chosen rationale. Do not silently turn assumptions into requirements.
16. Do not silently invent or change normalization, scoring, tie, missing-value or dealbreaker rules. Ask the user when a product or mathematical decision is genuinely unresolved.
17. Do not implement deferred features unless the user explicitly approves a scope change.
18. Do not begin a dependent task while its prerequisites have failing tests or unresolved critical defects. Commit or checkpoint working changes at sensible milestones, following the user's Git workflow.
19. Keep README setup and run instructions current. Never commit credentials, tokens, private keys or production secrets.

# 8. Gemini execution workflow and project tracking

Create and maintain the following two small Markdown files in the repository root. They are project memory for the coding workflow; they do not replace the PRD, architecture or this implementation plan.

## IMPLEMENTATION_STATUS.md

Track module/task status, dependencies, completion date, test status and blockers. Use only these statuses: NOT STARTED, IN PROGRESS, BLOCKED and DONE. Include a short overall progress summary and identify the single next recommended task.

Suggested structure:

```
# Implementation Status

## Current state
- Current module/task:
- Overall status:
- Last updated:
- Next recommended task:

## Task tracker
| Task | Status | Dependencies | Tests | Notes |
|---|---|---|---|---|
| 1.1 | NOT STARTED | None | Not run | |
| 1.2 | NOT STARTED | 1.1 | Not run | |
| ... | ... | ... | ... | |

## Blockers
- None
```

## TECHNICAL_DECISIONS.md

Record decisions that affect data models, API contracts, security, calculation behavior or dependencies. Keep entries short and link them to the relevant task.

```
# Technical Decisions

## TD-001 – [Decision title]
- Date:
- Related task:
- Context / unresolved question:
- Options considered:
- Decision:
- Rationale:
- Consequences:
- Status: PROPOSED / ACCEPTED / SUPERSEDED
```

## Recommended Gemini task cycle

20. User gives Gemini the PRD v1.3, Architecture v1.2 and this implementation plan, and asks it to inspect the repository before coding.
21. Gemini confirms the next task from IMPLEMENTATION_STATUS.md and checks its dependencies.
22. Gemini proposes a small implementation plan; the user reviews and approves it.
23. Gemini implements only that task, runs tests and fixes regressions.
24. Gemini updates both tracking files and reports the result. The user reviews the diff before authorizing the next task.

# 9. Definition of first-release completion

- A user can register, log in and manage private decisions.
- A user can create a decision with options, criteria and values.
- Quantitative and qualitative inputs are handled correctly; missing values are not treated as zero.
- The backend normalizes, calculates weighted totals, applies strict dealbreakers and ranks eligible options.
- The UI shows a score breakdown and a factual explanation of the result.
- Core calculation, validation, authentication and ownership tests pass.
- The application is documented and deployed in a simple three-tier setup.

# 10. Relationship to the original documents

This v2.1 plan intentionally narrows the implementation to the PRD v1.3 Phase 1 core. It defers the PRD's Phase 2 and Phase 3 capabilities rather than deleting them from the long-term product vision. The architecture's modular monolith, React, Spring Boot and PostgreSQL baseline is retained. A future revision of the PRD and architecture should formally reflect this reduced first-release scope if the project is to be treated as the new product baseline.

Source documents: Decision Intelligence Platform PRD v1.3; Decision Intelligence Platform System Architecture v1.2.