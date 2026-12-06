# Credit Risk and Loan Pricing Model

Your task is to build a credit risk model and a risk-based loan pricing service. The modelling work is done in Python. The resulting model is served through a .NET API that scores loan applications and prices them. The API must not depend on Python at runtime: the trained model is exported to a versioned file that the .NET service loads.

The purpose of this project is to show that you can take a statistical model from raw data to a tested production service. It connects directly to lending platform work. You have built the systems that capture applications and track arrears; this project builds the risk model behind them.

The project is scoped to be completed alongside normal work commitments. We are not looking for a bank-grade model. We are looking for a correct, well-documented model, clean code, and an honest account of the model's limits.

## Key Features

### 1. Data Preparation

Use a public loan dataset, for example the *Give Me Some Credit* or *Lending Club* data on Kaggle, or the UCI *Statlog (German Credit)* data.

- Define the default flag explicitly (for example, 90 or more days past due within 12 months) and document the definition.
- Split the data into training, validation and out-of-time or holdout test sets before any modelling decisions are made.
- Handle missing values, outliers and inconsistent categories in a documented, repeatable pipeline.
- The pipeline must produce the same output every time it runs on the same input.

### 2. Probability of Default (PD) Scorecard

Build a PD model using logistic regression.

- Bin the predictor variables and calculate Weight of Evidence (WoE) and Information Value (IV) for each one.
- Select variables using IV and correlation, and document why each one was kept or dropped.
- Convert the model into a points-based scorecard (for example, base score 600, 20 points to double the odds).
- The coefficients must make business sense. For example, more missed payments should never lower the default risk. Explain any coefficient that doesn't.

### 3. Model Validation

The model must be validated before it is used.

- **Discrimination:** report the Gini coefficient (2 × AUC − 1) and the KS statistic on the training and test sets.
- **Calibration:** compare predicted PD with observed default rates by score band.
- **Stability:** calculate the Population Stability Index (PSI) between the training and test populations.
- Present the results in a short validation report (notebook or Markdown) with charts.

### 4. Loss Given Default and Exposure at Default

- Estimate or assume LGD per product or collateral type, and document the basis.
- Calculate EAD. For amortising term loans this is the outstanding balance. For revolving credit include a credit conversion factor on the undrawn limit.

### 5. Expected Credit Loss (IFRS 9 Staging)

Calculate expected loss for each loan:

    EL = PD × LGD × EAD

Assign each loan to an IFRS 9 stage:

| Stage | Trigger | Loss horizon |
|---|---|---|
| 1 | Performing, no significant increase in credit risk | 12-month ECL |
| 2 | Significant increase in credit risk (30+ days past due backstop, or a defined PD deterioration) | Lifetime ECL |
| 3 | Credit-impaired (90+ days past due, or default) | Lifetime ECL |

- The staging rules must be explicit, configurable and individually tested.
- Lifetime ECL may use a simplified PD term structure. Document the simplification.

### 6. Risk-Based Loan Pricing

Price each loan so that the interest rate covers its risk and costs:

    rate = funding cost + expected loss rate + operating cost rate + capital charge + target margin

- The capital charge is capital held × cost of capital, divided by the loan amount. A simplified risk-weight approach is acceptable if documented.
- The quoted rate must never exceed the maximum rate allowed under the National Credit Act for the credit category. Keep the cap configurable rather than hard-coded, and note where the current value comes from.
- If the risk-based rate would exceed the cap, the application should be flagged or declined rather than priced at the cap.

### 7. Model Export

- Export the scorecard (bins, WoE values, points and model version) to a versioned JSON file.
- The .NET service loads this file at startup.
- A Python test and a .NET test must score the same sample applicants and get identical results.

### 8. Scoring and Pricing API

Expose a .NET API that:

- Scores an application and returns the PD, score, risk band and the main reason codes (the variables that cost the applicant the most points).
- Prices an approved application and returns the rate broken down into its components.
- Returns the ECL and IFRS 9 stage for an existing loan.
- Reports which model version produced each result.

### 9. Input Validation

At a minimum:

- Required applicant fields are present.
- Numeric fields are within sensible ranges (no negative income, and loan term is within product limits).
- Unknown categories are handled with a defined fallback bin, never a crash.
- The loan amount and term fall within product limits.

## Scope Assumptions

- Authentication and authorisation are not required.
- A single loan product (personal term loan) is enough. Revolving credit is optional.
- A simplified LGD and PD term structure are acceptable if documented.
- Macroeconomic overlays (forward-looking scenarios) are not required.
- The model does not need regulatory approval or sign-off.

## Review Criteria

### GitHub Submission

- Python and .NET code live in one repository.
- `.gitignore` is present. Raw data files and large artefacts are not committed; the README explains how to download the data.
- Commits are made with Git and follow the Git standards at the end of this file.
- `main` builds and runs.
- An informative README is present.
- Bonus: tags per milestone and automated builds.

### Documentation

- The README explains the default definition, the data source and the model's purpose.
- A model documentation page covers variable selection, validation results and limitations.
- Every assumption (LGD, cost of funds, capital ratio, NCA cap) is listed in one place, with its source.

### Solution Structure

    credit-risk-model/
    ├── python/          data pipeline, scorecard, validation, notebooks, export
    ├── src/             .NET API, domain (scoring, staging, pricing), infrastructure
    ├── tests/           .NET unit and integration tests
    ├── models/          exported scorecard JSON (versioned)
    └── docs/            model documentation and validation report

