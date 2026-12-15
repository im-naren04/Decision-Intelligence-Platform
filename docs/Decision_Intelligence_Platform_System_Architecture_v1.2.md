**SYSTEM  
ARCHITECTURE**

**Decision Intelligence Platform**

_Engineering architecture and implementation requirements_

| **Document control**    | **Value**                                                              |
| ----------------------- | ---------------------------------------------------------------------- |
| Version                 | 1.2 (Supersedes v1.1; aligns with PRD v1.3 and resolves §16 decisions) |
| Companion specification | Decision Intelligence Platform PRD v1.3                                |
| Purpose                 | Architecture baseline for module-wise implementation planning          |
| Initial release scope   | PRD Phases 1, 2 and 3; Phase 4 and future enhancements excluded        |
| Technology baseline     | React · Java / Spring Boot · PostgreSQL                                |
| Architecture style      | Three-tier deployment; modular monolithic backend; REST/JSON API       |

This document converts the updated PRD into concrete architecture requirements. Use it together with the PRD when creating the module-wise implementation plan. The PRD is authoritative for product behavior and mathematical rules; this document is authoritative for system structure, module boundaries, integration contracts, security, persistence, testing and deployment.

If a detail is not specified by either document, record an explicit implementation decision before coding the affected module. Do not silently change mathematical assumptions or expand MVP scope.

# 1. Architecture goals and principles

- Build one cohesive, domain-independent decision-support web application.
- Use a modular monolith for the backend. Do not split analytical engines into microservices for the initial release.
- Keep authoritative business rules and mathematical calculations on the backend. The frontend may provide interaction and display but is not the source of truth.
- Separate API transport, application orchestration, domain rules, analytical engines and persistence.
- Make saved scenarios immutable historical snapshots. Make simulation runs reproducible from their stored configuration, seed and algorithm version.
- Enforce ownership and privacy on every server-side resource access.
- Use PostgreSQL transactions and constraints to preserve consistency across related decision data.
- Prefer a low-cost, low-operations deployment. Do not introduce Kubernetes, Kafka, Redis or a distributed architecture without a demonstrated requirement.

# 2. Scope and architecture decisions

| **Area**             | **Decision for initial release**                                                                                           |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Product scope        | Implement PRD Phases 1–3. Phase 4 is future scope.                                                                         |
| Frontend             | React single-page application.                                                                                             |
| Backend              | One Java/Spring Boot application, organized by domain modules.                                                             |
| Database             | PostgreSQL; Spring Data JPA for normal persistence; Flyway for migrations.                                                 |
| API                  | Versioned REST endpoints using JSON over HTTPS.                                                                            |
| Authentication       | JWT-based account authentication, secure password hashing, refresh-token lifecycle and password reset.                     |
| Analysis             | Backend analytical engines with independent interfaces and tests.                                                          |
| Simulation execution | Synchronous lightweight calculations; mandatory bounded asynchronous background job execution for Monte Carlo simulations. |
| Explanations         | Deterministic rule-based engine for MVP. LLM narrative is future scope.                                                    |
| Integrations         | No external data or LLM integration required for MVP. Email delivery is needed for password reset.                         |
| Deployment           | Frontend hosting, one Spring Boot service and managed/hosted PostgreSQL.                                                   |

## 2.1 Explicit non-goals

- No microservices or service-to-service networking.
- No message broker, distributed cache or container orchestration platform for MVP.
- No collaborative editing, sharing roles or group preference aggregation.
- No LLM-generated decision reasoning in MVP.
- No combined-variable optimization, preference uncertainty or generalized optimization solver.
- No CSV/Excel imports, product APIs or external decision-data integrations in MVP.

# 3. High-level system architecture

```
[ Browser ]
     |
     | React SPA (routes, forms, charts, working state, templates)
     | HTTPS + JSON REST
     v
[ Spring Boot application ]
     |-- API / Controllers / DTO validation
     |-- Authentication + Authorization (JWT + refresh token families)
     |-- Decision, Template, Option, Criterion, Dealbreaker modules
     |-- Scenario snapshots & Working state persistence
     |-- Analytical engines
     |     Point-Value Resolution -> Normalization -> Scoring -> Eligibility -> Ranking
     |     Sensitivity | Monte Carlo (async) | Goal-seek | Pareto
     |     Deterministic explanations
     |-- Repositories / transaction boundary
     |
     v
[ PostgreSQL ]
     Users, decisions, working state, options, criteria, values,
     constraints, scenarios, refresh/reset tokens, simulation runs
```

The browser communicates only with the backend API for private application data. The backend owns validation, authorization, calculations and persistence. PostgreSQL is the durable source of truth.

## 3.1 Request flow

1. The React application sends a request through a centralized API client.
2. Spring Security authenticates the request and establishes the user identity.
3. The controller validates the request DTO and delegates to the relevant application service.
4. The service checks ownership and business invariants, then calls domain services or analytical engines.
5. Repositories persist changes inside a transaction when required.
6. The controller returns a stable response DTO. Errors are mapped through centralized exception handling.

# 4. Frontend architecture

## 4.1 Technology and responsibilities

- React for the single-page application; React Router for client-side navigation.
- Axios (or one equivalent HTTP client) for all backend communication.
- React Hook Form and Zod for form state and client-side schema validation. Backend validation remains mandatory.
- Recharts for score, sensitivity, Pareto and simulation visualizations.
- Use a consistent CSS strategy (CSS Modules or Tailwind); choose one and apply it consistently.
- Frontend responsibilities: render journeys, collect inputs, show loading/error states, display server results, and provide responsive interactions.
- Do not implement a second authoritative scoring, normalization, dealbreaker or goal-seek implementation in React.

## 4.2 Suggested feature-oriented structure

```
src/
  app/                 # app bootstrap, router, providers
  api/                 # axios instance, interceptors, API functions
  features/
    auth/
    dashboard/
    templates/         # predefined decision templates browser & instantiation
    decisions/
    options/
    criteria/
    evaluation/
    sensitivity/
    pareto/
    scenarios/
    simulation/
    goal-seek/
  components/          # shared UI components
  hooks/
  schemas/             # shared client validation schemas
  utils/
  styles/
```

## 4.3 Frontend behavior requirements

