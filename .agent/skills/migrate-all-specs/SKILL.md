---
name: migrate-all-specs
description: >-
  Continuously run the jersyman to my-shop migration one spec after another non-stop.
  Use when asked to run all remaining migration specs sequentially, verifying each spec
  is complete, opening a PR from a feature branch into main, waiting for CI, squash-merging,
  writing an implementation report in docs/spec_implementation_reports/, updating TRACKER.md,
  and immediately advancing to the next spec.
---

# migrate-all-specs

Continuously execute the `jersyman` → `my-shop` migration specs (`00` through `17`) **one spec after another, non-stop**, building each spec via [migrate-spec](../migrate-spec/SKILL.md) until every spec in `docs/migration/TRACKER.md` is `✅` (or a hard blocker is reached).

## Fixed Paths & Tooling

| | |
|---|---|
| Legacy repo (docs & source of truth) | `C:\Users\gopak\OneDrive\Documents\personal project\first_project` |
| New repo (`my-shop`) | `C:\Users\gopak\OneDrive\Documents\personal project\my-shop` |
| Tracker | `C:\Users\gopak\OneDrive\Documents\personal project\first_project\docs\migration\TRACKER.md` |
| Implementation reports | `C:\Users\gopak\OneDrive\Documents\personal project\first_project\docs\spec_implementation_reports\<NN>-<name>.md` |
| Specs | `<legacy>\docs\migration\specs\*.md` |
| Per-spec procedure | `C:\Users\gopak\OneDrive\Documents\personal project\first_project\.agent\skills\migrate-spec\SKILL.md` |
| GitHub repo & base branch | `gopakumar-k-a/my-shop`, base branch `main` |
| GitHub account | `gopakumar-k-a` (`gopak9145@gmail.com`) |

For GitHub PRs, checks, and merges, use whichever authenticated client is available:
1. **GitHub CLI (`gh`)**: run `gh` (or `"C:\Program Files\GitHub CLI\gh.exe"` on Windows if `gh` is not on `PATH`). Confirm `gh auth status` shows active account `gopakumar-k-a`.
2. **GitHub MCP (`github-personal`)**: if `mcp__github-personal__*` tools are available, confirm `get_me` returns `gopakumar-k-a`.

Never use a different GitHub account.

## Non-Negotiable Rules

1. **Always work in a feature branch.** Every spec uses its own branch `spec/<NN>-<name>` (for example `spec/01-auth-account`). Never commit spec implementation code directly to `main`.
2. **Always use `main` as the base branch.** Every feature branch is created directly from an up-to-date `main`, and every PR targets `--base main`. Never stack one spec's feature branch on top of another unmerged spec branch.
3. **Verify before PR, merge before advancing.** A spec is only done after local verification passes (`lint`, `typecheck`, `test`, `build`, and `test:e2e` where applicable), a new PR into `main` is opened, GitHub CI checks pass, the PR is squash-merged into `main`, `main` is pulled locally, an implementation report is written under `docs/spec_implementation_reports/`, and `TRACKER.md` is updated to `✅`.
4. **Run non-stop between specs.** Do not pause to ask for confirmation between specs when checks pass and `main` is clean. Immediately move to the next `⬜` spec in `TRACKER.md`.
5. **Preserve 1:1 legacy UI & UX parity.** Build all remaining pages (and Spec `17` parity retrofit) to match the exact visual design, layout structure, theme stylesheets/assets, and UX flows of `first_project` (`views/user/*.ejs` with `public/style.css` + `public/css/*`, and `views/admin/*.ejs` with `public/admin-assets/css/main.css`), implemented as React/Next.js components while keeping all security, transactional, XSS, and API invariants intact.

## Loop Procedure

Repeat the cycle below for each spec in order (`00` → `17`):

### 1. Sync `main` and Select the Next Spec

