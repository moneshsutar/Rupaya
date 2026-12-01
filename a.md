# Audit: Missing `@stdlib/blas/ext/base/ndarray` Implementations

**Issue:** [stdlib-js/stdlib#14404](https://github.com/stdlib-js/stdlib/issues/14404)
**Date:** 2026-11-01

## Summary

| Metric | Count |
|---|---|
| Total `blas/ext/base` modules | **442** |
| Existing `blas/ext/base/ndarray` modules | **299** |
| Missing ndarray implementations | **145** |
| Covered by open PRs | **37** |
| **Still available (no open PR)** | **108** |

---

## ✅ Already Covered by Open PRs (37 — do NOT work on these)

These missing packages already have an open PR on [stdlib-js/stdlib/pulls](https://github.com/stdlib-js/stdlib/pulls):

| # | Package | PR Title Pattern |
|---|---------|-----------------|
| 1 | `capx` | feat: add `blas/ext/base/ndarray/capx` |
| 2 | `dapxsum` | feat: add `blas/ext/base/ndarray/dapxsum` |
| 3 | `dasumpw` | feat: add `blas/ext/base/ndarray/dasumpw` |
| 4 | `dnanasum` | feat: add `blas/ext/base/ndarray/dnanasum` |
| 5 | `dnanasumors` | feat: add `blas/ext/base/ndarray/dnanasumors` |
| 6 | `dones` | feat: add `blas/ext/base/ndarray/dones` (#16333) |
| 7 | `drev` | feat: add `blas/ext/base/ndarray/drev` |
| 8 | `dsnansum` | feat: add `blas/ext/base/ndarray/dsnansum` |
| 9 | `dsnansumors` | feat: add `blas/ext/base/ndarray/dsnansumors` (#16314) |
| 10 | `dsnansumpw` | feat: add `blas/ext/base/ndarray/dsnansumpw` |
| 11 | `dsort2hp` | feat: add `blas/ext/base/ndarray/dsort2hp` + C ndarray API refactor |
| 12 | `dsort2ins` | feat: add C `ndarray` API and refactor `blas/ext/base/dsort2ins` |
| 13 | `dsort2sh` | feat: add C ndarray API and refactor `blas/ext/base/dsort2sh` |
| 14 | `dssum` | feat: add `blas/ext/base/ndarray/dssum` |
| 15 | `dssumors` | feat: add `blas/ext/base/ndarray/dssumors` |
| 16 | `dssumpw` | feat: add `blas/ext/base/ndarray/dssumpw` |
| 17 | `dzeros` | feat: add `blas/ext/base/ndarray/dzeros` (#16340) |
| 18 | `gapx` | feat: add `blas/ext/base/ndarray/gapx` |
| 19 | `gnancount` | feat: add `blas/ext/base/ndarray/gnancount` |
| 20 | `grev` | feat: add `blas/ext/base/ndarray/grev` |
| 21 | `gsort2hp` | feat: add `blas/ext/base/ndarray/gsort2hp` |
| 22 | `gsort2ins` | feat: add `blas/ext/base/ndarray/gsort2ins` |
| 23 | `sasumpw` | feat: add `blas/ext/base/ndarray/sasumpw` |
| 24 | `scusumpw` | feat: add `blas/ext/base/ndarray/scusumpw` |
| 25 | `sdsnansum` | feat: add `blas/ext/base/ndarray/sdsnansum` |
| 26 | `sdsnansumpw` | feat: add `blas/ext/base/ndarray/sdsnansumpw` |
| 27 | `sdssum` | feat: add `blas/ext/base/ndarray/sdssum` |
| 28 | `sdssumpw` | feat: add `blas/ext/base/ndarray/sdssumpw` |
| 29 | `sones` | feat: add `blas/ext/base/ndarray/sones` (#16334) |
| 30 | `srev` | feat: add `blas/ext/base/ndarray/srev` |
| 31 | `ssort2hp` | feat: add C ndarray API and refactor `blas/ext/base/ssort2hp` |
| 32 | `ssort2sh` | feat: add C ndarray API and refactor `blas/ext/base/ssort2sh` |
| 33 | `ssortins` | feat: add C ndarray API and refactor `blas/ext/base/ssortins` |
| 34 | `ssortsh` | feat: add C ndarray API and refactor `blas/ext/base/ssortsh` |
| 35 | `szeros` | feat: add `blas/ext/base/ndarray/szeros` (#16363) |
| 36 | `zapx` | feat: add `blas/ext/base/ndarray/zapx` |
| 37 | `zwxdy` | feat: add `blas/ext/base/ndarray/zwxdy` |

---

## 🟢 Still Remaining — Available for Implementation (108)

These packages exist in `blas/ext/base` but have **no ndarray variant** and **no open PR**. Grouped by prefix/type:

### Double-precision (`d*`) — 30 packages

| # | Package | Description (from base module) |
|---|---------|-------------------------------|
| 1 | `dapxsumkbn` | Add scalar, sum (Kahan-Babuška-Neumaier) |
| 2 | `dapxsumkbn2` | Add scalar, sum (2nd order KBN) |
| 3 | `dapxsumors` | Add scalar, sum (ordinary recursive) |
| 4 | `dapxsumpw` | Add scalar, sum (pairwise) |
| 5 | `dminheapify` | Min-heapify |
| 6 | `dminheap-sift-down` | Min-heap sift down |
| 7 | `dmskrev` | Reverse with mask |
| 8 | `dnancount` | Count non-NaN elements |
| 9 | `dnancusumkbn` | Cumulative sum ignoring NaN (KBN) |
| 10 | `dnannsum` | Sum ignoring NaN (return count) |
| 11 | `dnannsumkbn` | Sum ignoring NaN (KBN, return count) |
| 12 | `dnannsumkbn2` | Sum ignoring NaN (2nd order KBN, return count) |
| 13 | `dnannsumors` | Sum ignoring NaN (ordinary recursive, return count) |
| 14 | `dnannsumpw` | Sum ignoring NaN (pairwise, return count) |
| 15 | `dreplicate` | Replicate elements |
| 16 | `drrss` | Rescaled residual sum of squares |
| 17 | `drss` | Residual sum of squares |
| 18 | `drssbl` | RSS (blocked) |
| 19 | `drsskbn` | RSS (KBN) |
| 20 | `dsapxsum` | Add scalar (single-prec input), sum (double-prec) |
| 21 | `dsapxsumpw` | Add scalar (single-prec input), sum (pairwise, double-prec) |
| 22 | `dsnannsumors` | Sum ignoring NaN (single-prec input, ordinary recursive, return count) |
| 23 | `dwaxpb` | Weighted a*x+b |
| 24 | `dxpby` | x plus b*y |
| 25 | `dindex-of-column` | Index of column |
| 26 | `dindex-of-row` | Index of row |
| 27 | `dlast-index-of-row` | Last index of row |

### Single-precision (`s*`) — 21 packages

| # | Package |
|---|---------|
| 1 | `sapxsum` |
| 2 | `sapxsumkbn` |
| 3 | `sapxsumkbn2` |
| 4 | `sapxsumors` |
| 5 | `sapxsumpw` |
| 6 | `scartesian-product` |
| 7 | `scartesian-square` |
| 8 | `sdsapxsum` |
| 9 | `sdsapxsumpw` |
| 10 | `sindex-of-column` |
| 11 | `sindex-of-row` |
| 12 | `slast-index-of-row` |
| 13 | `sleft-pad-edge` |
| 14 | `sminheap-sift-down` |
| 15 | `smskrev` |
| 16 | `snancount` |
| 17 | `sreplicate` |
| 18 | `ssort2ins` |
| 19 | `swaxpb` |

### Generic (`g*`) — 46 packages

| # | Package |
|---|---------|
| 1 | `gapxsum` |
| 2 | `gapxsumkbn` |
| 3 | `gapxsumkbn2` |
| 4 | `gapxsumors` |
| 5 | `gapxsumpw` |
| 6 | `gasumpw` |
| 7 | `gcartesian-product` |
| 8 | `gcartesian-square` |
| 9 | `gconjoin` |
| 10 | `gevery` |
| 11 | `gfill-less-than-equal` |
| 12 | `gfirst-index-almost-equal` |
| 13 | `gfirst-index-almost-same-value` |
| 14 | `gfirst-index-greater-than-equal` |
| 15 | `gfirst-index-less-than-equal` |
| 16 | `gfirst-index-not-equal` |
| 17 | `gindex-of-almost-equal` |
| 18 | `gindex-of-almost-same-value` |
| 19 | `gindex-of-column` |
| 20 | `gindex-of-falsy-row` |
| 21 | `gindex-of-greater-than` |
| 22 | `gindex-of-greater-than-equal` |
| 23 | `gindex-of-greater-than-equal-sorted` |
| 24 | `gindex-of-greater-than-sorted` |
| 25 | `gindex-of-less-than-equal-sorted` |
| 26 | `gindex-of-less-than-sorted` |
| 27 | `gindex-of-row` |
| 28 | `gindex-of-same-value` |
| 29 | `gindex-of-truthy-row` |
| 30 | `glast-index-almost-equal` |
| 31 | `glast-index-almost-same-value` |
| 32 | `glast-index-greater-than` |
| 33 | `glast-index-greater-than-equal` |
| 34 | `glast-index-less-than-equal` |
| 35 | `glast-index-not-equal` |
| 36 | `glast-index-of-row` |
| 37 | `gminheapify` |
| 38 | `gminheap-sift-down` |
| 39 | `gmskrev` |
| 40 | `gnannsumkbn` |
| 41 | `gnannsumpw` |
| 42 | `gpad-edge` |
| 43 | `greplicate` |
| 44 | `gsort2sh` |
| 45 | `gsorthp-by` |
| 46 | `gsortins` |
| 47 | `gsortsh` |
| 48 | `gxpby` |
| 49 | `gxsadb` |

### Complex (`c*`) — 5 packages

| # | Package |
|---|---------|
| 1 | `cindex-of-column` |
| 2 | `cindex-of-row` |
| 3 | `clast-index-of-row` |
| 4 | `clinspace` |
| 5 | `creplicate` |

### Complex double (`z*`) — 6 packages

| # | Package |
|---|---------|
| 1 | `zcartesian-product` |
| 2 | `zcartesian-square` |
| 3 | `zindex-of-column` |
| 4 | `zindex-of-row` |
| 5 | `zlast-index-of-row` |
| 6 | `zlinspace` |
| 7 | `znancount` |
| 8 | `zreplicate` |

---

## 🎯 Recommended Picks (good first contributions)

> [!TIP]
> The following are straightforward packages to implement, following the pattern of existing ndarray modules like [`daxpb`](https://github.com/stdlib-js/stdlib/tree/develop/lib/node_modules/%40stdlib/blas/ext/base/ndarray/daxpb):

**Summation variants** (simple, well-patterned):
- `dapxsumkbn`, `dapxsumkbn2`, `dapxsumors`, `dapxsumpw`
- `sapxsum`, `sapxsumkbn`, `sapxsumkbn2`, `sapxsumors`, `sapxsumpw`
- `gapxsum`, `gapxsumkbn`, `gapxsumkbn2`, `gapxsumors`, `gapxsumpw`
- `dnancount`, `snancount`, `znancount`
- `dnannsum`, `dnannsumkbn`, `dnannsumkbn2`, `dnannsumors`, `dnannsumpw`
- `gnannsumkbn`, `gnannsumpw`
- `dsapxsum`, `dsapxsumpw`, `sdsapxsum`, `sdsapxsumpw`
- `gasumpw`
- `dsnannsumors`

**Utility operations** (simple pattern):
- `dxpby`, `gxpby` — x plus b*y
- `dwaxpb`, `swaxpb` — weighted a*x+b
- `dmskrev`, `smskrev`, `gmskrev` — reverse with mask
- `dreplicate`, `sreplicate`, `greplicate`, `creplicate`, `zreplicate`

> [!IMPORTANT]
> Always double-check the [open PRs list](https://github.com/stdlib-js/stdlib/pulls?q=is%3Aopen+%22blas%2Fext%2Fbase%2Fndarray%22+in%3Atitle) before starting work — new PRs may be opened at any time.