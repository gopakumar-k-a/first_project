# Spec 12: Admin Login, Dashboard & Sales Report — Implementation Report

- **Spec:** [docs/migration/specs/12-admin-auth-dashboard.md](../migration/specs/12-admin-auth-dashboard.md)
- **Branch:** `spec/12-admin-auth-dashboard` (base: `main`)
- **Pull Request:** [#13](https://github.com/gopakumar-k-a/my-shop/pull/13)
- **Merged Commit:** `4fdbd45` (2026-12-15)
- **CI Status:** Passed (`ci`, run `49587597533`, `2m36s`)

## What Was Implemented

### `packages/shared`
- Added `packages/shared/src/admin.ts` with `ADMIN_SALES_PAGE_SIZE = 20`, `adminDashboardQuerySchema`, `adminSalesReportQuerySchema`, `adminSalesCsvQuerySchema`, and response types (`AdminDashboardResponse`, `AdminSalesReportResponse`, `AdminSalesReportSummary`, `AdminSalesReportItem`).

### `apps/api`
- Added admin login audit logging in `apps/api/src/modules/auth/auth.controller.ts` (`ADM-D11`) alongside unified login (`ADM-D2` / `AUTH-D11`).
- Added CLI admin management script (`apps/api/src/cli/admin.ts`) exposed as `npm run admin:create` and `npm run admin:grant` (`ADM-D4`).
- Created shared `apps/api/src/modules/admin/revenue.helper.ts` implementing consistent `Asia/Kolkata` (`+05:30`) date windows (`ADM-D8`), gross sales excluding cancelled-before-payment orders (`ADM-D5`), net revenue (`collected - refund`), and legacy pre-cutover refund estimation.
- Built `admin.dashboard.service.ts`, controller, and router (`GET /api/v1/admin/dashboard`, `GET /api/v1/admin/reports/sales`, `GET /api/v1/admin/reports/sales.csv`) mounted under `requireUser + requireAdmin`.

### `apps/web`
- Created `/admin/login` (`AdminLoginForm.tsx`) showing `"This account doesn't have admin access"` for non-admin users.
- Created guarded `AdminShell.tsx` and `apps/web/src/app/admin/(panel)/layout.tsx` (moved `/admin/coupons` under the admin panel shell cleanly).
- Built `/admin` (`AdminDashboardView.tsx`) with summary cards, IST year picker, Recharts monthly revenue LineChart, orders/users/products BarChart, and status PieChart donut (including `returned`).
- Built `/admin/reports/sales` (`AdminSalesReportView.tsx`) with presets (`Today`, `Last 7 days`, `Last 30 days`, `This month`), custom IST dates, CSV export link, print button, and 20/page table.

## Acceptance Criteria & Verification

- [x] Customer token returns `403 FORBIDDEN` across every `/api/v1/admin/*` route — `apps/api/src/modules/admin/admin.dashboard.test.ts`
- [x] Unknown email login returns `401`, never `500` — `admin.dashboard.test.ts`
- [x] Cancelled-before-payment order excluded from revenue; returned order refund subtracted — `admin.dashboard.test.ts`
- [x] Report `from=2026-03-01&to=2026-03-01` includes `23:30 IST` orders — `admin.dashboard.test.ts`
- [x] Year-isolated dashboard monthly series (`2026` excludes `2025`) — `admin.dashboard.test.ts`
- [x] CSV export matches all report rows and exact net revenue summary — `admin.dashboard.test.ts`
- [x] `/admin/login`, `/admin`, `/admin/reports/sales` flows — `apps/web/e2e/admin.spec.ts` (passed in CI run `49587597533`)

## Checks Run
- `npm run lint` — passed
- `npm run typecheck` — passed
- `npm test` — passed (`@my-shop/shared`: 6 tests; `@my-shop/api`: 18 files / 65 tests)
- `npm run build` — passed
- `npm run test:e2e` — passed in CI (`run 49587597533`)

## Defects Fixed, Defaults & Follow-ups
- **Legacy defects fixed:** `ADM-D2`..`ADM-D11`.
- **Advancing immediately to Spec 13 (`13-admin-catalog`).**
