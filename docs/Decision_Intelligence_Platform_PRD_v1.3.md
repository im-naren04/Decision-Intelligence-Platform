Product Requirements Document (PRD)

# Multi-Criteria Decision & Trade-Off Explorer

**Requirements finalized** | **MVP + Future roadmap** | **Version 1.3**

Decision Intelligence Platform

A transparent, uncertainty-aware decision-support application that helps users compare alternatives, explore trade-offs, quantify decision confidence, and understand what would need to change for a different option to win.

| **Attribute**    | **Specification**                            |
| ---------------- | -------------------------------------------- |
| Product type     | Full-stack web application                   |
| Frontend         | React                                        |
| Backend          | Java + Spring Boot                           |
| Database         | PostgreSQL                                   |
| Architecture     | REST-based layered architecture              |
| Primary users    | Individual decision-makers                   |
| Authentication   | Account-based, private by default            |
| Document purpose | Product requirements and engineering handoff |

# 1. Product overview

## 1.1 Problem statement

People frequently make complex decisions involving several competing factors.

Examples include:

- Choosing between multiple job offers.
- Comparing laptops based on price, performance, and battery life.
- Selecting apartments based on rent, commute, safety, and amenities.
- Evaluating software vendors based on reliability, pricing, support, and scalability.
- Comparing colleges, investment alternatives, or business opportunities.

Existing approaches typically involve spreadsheets, manually maintained pros-and-cons lists, or simple weighted scoring calculators.

These approaches have several limitations:

1. Different criteria use different measurement scales, making direct comparisons difficult.
2. Users often assign weights based on intuition without understanding how sensitive the final decision is to those weights.
3. Most tools assume that the entered data is exact, even when real-world information is uncertain.
4. They identify the winning option but rarely explain what would make a losing option win.
5. They fail to identify alternatives that are objectively inferior across every criterion.
6. Saved comparisons often fail to preserve the reasoning and assumptions behind the original decision.

The proposed application addresses these limitations by providing a structured decision-making environment supported by mathematical scoring, sensitivity analysis, uncertainty simulation, optimization, and explainable insights.

## 1.2 Product vision

Build a domain-independent decision intelligence platform that answers five questions:

7. Which alternative is the best according to my current priorities?
8. How confident should I be in this decision?
9. How much would my priorities need to change before another option wins?
10. What is the smallest improvement required for a losing option to become the winner?
11. Is the winning option genuinely superior, or does it involve a trade-off?

## 1.3 Product positioning

The application should function as a smart pros-and-cons calculator combined with decision-analysis capabilities.

It should not make decisions on behalf of users. Instead, it should make their reasoning measurable, transparent, and easier to evaluate.

# 2. Product objectives

## Primary objectives

| **ID** | **Objective**                                                              |
| ------ | -------------------------------------------------------------------------- |
| OBJ-01 | Enable users to create custom decisions and compare multiple alternatives. |
| OBJ-02 | Normalize different criteria into comparable 0–100 scores.                 |
| OBJ-03 | Allow configurable importance weights and scoring rules.                   |
| OBJ-04 | Enforce mandatory dealbreaker conditions.                                  |
| OBJ-05 | Provide real-time ranking updates when priorities change.                  |
| OBJ-06 | Calculate how sensitive the winning decision is to changes in weights.     |
| OBJ-07 | Quantify uncertainty using Monte Carlo simulation and win probabilities.   |
| OBJ-08 | Identify minimum changes required for losing alternatives to win.          |
| OBJ-09 | Identify Pareto-dominated and non-dominated alternatives.                  |
| OBJ-10 | Generate understandable explanations of rankings and trade-offs.           |
| OBJ-11 | Preserve complete decision snapshots for future comparison.                |

## Success metrics

The following are proposed product-level metrics, not guaranteed outcomes.

- A user can create and evaluate a basic decision without assistance.
- Every displayed ranking can be traced to its underlying scores and weights.
- Changing a weight updates the relevant results without requiring a page reload.
- Saved scenarios reproduce their original results when reopened.
- Monte Carlo simulations produce reproducible results when supplied with the same random seed and configuration.
- Every reverse goal-seek recommendation identifies its assumptions and constraints.
- No strictly dominated alternative is incorrectly identified as non-dominated under the configured criteria.

# 3. Target users and user roles

## 3.1 Target audience

The product will support both general consumers and professional users.

**Primary audience: General consumers**

- Students comparing colleges or career opportunities.
- Professionals comparing job offers.
- Consumers purchasing expensive products.
- Individuals evaluating housing or relocation options.

**Secondary audience: Professionals**

- Business teams evaluating vendors.
- Software teams comparing technology solutions.
- Procurement teams evaluating suppliers.
- Managers comparing business alternatives.

The application must remain domain-independent. It should not have hardcoded assumptions about jobs, laptops, apartments, or any other specific decision category.

## 3.2 User roles

| **Role**                                  | **Permissions**                                                                                                      |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Guest                                     | Can access public landing pages and registration/login.                                                              |
| Registered user                           | Can create, edit, view, delete, and manage personal decisions.                                                       |
| Shared viewer (future)                    | Can view a decision shared by its owner.                                                                             |
| Collaborator (future)                     | Can participate in shared decision editing.                                                                          |
| Administrator (optional operational role) | Can manage application-level operational concerns, without automatically gaining access to private decision content. |

## 3.3 Authentication

The initial release will use account-based authentication.

Requirements:

- User registration.
- User login and logout.
- Secure password storage.
- JWT-based authentication.
- Protected application routes.
- Ownership-based authorization.
- Password reset capability.
- Short-lived access tokens, refresh tokens with rotation and revocation, and server-side authorization on every protected resource (see the lifecycle below).

**Privacy rule:** All decisions are private by default. A registered user must never be able to access another user's decisions by manipulating IDs or API requests.

**Authentication lifecycle**

- **Password hashing.** Passwords are hashed with Argon2id or BCrypt, using an individually salted, adaptive work factor. Passwords are at least 12 characters, allow at least 64 and have no character-composition rules.
- **Access tokens.** JWT access tokens expire after 15 minutes. They are held in memory by the frontend and never in localStorage or sessionStorage.
- **Refresh tokens.** Refresh tokens are opaque, random and stored only as hashes. The default lifetime is 7 days (proposed). Every refresh issues a new refresh token and revokes the previous one (rotation). If a revoked token is presented again, the whole token family is revoked and the user must sign in again.
- **Refresh token storage.** The refresh token is delivered in an HttpOnly, Secure, SameSite cookie scoped to the authentication endpoints. Cookie-based refresh and logout endpoints must be protected against CSRF.
- **Logout and revocation.** Logout revokes the current refresh token. A successful password reset revokes all of the user's refresh tokens. An access token already issued stays valid until it expires.
- **Password reset.** Reset tokens are cryptographically random, single-use, stored only as hashes, and expire after 15 minutes. Requests are rate limited and never reveal whether an email is registered.
- **Registration.** Email verification is not required in MVP 1. A new account is usable immediately. Email verification is a future enhancement (to be confirmed by the product owner). Login attempts are rate limited.
- **Authorization.** The backend verifies authentication and decision ownership on every protected request. The frontend is never the authority for resource ownership: hidden or disabled controls do not count as authorization.

# 4. Core product concepts and terminology

The following terminology must remain consistent throughout the application and implementation.

| **Term**               | **Definition**                                                                                             |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| Decision               | A complete comparison problem created by a user.                                                           |
| Option                 | An alternative being evaluated.                                                                            |
| Criterion              | A factor used to compare alternatives.                                                                     |
| Raw value              | The original value entered for an option against a criterion.                                              |
| Normalized score       | A comparable score between 0 and 100.                                                                      |
| Weight                 | The importance assigned to a criterion.                                                                    |
| Dealbreaker            | A mandatory condition an option must satisfy.                                                              |
| Scenario               | A saved configuration of a decision.                                                                       |
| Sensitivity analysis   | Evaluation of how rankings change when weights change.                                                     |
| Tipping point          | A weight or value at which the winning alternative changes.                                                |
| Monte Carlo simulation | Repeated evaluation using randomly sampled uncertain inputs.                                               |
| Win probability        | Percentage of simulations in which an option achieves the highest eligible score.                          |
| Pareto dominance       | A condition where one alternative is at least as good on all criteria and strictly better on at least one. |
| Counterfactual         | A hypothetical modification that could change the outcome.                                                 |

5\. Functional requirements

# 5.1 Decision management

**MVP 1**

The user must be able to create and manage independent decision projects.

## FR-001: Create decision

Users must be able to create a decision with:

- Decision title.
- Description.
- Optional category.
- Creation timestamp.
- Last-modified timestamp.

Example:

Title: Which job offer should I accept?  
Category: Career  
Description: Compare three offers based on salary,  
work-life balance, location and learning opportunities.

## FR-002: Manage decisions

Users must be able to:

- View all their decisions.
- Open an existing decision.
- Edit decision details.
- Delete a decision after confirmation.
- Search and filter their decisions.
- Sort decisions by creation date and last-modified date.

## FR-003: Decision templates

The application should provide optional predefined templates:

- Job Offer Comparison.
- Laptop Comparison.
- Apartment Comparison.
- College Selection.
- Software Vendor Evaluation.

Templates should prepopulate relevant criteria and example scoring configurations.

Users must be able to modify everything in a template.

Templates are starting configurations, not fixed workflows.

## FR-004: Decision lifecycle

A decision can be in one of the following states:

- Draft.
- Active.
- Archived.

Archiving must not delete the decision or its saved scenarios.

# 5.2 Option management

**MVP 1**

An option represents one alternative in a decision.

## FR-005: Add options

Users must be able to:

- Add multiple options.
- Specify an option name.
- Add an optional description.
- Edit option details.
- Delete options.
- Reorder options.

Example:

| **Option ID** | **Option name** |
| ------------- | --------------- |
| O1            | Company A       |
| O2            | Company B       |
| O3            | Company C       |

The initial product should support a minimum of two options.

A recommended MVP limit is 10 options per decision to keep the comparison interface manageable.

## FR-006: Option evaluation

Every option must be evaluated against every active criterion.

If a criterion has no value for an option, the application must identify the missing input rather than silently assigning zero.

Missing values must not be confused with a genuine score of zero.

The user must complete required inputs or explicitly configure a supported missing-data policy before final analysis.

# 5.3 Criteria management

**MVP 1**

## FR-007: Create criteria

Users must be able to create custom criteria.

Each criterion must contain:

- Criterion name.
- Optional description.
- Category.
- Measurement type.
- Optimization direction.
- Scoring method.
- Importance weight.
- Optional unit.
- Optional scoring boundaries.

Examples:

