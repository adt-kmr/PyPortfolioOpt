# Test results: open pull requests

27 December 2026. Windows 11, Python 3.12.10, scipy 1.18.1, cvxpy 1.10.0. Base `a6638d2`.
Lint is ruff 0.14.5, the version pinned in `.pre-commit-config.yaml`.

| PR | Tests run | Result | Lint |
|---|---|---|---|
| 755 | full suite | 319 passed, 5 skipped | fails I001 in `hierarchical_portfolio.py` |
| 803 | full suite | 310 passed, 7 failed (all issue 754), 5 skipped | passes |
| 792 | frontier, base, custom objectives | 113 passed | passes |
| 793 | frontier, base, custom objectives | 113 passed | passes |
| 794 | frontier, base, custom objectives | 113 passed | passes |
| 796 | semivariance | 30 passed, 2 skipped | passes |
| 792 + 793 + 794 merged | frontier, base, custom objectives | 115 passed | passes |

## Extra checks

- **803:** largest gap between simple and log estimates of `mean_historical_return` falls from
  22.8 percentage points to rounding error. `capm_return` without a benchmark still differs by
  up to 13.4 points: the proxy averages log returns across assets (18.2% a year, against 26.3%
  for the simple equal-weighted return).
- **792:** 60 random market-neutral problems, one target 2% below and one 2% above the true
  maximum: 59 of 120 wrong on `main`, 0 with the PR. The cached maximum is reused if
  `market_neutral` changes after a rejected target.
- **793:** 40 random problems for each kind of covariance. With a zero-volatility asset, `main`
  rejects all 40 feasible targets and the PR solves all 40. With fewer observations than assets,
  `main` rejects 23 of 40 and the PR none. Targets below the true minimum are still rejected.
- **794:** 6 rewritten affine constraints match their standard form (0 of 6 on `main`). Convex
  constraints with an offset, such as `cp.norm(w, 1) - 1.2 <= 0`, still fail as on `main`.
- **796:** 45 random market-neutral problems: 30 exceed the target on `main`, 0 with the PR.
  Fully invested `min_semivariance` weights are unchanged (largest difference 3e-9).
- **793 and 770** conflict with each other.