- Protect authenticated routes with an auth-state guard, but never treat a route guard as authorization.
- Centralize base URL, request headers, token handling, response parsing and error normalization in one API client.
- Handle token expiry centrally. If refresh is supported, coordinate concurrent 401 responses so only one refresh request is in flight; retry eligible requests once and prevent refresh loops.
- Keep access credentials in memory where practical; do not persist access tokens in localStorage. Store refresh credentials in a Secure, HttpOnly, SameSite cookie when the chosen deployment topology supports cookie-based refresh.
- Debounce high-frequency weight-slider updates. Cancel or ignore stale responses so older calculations cannot overwrite newer UI state.
- **Working state & restore UX:** Manage restored scenarios as an explicit unsaved working state in the workspace: display the source scenario label/ID, prompt for confirmation (offering to save the current working state as a new scenario first) before replacing unsaved edits on restore, and commit changes to the underlying decision only when the user explicitly saves.
- **Decision templates (FR-003):** Provide a Templates view and Dashboard quick-access cards (Job Offer, Laptop, Apartment, College, Software Vendor) that instantiate a fully editable decision without locking the user into category-specific workflows.
- Show explicit loading, empty, validation, unauthorized, not-found and server-error states. Preserve user-entered form data after recoverable failures.
- Represent simulation states visibly: queued, running, completed and failed. Poll at a reasonable interval and stop polling on terminal states.
- Ensure forms, sliders, dialogs and charts are keyboard accessible, labelled and responsive.

# 5. Backend architecture

## 5.1 Modular monolith and layers

The backend is one deployable Spring Boot application. Modules are logical boundaries inside that application, not separate services.

| **Layer**                | **Responsibilities**                                                                                       |
| ------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Controller / API         | HTTP routing, request/response DTOs, status codes, input binding; no domain calculations.                  |
| Application service      | Use-case orchestration, transaction boundaries, ownership checks and coordination of domain services.      |
| Domain / analytical      | Business invariants and pure analytical calculations. Must not depend on HTTP, React or repositories.      |
| Repository / persistence | JPA repositories and database access. No business policy hidden in repository methods.                     |
| Infrastructure / config  | Spring Security, CORS, persistence configuration, email adapter, executor configuration and observability. |

## 5.2 Suggested package structure

```
com.decisionintelligence
  auth/          controller, service, dto, security
  user/
  template/      controller, service, repository, entity, dto
  decision/      controller, service, repository, entity, dto
  option/
  criterion/
  optionvalue/
  dealbreaker/
  scoring/       normalization, model, service
  ranking/
  sensitivity/
  simulation/
  goalseek/
  pareto/
  scenario/
  explanation/
  common/        exception, validation, response
  config/
```

Keep packages organized by business capability. Shared utilities should remain small; avoid a large generic 'utils' package. Define module interfaces so engines can be tested without starting Spring or connecting to PostgreSQL.

## 5.3 Analytical engine boundaries

| **Engine**               | **Input and responsibility**                                                                                                                                                       | **Output**                                                           |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Normalization            | Representative point values (exact value, triangular mode, or uniform midpoint per FR-014A), scoring method, direction, and shared bounds (fixed or derived from range endpoints). | Normalized score 0–100 plus calculation metadata.                    |
| Scoring                  | Normalized scores and effective criterion weights.                                                                                                                                 | Weighted total for each option.                                      |
| Constraint / dealbreaker | Option values (representative point values for quantitative thresholds and explicit per-option boolean satisfaction for qualitative conditions) and strict/warning-only modes.     | Eligibility, violations and explanations.                            |
| Ranking                  | Scores, eligibility and epsilon tie rule.                                                                                                                                          | Ordered eligible options, ties and no-winner state.                  |
| Sensitivity              | Baseline configuration and weight redistribution policy.                                                                                                                           | Valid intervals, tipping points and transitions.                     |
| Monte Carlo              | Immutable scenario snapshot, distributions, fixed per-run normalization bounds, seed, iteration count, and deterministic PRNG algorithm.                                           | Win/tie/no-eligible probabilities, score summaries and run metadata. |
| Goal-seek                | Selected losing option, variable, direction, step and search limits.                                                                                                               | First feasible strict win at configured resolution, or no solution.  |
| Pareto                   | Normalized scores for active criteria and eligibility.                                                                                                                             | Dominance relations and frontier; independent of weights.            |
| Explanation              | Structured outputs from verified engines.                                                                                                                                          | Deterministic factual insights; no independent recalculation.        |

## 5.4 Calculation orchestration

- Provide one application-level evaluation service that coordinates normalization, dealbreaker evaluation, weighted scoring, ranking, Pareto and deterministic explanation as needed.
- **Representative point values & shared bounds (FR-014A):** Implement FR-014A once as a shared point-value and normalization-bound resolver consumed by all engines. Outside Monte Carlo, every uncertain input resolves to a single representative point value: the mode (most likely value) for a triangular distribution and the midpoint (a + b) / 2 for a uniform distribution; threshold dealbreakers also evaluate against this representative point value. Where bounds are derived rather than user-fixed, L and U use the lowest and highest range endpoints across all options (including disqualified options), with exact values contributing as both endpoints.
- Ordinary ranking uses the PRD epsilon (1e-9) for tie display. Monte Carlo iterations use the same epsilon and the PRD's single-winner/tie/no-eligible accounting.
- An option with missing required criterion data is not assigned a zero. Block final analysis or apply only an explicitly supported missing-data policy.
- Pareto analysis must not run on incomplete criterion data unless a defined missing-data policy makes the comparison valid.
- **Granular invalidation & dependency rules (FR-014A):** Apply fine-grained invalidation according to FR-014A rather than blanket recalculation. Changing the min, max, distribution parameters, or distribution type of an uncertain input invalidates dependent Monte Carlo runs (marking them STALE) without recalculating ordinary rankings, sensitivity, Pareto, or goal-seek—unless the change shifts a representative point value or moves a derived normalization bound L or U, in which case affected ordinary analyses must also be recalculated:

| **Change Type**                                                                                     | **Ordinary Scoring & Ranking**          | **Sensitivity & Pareto**    | **Goal-Seek**                 | **Monte Carlo Runs**                                 |
| --------------------------------------------------------------------------------------------------- | --------------------------------------- | --------------------------- | ----------------------------- | ---------------------------------------------------- |
| Exact raw value, manual score, weight, scoring rule, dealbreaker, fixed bound, or option add/remove | Recalculate (CURRENT)                   | Recalculate (CURRENT)       | Invalidate / Re-run on demand | Mark STALE (fingerprint mismatch)                    |
| Uncertain input: point value (mode/midpoint) changes                                                | Recalculate (CURRENT)                   | Recalculate (CURRENT)       | Invalidate / Re-run on demand | Mark STALE (fingerprint mismatch)                    |
| Uncertain input: range endpoints move derived L or U (point value unchanged)                        | Recalculate affected criterion & totals | Recalculate (CURRENT)       | Invalidate / Re-run on demand | Mark STALE (fingerprint mismatch)                    |
| Uncertain input: range endpoints/distribution change without moving point value or derived L/U      | Unchanged (remains CURRENT)             | Unchanged (remains CURRENT) | Unchanged (remains CURRENT)   | Mark STALE (fingerprint mismatch)                    |
| Scenario restore into working state                                                                 | Evaluate working state                  | Evaluate working state      | Evaluate working state        | Unchanged (runs stay bound to their source scenario) |