| **Criterion** | **Unit** | **Direction**    |
| ------------- | -------- | ---------------- |
| Salary        | ₹/year   | Higher is better |
| Rent          | ₹/month  | Lower is better  |
| Battery life  | Hours    | Higher is better |
| Commute       | Minutes  | Lower is better  |
| Reliability   | Score    | Higher is better |

## FR-008: Criterion types

The application should support:

12. Quantitative criteria: numbers, currency, percentages, durations, and similar measurable values.
13. Qualitative criteria: subjective ratings or manually assigned scores.

Examples of qualitative criteria:

- Company culture.
- Ease of use.
- Learning opportunities.
- Brand reputation.

Qualitative values can be entered directly as normalized scores between 0 and 100.

## FR-009: Criterion categories

Users should be able to group criteria into categories such as:

- Financial.
- Performance.
- Convenience.
- Reliability.
- Personal preference.

Categories are organizational and must not independently affect scoring.

## FR-010: Criterion management

Users must be able to:

- Add criteria.
- Edit criteria.
- Delete criteria.
- Reorder criteria.
- Change scoring direction.
- Change scoring method.
- Adjust importance weights.

Changing a criterion configuration must trigger recalculation of dependent results.

# 5.4 Scoring and normalization engine

**Core engine · MVP 1**

This is one of the most important application components.

The system must support three scoring approaches.

## FR-011: Automatic normalization

The application converts raw numerical values into normalized scores between 0 and 100.

For min-max normalization:

**Higher is better:**

Sᵢ = (xᵢ − L) / (U − L) × 100

**Lower is better:**

Sᵢ = (U − xᵢ) / (U − L) × 100

Where:

- xᵢ is the option's raw value.
- L is the lower bound defined in FR-014A.
- U is the upper bound defined in FR-014A.

Example:

| **Option** | **Price** | **Normalized cost score** |
| ---------- | --------- | ------------------------- |
| A          | ₹50,000   | 100                       |
| B          | ₹60,000   | 50                        |
| C          | ₹70,000   | 0                         |

For lower-is-better criteria, the cheapest alternative receives the highest score.

**Important edge case:** When all options have identical values for a criterion, the system must assign the same neutral score to all options for that criterion. The recommended default is 100, since all options perform equally well relative to one another. This criterion contributes no differentiation to the ranking.

## FR-012: Manual scoring

Users can directly assign a score between 0 and 100.

Example:

| **Option** | **Performance score** |
| ---------- | --------------------- |
| A          | 85                    |
| B          | 92                    |
| C          | 70                    |

Manual scores must be validated to prevent values outside the supported range.

## FR-013: Custom scoring rules

Users should be able to configure scoring boundaries.

Example:

For battery life:

- 5 hours or less = 0.
- 10 hours or more = 100.
- Values between them are proportionally scored.

The application should support configurable linear scoring and a threshold-based scoring method.

The user must explicitly define whether intermediate values are linearly interpolated or assigned according to thresholds.

## FR-014: Weighted scoring

The default decision model will use a weighted additive scoring method.

TotalScore(Oᵢ) = Σⱼ (wⱼ / 100) × Sᵢⱼ

Where:

- Oᵢ represents an option.
- wⱼ represents the normalized importance weight of criterion j.
- Sᵢⱼ represents the normalized score of option i for criterion j.

All criterion weights must sum to 100%.

Example:

| **Criterion**     | **Weight** |
| ----------------- | ---------- |
| Salary            | 40%        |
| Work-life balance | 35%        |
| Location          | 25%        |
| Total             | 100%       |

The system must normalize weights when appropriate and clearly show the effective weights used in the calculation.

## FR-014A: Shared criterion bounds and point values

Every analysis (ranking, sensitivity, Pareto, Monte Carlo and goal-seek) must use the same lower bound L and upper bound U for a min-max criterion.

- Where the user sets fixed bounds, use them. A value outside the bounds scores 0 or 100 as appropriate, and the application must show a warning.
- Otherwise, L is the lowest and U the highest endpoint across all options, including disqualified ones. An exact value counts as both endpoints; an uncertain value contributes its minimum and maximum.
- If U equals L, every option receives a score of 100 for that criterion.

Outside Monte Carlo, an uncertain value is represented by a single point value: the most likely value for a triangular distribution and the midpoint for a uniform distribution. Dealbreakers are evaluated on the same point value.

**Representative point values and invalidation rules**

Ordinary analysis uses the representative point value. Changing an uncertain input affects results as follows:

- **Ordinary results.** Ranking, score breakdown, sensitivity, Pareto and goal-seek results use the point value only. They are recalculated only when a point value or another scoring input changes: a raw value, manual score, weight, scoring rule, option, dealbreaker or fixed bound.
- **Derived bounds.** If the range endpoints move a derived normalisation bound (L or U) under FR-014A, scores for every option on that criterion change. All ordinary results that depend on that criterion must then be recalculated, even when the point value is unchanged.
- **Uncertainty boundaries and parameters.** Changing the minimum, maximum or distribution parameters of an uncertain value, or switching its distribution type, does not by itself change ordinary rankings. It does invalidate every Monte Carlo result that depends on that value.
- **Stale simulations.** Invalidated simulation runs are marked as stale, shown with a clear indicator and kept as historical records. They are never recalculated or silently deleted. The user must start a new run to obtain current results.

Example: moving a range from 10–20 to 5–25 while keeping the midpoint at 15 leaves the point value unchanged. Ordinary rankings stay the same unless the new endpoints move a derived bound, but any existing simulation that used the old range becomes stale.

This rule applies to min-max normalisation. Manual scoring and custom scoring rules keep their own configured rules.

## FR-015: Real-time recalculation

Whenever the user modifies:

- A criterion score.
- A raw value.
- A criterion weight.
- A scoring rule.
- An option.
- A dealbreaker.

The application must update all dependent analysis results.

The UI should avoid unnecessary full-page reloads.

Ordinary recalculation is synchronous (see section 7.1). Which changes require recalculation, and which only invalidate simulations, is defined in FR-014A.

# 5.5 Dealbreaker management

**MVP 1**

## FR-016: Define dealbreakers

Users must be able to define mandatory conditions.

Two types must be supported.

**Threshold-based dealbreakers**

Example:

Maximum monthly rent: ₹30,000  
Minimum battery life: 8 hours  
Minimum salary: ₹12 LPA

**Condition-based dealbreakers**

Example:

Must support remote work.  
Must include a particular software feature.  
Must have an EV charging facility.

For qualitative conditions, users must explicitly indicate whether an option satisfies the requirement.

## FR-017: Dealbreaker actions

Each dealbreaker must have one of two enforcement modes:

14. Strict disqualification.
15. Warning only.

If an option violates a strict dealbreaker:

- Mark it as ineligible.
- Exclude it from the primary winner calculation.
- Display which condition it violated.
- Retain its data for comparison and diagnostics.

Warning-only violations must not automatically disqualify an option.

## FR-018: Constraint transparency

The application must explain why an option is disqualified.

It must not silently remove an option from the comparison.

If every option violates strict conditions, the system must display that no eligible winner exists.

# 5.6 Interactive sensitivity analysis

**Flagship feature · MVP 2**

## FR-019: Weight adjustment sliders

Users must be able to adjust criterion weights using interactive sliders.

The application must display:

- Current weight.
- Updated weight.
- Current ranking.
- Updated ranking.
- Score differences.

The sum of weights must remain 100%.

When one weight changes, the other weights should be proportionally redistributed by default, preserving their relative proportions.

If all other weights are zero, the remaining weight (100 minus the adjusted weight) is split equally among the other criteria. With only one criterion, its weight stays at 100%.

## FR-020: Tipping-point detection

The application must calculate how much a criterion's weight needs to change before the current winner changes.

Example:

Current winner: Option A  
<br/>Current reliability weight: 20%  
<br/>Tipping point: 34%  
<br/>At approximately 34%, Option B overtakes Option A.

The system must calculate the relevant tipping point rather than estimate it using arbitrary slider increments.

The implementation should support:

- Weight increases.
- Weight decreases.
- Multiple possible ranking transitions.
- Identification of scenarios where no winner change is possible within valid weight bounds.

For the default proportional redistribution model, the system should calculate score crossings analytically where possible.

For two options, if criterion k changes to weight t, and the remaining weights are redistributed proportionally, the score difference is linear in t. This allows exact calculation of the crossing point, subject to the valid weight range and dealbreaker eligibility.

For multiple options, the system must identify the earliest point at which the current winner is overtaken by any competitor.

## FR-021: Sensitivity visualization

The results page must visually display:

- Current winner.
- Weight stability interval.
- Tipping points.
- Competitors that become winners.
- The criterion responsible for each transition.

A user should be able to understand how robust their current choice is without interpreting raw mathematical output.

# 5.7 Uncertainty ranges and Monte Carlo simulation

**Major differentiator · MVP 3**

## FR-022: Support uncertain values

Users must be able to specify ranges instead of exact values for criteria.

Examples:

| **Criterion** | **Option A** | **Option B** |
| ------------- | ------------ | ------------ |
| Annual bonus  | ₹1L–₹3L      | ₹0.5L–₹2L    |
| Commute       | 25–45 min    | 15–25 min    |
| Battery life  | 8–10 hrs     | 9–12 hrs     |

Uncertainty must be configurable independently for each option-criterion combination.

The application must support both:

**1\. Uniform distribution**

Every value between the minimum and maximum is equally likely.

X ~ U(a, b)

**2\. Triangular distribution**

Users specify:

- Minimum value.
- Most likely value.
- Maximum value.

X ~ Triangular(a, m, b)

Where m represents the most likely value.

For example:

Annual bonus:  
Minimum: ₹1,00,000  
Most likely: ₹2,00,000  
Maximum: ₹3,00,000  
Distribution: Triangular

## FR-023: Distribution validation

The system must enforce:

- Minimum cannot exceed maximum.
- Triangular mode must lie between minimum and maximum.
- Uniform distribution must have valid boundaries.
- Values must be compatible with the criterion's measurement type.
- Currency and unit conversions must be consistent.

The user must be able to switch between exact values and uncertain ranges.

## FR-024: Monte Carlo simulation

The application must simulate possible outcomes by repeatedly sampling uncertain values and recalculating rankings.

Proposed MVP 3 default:

- 10,000 simulation iterations.
- Configurable iteration count.
- Reproducible random seed.
- Progress indication for longer simulations.
- Clear indication of simulation completion or failure.

For each simulation:

16. Sample uncertain criterion values according to their configured distributions.
17. Convert sampled values into normalized scores.
18. Evaluate dealbreakers.
19. Calculate weighted scores.
20. Identify the winning eligible option.
21. Record the winner and relevant scores.

