# Test results: two-asset weight bounds

- Date: 27 December 2026
- Base: `a6638d2` (upstream `main`)
- Fix: `cd89a19` on `fix/two-asset-weight-bounds`
- Windows 11, Python 3.12.10, numpy 2.5.5, pandas 3.1.2, scipy 1.18.1, cvxpy 1.10.0

## Full test suite

| | Passed | Failed | Skipped |
|---|---|---|---|
| Before the fix | 305 | 7 | 5 |
| After the fix | 313 | 7 | 5 |

The same 7 tests fail in both runs. All of them raise
`module 'scipy.cluster.hierarchy' has no attribute '_LINKAGE_METHODS'`, which is
[issue 754](https://github.com/PyPortfolio/PyPortfolioOpt/issues/754):

- `test_hrp.py`: `test_hrp_errors`, `test_hrp_portfolio`, `test_portfolio_performance`,
  `test_pass_cov_matrix`, `test_quasi_dag`
- `test_plotting.py`: `test_dendrogram_plot`, `test_weight_plot`

## New tests

8 cases were added. Without the fix, 5 fail and 3 pass. With it, all 8 pass.

## Old and new behaviour compared

24 kinds of bounds were tried with 1, 2, 3 and 5 assets (96 combinations).
82 gave identical results and 14 changed:

- 7 two-asset inputs that were misread or crashed now give the right bounds.
- 7 malformed flat inputs now raise the intended `TypeError` instead of `IndexError`.

## Reproduce

```
python -m pytest tests/test_base_optimizer.py -k two_assets
python -m pytest tests
```