- **Stateless staleness detection via configuration fingerprinting:** Do not store a mutable 'is_stale' flag on immutable simulation runs. Instead, persist a deterministic SHA-256 configuration fingerprint (covering normalized inputs, bounds, weights, dealbreakers, and algorithm version) on each simulation run and derive CURRENT vs. STALE dynamically at read time by comparing the run's fingerprint against the active decision or scenario configuration fingerprint.
- Analytical engines should be deterministic for identical inputs except where random sampling is explicitly involved.

# 6. Database and persistence architecture

## 6.1 Database standards

- PostgreSQL is the primary durable store. Use Flyway versioned migrations; do not rely on Hibernate auto-update in deployed environments.
- Use UUID primary keys for externally addressable entities. Use TIMESTAMPTZ for timestamps and store timestamps in UTC.
- Use NUMERIC/DECIMAL for weights, raw numeric values, normalized scores and monetary/measurement calculations where precision matters. Avoid binary floating-point persistence for authoritative decimal values.
- Add foreign keys, NOT NULL, CHECK and UNIQUE constraints for invariants that the database can enforce.
- Index foreign keys and common owner-scoped queries, especially decisions by owner and modification time.
- Use JPA for ordinary CRUD. Use explicit SQL/native queries only when there is a measurable need.

## 6.2 Logical entities

| **Entity**            | **Purpose / important fields**                                                                                                                                                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| users                 | id, email (unique), password_hash, created_at, updated_at, account status.                                                                                                                                                                                                                                         |
| refresh_tokens        | id, user_id, token_family_id (UUID for rotation lineage), hashed token identifier/secret, expiry, revoked_at, created_at; never store reusable plaintext refresh secrets.                                                                                                                                          |
| password_reset_tokens | user_id, hashed single-use token, expiry, used_at, created_at.                                                                                                                                                                                                                                                     |
| decisions             | id, owner_id, template_id (nullable FK), title, description, category, lifecycle status, working_state JSONB (nullable; active uncommitted workspace state), source_scenario_id (nullable FK), timestamps.                                                                                                         |
| options               | decision_id, name, description, display_order.                                                                                                                                                                                                                                                                     |
| criteria              | id, decision_id, name, description, category, measurement_type, unit, optimization_direction, scoring_method, weight, bound_min (nullable), bound_max (nullable), goal_seek_step_size (nullable), goal_seek_min (nullable), goal_seek_max (nullable), scoring_config JSONB, display_order.                         |
| option_values         | id, option_id, criterion_id, input_mode (EXACT, UNCERTAIN, MANUAL_SCORE), raw_value (nullable), manual_score (nullable), uncertainty_config JSONB (nullable), timestamps. Absence of a row represents MISSING data (never 0 or null-as-zero).                                                                      |
| dealbreakers          | id, decision_id, criterion_id (nullable for standalone qualitative conditions), name, condition_type (THRESHOLD, QUALITATIVE_CONDITION), operator, threshold_value (nullable), qualitative_evaluations JSONB (map of option_id -> boolean satisfies), enforcement (STRICT, WARNING_ONLY).                          |
| scenarios             | id, decision_id, name, is_automatic (boolean; true for auto-snapshots created on Monte Carlo Run, hidden from default list), snapshot JSONB (includes qualitative dealbreaker responses), snapshot_schema_version, algorithm_version, config_fingerprint, created_at.                                              |
| simulation_runs       | id, scenario_id, status (QUEUED, RUNNING, COMPLETED, FAILED), random_seed, iteration_count, iterations_completed (integer, default 0), algorithm_version, config_fingerprint, normalization_bounds JSONB (fixed per-run L/U bounds), configuration JSONB, results JSONB, failure_reason, started_at, completed_at. |
| decision_templates    | id, code (unique), name, description, category, template_config JSONB (prepopulated criteria, weights, scoring rules, sample options), is_active, created_at.                                                                                                                                                      |

## 6.3 Option-value schema consistency

The option-value representation must support both exact inputs and uncertainty ranges without losing measurement semantics. Avoid a schema that lists only raw_value, normalized_score and uncertainty_config while later logic requires input mode, min/most-likely/max and distribution type.

- Represent input_mode explicitly (for example EXACT, UNCERTAIN, MANUAL_SCORE).
- For exact quantitative input, persist the raw numeric value and its unit-compatible representation.
- For manual scoring, persist the normalized manual score and validate 0–100.
- For uncertainty, persist distribution_type and finite min/max values; triangular distributions also require mode/most-likely. A JSONB configuration object is acceptable if validated and versioned, or use explicit columns if simpler.
- Keep normalized scores as derived data unless there is a demonstrated cache requirement. If cached, store the calculation version/configuration key and invalidate whenever any dependency changes.
- **Missing-value representation:** Represent missing option values strictly by the absence of an option_values row for (option_id, criterion_id). Never insert placeholder rows with 0 or NULL numeric values to signify missing inputs; deleting a value removes the row.
- **Qualitative dealbreaker storage (FR-016):** For condition-based qualitative dealbreakers (FR-016), persist explicit per-option boolean satisfaction (satisfies: true/false) inside dealbreakers.qualitative_evaluations (and serialize it into scenario snapshots). Unanswered qualitative dealbreakers for an option block strict winner eligibility until answered.
- Enforce one option-value record per (option_id, criterion_id). Ensure option and criterion belong to the same parent decision; enforce this in service logic and, where practical, with composite relational constraints.

## 6.4 Immutable scenario snapshots