The application must aggregate the results across all iterations.

Normalisation bounds follow FR-014A. They are calculated once when the run starts and stay fixed for every iteration; sampled values must never trigger a recalculation. A future unbounded distribution may be used only once it is explicitly truncated or given finite bounds.

The bounds, distribution parameters, scoring configuration, weights, dealbreakers, random seed, iteration count and algorithm version are stored with the run. A changed configuration requires a new run; completed runs are never recalculated.

A simulation always belongs to a scenario. When the user selects Run, the application first saves an automatic snapshot of the current configuration and runs the simulation against it. Automatic snapshots are hidden from the scenario list by default.

## FR-025: Win probability

The win probability for an option is:

P(Oᵢ wins) = (simulations won by Oᵢ / total simulations) × 100

Example:

| **Option** | **Win probability** |
| ---------- | ------------------- |
| A          | 68%                 |
| B          | 27%                 |
| C          | 5%                  |

An iteration has a single winner only when one eligible option scores more than every other by over the tolerance epsilon (1e-9). If two or more options are within epsilon of the top score, the iteration is counted as a tie and not as a win for any of them.

Win percentages, the tie percentage and the no-eligible-winner percentage must together total 100%. Ties are also reported by the set of options involved. Ordinary ranking uses the same epsilon to display ties.

If some simulations have no eligible options, those must be reported separately rather than silently excluded from the denominator.

The application should display:

- Win probability.
- Average weighted score.
- Score distribution.
- Frequency of dealbreaker violations.
- Number of simulations with no eligible winner.
- Number of tied simulations.

## FR-026: Monte Carlo visualization

The results interface should include:

- Win probability comparison.
- Score distribution charts.
- A comparison of score variability.
- Simulation configuration.
- Explanation of what the probabilities mean.

The application must communicate that a 68% win probability is not a 68% real-world probability of making the correct decision.

It is conditional on the entered values, scoring model, distributions, and weights.

## FR-027: Uncertainty sources

The architecture must distinguish two kinds of uncertainty:

22. **Performance uncertainty:** The actual performance of an option may vary.
23. **Preference uncertainty:** The importance assigned to criteria may itself be uncertain.

MVP 3 will support performance uncertainty through the configured distributions.

Preference uncertainty should be represented as a separate extension point, allowing future simulation of varying weights without redesigning the scoring engine.

This distinction is important because uncertain performance and uncertain user preferences are mathematically different.

## FR-028: Reproducibility

Each completed simulation must retain enough configuration to reproduce the results.

Store:

- Simulation seed.
- Number of iterations.
- Distribution parameters.
- Scoring configuration.
- Weight configuration.
- Dealbreaker configuration.
- Algorithm version.

The application must distinguish between results generated from different configurations.

# 5.8 Reverse Goal-Seek: How an alternative can win

**Signature differentiator · MVP 3**

## FR-029: Reverse goal-seek functionality

The application must allow users to select a currently losing alternative and ask:

**"What is the smallest change required for this option to become the winner?"**

The system must analyze changes to:

- Individual performance values.
- Individual normalized scores.
- Criterion importance weights.

The selected losing option must become the winner, not merely tie with the current winner.

## FR-030: Performance-based goal-seek

### Recalculation for each candidate

For every candidate raw-value change, the engine must apply FR-014A again. Where bounds are derived from the options, a change to an extreme value moves L or U, so every option's score on that criterion, its weighted total and its eligibility must be recalculated. Where the user has set fixed bounds, only the target option's score changes. For an uncertain value, the candidate moves the point value and shifts the whole range by the same amount.

### Search step and bounds

Every quantitative criterion has a goal-seek step size in its native unit, with a minimum and maximum search limit. The system supplies defaults based on the measurement type, and the user may override them per criterion or per request. The step must be positive and compatible with the unit. Search limits are separate from the scoring bounds in FR-014A.

**Proposed defaults**

| **Measurement type** | **Default step**                                                 | **Default search limits**                                                                                                               |
| -------------------- | ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Manual 0–100 score   | 0.01                                                             | 0 and 100                                                                                                                               |
| Currency             | One unit of the smallest displayed denomination (for example ₹1) | Current value to zero for cost criteria; for benefit criteria, up to the current value plus the observed range                          |
| Duration             | One unit of the criterion's unit (for example 1 minute)          | Zero up to the current value plus the observed range                                                                                    |
| Percentage           | 0.1 percentage points                                            | 0 and 100                                                                                                                               |
| Count                | 1                                                                | Zero up to the current value plus the observed range                                                                                    |
| Other quantity       | One unit at the criterion's display precision                    | The fixed scoring bounds if set; otherwise the observed range extended by 50% at each end, never below zero for non-negative quantities |

**Validation**

- The step must be positive, compatible with the unit, and consistent with the criterion's display precision.
- The minimum search limit must be below the maximum, and the current value must lie within the limits.
- The search direction must be compatible with the criterion's optimization direction: for a benefit criterion the search increases the target option's value, and for a cost criterion it decreases it. A direction that cannot improve the target option is rejected. For custom scoring rules, the direction is validated against the rule's declared monotonicity where one is defined.
- The number of candidates (range divided by step) must not exceed a configured cap (default 100,000, proposed). A request that exceeds it is rejected with a message asking for a larger step or narrower limits.
- The result reports whether the defaults or user overrides were used.

The search must evaluate candidate values in the allowed direction, advancing by the configured step size, and return the first candidate at which the target option is the highest-scoring eligible alternative and strictly exceeds the current winner. The reported result is the smallest winning change at the configured step resolution; it is not a claim of the exact continuous mathematical minimum.

A strict win means the target score exceeds every other eligible score by more than epsilon (1e-9). Epsilon is an internal tolerance and is distinct from the step size. If no candidate within the search limits produces a strict win, return a no-feasible-solution result.

The result must report the configured step size, searched bounds, number of candidates evaluated, full recalculated score impact, and any normalisation-bound changes. All proposed changes remain hypothetical and must not modify the saved decision.

Example:

Current winner: Option A  
Selected alternative: Option B  
<br/>Current reliability score:  
Option A = 85  
Option B = 70  
<br/>Required change:  
Option B reliability score must increase  
to the minimum value that makes B win.

The application must calculate the required change based on the current weighted scoring model.

For quantitative criteria, it should also convert the required normalized score into a corresponding raw value wherever the scoring function is invertible.

Example:

Current price: ₹60,000  
Required price: ₹52,000

This is particularly useful for identifying negotiation opportunities.

## FR-031: Preference-based goal-seek

The system must calculate the smallest feasible weight change that makes the selected alternative win.

Example:

Current performance weight: 20%  
Required performance weight: 35%  
<br/>Option B becomes the winner.

The application must use the same weight redistribution policy as the standard sensitivity analysis unless the user explicitly selects a different supported scenario.

Weight goal-seek searches in steps of 0.01 percentage points, in both directions, and returns the smallest change that produces a strict win.

## FR-032: Combined goal-seek

The product vision includes identifying combinations of changes.

Example:

Reduce price by ₹3,000.  
Improve reliability by 5 points.  
Increase performance importance by 3 percentage points.

The system should eventually find the smallest combination of changes that makes the selected alternative win.

**Phased implementation decision:**

| **Phase** | **Scope**                                    |
| --------- | -------------------------------------------- |
| MVP 3     | Single-variable performance changes          |
| MVP 3     | Single-variable weight changes               |
| Future    | Combined performance changes                 |
| Future    | Combined weight and performance changes      |
| Future    | Multiple competing counterfactual strategies |

The first release should not attempt a full generalized optimization solver.

## FR-033: Optimization objective

For the initial implementation, the objective is to minimize the magnitude of the selected variable's change while satisfying the winning condition.

The application must define the optimization direction:

- Increase a higher-is-better performance value.
- Decrease a lower-is-better performance value.
- Increase or decrease a normalized score within 0–100.
- Adjust weights within the valid weight constraints.

The selected alternative must satisfy all strict dealbreakers after the proposed change.

## FR-034: Goal-seek result presentation

Each recommendation must include:

- Current value.
- Required value.
- Absolute change.
- Percentage change where meaningful.
- Current score.
- Predicted score after the change.
- Resulting winner.
- Constraints or assumptions.
- Whether the change is mathematically feasible.

If no feasible change exists within the configured bounds, the application must say so.

## FR-035: Goal-seek explanations

The application should translate optimization results into practical language.

Example:

"Option B currently loses because its reliability score is 15 points lower than Option A. Improving reliability to 82 would make Option B the leading alternative, assuming all other inputs remain unchanged."

The application must clearly distinguish hypothetical recommendations from actual changes to the decision.

Goal-seek must never silently modify the original decision.

# 5.9 Pareto dominance and Pareto frontier

**MVP 2**

## FR-036: Identify dominated alternatives

The application must detect alternatives that are objectively inferior across all configured criteria.

For normalized scores, option A dominates option B if:

S(A, j) ≥ S(B, j)

for every criterion j, and:

S(A, k) > S(B, k)

for at least one criterion k.

This assumes that higher normalized scores always represent better performance, regardless of the original measurement direction.

## FR-037: Pareto classification

Every eligible alternative must be classified as:

- Dominated.
- Non-dominated.

The set of all non-dominated alternatives constitutes the Pareto frontier.

The calculation must be independent of criterion importance weights.

## FR-038: Pareto explanations

Example:

Option C is dominated by Option A.  
<br/>Option A performs better on:  
\- Cost  
\- Reliability  
\- Performance  
<br/>There is no criterion in which Option C  
outperforms Option A.

For non-dominated alternatives, the application should identify the trade-offs that prevent one option from dominating another.

Example:

"Option B is cheaper, while Option A provides better reliability and performance."

## FR-039: Interaction with dealbreakers

The Pareto analysis must distinguish between:

- Eligible alternatives.
- Strictly disqualified alternatives.

The primary Pareto frontier should contain eligible alternatives only.

Disqualified alternatives may be displayed separately for diagnostic purposes.

## FR-039A: Incomplete criterion data

Pareto analysis must not run on incomplete criterion data unless an explicitly supported missing-data policy has been selected. This prevents an option from being declared dominated on the basis of missing information.

- Completeness check: every eligible alternative must have a value for every active criterion (FR-006). A missing value is distinct from a zero score.
- If any value is missing, no dominated or non-dominated classification is produced. The application shows an incomplete-analysis status that lists each missing option and criterion pair, with a direct way to fill it in.
- MVP 2 supports no missing-data policy, so incomplete data always blocks the analysis. A policy added later must be selected explicitly by the user, shown on the results and recorded with the analysis. The default is never to impute silently.
- The Pareto API returns an incomplete-analysis response that identifies the missing values rather than a partial result.