1. Read `docs/migration/TRACKER.md`.
2. Check `<new>\` git state:
   - Run `git -C "<new>" status`. If there are uncommitted user changes or `main` has diverged unpushed commits, **stop** and report to the user.
   - Ensure you are on `main` and up to date:
     `git -C "<new>" switch main` and `git -C "<new>" pull --ff-only`.
3. Pick the next spec in build order (`00` through `17`):
   - If any spec is `🚧` (in progress) and its branch `spec/<NN>-<name>` exists locally or on `origin`, switch to it (rebased/updated against `main` if needed), verify what remains, finish and merge it before starting the next `⬜` spec.
   - Otherwise, select the lowest-numbered spec whose status is `⬜`.
   - If all specs `00`–`17` are `✅`, verify `main` passes all checks and finish with a summary.
4. For any earlier spec already marked `✅` whose completion is in doubt (or when starting a run), verify its PR is `MERGED` into `main` and `npm run lint`, `npm run typecheck`, `npm test`, and `npm run build` pass on `main` before branching the next spec.

### 2. Branch Off `main` and Develop the Spec (via `migrate-spec`)

For all per-spec development work, **read and follow `C:\Users\gopak\OneDrive\Documents\personal project\first_project\.agent\skills\migrate-spec\SKILL.md`**, specifically:
- **Section 2 (Check it's ready to build):** verify prerequisite specs are `✅`, `my-shop` is clean on `main`, apply spec defaults for open owner decisions, and mark the spec `🚧` in `TRACKER.md`.
- **Section 3 (Read before writing):** read the entire spec, `00-architecture.md`, `01-data-model.md`, every listed legacy source file, and the existing `my-shop` files you will touch (fixing the spec in `first_project` if legacy code contradicts it).
- **Section 4 (Build):** create `spec/<NN>-<name>` directly from `main` (`git -C "<new>" switch -c spec/<NN>-<name>`) and build in the exact order defined in `migrate-spec` (`packages/shared` → `apps/api` → API Vitest tests → `apps/web` → Playwright E2E tests), committing logical steps on the feature branch.

### 3. Verify the Spec Is Completed (via `migrate-spec` Section 5)

Follow **Section 5** of [migrate-spec](../migrate-spec/SKILL.md): run `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`, and `npm run test:e2e` from `<new>`, and verify every acceptance criterion maps to a passing test (or explicit manual check only when untestable).
- *Windows Playwright note:* if local Windows blocks launching `chrome-headless-shell.exe` with `spawn UNKNOWN`, verify non-browser E2E/API checks pass locally and require CI's Playwright job on the PR to be green before merging.
- Confirm `git -C "<new>" branch --show-current` is `spec/<NN>-<name>` and the working tree is clean.

### 4. Create PR Against `main`, Wait for CI, and Merge (via `migrate-spec` Sections 6–7)

Follow **Sections 6 and 7** of [migrate-spec](../migrate-spec/SKILL.md) (with `main` always as `--base main`), using `gh` CLI (`gh` or `"C:\Program Files\GitHub CLI\gh.exe"`) when `mcp__github-personal__*` is unavailable:
1. Push `spec/<NN>-<name>` to `origin` and open a **new PR** targeting `main` using the PR body template in `migrate-spec` Section 6.
2. Watch CI checks (up to ~20 minutes). Fix any failures on `spec/<NN>-<name>`, push, and re-verify; if stuck/blocked by missing secrets or external infra, leave the PR open, mark `⏸️` in `TRACKER.md` with the reason, and **stop** to notify the user.
3. Once all checks are green, **squash-merge** the PR into `main` (`Spec <NN>: <title>`), delete the remote and local feature branch, and run `git -C "<new>" switch main && git -C "<new>" pull --ff-only`.

### 5. Write Implementation Report, Update Tracker (via `migrate-spec` Section 8), and Continue Non-Stop

1. In `first_project`, create `docs/spec_implementation_reports/<NN>-<name>.md` documenting the completed and merged spec:
   - **Header:** Spec number & title, link to `docs/migration/specs/<NN>-<name>.md`, branch (`spec/<NN>-<name>`), PR link (`[#N](https://github.com/gopakumar-k-a/my-shop/pull/N)`), merge date, and CI status.
   - **What was implemented:** Changes across `packages/shared`, `apps/api`, `apps/web`, and tests added.
   - **Acceptance criteria & verification:** Each criterion mapped to its passing test file/test name (or manual check), plus the results of `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`, and `npm run test:e2e` / CI Playwright.
   - **Decisions & follow-ups:** Legacy defects fixed, defaults used for open owner decisions, stubs left for later specs, and any spec corrections made.
2. Follow **Section 8** of [migrate-spec](../migrate-spec/SKILL.md) to update `docs/migration/TRACKER.md` to `✅` with branch, PR link, today's date, and phase completion note if applicable.
3. Stage and commit **only** `docs/migration/` (including `TRACKER.md` and any spec corrections) and `docs/spec_implementation_reports/<NN>-<name>.md` to `first_project` `main` (e.g. `docs(migration): spec <NN> <name> merged (my-shop#N)`), leaving any unrelated uncommitted files untouched, and push.
4. Immediately loop back to **Step 1** for the next spec until all specs are `✅`.