Business rules (staging, pricing, caps) must live in the domain layer, not in controllers.

### SOLID and Design

- Separate interfaces for scoring, ECL calculation and pricing, so each can change independently (for example, swapping in a gradient-boosted model later).
- Pricing components should be composable, so a new cost component can be added without editing existing ones.
- Configuration (rates, caps, thresholds) is injected, never hard-coded.

### Unit Tests

At a minimum, test:

- WoE and binning on a small hand-calculated example
- A known applicant's score, calculated by hand
- Each IFRS 9 staging rule, including the boundaries (29 and 30 days past due)
- The ECL calculation
- The pricing breakdown, and rejection when the NCA cap would be breached
- That Python and .NET produce the same scores for the shared sample applicants
- Invalid inputs return clear validation errors

### Error Handling

- The API returns RFC 9457 `ProblemDetails` for every error, with field-level validation messages.
- A missing or corrupt model file stops the service at startup with a clear message. The service must never fall back to scoring with defaults.

## Technical Expectations

- Python 3.11+ with pandas, scikit-learn and matplotlib
- .NET 10 API with OpenAPI/Swagger documentation
- pytest and xUnit test suites
- GitHub Actions CI running both test suites
- A README with setup steps for both languages

## Optional Enhancements

- A gradient-boosted model (XGBoost or LightGBM) compared against the scorecard, with an explainability note
- A forward-looking ECL overlay with base, upside and downside scenarios
- Reject inference
- A small dashboard showing the portfolio by risk band and stage
- Docker Compose to run the API with one command

## README Must Cover

- The data source and how to download it
- The default definition and modelling choices
- How to run the pipeline, the notebooks, the API and the tests
- Assumptions, limitations and trade-offs

## Suggested Build Order

Each step is one branch and one pull request.

1. `chore/solution-setup`: repo structure, CI, README skeleton
2. `feat/data-pipeline`: cleaning and the train/test split
3. `feat/woe-binning`: binning and WoE/IV
4. `feat/pd-scorecard`: logistic regression and points scaling
5. `feat/model-validation`: Gini, KS, calibration, PSI report
6. `feat/scorecard-export`: versioned JSON export
7. `feat/scoring-api`: .NET scoring endpoint
8. `feat/ifrs9-staging-ecl`: staging and ECL
9. `feat/risk-based-pricing`: pricing components and the NCA cap
10. `chore/readme-docs`: final documentation

## Summary

A successful project shows a model that is statistically sound, honestly validated and safely put into production. A smaller model that is explained, tested and served correctly is worth more than a complex model nobody can explain.

---

# Git history and commit standards

Follow these when drafting commit messages, branch names and PR descriptions.

## Who commits

Claude never commits, stages, pushes or opens PRs. The user does that. When asked, Claude drafts the commit message and PR description, and the user uses them.

## Branching

- Every change gets its own branch cut from `development`. Never work directly on `development`, `staging` or `main`.
- Branch names are `<type>/<kebab-case-summary>`, using the same types as commits: `feat/pd-scorecard`, `fix/woe-empty-bin`, `chore/readme-ci`.
- Python modelling work is prefixed `model-` (`feat/model-calibration-report`). .NET API work has no prefix (`feat/scoring-api`).
- Check `git branch --show-current` and `git status` before starting work.
- One feature or fix per branch, merged by pull request into `development`.

## Commit messages

Conventional Commits, with one commit per branch for most work.

    <type>[(scope)]: <summary>

- **Types in use:** `feat`, `fix`, `chore`, `test`, `docs`.
- **Scope** is optional. The only scope in use is `model`, for Python-only changes: `feat(model): add PSI to the validation report`. Leave it off for .NET or cross-cutting changes.
- **Summary:** imperative mood, lowercase after the colon, no trailing full stop. Describe the outcome, not the files touched. Aim for 72 characters or fewer, and don't let it get truncated.
  - Good: `feat: price loans from their risk with an itemised rate`
  - Good: `fix: stage loans at exactly 30 days past due as stage 2`
  - Avoid: a leading space, or an ellipsis from a cut-off subject.
- **Body:** usually omitted. Add one only when the why isn't obvious, for example when a model change alters existing scores.
- A change that alters model output must say so in the body and bump the model version.

## Pull requests

- Merge with a merge commit (`Merge pull request #N from <owner>/<branch>`), so history stays one commit per branch plus its merge. Don't squash or rebase merged branches.
- The PR title is the commit summary.
- For anything larger than a small fix, the description has these sections:
  - **Summary:** what and why, in a few sentences.
  - **Changes:** grouped bullets.
  - **Tests:** what was added, and the pass count.
  - **Model impact:** any change to scores, Gini or PSI, with before and after figures.
  - **How to verify:** runnable steps.
  - **Notes:** caveats, what wasn't tested, and decisions the reviewer should know about.
- Be honest in Notes. Say what was not validated, for example performance on an out-of-time sample.

## Tags

- Tag each milestone with semantic versioning on `main`: `v0.1.0` (pipeline), `v0.2.0` (scorecard), `v1.0.0` (scoring and pricing API).
- Model versions in the exported JSON are separate from release tags, and both are listed in the release notes.

## History hygiene

- Don't commit secrets, `.env` files, raw datasets or build output. `.gitignore` must stay in place.
- Don't rewrite history on shared branches.
- `main` must always build and run. CI (`.github/workflows/ci.yml`) runs the Python and .NET tests on every push and PR.