## FR-040: Pareto visualization

The UI should include:

- Dominance indicators.
- Pareto frontier visualization where appropriate.
- A dominance relationship view.
- Plain-English explanations.

For higher-dimensional decisions, where a simple two-dimensional frontier chart is insufficient, the application should provide a table or dominance matrix.

# 5.10 Explainable decision summaries

**MVP 1 (basic explanations) · MVP 2 (full summaries)**

## FR-041: Automatic decision summary

The application must generate a plain-English summary after calculating rankings.

The summary should include:

24. Current winner.
25. Winning score.
26. Main reasons for winning.
27. Largest advantages over competitors.
28. Largest disadvantages or sacrifices.
29. Important dealbreaker warnings.
30. Sensitivity observations.
31. Pareto findings.
32. Uncertainty observations when simulation results exist.

## FR-042: Hybrid explanation architecture

The product will use a hybrid explanation system.

**Layer 1: Deterministic explanation engine**

This engine calculates factual insights using explicit rules.

Examples:

- Largest score contribution.
- Largest criterion-level advantage.
- Difference in overall scores.
- Weight tipping points.
- Dominated alternatives.
- Win probabilities.

These calculations must not depend on an LLM.

**Layer 2: Optional LLM-generated narrative**

An LLM can transform verified insights into more natural language.

It must receive structured analysis results rather than raw user input as its only source of truth.

The LLM must not:

- Change scores.
- Invent reasons for a ranking.
- Modify calculated probabilities.
- Create unsupported claims.
- Override dealbreaker results.

The deterministic explanation must remain available if the LLM is unavailable.

LLM integration is a future enhancement, not a dependency for the MVP.

## FR-043: Explanation traceability

Every numerical claim in a summary must be traceable to the underlying calculation.

For example:

"Option A wins primarily because of reliability."

The user should be able to open the detailed breakdown and see the actual reliability scores, weight, and contribution to the final result.

# 5.11 Scenario and snapshot management

**MVP 2**

## FR-044: Save scenario

Users must be able to save multiple configurations of the same decision.

Example:

- Best Overall.
- Strict Budget.
- Performance First.
- Work-Life Balance Priority.

A scenario must contain a complete snapshot of the decision state.

This includes:

- Decision configuration.
- Options and their values.
- Criteria.
- Scoring methods.
- Criterion weights.
- Dealbreaker configurations.
- Uncertainty distributions.
- Relevant simulation settings.
- Analysis results or enough versioned configuration to reproduce them.

## FR-045: Scenario independence

Saving a scenario must not modify another saved scenario.

Users should be able to explore changes without accidentally overwriting their original configuration.

## FR-046: Restore scenario

Users must be able to restore a saved scenario into the decision workspace.

Restoring a scenario loads its saved configuration into the current working state of the decision. It must behave as follows:

- The restored configuration becomes the current working state. It is not written to the underlying decision until the user explicitly saves it.
- The original saved scenario is never modified by a restore, or by edits made afterwards to the working state.
- No other historical scenario is modified.
- If the working state has unsaved changes, the application must show a confirmation that states clearly that restoring will replace them. The confirmation should offer to save the current working state as a new scenario first.
- Restoring a scenario must not delete or alter existing simulation runs. Runs remain attached to the scenario they were started from.
- The restored state must show which scenario it came from, so the user can tell it apart from the saved decision.

## FR-047: Side-by-side scenario comparison

Users must be able to select two or more saved scenarios and compare:

- Criterion weights.
- Option scores.
- Overall rankings.
- Dealbreaker outcomes.
- Win probabilities, when simulations exist.
- Sensitivity results.
- Pareto classifications.

## FR-048: Scenario differences

The application should highlight changes between scenarios.

Example:

Best Overall vs Strict Budget  
<br/>Changes:  
\- Cost importance: 20% → 40%  
\- Performance importance: 35% → 20%  
\- Option A rank: 1 → 2  
\- Option B rank: 2 → 1  
<br/>Reason:  
Option B performs better under the increased  
importance assigned to cost.

## FR-049: Snapshot integrity

A saved scenario must preserve the configuration under which it was created.

Editing the original decision must not silently rewrite historical snapshots.

The application should retain the calculation algorithm version associated with a snapshot.

# 5.12 Dashboard and results interface

**MVP 1–3 (sections arrive with their features)**

The results page should be the central workspace for evaluating decisions.

It should contain the following sections.

| **Section**          | **Purpose**                                    |
| -------------------- | ---------------------------------------------- |
| Overall ranking      | Show ranked alternatives and aggregate scores. |
| Score breakdown      | Show criterion-level contributions.            |
| Weight controls      | Allow interactive priority adjustments.        |
| Sensitivity analysis | Show tipping points and stability.             |
| Monte Carlo analysis | Show uncertainty and win probabilities.        |
| Reverse goal-seek    | Explore what would make another option win.    |
| Pareto analysis      | Identify dominated alternatives.               |
| Decision summary     | Explain the results in plain language.         |
| Scenario manager     | Save and compare configurations.               |

These sections may use tabs or collapsible panels to avoid overwhelming the user.

The application should not display every advanced analysis simultaneously by default.

6\. Mathematical and business rules

This section establishes the rules that the engineering team must follow.

# 6.1 Score calculation

The default calculation is a weighted sum of normalized criterion scores.

Score(Oᵢ) = Σⱼ (wⱼ / 100) × Sᵢⱼ

The score must remain between 0 and 100 when weights sum to 100 and normalized scores are within the same range.

# 6.2 Ranking

Eligible options are ranked in descending order of total weighted score.

A higher score represents a better alternative.

Tied scores must be displayed as ties rather than arbitrarily assigning different ranks.

# 6.3 Weight validation

Σⱼ wⱼ = 100

The application must not silently accept invalid weight configurations.

The UI should show the remaining weight budget when the user edits individual weights.

# 6.4 Dealbreaker precedence

Strict dealbreakers are evaluated before determining the winner.

A disqualified option must not win even if it has the highest weighted score.

# 6.5 Sensitivity calculations

Sensitivity calculations must respect:

- Valid weight boundaries.
- Total weight constraints.
- Current criterion configuration.
- Dealbreaker eligibility.
- The configured weight redistribution policy.

# 6.6 Monte Carlo calculation

Each iteration must apply the same scoring, bounds (FR-014A) and constraint rules used in normal ranking.

The system must not use a different scoring formula for simulations.

# 6.7 Pareto calculations

Pareto dominance must use normalized criterion scores, not aggregate weighted scores.

This ensures that changing weights does not change whether one option objectively dominates another.

# 6.8 Goal-seek calculations

Each goal-seek candidate must apply FR-014A and then recalculate all weighted totals and dealbreaker eligibility.

Goal-seek must use the configured step size and search limits, and return the first strictly winning candidate at that resolution. It does not claim an exact continuous minimum. The result reports the step size, search limits, number of candidates evaluated, score impact and any change in L or U.

The application must distinguish:

- A tie with the current winner.
- Strictly overtaking the current winner.
- Becoming the highest-scoring eligible alternative.

The default winning condition is strictly exceeding the current winner's score.

Where the scoring function creates discrete values or plateaus, the system must report that limitation rather than inventing a precise continuous tipping point.

# 6.9 Calculation precision

Internally, the application should use sufficient decimal precision for scoring and analysis.

Displayed values can be rounded for readability.

Rounding must not change the actual ranking or feasibility result.

7\. Non-functional requirements

# 7.1 Performance

| **ID** | **Requirement**                                                                                                                                                |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| NFR-01 | Normal score recalculation should feel instantaneous for ordinary decisions.                                                                                   |
| NFR-02 | Weight slider changes should not require a full page reload.                                                                                                   |
| NFR-03 | Standard API requests should generally complete within 500 ms under normal test conditions.                                                                    |
| NFR-04 | A 10,000-iteration Monte Carlo simulation should target completion within 3 seconds for a typical decision on the target deployment environment.               |
| NFR-05 | Long-running simulations must not block unrelated API requests.                                                                                                |
| NFR-06 | Monte Carlo simulation must run as an asynchronous job. Other expensive analysis may adopt the same job pattern if profiling shows that it cannot meet NFR-03. |

The performance figures are engineering targets, not universal guarantees.

**Execution and communication model**

- **Ordinary analysis.** Scoring, ranking, weight-slider updates, sensitivity and Pareto analysis use synchronous REST requests. The frontend should debounce slider input and discard responses that arrive out of order.
- **Monte Carlo.** Starting a simulation returns immediately with the run ID and an initial status. The simulation runs as a background job inside the modular monolith, on a bounded executor with a per-user limit on concurrent runs (default 2, proposed).
- **Job status.** Run states are QUEUED, RUNNING, COMPLETED and FAILED. The status response includes the iterations completed, the total iterations, any error message and, when complete, the results.
- **Polling.** The frontend polls the status endpoint about once per second while a run is active, with a modest back-off for long runs. It shows started, running with progress, completed or failed states.
- **Interruption.** Runs interrupted by a server restart are marked FAILED on startup. Decision data is not affected.
- **Push channels.** WebSockets or Server-Sent Events are not part of the MVP and are considered only if polling proves inadequate. No message broker or separate service is needed.

# 7.2 Security

- Passwords must be hashed using Argon2id or BCrypt.
- JWT authentication must protect private APIs.
- Authorization must verify decision ownership on every protected request. The backend, not the frontend, is the authority for resource ownership.
- Refresh tokens must be rotated on use, stored only as hashes and delivered in HttpOnly, Secure cookies. Access tokens must not be persisted in browser storage.
- User input must be validated on both frontend and backend.
- API endpoints must not expose private decision information.
- Secrets must be managed through environment variables or a secure configuration mechanism.
- CORS must be configured explicitly.
- Sensitive information must not be written into application logs.

# 7.3 Reliability

- Saved scenarios must survive application restarts.
- Failed analysis requests must not corrupt saved decisions.
- Database operations that modify related decision entities must maintain transactional consistency.
- Simulation failures must be reported clearly.
- The application must handle invalid or incomplete decision configurations gracefully.

# 7.4 Maintainability

The application must follow separation of concerns.

The scoring engine, sensitivity engine, simulation engine, goal-seek engine, and Pareto engine must be independently testable.

The frontend must not contain authoritative business calculations.

# 7.5 Scalability

The architecture should support:

- More users.
- More saved decisions.
- Multiple simultaneous simulations.
- Increasing numbers of criteria and options.

The initial release does not need distributed microservices.

A modular monolithic Spring Boot backend is preferred.

# 7.6 Usability and accessibility