- A scenario is an immutable historical snapshot of the complete decision configuration required to reproduce its results: options, criteria, weights, scoring methods/bounds, option values, uncertainty settings and dealbreakers.
- Store a relational decision reference plus JSONB snapshot payload and snapshot schema version.
- **Working state & restore persistence (FR-046):** Do not mutate a saved scenario when restoring it. Restoring a scenario writes its snapshot payload into decisions.working_state (alongside decisions.source_scenario_id) without modifying the canonical relational child tables (options, criteria, option_values, dealbreakers). Subsequent edits in the workspace mutate working_state; the canonical decision tables are updated only when the user explicitly invokes Save Working State, which clears working_state.
- Ask for confirmation before replacing unsaved working changes. Preserve existing snapshots when source options or criteria are later edited or deleted.
- Monte Carlo Run must first create an automatic scenario snapshot and run against that snapshot. Automatic snapshots are hidden from the ordinary scenario list by default, as specified in the PRD.

## 6.5 Transactions and integrity

- Create/update/delete operations spanning a decision and its children must use a transaction.
- **Cascade deletion policy:** Deleting a decision cascades transactionally to all owned child records—options, criteria, option_values, dealbreakers, scenarios, and simulation_runs—because all decisions are private and deletion requires explicit user confirmation. Deleting an individual user-saved scenario deletes that scenario and its attached simulation_runs (or blocks deletion if an active QUEUED/RUNNING simulation is currently executing on it).
- Do not allow a failed calculation or simulation to partially modify saved decision inputs.
- Use optimistic locking/version fields for editable decision aggregates if concurrent tabs or stale updates could overwrite newer state.

# 7. API and communication architecture

## 7.1 API conventions

- Expose a versioned base path such as /api/v1.
- Use REST resource naming, JSON request/response bodies and HTTPS in every deployed environment.
- Use DTOs rather than exposing JPA entities directly.
- Validate request payloads on the server using Bean Validation and domain-level checks.
- Use consistent status codes: 200/201 for successful reads/creates, 204 where a response body is unnecessary, 400 for invalid input, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict and 500 for unexpected failures.
- Publish an OpenAPI specification and keep it aligned with implemented DTOs and endpoints.
- Paginate dashboard/list endpoints and support server-side filtering/sorting where the PRD requires it.

## 7.2 Required endpoint coverage

| **Capability**       | **Representative endpoint coverage**                                                                                                                                                                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Authentication       | POST /api/v1/auth/register, /login, /refresh, /logout, /forgot-password, /reset-password.                                                                                                                                                                          |
| Decisions            | GET/POST /api/v1/decisions; GET/PUT/DELETE /api/v1/decisions/{id}; GET/PUT /api/v1/decisions/{id}/working-state and POST /api/v1/decisions/{id}/working-state/commit (saves uncommitted working state into canonical decision).                                    |
| Options              | POST/GET under /api/v1/decisions/{decisionId}/options; PUT/DELETE /api/v1/options/{optionId}; reorder endpoint or order field update.                                                                                                                              |
| Criteria             | POST/GET under /api/v1/decisions/{decisionId}/criteria; PUT/DELETE /api/v1/criteria/{criterionId}; weight/configuration updates.                                                                                                                                   |
| Option values        | POST /api/v1/options/{optionId}/values; PUT /api/v1/options/{optionId}/values/{valueId}; GET /api/v1/decisions/{decisionId}/values; bulk upsert endpoint for matrix entry.                                                                                         |
| Evaluation           | POST /api/v1/decisions/{id}/calculate; POST /api/v1/decisions/{id}/recalculate; GET /api/v1/decisions/{id}/results.                                                                                                                                                |
| Sensitivity / Pareto | POST /api/v1/decisions/{id}/sensitivity; POST /api/v1/decisions/{id}/sensitivity/adjust; GET /api/v1/decisions/{id}/pareto.                                                                                                                                        |
| Scenarios            | POST/GET /api/v1/decisions/{id}/scenarios; GET/DELETE /api/v1/scenarios/{id}; POST /api/v1/scenarios/{id}/restore (populates decision working_state); POST /api/v1/scenarios/compare.                                                                              |
| Simulation           | POST /api/v1/scenarios/{scenarioId}/simulations (returns 202 Accepted); GET /api/v1/simulations/{id} (returns status, iterationsCompleted, totalIterations, results, normalizationBounds, and computed staleness); GET /api/v1/scenarios/{scenarioId}/simulations. |
| Goal-seek            | POST /api/v1/decisions/{id}/goal-seek (unified endpoint accepting variableType: PERFORMANCE \| WEIGHT).                                                                                                                                                            |
| Templates            | GET /api/v1/templates (list predefined templates); GET /api/v1/templates/{id}; POST /api/v1/templates/{id}/instantiate (creates editable decision).                                                                                                                |

These are architectural endpoint requirements and representative paths, not a substitute for the final API contract. The module-wise plan should define exact request/response DTOs, validation rules and ownership behavior before implementing each endpoint.

## 7.3 Synchronous and asynchronous work

| **Operation**                                        | **Execution model**                                                                                                                                                                                      |
| ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CRUD, validation, normal scoring/ranking             | Synchronous request/response.                                                                                                                                                                            |
| Weight-slider recalculation and ordinary sensitivity | Synchronous for normal decision sizes; debounce requests and avoid stale updates.                                                                                                                        |
| Pareto and single-variable goal-seek                 | Synchronous initially if within performance targets; isolate engines so they can be moved to background execution if measurements require it.                                                            |
| Monte Carlo simulation                               | Mandatory asynchronous background job lifecycle (never executed synchronously on HTTP request threads). Returns 202 Accepted with run ID; persists status, progress (iterations_completed), and results. |

- Use a bounded Spring-managed executor for simulation jobs; set explicit thread and queue limits to prevent resource exhaustion.
- Persist QUEUED, RUNNING, COMPLETED and FAILED status transitions. Store failure reason safely without stack traces or secrets.
- Expose status/result polling. Polling must stop at terminal state.
- **Startup restart policy (FR-024 / EC-21):** On application startup (assuming single-instance MVP deployment), any simulation_runs found in QUEUED or RUNNING state are transitioned immediately to FAILED with failure reason 'Interrupted by server restart'. Partial results are never marked COMPLETED, and decision data remains intact.
- Limit simultaneous runs per user and globally; return a clear capacity response when limits are reached.
- Completed runs are immutable and tied to their exact scenario/configuration, seed, iteration count, bounds and algorithm version. A changed configuration creates a new run.

# 8. Authentication and authorization

## 8.1 Authentication

