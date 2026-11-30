# Regression on tag v1.0 (29 November 2026)

**Code:** tag `v1.0` = commit `4f04c03` (main after PRs #89–#104; no open PR). **Run by:** Kiệt (PB-41-10, before the freeze). **Databases:** tests on `RTS_DB_TEST` with `DB_NAME=RTS_DB_NOWRITE`; live checks on `RTS_DB_DEMO` and `RTS_HQ` of the demo stack. `RTS_DB` was not written.

This file records the regression on the tagged commit. `docs/sprint-4/Regression_Evidence_v1.0.md` in the repository is the earlier rehearsal of the same runbook on `a5f509b` (27 November).

## 1. Automated suites (temporary worktree of `4f04c03`)

| Suite | Command | Result |
|---|---|---|
| Middleware (pytest) | `docker compose run --rm --no-deps` with the repository mounted at `/repo`, `TEST_DB_NAME=RTS_DB_TEST`, `DB_NAME=RTS_DB_NOWRITE` | **1500 passed**, 0 failed, 0 skipped, 0 xfail (114.5 s) |
| hq-demo (pytest) | same, `HQ_DB_NAME=RTS_HQ_TEST` | **28 passed** |
| StaffApp.Tests | `dotnet test clients/staff-app/StaffApp.sln` | **131 passed**, 0 skipped |
| DemoPos.Tests | `dotnet test clients/demo-pos` | **159 passed**, 0 skipped |
| DemoConsole.Tests | `dotnet test clients/demo-console` | **229 passed**, 0 skipped |

## 2. Live checks on the demo stack

| Check | Result |
|---|---|
| `scripts/demo/reset_demo_db.ps1` | Database `RTS_DB_DEMO` ready: 30 products (6 categories, 5 each), stock STORE-DN1 1585 / STORE-DN2 1135 / STORE-DN3 765, 7,955 history transactions, 8 open alerts (Dairy and Bakery only), HQ `RTS_HQ` empty, forecast job ran |
| `scripts/demo/sprint2_smoke.py` | **ALL CHECKS PASSED** |
| `scripts/e2e/e2e_check.py --db RTS_DB_DEMO --hq-db RTS_HQ` | Every business step **PASS**: SALE, RETURN, SALE, CANCELLATION through the mTLS gateway with the expected stock after each; all four transactions ACKED in one batch; HQ delta sold 5 / returned 3 / net revenue 64,000. `sync_reconcile.py`: rule 2 (HQ totals = ACKED batch lines) PASS, rule 3 (each transaction in at most one batch) PASS, **rule 1 FAIL** for the 14 PB-52 SKUs whose opening stock is not 40/25/15 (known limitation: the script assumes the test-seed opening stock; real stock is correct) |
| Jobs `near-expiry`, `recommendation` | 8 open alerts (2 EXPIRED, 6 NEAR_EXPIRY); forecasts SURPLUS 54, SHORTAGE 30, BALANCED 6 (90 rows = 30 SKUs × 3 stores); 14 PENDING recommendations: 6 near-expiry discounts, 4 discounts of 10% (SKU-0025, SKU-0030 at two stores), 4 redistributions (SKU-0015, SKU-0017, SKU-0020, SKU-0022); reasons written in Vietnamese |
| Final reset | `RTS_DB_DEMO` left clean for the video: 30 products, 0 live transactions, HQ empty |

## 3. Environment note

The second reset stopped at the service start with `service "migrate" didn't complete successfully` because a stale `retailsync-migrate-1` container was left from an earlier run. `docker rm -f retailsync-migrate-1` followed by `docker compose up -d --force-recreate --wait middleware pos-gateway hq-demo` fixed it; the database work of the reset had already completed.

## 4. Outcome

No regression on `v1.0`. UAT issue #99 was closed by the Product Owner on 29 November; tag `v1.0` was pushed the same day. Known limitations:

1. Demo Console: when the window is maximized after it opens, the stock grid keeps its small height (PB-41-8, deferred); drag the splitter to resize it.
2. `scripts/sync_reconcile.py` rule 1 assumes the test-seed opening stock of 40/25/15, so on the PB-52 demo data it reports false differences for the 14 SKUs with other opening stock (42 of 90 store/SKU rows); rules 2 and 3 pass.