- Responsive desktop and mobile layouts.
- Clear error messages.
- Accessible form controls.
- Keyboard-operable interactions.
- Appropriate contrast.
- Clear visualization labels.
- Tooltips for mathematical concepts.
- No unexplained mathematical terminology in the primary user journey.

# 7.7 Auditability and reproducibility

The application must retain the relevant calculation inputs and algorithm version for saved snapshots and completed simulations.

Users must be able to inspect why a particular result was produced.

8\. User journeys

This section describes the complete expected user experience.

# Journey 1: Creating a new decision

**Primary journey**

**Scenario:** A user wants to compare three job offers.

33. **Open dashboard:** User logs in and sees their existing decisions and a Create Decision action.
34. **Create decision:** User enters "Compare Job Offers" and selects Career as the category.
35. **Add options:** User adds Company A, Company B, and Company C.
36. **Define criteria:** User adds Salary, Work-Life Balance, Location, Learning Opportunities, and Brand Reputation.
37. **Configure scoring:** User chooses the scoring method and optimization direction for each criterion.
38. **Assign weights:** User assigns importance to each criterion, ensuring the total equals 100%.
39. **Enter option values:** User fills in the corresponding values for every option.
40. **Configure dealbreakers:** User sets a minimum salary and a remote-work requirement.
41. **View results:** Application calculates scores, rankings, and explanations.

**Expected outcome:** The user obtains a ranked comparison with clear reasoning.

# Journey 2: Exploring sensitivity

**Scenario:** The user is unsure whether work-life balance or salary should matter more.

42. User opens the results dashboard.
43. User adjusts the Work-Life Balance slider.
44. The application proportionally redistributes other weights.
45. Scores and rankings update.
46. The application identifies the point at which another option becomes the winner.
47. The user reviews the sensitivity explanation.

**Expected outcome:** The user understands how dependent their decision is on personal priorities.

# Journey 3: Evaluating uncertainty

**Scenario:** The exact annual bonus and commute duration are unknown.

48. User opens criterion values.
49. User switches the bonus field from an exact number to a range.
50. User chooses a triangular distribution.
51. User configures minimum, most likely, and maximum values.
52. User configures commute as a uniform distribution.
53. User runs a Monte Carlo simulation; the application saves an automatic snapshot of the inputs.
54. Application displays win probabilities and score distributions.

**Expected outcome:** The user understands how uncertain inputs could change the ranking.

# Journey 4: Finding a way for a losing option to win

**Scenario:** Company B has a lower total score, but the user prefers it.

55. User opens Reverse Goal-Seek.
56. User selects Company B.
57. Application identifies available improvement variables.
58. User selects Reliability.
59. Application calculates the minimum improvement needed for Company B to overtake Company A.
60. Application displays the hypothetical result and assumptions.

**Expected outcome:** The user discovers practical ways to improve the losing alternative.

# Journey 5: Understanding Pareto dominance

**Scenario:** The user is comparing five laptops.

61. User opens Pareto Analysis.
62. Application compares alternatives across normalized criteria.
63. Application identifies dominated alternatives.
64. Application displays why one option is inferior across all criteria.
65. User focuses on non-dominated alternatives.

**Expected outcome:** The user avoids spending time evaluating objectively inferior options.

# Journey 6: Saving and comparing scenarios

**Scenario:** The user wants to compare a budget-focused decision against a performance-focused decision.

66. User configures the first scenario.
67. User saves it as "Best Overall".
68. User increases the importance of cost.
69. User saves the second scenario as "Strict Budget".
70. User opens Scenario Comparison.
71. Application displays changes in weights, rankings, and scores.

**Expected outcome:** The user can compare different decision priorities without losing earlier configurations.

9\. UI/UX and page structure

The proposed design direction is a hybrid SaaS dashboard with guided decision creation and a dedicated analytical workspace.

# 9.1 Application navigation

The main application should have the following structure:

**Decision Intelligence**

- Dashboard
- My Decisions
- Create Decision
- Templates
- Settings

**Decision workspace (opened after selecting a decision)**

- Comparison
- Sensitivity
- Uncertainty
- Reverse Goal-Seek
- Pareto Analysis
- Scenarios

# 9.2 Dashboard

The dashboard should display:

- Welcome message.
- Create Decision button.
- Recent decisions.
- Number of active decisions.
- Archived decisions.
- Last-modified timestamps.
- Quick access to templates.

# 9.3 Decision creation wizard

Use a guided multi-step workflow:

| **Step** | **Screen**           |
| -------- | -------------------- |
| 1        | Decision details     |
| 2        | Add options          |
| 3        | Define criteria      |
| 4        | Configure scoring    |
| 5        | Assign weights       |
| 6        | Enter values         |
| 7        | Define dealbreakers  |
| 8        | Review and calculate |

The wizard must allow users to go back and modify previous steps.

# 9.4 Comparison workspace

The comparison page should contain:

- Overall ranking cards.
- Option comparison table.
- Criterion-level score breakdown.
- Weight controls.
- Decision summary.

Users should be able to switch between raw values and normalized scores.

# 9.5 Analytical workspace

Advanced features should have their own sections rather than overcrowding the comparison screen.

**Sensitivity:** Interactive sliders, tipping-point calculations, ranking stability.

**Uncertainty:** Distribution configuration, Monte Carlo simulation, probability charts.

**Reverse Goal-Seek:** Select a losing alternative, choose a variable, view minimum required changes.

**Pareto:** Dominance relationships, frontier, trade-off explanations.

**Scenarios:** Saved snapshots and side-by-side comparison.

# 9.6 Visual design direction

The interface should be:

- Modern and minimal.
- Data-oriented but not overwhelming.
- Responsive.
- Consistent in typography and spacing.
- Focused on clear charts and visual explanations.

Avoid making the application look like a traditional spreadsheet.

The main product experience should emphasize understanding the decision rather than entering large amounts of data.

10\. Edge cases and expected behaviour

These cases must be explicitly handled during implementation and testing.

| **ID** | **Edge case**                                           | **Expected behaviour**                                                |
| ------ | ------------------------------------------------------- | --------------------------------------------------------------------- |
| EC-01  | Only one option exists                                  | Request at least one additional option before comparison.             |
| EC-02  | No criteria exist                                       | Do not calculate rankings.                                            |
| EC-03  | Weights do not sum to 100%                              | Show validation or normalize using an explicitly selected action.     |
| EC-04  | All weights are zero                                    | Block weighted analysis.                                              |
| EC-05  | All options have identical criterion values             | Assign equal scores; do not divide by zero.                           |
| EC-06  | Criterion value is missing                              | Mark analysis incomplete or apply an explicitly configured policy.    |
| EC-07  | Negative numerical values                               | Permit where the measurement and scoring rules allow them.            |
| EC-08  | Strict dealbreaker violation                            | Disqualify the option.                                                |
| EC-09  | Every option is disqualified                            | Display no eligible winner.                                           |
| EC-10  | Two options have identical scores                       | Display a tie.                                                        |
| EC-11  | Weight changes cannot change the winner                 | Explain that no tipping point exists within valid bounds.             |
| EC-12  | Weight redistribution encounters zero remaining weights | Use a documented fallback distribution.                               |
| EC-13  | Monte Carlo inputs are invalid                          | Prevent simulation and explain the invalid parameters.                |
| EC-14  | No eligible winner in some simulation iterations        | Report those iterations separately.                                   |
| EC-15  | Monte Carlo results are tied                            | Use a consistent tie policy and account for ties separately.          |
| EC-16  | Selected goal-seek variable cannot produce a win        | Report that no feasible solution exists.                              |
| EC-17  | Goal-seek would violate a dealbreaker                   | Reject the proposed solution.                                         |
| EC-18  | All options have identical scores on all criteria       | All are non-dominated.                                                |
| EC-19  | A scenario's original decision is edited                | Preserve the original snapshot.                                       |
| EC-20  | User tries to access another user's decision            | Return an authorization error.                                        |
| EC-21  | Simulation is interrupted                               | Preserve existing decision data and report simulation failure.        |
| EC-22  | Criterion is deleted after scenarios exist              | Preserve the historical criterion in existing snapshots.              |
| EC-23  | A new option is added                                   | Recalculate rankings and min-max normalization for affected criteria. |
| EC-24  | Scoring method changes                                  | Invalidate and recompute dependent analysis.                          |

## Additional business rules

72. The application must distinguish between a zero score and missing data.
73. A disqualified option must never be presented as the eligible winner.
74. The Pareto engine must not depend on importance weights.
75. Simulation results must be associated with the exact configuration used to generate them.
76. Scenario snapshots must be immutable historical records.
77. A hypothetical goal-seek modification must never silently update the original decision.
78. All explanations must be consistent with the calculation engine.
79. Changing an input that affects normalization must invalidate dependent analyses.
80. Changing the boundaries or distribution parameters of an uncertain value must invalidate dependent Monte Carlo results without recalculating ordinary results, unless a derived normalisation bound moves.
81. Pareto analysis must not run on incomplete criterion data unless an explicitly supported missing-data policy has been selected (FR-039A).
82. Restoring a scenario must never modify any saved scenario, and must change the underlying decision only when the user explicitly saves it (FR-046).

11\. MVP scope and phased development

This is particularly important.

The project has several interesting mathematical features, but implementing everything at once would increase complexity and make debugging difficult.

Development is split into four phases. Phases 1 to 3 are delivered as three release milestones, MVP 1, MVP 2 and MVP 3. Phase 4 is post-MVP.

# Phase 1 (MVP 1): Functional decision engine

**MVP 1**

**Objective:** Build a complete, usable decision comparison application.

Features:

- Registration and login.
- Dashboard.
- Create, edit, and delete decisions.
- Option management.
- Criteria management.
- Manual scoring.
- Automatic normalization.
- Custom scoring rules.
- Weighted scoring.
- Dealbreakers.
- Ranking and comparison.
- Basic decision explanations.
- PostgreSQL persistence.

**Deliverable:** Users can create a decision, evaluate alternatives, and identify the highest-scoring eligible option.

# Phase 2 (MVP 2): Interactive decision intelligence

**MVP 2**

**Objective:** Introduce interactive exploration and explainability.

Features:

- Weight sliders.
- Real-time score recalculation.
- Tipping-point detection.
- Sensitivity visualizations.
- Pareto dominance.
- Pareto frontier.
- Plain-English deterministic summaries.
- Scenario snapshots.
- Scenario restoration.
- Side-by-side scenario comparison.

**Deliverable:** Users can understand how rankings change and preserve different priority configurations.

# Phase 3 (MVP 3): Uncertainty and optimization

**MVP 3**

**Objective:** Make the platform capable of reasoning about uncertain inputs and counterfactuals.

Features:

- Exact values and uncertainty ranges.
- Uniform distributions.
- Triangular distributions.
- Monte Carlo simulation.
- Win probabilities.
- Score distributions.
- Reproducible simulation results.
- Single-variable performance goal-seek.
- Single-variable weight goal-seek.
- Goal-seek explanations.

**Deliverable:** Users can evaluate uncertain decisions and discover the smallest individual changes required for another option to win.

# Phase 4 (Future): Advanced intelligence

**Future enhancements**

Features:

- Combined-variable goal-seek.
- Combined optimization across weights and performance.
- Preference uncertainty simulation.
- LLM-generated decision summaries.
- Shareable read-only decisions.
- Collaborative decision-making.
- Additional scoring models.
- Advanced reporting and exports.
- Decision history and audit trails.
- More advanced visualization.

**Deliverable:** A more sophisticated decision intelligence platform.

## MVP definition

The MVP is delivered in three releases. Each release must be usable, tested and deployable on its own, and later releases build on earlier ones without changing their behaviour.

| **Release** | **Scope**                                                                                                                            | **Outcome**                                                                                              |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| MVP 1       | Core decision engine, authentication, CRUD, normalisation, weighted scoring, dealbreakers, ranking and basic explanations (Phase 1). | Users can create a decision, evaluate alternatives and identify the highest-scoring eligible option.     |
| MVP 2       | Interactive sensitivity analysis, Pareto analysis, scenarios and snapshots, deterministic explanations (Phase 2).                    | Users can see how rankings change and preserve and compare priority configurations.                      |
| MVP 3       | Uncertainty ranges, Monte Carlo simulation, win probabilities and single-variable reverse goal-seek (Phase 3).                       | Users can evaluate uncertain decisions and find the smallest single change that lets another option win. |
| Future      | Combined optimization, preference uncertainty, LLM-generated explanations and the other Phase 4 items.                               | Outside the initial implementation scope.                                                                |

Release dependencies: Monte Carlo runs belong to scenarios (FR-024), so scenario snapshots in MVP 2 are a prerequisite for MVP 3. Data-model and API contracts for later releases should be designed up front so that later releases do not need breaking schema changes.

Phase 4 should remain outside the initial implementation scope.

Taken together, MVP 1 to MVP 3 form an ambitious MVP. Releasing it in stages ensures that the three major differentiators reach the actual product, while each stage can be validated before the next begins.

12\. Future enhancements

Beyond the initial roadmap, the following enhancements could make the product more powerful.

## 12.1 AI decision assistant

Allow users to ask:

- Why did Option A win?
- What is the biggest weakness of Option B?
- What happens if my budget increases?
- Which criteria are driving my decision?
- Is my decision robust?

The assistant should query verified decision-analysis results rather than calculate independently.

## 12.2 External data integrations

Allow users to import decision information from:

- CSV files.
- Excel spreadsheets.
- External APIs.
- Product comparison sources.

## 12.3 Additional decision models

Support additional MCDA approaches:

- TOPSIS.
- AHP (Analytic Hierarchy Process).
- ELECTRE.
- PROMETHEE.

These should be introduced as alternative scoring models, not mixed into the default weighted-sum calculation.

## 12.4 Collaborative decisions

Allow users to invite others to participate.

Potential functionality:

- Shared decisions.
- Individual weight profiles.
- Group preference aggregation.
- Voting.
- Comments.
- Collaborative scenario comparison.

## 12.5 Group decision intelligence

An especially interesting extension would be allowing multiple users to assign different weights.

For example:

A team evaluating vendors might have:

- Engineering prioritizing reliability.
- Finance prioritizing cost.
- Management prioritizing scalability.

The system could identify where their preferences conflict and find options that perform well across different preference profiles.

## 12.6 Decision reports

Allow users to export:

- PDF decision reports.
- CSV comparisons.
- Scenario comparisons.
- Monte Carlo results.
- Sensitivity analysis reports.

13\. Technical architecture

# 13.1 Architecture recommendation

Use a **modular monolithic architecture** with React as the frontend and Spring Boot as the backend.

Do not start with microservices.

The application has several independent analytical engines, but they belong to one cohesive domain. Keeping them within one Spring Boot application makes development, testing, deployment, and debugging easier.

**High-level system architecture**

React Frontend:

- Dashboard
- Decision Wizard
- Charts
- Sliders
- Scenario Workspace

REST API · JSON · HTTPS

Spring Boot Backend:

- Authentication & Authorization
- Decision Management
- Option & Criteria Management
- Scoring & Normalization
- Dealbreaker Evaluation
- Sensitivity Analysis
- Monte Carlo Simulation
- Reverse Goal-Seek
- Pareto Analysis
- Scenario Management
- Explanation Engine

PostgreSQL:

- Users
- Decisions
- Options
- Criteria
- Scores
- Constraints
- Scenarios
- Simulation Metadata

# 13.2 Frontend technology

| **Technology**     | **Purpose**                    |
| ------------------ | ------------------------------ |
| React              | Component-based frontend       |
| React Router       | Client-side navigation         |
| Axios              | REST API communication         |
| Recharts           | Charts and visualizations      |
| React Hook Form    | Form management                |
| Zod                | Client-side validation         |
| CSS / Tailwind CSS | Styling and responsive layouts |

The frontend should primarily handle:

- Rendering data.
- Form interactions.
- User input validation.
- Slider interactions.
- Chart visualization.
- API communication.
- Displaying calculation results.

The frontend must not be the source of truth for business calculations.

For example, changing a slider can request recalculation from the backend, and the backend returns the authoritative ranking and updated analysis.

For responsiveness, the frontend may maintain temporary slider state and debounce requests, provided the final displayed results are confirmed by the backend.

# 13.3 Backend technology

| **Technology**    | **Purpose**                      |
| ----------------- | -------------------------------- |
| Java              | Primary programming language     |
| Spring Boot       | Application framework            |
| Spring Web        | REST API development             |
| Spring Security   | Authentication and authorization |
| Spring Data JPA   | Database operations              |
| Hibernate         | ORM                              |
| Bean Validation   | Request validation               |
| PostgreSQL Driver | Database connectivity            |
| JWT library       | Token management                 |
| JUnit 5           | Unit testing                     |
| Mockito           | Service-layer testing            |
| Testcontainers    | Database integration testing     |
| Springdoc OpenAPI | API documentation                |

# 13.4 Backend module boundaries

The following package structure is recommended.

com.decisionintelligence  
│  
├── auth  
│ ├── controller  
│ ├── service  
│ ├── dto  
│ └── security  
│  
├── user  
│  
├── decision  
│ ├── controller  
│ ├── service  
│ ├── repository  
│ ├── entity  
│ └── dto  
│  
├── option  
│  
├── criterion  
│  
├── scoring  
│ ├── service  
│ ├── normalization  
│ └── model  
│  
├── dealbreaker  
│  
├── sensitivity  
│  
├── simulation  
│  
├── goalseek  
│  
├── pareto  
│  
├── scenario  
│  
├── explanation  
│  
├── common  
│ ├── exception  
│ ├── validation  
│ └── response  
│  
└── config

This is a suggested logical organization, not a requirement to create a separate Spring Boot application for every module.

## 13.5 Analytical engine separation

Each analytical capability must have a well-defined responsibility.

| **Engine**           | **Responsibility**                                |
| -------------------- | ------------------------------------------------- |
| Normalization Engine | Convert raw values into normalized scores.        |
| Scoring Engine       | Calculate weighted aggregate scores.              |
| Constraint Engine    | Evaluate dealbreakers and eligibility.            |
| Ranking Engine       | Rank eligible alternatives.                       |
| Sensitivity Engine   | Find ranking transitions as weights change.       |
| Simulation Engine    | Run Monte Carlo simulations.                      |
| Goal-Seek Engine     | Find minimum feasible changes.                    |
| Pareto Engine        | Identify dominated alternatives.                  |
| Explanation Engine   | Convert calculated results into factual insights. |

The engines should consume structured input and produce structured output.

They should not directly depend on React, HTTP controllers, or database repositories.

This will allow the mathematical components to be tested independently.

# 13.6 Database recommendation

Use PostgreSQL as the primary persistence layer.

Use Spring Data JPA for standard entity operations.

Use database migrations through Flyway to manage schema changes.

Use relational tables for core entities.

For immutable scenario snapshots, use JSONB where appropriate, alongside relational identifiers and metadata.

This gives us a useful balance between relational integrity and flexible historical configurations.

14\. Proposed database design

This is the recommended initial logical data model. Exact column types, indexes, constraints, and normalization can be finalized during implementation.

# 14.1 Entity relationship overview