- Hash passwords using a modern adaptive password-hashing algorithm supported by Spring Security (for example BCrypt or Argon2 with an appropriate work factor). Never encrypt passwords reversibly or log credentials.
- Use short-lived access JWTs and refresh tokens. PRD API/auth details specify a 15-minute access-token lifetime; keep that value configurable.
- Validate signature, issuer/audience as configured, expiry and token purpose. Keep signing keys in environment-backed secret configuration.
- **Refresh token rotation & family revocation:** Store refresh tokens hashed server-side with token_family_id, expiry, and revocation state. Rotate refresh tokens on every use within the same token_family_id; if an already-revoked token is presented again, immediately revoke the entire token family and force re-authentication.
- Prefer access tokens in memory and refresh tokens in Secure, HttpOnly, SameSite cookies. Configure CSRF protections appropriate to cookie-based refresh endpoints.
- Password-reset tokens must be random, single-use, stored hashed, time-limited (PRD specifies 15 minutes) and invalidated after successful use. Rate-limit reset requests and avoid account-enumeration responses.
- Configure explicit CORS origins. Do not use wildcard origins with credentials.

## 8.2 Authorization and privacy

- Every decision-scoped request must verify that the authenticated user owns the parent decision.
- Child resources (options, criteria, values, dealbreakers, scenarios and simulations) must be authorized through their parent decision, not merely by checking that a child ID exists.
- Perform ownership checks in backend application services or a centralized authorization component before returning or mutating data.
- **Consistent cross-user access response (EC-20):** Cross-user access policy: return HTTP 404 Not Found with standardized error code RESOURCE_NOT_FOUND whenever an authenticated user requests or mutates a decision (or child resource) they do not own, preventing resource-existence enumeration while satisfying PRD EC-20 ownership enforcement.
- Frontend route guards are usability only. They do not replace server-side checks.
- An administrator's operational role must not automatically grant access to private decision content.

# 9. Validation, errors and resilience

## 9.1 Validation layers

- Frontend validation improves usability but is never trusted as the only validation.
- Controller DTO validation handles shape, required fields, ranges and basic formats.
- Domain validation enforces cross-field and cross-entity rules: weights total 100%, min <= max, triangular mode within range, step size positive, limits coherent, valid units and option/criterion parent consistency.
- Database constraints protect uniqueness, references and simple invariants against race conditions or non-API writes.
- Return field-level validation errors where possible so the UI can identify the affected input.

## 9.2 Error handling

- **Unified error envelope:** Implement centralized Spring exception mapping (@RestControllerAdvice) returning a unified JSON error envelope that satisfies both PRD §15.12 and architecture tracing requirements: { "timestamp", "status", "error", "code", "message", "path", "correlationId", "fieldErrors": \[...\] }.
- Map expected domain exceptions to deliberate 4xx responses. Do not leak stack traces, SQL, internal class names, secrets or token values.
- Log unexpected failures with a correlation ID and sanitized context. Never log passwords, access/refresh tokens, reset tokens or sensitive user data.
- Frontend API layer should normalize errors and show actionable messages. Preserve form state after recoverable failures.
- Simulation failures must be persisted and surfaced as FAILED with a safe explanation; saved decision data must remain unchanged.

## 9.3 Cache and recalculation invalidation

- Start without a distributed cache. Add local caching only after profiling demonstrates a need.
- Treat normalized scores and all analytical outputs as derived from source configuration.
- **Granular invalidation & fingerprint-based staleness:** Apply the granular FR-014A dependency rules (Section 5.4): ordinary results recalculate synchronously only when a point value, derived normalization bound (L or U), weight, scoring rule, dealbreaker, or option set changes. Monte Carlo runs store an immutable configuration fingerprint; staleness (CURRENT vs. STALE) is computed on read by comparing the run's fingerprint to the current configuration fingerprint without mutating historical runs.
- Never reuse a completed simulation for a changed scenario configuration.

# 10. External integrations and email

- No LLM, product-data API, CSV/Excel service or third-party analytics integration is required for MVP.
- Password reset requires an email-delivery adapter. Keep email sending behind an interface so SMTP/provider details do not leak into auth business logic.
- Use a free-tier SMTP/provider allowance or institutionally available SMTP during development if available; do not make the product dependent on a paid AI API.
- Keep provider credentials in environment variables or a deployment secret store. Never commit credentials.
- If email delivery is unavailable, return a safe generic response and log a correlation ID; do not reveal whether an account exists.
- Optional future integrations must be isolated behind adapters and must not be required for core decision calculations.

# 11. Security baseline

- Enforce HTTPS in deployed environments and secure headers appropriate to the frontend/backend hosting topology.
- Use explicit CORS allowlists and safe cookie attributes.
- Validate and encode user-controlled text when rendering; prevent injection and unsafe HTML rendering.
- Use parameterized persistence access; do not concatenate user input into SQL.
- Apply rate limits to login, registration and password-reset endpoints; consider limits on expensive simulation and goal-seek requests.
- Set request payload size limits and simulation iteration caps to prevent resource exhaustion.
- Keep secrets outside source control; provide .env.example with names and safe placeholders only.
- Keep dependencies updated and scan for known vulnerabilities as part of the build process.

# 12. Performance and scalability

| **PRD target / requirement**                                                 | **Architecture response**                                                                                   |
| ---------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Ordinary recalculation should feel instantaneous                             | Keep engines in-process, pure and efficient; avoid database round trips inside candidate/iteration loops.   |
| Standard API generally under 500 ms in normal test conditions                | Use indexed queries, DTO projections where useful, bounded payloads and performance tests.                  |
| 10,000 Monte Carlo iterations target under 3 seconds for typical decision    | Preload immutable run configuration once; sample and calculate in memory; profile before optimizing.        |
| Long-running simulation must not block unrelated requests                    | Bounded background executor and persisted job state.                                                        |
| Support more users, decisions, simultaneous simulations and larger decisions | Stateless API instances as a future scaling option; database indexes and explicit concurrency limits first. |

- Never query PostgreSQL once per Monte Carlo iteration. Load the complete immutable run configuration before entering the simulation loop.
- Keep loops in analytical engines free of HTTP, JPA and logging overhead.
- Measure representative decisions, including maximum supported option count and larger criteria counts.
- Use request debouncing and cancellation/stale-response protection for interactive sliders.
- Treat PRD performance figures as targets to verify on the actual deployment environment, not guarantees.

# 13. Testing architecture and quality gates

## 13.1 Test layers

| **Test type**                | **Required coverage**                                                                                                                                                                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Unit tests                   | Pure analytical engines, normalization edge cases, epsilon ties, dealbreakers, sensitivity crossings, Monte Carlo distributions and accounting, goal-seek step/bounds, Pareto dominance, explanations. |
| Service tests                | Use-case orchestration, transactions, scenario restore semantics, ownership enforcement and invalidation behavior.                                                                                     |
| Repository/integration tests | Flyway migrations, constraints, JPA mappings, parent-child consistency, JSONB snapshot persistence and token lifecycle.                                                                                |
| API tests                    | Authentication, validation, status codes, DTO contracts, pagination and cross-user access attempts.                                                                                                    |
| Frontend tests               | Forms, route behavior, API error/loading states, slider behavior, stale response handling and accessible interactions.                                                                                 |
| End-to-end tests             | Create decision through results; edit inputs and recalculate; save/restore/compare scenarios; run simulation and view result; run goal-seek without mutating source decision.                          |

## 13.2 Mathematical test requirements

- Use table-driven tests and known numerical examples for every engine.
- Test min-max bounds when bounds are fixed versus derived from current options, including adding/removing options and changing extreme values.
- Test all-equal criterion values, missing values versus genuine zero, lower-is-better direction and manual score limits.
- Test that a goal-seek candidate recalculates all options when a derived min/max extreme moves; test fixed bounds separately.
- Test the configured search step and limits; report first strict win at configured resolution, not a false continuous optimum.
- Test Monte Carlo with fixed seed and exact stored configuration; win + tie + no-eligible percentages must total 100%.
- Test immutable scenarios and that restoring one does not mutate the historical snapshot.
- Test that incomplete criterion data blocks Pareto analysis unless an explicit missing-data policy is active.

# 14. Deployment and environments

## 14.1 Initial deployment topology

```
Users
  |
  v
React static build (CDN / static hosting)
  |
  | HTTPS API calls
  v
Spring Boot application (single service / container)
  |
  | private database connection
  v
PostgreSQL (managed or hosted database)
```

- Deploy React as static assets on a static hosting platform/CDN.
- Deploy the Spring Boot application as one service, preferably from a Docker image or a Java-compatible application host.
- Use a separate PostgreSQL instance/service. Do not run the production database inside the application container.
- Use platform-provided TLS, or configure TLS termination at the hosting layer.
- Keep the deployment simple and cost-conscious. No Kubernetes, service mesh, message broker or multi-service topology for MVP.

## 14.2 Environments and configuration

| **Environment** | **Purpose / rule**                                                                                         |
| --------------- | ---------------------------------------------------------------------------------------------------------- |
| Local           | React dev server, Spring Boot local process/container and local PostgreSQL or disposable test database.    |
| Test / CI       | Isolated database; run migrations and automated tests on every pull request.                               |
| Production      | Separate database and secrets; HTTPS; restricted CORS; backups; health checks; no debug endpoints exposed. |

- Externalize database URL, credentials, JWT signing secret/key, allowed frontend origins, email settings, token lifetimes, simulation executor limits and application profile.
- Provide .env.example and application configuration templates without real secrets.
- Run Flyway migrations as a controlled deployment step before the new application version serves traffic.
- Use a health endpoint for process/liveness and a readiness check that verifies essential dependencies without exposing internal details.
- Configure automated PostgreSQL backups and periodically verify restoration.
- Keep logs structured and sanitized; monitor error rate, latency, simulation queue depth and failed runs.

## 14.3 CI/CD minimum

7. Install dependencies and compile frontend/backend.
8. Run frontend lint/type checks and backend static checks.
9. Run unit, integration and API tests against an isolated database.
10. Build the frontend static artifact and backend deployable artifact/container.
11. Deploy to the selected hosting targets after the required checks pass.
12. Apply Flyway migrations and verify health/readiness before considering deployment successful.

# 15. Observability and operational behavior

- Use structured application logs with request/correlation IDs.
- Record operational metrics: API latency/error rates, database connection pool health, active simulation count, queue depth, simulation duration and failure rate.
- Expose no sensitive user content in metrics labels or logs.
- Use clear simulation status transitions and retain enough safe failure metadata for debugging.
- Provide graceful shutdown so active simulation jobs are either completed or marked interrupted according to the documented restart policy.

# 16. Key implementation contracts and unresolved choices

The following decisions must be finalized in the module-wise implementation plan or before the corresponding module is coded. They are deliberately called out so an AI coding agent does not invent incompatible behavior.

| **Decision to finalize**  | **Resolved architectural decision**                                                                                                                                                                                                                                    |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Option-value storage      | Resolved: Use explicit input_mode (EXACT, UNCERTAIN, MANUAL_SCORE), numeric raw_value/manual_score columns, validated uncertainty_config JSONB, and absent-row semantics for missing values.                                                                           |
| API DTO contracts         | Resolved: Canonical paths follow PRD §15 (/calculate, /recalculate, /results, GET /pareto, unified POST /goal-seek, /forgot-password, /templates, /working-state) with unified superset error envelope.                                                                |
| Refresh-token transport   | Resolved: Access JWT (15 min) in memory; opaque refresh token (7 days) in Secure, HttpOnly, SameSite=Strict cookie scoped to /api/v1/auth with CSRF token validation and token_family_id reuse revocation.                                                             |
| Email provider            | Resolved: Abstract behind EmailSender interface; use SMTP (or no-op log adapter in local dev) with per-email/IP rate limiting and non-enumerating 200 OK responses.                                                                                                    |
| Simulation restart policy | Resolved: Under single-instance MVP deployment, an ApplicationReadyEvent startup hook marks all QUEUED/RUNNING simulation_runs as FAILED ('Interrupted by server restart').                                                                                            |
| Simulation limits         | Resolved: Default 10,000 iterations (configurable cap 100,000), max 2 concurrent runs per user, global bounded executor (4 worker threads, queue capacity 20), and goal-seek candidate cap of 100,000.                                                                 |
| Deletion/retention        | Resolved: Deleting a decision cascades transactionally to options, criteria, option_values, dealbreakers, scenarios, and simulation_runs. Deleting a single scenario cascades to its simulation_runs (blocked if a run is QUEUED/RUNNING).                             |
| Calculation precision     | Resolved: Persist authoritative inputs/scores in PostgreSQL NUMERIC / Java BigDecimal (MathContext.DECIMAL64, scale 10); execute Monte Carlo inner loop in primitive double for <3s latency; fix tie/win epsilon at 1e-9 and PRNG to java.util.SplittableRandom(seed). |
| Algorithm versioning      | Resolved: Assign explicit semantic version constants (e.g., SCORING_V1, MONTE_CARLO_V1, GOALSEEK_V1) persisted on scenarios and simulation_runs and included in configuration fingerprints.                                                                            |

# 17. Dependency-aware module implementation order

This is an architectural dependency order, not the detailed implementation plan. The next planning document should break each module into tasks, files, APIs, tests and acceptance criteria.