USERS ||--o{ DECISIONS : owns  
USERS ||--o{ PASSWORD_RESET_TOKENS : requests  
USERS ||--o{ REFRESH_TOKENS : holds  
DECISIONS ||--o{ OPTIONS : contains  
DECISIONS ||--o{ CRITERIA : defines  
DECISIONS ||--o{ DEALBREAKERS : configures  
OPTIONS ||--o{ OPTION_VALUES : has  
CRITERIA ||--o{ OPTION_VALUES : evaluates  
DECISIONS ||--o{ SCENARIOS : saves  
SCENARIOS ||--o{ SIMULATION_RUNS : contains

## Entity fields

**USERS**

- uuid id (PK)
- string email
- string password_hash
- timestamp created_at

**DECISIONS**

- uuid id (PK)
- uuid user_id (FK)
- string title
- string description
- string category
- string status
- timestamp created_at
- timestamp updated_at

**OPTIONS**

- uuid id (PK)
- uuid decision_id (FK)
- string name
- string description

**CRITERIA**

- uuid id (PK)
- uuid decision_id (FK)
- string name
- string direction
- string scoring_method
- decimal weight
- decimal goal_seek_step_size (nullable for non-quantitative criteria)
- decimal goal_seek_min (nullable)
- decimal goal_seek_max (nullable)
- decimal bound_min (nullable, user-set scoring bound)
- decimal bound_max (nullable, user-set scoring bound)
- jsonb scoring_config

**OPTION_VALUES**

- uuid id (PK)
- uuid option_id (FK)
- uuid criterion_id (FK)
- decimal raw_value
- decimal normalized_score
- jsonb uncertainty_config

**DEALBREAKERS**

- uuid id (PK)
- uuid decision_id (FK)
- string name
- string enforcement
- jsonb condition_config

**SCENARIOS**

- uuid id (PK)
- uuid decision_id (FK)
- string name
- boolean is_automatic
- jsonb snapshot
- string algorithm_version
- timestamp created_at

**SIMULATION_RUNS**

- uuid id (PK)
- uuid scenario_id (FK)
- integer iterations
- bigint random_seed
- jsonb configuration
- jsonb results
- jsonb normalization_bounds (fixed per-run criterion bounds)
- string status
- timestamp created_at
- timestamp completed_at (nullable)

**PASSWORD_RESET_TOKENS**

- uuid id (PK)
- uuid user_id (FK)
- string token_hash (unique)
- timestamp expires_at
- timestamp used_at (nullable)
- timestamp created_at

**REFRESH_TOKENS**

- uuid id (PK)
- uuid user_id (FK)
- string token_hash (unique)
- timestamp expires_at
- timestamp revoked_at (nullable)
- timestamp created_at

# 14.2 Important entities

## Users

Stores account information.

Important fields:

- ID.
- Email.
- Password hash.
- Created timestamp.
- Updated timestamp.

## Decisions

Stores the main decision project.

Important fields:

- ID.
- User ID.
- Title.
- Description.
- Category.
- Status.
- Timestamps.

## Options

Stores the alternatives being evaluated.

Each option belongs to one decision.

## Criteria

Stores criterion configuration.

Important fields:

- Name.
- Measurement type.
- Optimization direction.
- Weight.
- Scoring method.
- Scoring configuration.
- Unit.
- Goal-seek step size and search limits.
- User-set scoring bounds.

## Option Values

Stores the value of an option against a criterion.

Important fields:

- Option ID.
- Criterion ID.
- Input type.
- Exact raw value, where applicable.
- Minimum value.
- Most likely value.
- Maximum value.
- Distribution type.
- Manual score, where applicable.

The implementation must support exact and uncertain inputs without forcing every criterion to have the same representation.

## Dealbreakers

Stores mandatory requirements.

Important fields:

- Decision ID.
- Name.
- Condition type.
- Comparison operator.
- Threshold or expected value.
- Enforcement mode.

## Scenarios

Stores immutable snapshots of decision configurations.

Important fields:

- Decision ID.
- Scenario name.
- Snapshot JSONB.
- Calculation algorithm version.
- Creation timestamp.
- Automatic or user-saved flag.

## Simulation Runs

Stores simulation metadata and results.

Important fields:

- Scenario ID.
- Iteration count.
- Random seed.
- Simulation configuration.
- Results.
- Status.
- Execution timestamp.
- Normalisation bounds used by every iteration.

## Password Reset Tokens

Stores hashed, single-use password reset tokens with expiry and consumption metadata. The raw token is never stored.

## Refresh Tokens

Stores hashed refresh tokens so that logout and password reset can revoke them.

# 14.3 Important database constraints

The database should enforce:

- Unique user email.
- Valid foreign-key relationships.
- Unique option-criterion value combinations within a decision.
- Non-negative weights.
- Valid status values.
- Valid ownership relationships.
- Valid scenario associations.

Application-level validation must additionally enforce total weight constraints, score ranges, and distribution rules.

15\. API requirements

The backend must expose documented REST APIs.

The following endpoints are proposed contracts for implementation planning. Exact request and response DTOs should be finalized before coding.

# 15.1 Authentication APIs

| **Method** | **Endpoint**                 | **Purpose**                                                        |
| ---------- | ---------------------------- | ------------------------------------------------------------------ |
| POST       | /api/v1/auth/register        | Register user                                                      |
| POST       | /api/v1/auth/login           | Authenticate user                                                  |
| POST       | /api/v1/auth/refresh         | Refresh authentication                                             |
| POST       | /api/v1/auth/logout          | End session                                                        |
| POST       | /api/v1/auth/forgot-password | Request a password reset email; return a non-enumerating response. |
| POST       | /api/v1/auth/reset-password  | Reset password using a valid, unexpired, single-use token.         |

POST /api/v1/auth/forgot-password: accept an email address and enqueue a reset email when an account exists. Always return the same generic success message regardless of whether the email is registered, to prevent account enumeration.

POST /api/v1/auth/reset-password: accept a reset token and new password. Validate token hash, expiry, and unused status; update the password hash; mark the token used; and revoke all of the user's refresh tokens.

Password reset tokens must be cryptographically random, single-use, stored only as hashes, and expire after 15 minutes by default. Apply rate limiting. Never return the raw token in an API response. Passwords must be at least 12 characters, with at least 64 allowed and no character-composition rules.

Access tokens (JWT) expire after 15 minutes. Logout revokes the current refresh token. An already issued access token stays valid until it expires.

Refresh tokens are rotated on every use, and the reuse of an already rotated token revokes the whole token family. Refresh tokens expire after 7 days by default and are delivered in an HttpOnly, Secure, SameSite cookie. See section 3.3 for the full lifecycle.

# 15.2 Decision APIs

| **Method** | **Endpoint**           | **Purpose**           |
| ---------- | ---------------------- | --------------------- |
| POST       | /api/v1/decisions      | Create decision       |
| GET        | /api/v1/decisions      | List user's decisions |
| GET        | /api/v1/decisions/{id} | Get decision          |
| PUT        | /api/v1/decisions/{id} | Update decision       |
| DELETE     | /api/v1/decisions/{id} | Delete decision       |

# 15.3 Option APIs

| **Method** | **Endpoint**                   | **Purpose**   |
| ---------- | ------------------------------ | ------------- |
| POST       | /api/v1/decisions/{id}/options | Add option    |
| PUT        | /api/v1/options/{id}           | Update option |
| DELETE     | /api/v1/options/{id}           | Delete option |

# 15.4 Criteria APIs

| **Method** | **Endpoint**                    | **Purpose**      |
| ---------- | ------------------------------- | ---------------- |
| POST       | /api/v1/decisions/{id}/criteria | Add criterion    |
| PUT        | /api/v1/criteria/{id}           | Update criterion |
| DELETE     | /api/v1/criteria/{id}           | Delete criterion |

# 15.5 Scoring APIs

| **Method** | **Endpoint**                       | **Purpose**                             |
| ---------- | ---------------------------------- | --------------------------------------- |
| POST       | /api/v1/decisions/{id}/calculate   | Calculate scores and rankings           |
| POST       | /api/v1/decisions/{id}/recalculate | Recalculate after configuration changes |
| GET        | /api/v1/decisions/{id}/results     | Retrieve calculated results             |

# 15.6 Dealbreaker APIs

| **Method** | **Endpoint**                        | **Purpose**        |
| ---------- | ----------------------------------- | ------------------ |
| POST       | /api/v1/decisions/{id}/dealbreakers | Create dealbreaker |
| PUT        | /api/v1/dealbreakers/{id}           | Update dealbreaker |
| DELETE     | /api/v1/dealbreakers/{id}           | Delete dealbreaker |

# 15.7 Sensitivity APIs

| **Method** | **Endpoint**                              | **Purpose**               |
| ---------- | ----------------------------------------- | ------------------------- |
| POST       | /api/v1/decisions/{id}/sensitivity        | Run sensitivity analysis  |
| POST       | /api/v1/decisions/{id}/sensitivity/adjust | Evaluate modified weights |

# 15.8 Simulation APIs

POST /api/v1/scenarios/{scenarioId}/simulations starts a simulation. The scenario is the direct parent of a simulation run; the backend resolves its decision and complete configuration through the scenario relationship. Do not accept a separate decisionId in this request.

Example request: {"iterations":10000,"randomSeed":42}. The response includes the simulationRunId and initial status. GET /api/v1/simulations/{id} returns the status and, when complete, the results and fixed normalisation bounds. GET /api/v1/scenarios/{scenarioId}/simulations lists the runs for that scenario.

POST /api/v1/scenarios/{scenarioId}/simulations returns 202 Accepted with the simulationRunId and status QUEUED. GET /api/v1/simulations/{id} returns the status (QUEUED, RUNNING, COMPLETED or FAILED), the iterations completed and total, an error message for failed runs and, when complete, the results. The frontend polls this endpoint while a run is active.

| **Method** | **Endpoint**                               | **Purpose**                                                |
| ---------- | ------------------------------------------ | ---------------------------------------------------------- |
| POST       | /api/v1/scenarios/{scenarioId}/simulations | Start a Monte Carlo simulation for the specified scenario. |
| GET        | /api/v1/simulations/{id}                   | Retrieve simulation status/results                         |
| GET        | /api/v1/scenarios/{scenarioId}/simulations | List simulation runs belonging to the specified scenario.  |

# 15.9 Goal-seek APIs

The request may include a goal-seek step size and search limits for the criterion; otherwise the backend applies the defaults defined in FR-030. The request is validated as described in FR-030, including search direction and the maximum candidate count. The response must include the step size, search limits, candidate count, current and resulting scores for all affected options, whether the target strictly wins, and a no-feasible-solution status where appropriate.

| **Method** | **Endpoint**                     | **Purpose**                 |
| ---------- | -------------------------------- | --------------------------- |
| POST       | /api/v1/decisions/{id}/goal-seek | Find minimum winning change |

The request must identify:

- Target option.
- Variable type.
- Criterion.
- Optimization direction, where relevant.
- Search limits.

# 15.10 Pareto APIs

| **Method** | **Endpoint**                  | **Purpose**                                                |
| ---------- | ----------------------------- | ---------------------------------------------------------- |
| GET        | /api/v1/decisions/{id}/pareto | Retrieve Pareto classification and dominance relationships |

# 15.11 Scenario APIs

POST /api/v1/scenarios/{id}/restore loads the saved configuration into the current working state of the decision and returns it. It does not modify the saved scenario, any other scenario, or the stored decision. The client must confirm replacement of unsaved changes before calling it, and the stored decision changes only when the user explicitly saves the working state.

| **Method** | **Endpoint**                     | **Purpose**       |
| ---------- | -------------------------------- | ----------------- |
| POST       | /api/v1/decisions/{id}/scenarios | Save scenario     |
| GET        | /api/v1/decisions/{id}/scenarios | List scenarios    |
| GET        | /api/v1/scenarios/{id}           | Retrieve scenario |
| POST       | /api/v1/scenarios/{id}/restore   | Restore scenario  |
| DELETE     | /api/v1/scenarios/{id}           | Delete scenario   |
| POST       | /api/v1/scenarios/compare        | Compare scenarios |

# 15.12 API conventions

All APIs must:

- Use JSON request and response bodies.
- Follow consistent naming conventions.
- Validate request payloads.
- Return meaningful HTTP status codes.
- Return standardized error responses.
- Enforce authentication and ownership.
- Include pagination for collection endpoints where appropriate.

Recommended error response:

{  
"timestamp": "2026-12-10T12:00:00Z",  
"status": 400,  
"error": "VALIDATION_ERROR",  
"message": "Criterion weights must sum to 100.",  
"path": "/api/v1/decisions/123/calculate"  
}

16\. Testing requirements and acceptance criteria

Testing must cover both conventional application functionality and the mathematical correctness of the decision engines.

# 16.1 Authentication testing

Password reset rejects expired, invalid and already-used tokens. A successful reset consumes the token and revokes all refresh tokens. Logout revokes the current refresh token. Forgot-password responses do not reveal whether an email is registered.

- Users can register successfully.
- Duplicate emails are rejected.
- Refresh token rotation issues a new token and revokes the old one; reusing a rotated token revokes the token family.
- A user can never read or modify another user's decisions, scenarios or simulations, even when the IDs are known.
- Invalid login credentials are rejected.
- Protected APIs reject unauthenticated requests.
- Users cannot access another user's decisions.

# 16.2 Scoring engine testing

- Higher-is-better normalization produces correct scores.
- Lower-is-better normalization produces correct scores.
- Manual scoring validates boundaries.
- Custom scoring follows configured rules.
- Equal criterion values do not cause division by zero.
- Weighted scores are calculated correctly.
- Weight totals are validated.
- Bounds regression case: price weighted 40%, battery 60%. A = ₹50,000 and 10 h; B = ₹60,000 and 12 h; C = ₹70,000 and 4–12 h (triangular, most likely 8). Ranking must give A 85, B 80, C 30, and Monte Carlo must report A winning 100% of iterations.

# 16.3 Dealbreaker testing

- Strict violations disqualify alternatives.
- Warning-only violations preserve eligibility.
- Multiple dealbreakers are evaluated correctly.
- No eligible winner is reported correctly.

# 16.4 Sensitivity testing

- Weight adjustments preserve the 100% total.
- Rankings update correctly.
- Tipping points match analytically calculated values where applicable.
- No-transition scenarios are detected.
- Multiple ranking transitions are handled.

# 16.5 Monte Carlo testing

All iterations in a run use exactly the same persisted normalisation bounds; tests must verify that bounds do not change between iterations.

Constant criteria use the neutral score. Ties are counted separately, and win, tie and no-winner percentages total 100%.

- Uniform samples remain within configured boundaries.
- Triangular samples remain within configured boundaries.
- Fixed seeds produce reproducible results.
- Win probabilities are calculated correctly.
- No-winner simulations are accounted for.
- Dealbreakers are evaluated in every iteration.

# 16.6 Goal-seek testing

A candidate that moves L or U must cause every option's score on that criterion to be recalculated; with user-set bounds, only the target's score changes.

The returned change must be the first strict win at the configured criterion step size; tests must distinguish step size from floating-point epsilon.

- Performance changes produce valid counterfactuals.
- Weight changes preserve valid weight constraints.
- Solutions actually make the target option win.
- Infeasible cases are correctly identified.
- Original decision data remains unchanged.

# 16.7 Pareto testing

- Strictly dominated alternatives are identified.
- Non-dominated alternatives are retained.
- Pareto classification is independent of weights.
- Ties across all criteria are handled correctly.
- Dealbreaker eligibility is respected.

# 16.8 Scenario testing

- Saved scenarios preserve complete configurations.
- Restored scenarios reproduce their original state.
- Changes to the working decision do not alter historical snapshots.
- Scenario comparisons correctly identify differences.

# 16.9 End-to-end acceptance criteria

Each release (MVP 1, MVP 2 and MVP 3) is accepted when the workflows within its scope pass. The complete MVP is functionally complete when the following workflows pass:

| **ID** | **Acceptance criterion**                                                  |
| ------ | ------------------------------------------------------------------------- |
| AC-01  | A registered user can create a decision and add at least two options.     |
| AC-02  | A user can create quantitative and qualitative criteria.                  |
| AC-03  | A user can assign weights and obtain a valid weighted ranking.            |
| AC-04  | Changing a weight updates the results.                                    |
| AC-05  | The application identifies a valid tipping point where one exists.        |
| AC-06  | Strict dealbreakers prevent ineligible options from winning.              |
| AC-07  | Users can save and restore scenarios.                                     |
| AC-08  | Users can compare saved scenarios.                                        |
| AC-09  | The application identifies Pareto-dominated alternatives correctly.       |
| AC-10  | Users can enter uniform and triangular uncertainty ranges.                |
| AC-11  | Users can run Monte Carlo simulations and view win probabilities.         |
| AC-12  | Users can reproduce a simulation using its stored configuration and seed. |
| AC-13  | Users can run performance-based goal-seek.                                |
| AC-14  | Users can run weight-based goal-seek.                                     |
| AC-15  | Goal-seek results do not silently modify the original decision.           |
| AC-16  | The application produces traceable plain-English explanations.            |
| AC-17  | All private decisions are protected by ownership-based authorization.     |

17\. Development priorities

The recommended implementation order is:

| **Priority** | **Module**                         | **Reason**                   |
| ------------ | ---------------------------------- | ---------------------------- |
| P0           | Authentication                     | Foundation for private data  |
| P0           | Decision and option management     | Core domain                  |
| P0           | Criteria and scoring configuration | Required for comparison      |
| P0           | Normalization and weighted scoring | Mathematical foundation      |
| P0           | Dealbreakers                       | Eligibility rules            |
| P0           | Ranking and comparison UI          | Core user experience         |
| P1           | Sensitivity analysis               | Major differentiator         |
| P1           | Scenario management                | Preserves user work          |
| P1           | Pareto analysis                    | Objective trade-off analysis |
| P1           | Explanation engine                 | Decision transparency        |
| P1           | Monte Carlo simulation             | Uncertainty analysis         |
| P1           | Single-variable goal-seek          | Counterfactual analysis      |
| P2           | Combined optimization              | Advanced intelligence        |
| P2           | Preference uncertainty             | Advanced simulation          |
| P2           | LLM integration                    | Conversational explanations  |
| P2           | Sharing and collaboration          | Multi-user functionality     |

The development order should follow dependency relationships. For example, Monte Carlo simulation should not be implemented before the normal scoring and constraint engines are stable.

18\. Explicit assumptions and decisions

The following assumptions are being used to make the PRD implementation-ready. They should not be silently changed by an AI coding agent.

| **Area**                | **Agreed requirement or proposed default**       |
| ----------------------- | ------------------------------------------------ |
| Product audience        | Both consumers and professionals                 |
| Decision creation       | Custom decisions and predefined templates        |
| Options                 | Multiple options; recommended MVP limit of 10    |
| Criteria                | Quantitative and qualitative                     |
| Scoring                 | Automatic, manual, and custom                    |
| Normalization           | 0–100                                            |
| Weight total            | 100%                                             |
| Weight adjustment       | Proportional redistribution by default           |
| Dealbreakers            | Strict and warning-only                          |
| Sensitivity             | Interactive sliders and automatic tipping points |
| Uncertainty             | Uniform and triangular distributions             |
| Monte Carlo             | 10,000 iterations by default                     |
| Performance uncertainty | MVP 3                                            |
| Preference uncertainty  | Future enhancement                               |
| Reverse goal-seek       | Single-variable changes in MVP 3                 |
| Combined optimization   | Future enhancement                               |
| Pareto analysis         | MVP 2                                            |
| Decision summaries      | Deterministic factual analysis first             |
| LLM explanations        | Future enhancement                               |
| Scenarios               | Complete, immutable snapshots                    |
| Authentication          | Account-based                                    |
| Privacy                 | Private by default                               |
| Collaboration           | Future enhancement                               |
| Backend architecture    | Modular monolith                                 |
| Frontend calculations   | Backend remains authoritative                    |
| Database                | PostgreSQL                                       |
| API                     | REST                                             |

## Additional mathematical assumptions requiring consistent implementation

83. The default weighted-sum model is compensatory: a high score in one criterion can offset a lower score elsewhere, except where strict dealbreakers prohibit it.
84. Min-max bounds are shared by all engines and follow FR-014A.
85. Adding or deleting an alternative can change existing normalized scores under relative min-max normalization.
86. Pareto dominance uses all active criteria and normalized performance scores, independently of weights.
87. Monte Carlo probabilities are conditional on the user-specified uncertainty distributions and fixed preferences.
88. Ties use the epsilon rule in FR-025 in both ordinary ranking and simulation reporting.
89. The simulation engine should record no-winner outcomes separately.
90. Sensitivity analysis and goal-seek must use consistent weight redistribution rules.
91. Scenario snapshots must preserve both input configuration and calculation-version metadata.
92. All analysis outputs must be distinguishable as current, stale, failed, or completed.

19\. Instructions for the AI coding agent

This section is particularly important because the PRD will be used as the primary reference when implementing the application.

The coding agent must follow these principles.

## 19.1 Follow the requirements before making implementation decisions

- Do not introduce additional features without approval.
- Do not silently simplify mathematical functionality.
- Do not replace specified algorithms with approximations without documenting the change.
- Do not assume missing values are zero.
- Do not ignore dealbreaker conditions during analysis.
- Do not use an LLM as the source of truth for calculations.

## 19.2 Implement incrementally

The agent should implement the project in logical modules.

Build and test the mathematical scoring engine on its own first; every other analytical feature depends on it.

For each module:

93. Understand its functional requirements.
94. Identify dependencies.
95. Design its interfaces.
96. Implement backend functionality.
97. Implement corresponding frontend functionality.
98. Add unit and integration tests.
99. Verify the feature before moving forward.

## 19.3 Mathematical correctness takes priority

The scoring, normalization, sensitivity, Monte Carlo, goal-seek, and Pareto engines must have independent tests.

All numerical results must be explainable and reproducible.

## 19.4 Maintain clean architecture

- Keep controllers thin.
- Put business logic in service/domain layers.
- Use DTOs for API communication.
- Keep database entities separate from API response models.
- Avoid unnecessary duplication.
- Use transactions where required.
- Maintain clear module boundaries.

## 19.5 Do not overengineer

The initial implementation should be a modular monolith.

Do not introduce Kafka, Kubernetes, Redis, microservices, or distributed infrastructure unless a demonstrated requirement justifies them.

The objective is to build a robust, well-engineered application, not to maximize the number of technologies used.

20\. Final product definition

# Decision Intelligence Platform

**The product in one sentence:**

An interactive decision-support platform that evaluates alternatives using weighted criteria, analyzes uncertainty, identifies ranking tipping points, discovers minimum counterfactual changes, and explains trade-offs in plain English.

## Five core capabilities

**Intelligent scoring**

Normalization, weighted scores and dealbreakers.

**Sensitivity analysis**

Discover how changing priorities affects the winner.

**Uncertainty intelligence**

Monte Carlo simulations and win probabilities.

**Reverse goal-seek**

Discover what would make a losing alternative win.

**Pareto and explainability**

Identify dominated alternatives and explain trade-offs.