13. Project foundation: repository structure, build, environment configuration, Docker/local setup, CI and Flyway baseline.
14. Authentication and user foundation: registration, login, token lifecycle, password reset, security configuration.
15. Decision aggregate: decision CRUD, lifecycle, dashboard queries and owner-scoped authorization.
16. Decision templates (MVP 1, FR-003): predefined starter templates (Job Offer, Laptop, Apartment, College, Software Vendor) seeding, listing, and instantiation into editable decisions.
17. Options and criteria: CRUD, ordering, measurement/scoring configuration and parent-child integrity.
18. Option values: exact/manual/uncertain input model, bulk matrix operations and validation.
19. Core evaluation: normalization, weighted scoring, dealbreakers, eligibility and ranking.
20. Deterministic explanations: factual summary from engine outputs.
21. Scenario snapshots: immutable save, restore-to-working-state and comparison.
22. Interactive sensitivity: weight redistribution, slider recalculation and tipping-point detection.
23. Pareto analysis: eligible alternatives, dominance relations and frontier.
24. Monte Carlo: automatic scenario snapshot, bounded execution, reproducible run, progress/status and results.
25. Reverse goal-seek: single-variable performance and weight searches, hypothetical-only output.
26. Frontend integration and end-to-end hardening across all journeys; performance, security and deployment verification.

# 18. Definition of architecture completion

- All modules have explicit boundaries and no analytical engine depends on controllers, React or repositories.
- Every private API path enforces ownership through the parent decision.
- Database migrations create the documented relational model and required constraints/indexes.
- Scenario snapshots are immutable and simulation runs are reproducible and configuration-bound.
- Option-value schema fully supports exact, manual and uncertain inputs without confusing missing data with zero.
- API contracts are documented and frontend calls use one centralized client.
- Errors are consistent, safe and actionable.
- Automated tests cover mathematical edge cases, ownership, transactions, snapshots and simulation lifecycle.
- Deployment can be reproduced from documented configuration without committing secrets.

# 19. PRD v1.3 alignment and implementation contracts

This section records the architecture requirements verified against **Decision Intelligence Platform PRD v1.3**. It supplements the preceding architecture sections. If an earlier generic statement conflicts with a specific requirement below, the PRD v1.3 rule and this explicit reconciliation take precedence.

## 19.1 Product scope and release boundaries

- Deliver the product in three independently usable and deployable releases: MVP 1 (Phase 1 core decision engine), MVP 2 (Phase 2 interactive decision intelligence), and MVP 3 (Phase 3 uncertainty and optimization). Each release must preserve the behavior of earlier releases.
- Phase 4 is post-MVP. Do not implement combined-variable optimization, preference-uncertainty simulation, LLM-generated narratives, sharing/collaboration, group preference aggregation, additional MCDA models, or advanced reporting/export as MVP dependencies.
- Decision templates are configurable starter data, not fixed workflows. Seed optional templates for Job Offer, Laptop, Apartment, College, and Software Vendor comparisons. Users must be able to edit every prepopulated criterion and scoring configuration.
- Keep decisions domain-independent. Do not hardcode business rules for a particular decision category. Criterion categories such as Financial, Performance, Convenience, Reliability, and Personal Preference are organizational labels only and must not affect scores.
- Support at least two options per decision. Use the PRD's recommended initial ceiling of 10 options as a configurable product limit, not as a mathematical assumption.

## 19.2 Criterion and option-value domain model

- Criteria must explicitly represent quantitative versus qualitative measurement, unit, optimization direction, category, scoring method/configuration, weight, and ordering.
- Qualitative/manual inputs are normalized scores in \[0, 100\]. Quantitative inputs retain their raw measurement and unit semantics; never treat raw numeric values as already-normalized scores.
- The option-value model must distinguish EXACT, UNCERTAIN, and MANUAL_SCORE input modes. EXACT stores a raw value; UNCERTAIN stores distribution type and validated parameters; MANUAL_SCORE stores a score in \[0, 100\]. Missing input is a separate state and must never be represented as numeric zero.
- For uniform uncertainty, persist finite minimum and maximum values. For triangular uncertainty, persist finite minimum, most-likely/mode, and maximum values and validate min <= mode <= max. Persist the selected distribution type explicitly.
- Enforce one value per (option_id, criterion_id), and enforce that both referenced records belong to the same decision. Validate units and criterion measurement compatibility at the domain/service layer.
- Support criterion-specific goal-seek step size and search minimum/maximum. These are distinct from normalization bounds and must not be conflated in the schema.

## 19.3 Shared normalization and scoring contract

- Implement FR-014A once as a shared normalization-bound service consumed by ordinary evaluation, sensitivity, Pareto, Monte Carlo, and goal-seek. Do not reimplement bound selection independently in each engine.
- The normalization service must distinguish user-fixed scoring bounds from bounds derived from the current option set. Under relative min-max normalization, adding/removing an option or changing an extreme value can change existing options' normalized scores.
- For every goal-seek candidate, recompute the relevant shared bounds and then recalculate all affected options, weighted totals, eligibility, and ranking. A candidate that changes the min/max extreme can change the scores of other options.
- Preserve the PRD's all-equal-value behavior, lower-is-better direction, manual-score limits, missing-data rules, and epsilon tie policy. Rounding is presentation-only and must never change ranking or feasibility.
- The weighted-sum model is compensatory; strict dealbreakers are evaluated before winner selection. Warning-only dealbreakers remain visible but do not disqualify an option.
- Pareto dominance uses normalized performance across all active criteria, independent of criterion weights. Apply the PRD's dealbreaker interaction and incomplete-data policy; do not silently omit missing dimensions.

## 19.4 Sensitivity and reverse goal-seek

- Sensitivity and weight goal-seek must share the exact weight redistribution policy, valid weight boundaries, and total-weight constraint (weights sum to 100).
- Performance goal-seek supports one selected variable at a time: raw quantitative performance or normalized manual score, within the criterion's configured search limits and step size. Weight goal-seek changes one selected criterion weight while redistributing the remaining weight according to the configured policy.
- For each candidate, re-run normalization, all affected option scores, dealbreakers, and ranking. The default success condition is strictly exceeding the current eligible winner; a tie is not a win.
- Return the first feasible strict win at the configured search resolution, not a claimed continuous optimum. Include current/required value, absolute and meaningful percentage change, score impact, resulting winner, step size, search limits, candidates evaluated, feasibility, assumptions, and any change in shared lower/upper bounds.
- If no feasible candidate exists within configured limits, return an explicit no-solution result. Do not mutate the saved decision; goal-seek results are hypothetical analysis outputs.

## 19.5 Monte Carlo execution, reproducibility, and uncertainty

- Monte Carlo is an asynchronous job by requirement, not merely an optimization that may be deferred until performance degrades. The start endpoint returns immediately with run ID and initial QUEUED/RUNNING status; status/result retrieval is separate.
- Before execution, create an automatic immutable scenario snapshot and bind the run to that snapshot. Store seed, iteration count, exact distribution parameters, fixed preferences/weights, dealbreaker configuration, normalization bounds policy and per-run resolved bounds, algorithm version, and configuration snapshot.
- Load the complete immutable run configuration once before the iteration loop. Do not query PostgreSQL, call HTTP services, or perform repository work per iteration.
- Persist QUEUED, RUNNING, COMPLETED, and FAILED states along with iterations_completed so GET /api/v1/simulations/{id} always reports live progress (iterationsCompleted and totalIterations). On single-instance startup, mark interrupted QUEUED/RUNNING jobs FAILED.
- Use the same normalization, scoring, dealbreaker, and epsilon tie rules as ordinary evaluation. Report win, tie, and no-eligible/no-winner outcomes separately; their percentages must total 100%.
- MVP 3 supports performance uncertainty only. Keep preference uncertainty as a future extension point; do not sample weights in MVP 3.
- Completed runs are immutable and reproducible from their stored seed, input snapshot, resolved bounds, iteration count, and algorithm version. A changed configuration requires a new run.

## 19.6 Scenario snapshots and analysis-result lifecycle

- A saved scenario is a complete immutable snapshot of the configuration needed to reproduce analysis: decision metadata, options, criteria, weights, scoring rules/bounds, option values and uncertainty parameters, dealbreakers, relevant simulation settings, and calculation-version metadata.
- Restoring a scenario loads it into the current editable working state; it does not rewrite the underlying saved decision or the historical scenario. Confirm before replacing unsaved changes and offer saving the current state as a new scenario.
- Restoring a scenario must not delete, rewrite, or detach simulation runs. Each run remains bound to the exact scenario snapshot from which it started.
- Represent analysis outputs with explicit lifecycle/freshness states: CURRENT, STALE, FAILED, or COMPLETED. Compute CURRENT vs. STALE dynamically by comparing the run's persisted SHA-256 configuration fingerprint against the active configuration fingerprint without mutating completed simulation records.
- Retain snapshot schema version and algorithm version. Use versioned JSONB snapshot payloads plus relational identifiers/metadata so historical records remain interpretable after schema evolution.

## 19.7 Explanation architecture and future AI boundary

- MVP explanation output is deterministic and rule-based. It consumes verified structured outputs from scoring, ranking, sensitivity, Pareto, and simulation engines and produces factual insights such as score contributions, criterion advantages, score gaps, tipping points, dominance, and win probabilities.
- Every numerical or causal claim shown to the user must be traceable to the underlying result fields and calculation metadata. The explanation layer must not independently recalculate scores or invent reasons.
- The PRD's hybrid architecture is a future-ready boundary: an optional LLM may later verbalize verified structured insights, but it is not an MVP dependency. It must never modify scores, probabilities, dealbreaker outcomes, or factual claims. The deterministic explanation remains available when no LLM is configured.
- Do not add a paid AI API or local LLM runtime to the MVP architecture. If introduced later, isolate it behind an adapter and preserve the deterministic engine as the source of truth.

## 19.8 API, persistence, and operational additions

- Expose endpoints for decision templates (list and instantiate), criterion categories where applicable, and bulk option-value matrix entry. Exact request/response DTOs, validation, and status codes must be finalized in the implementation plan and OpenAPI contract.
- Simulation start must return a job resource/run ID promptly. Provide separate status and completed-result retrieval. Define idempotency/duplicate-start behavior and per-user/global concurrency limits before implementation.
- Persist simulation resolved normalization bounds for each run (or an equivalently versioned per-run representation) so the exact sampled calculations can be reproduced.
- Use explicit result version/configuration keys for derived analysis. Mark dependent outputs stale after changes to options, criteria, weights, values, bounds, scoring methods, or dealbreakers.
- Keep CSV/Excel import, external product/data APIs, alternate MCDA methods (TOPSIS/AHP/ELECTRE/PROMETHEE), collaboration, sharing, group preference profiles, and PDF/CSV reporting behind future-phase boundaries.

## 19.9 Required verification cases added by PRD v1.3

- Template instantiation creates editable starter data and does not lock users into a category-specific workflow.
- Quantitative, qualitative/manual-score, exact, uncertain, and missing-value states remain distinct through API, persistence, and calculations.
- Uniform and triangular distributions validate boundaries and produce reproducible samples for a fixed seed.
- Goal-seek tests cover both fixed and derived normalization bounds, including a candidate that changes the current minimum or maximum and therefore changes other options' scores.
- Goal-seek distinguishes tie, strict overtake, and highest-scoring eligible option; verifies configured step and limits and returns no-solution when appropriate.
- Monte Carlo is asynchronous, stores the automatic snapshot and resolved bounds, survives restart according to policy, and accounts for win + tie + no-winner = 100%.
- Scenario restore replaces only working state, confirms unsaved changes, preserves historical snapshots, and leaves simulation runs attached to their original snapshots.
- Every analysis output becomes stale after relevant source changes and is never displayed as current until recalculated.
- Deterministic explanations cite structured calculation facts; absence/failure of an optional LLM cannot affect MVP analysis.

## 19.10 Implementation-plan precedence

The module-wise implementation plan must use PRD v1.3 as the functional source of truth and this System Architecture v1.1 as the engineering source of truth. For each module, define dependencies, exact files/packages, schema migrations, API DTOs, error cases, mathematical test vectors, frontend behavior, and acceptance criteria. Resolve every item in Section 16 before the affected module is coded. Do not let an implementation agent infer or simplify unspecified mathematics.

# Appendix A. Relationship to PRD v1.3

This architecture document does not replace the PRD. Use the PRD for functional behavior, business rules, mathematical formulas, user journeys, MVP/future scope and acceptance expectations. In particular, implement the PRD's shared min-max bound policy (FR-014A), epsilon tie policy, uncertainty distributions, simulation accounting, goal-seek search resolution and Pareto eligibility rules exactly. This architecture document adds the engineering structure needed to implement those rules consistently.

Where the PRD says an implementation detail may be finalized during implementation, use Section 16 above to make that choice explicit and record it in the implementation plan.