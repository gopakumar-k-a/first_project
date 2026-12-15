---
name: migrate-spec
description: Build one jersyman → my-shop migration spec end to end. Reads a spec from docs/migration/specs/, implements its API and Next.js pages in the my-shop repo with tests, opens a pull request on GitHub (gopakumar-k-a/my-shop) through the github-personal MCP server, merges it once checks pass, and marks the spec done in docs/migration/TRACKER.md. Run only when the user types /migrate-spec.
argument-hint: "[path to spec, e.g. docs/migration/specs/02-catalog.md]"
disable-model-invocation: true
---

# migrate-spec

You're building **one spec** of the jersyman migration, from reading it to a merged PR. The user starts this deliberately, one spec at a time, so finish that spec properly rather than racing to the merge.

## Fixed facts

| | |
|---|---|
| Legacy repo (source of truth, mostly read-only) | `C:\Users\gopak\OneDrive\Documents\personal project\first_project` |
| Migration docs | `<legacy>/docs/migration/` (README, 00-architecture, 01-data-model, TRACKER, `specs/`) |
| New repo (where the code goes) | `C:\Users\gopak\OneDrive\Documents\personal project\my-shop` |
| GitHub | `gopakumar-k-a/my-shop`, base branch `main` |
| Git identity for both repos | `gopakumar-k-a` / `gopak9145@gmail.com` (already set per repo; verify, don't change global config) |
| GitHub API access | The **github-personal** MCP server (tools named `mcp__github-personal__*`). `gh` isn't installed. Never use a work account or any other GitHub MCP |

Use absolute paths. The new repo is outside this project's working folder, so `cd` in Bash won't persist; pass `-C` to git or use `cd "<path>" && …` in one command.

## 1. Work out which spec

1. If the user gave an argument (`$ARGUMENTS`), use it. A bare name like `02-catalog` or `catalog` means `docs/migration/specs/<match>.md`.
2. Otherwise use the spec file the user has **open or selected in the IDE** (the `ide_opened_file` / `ide_selection` context in their message).
3. If neither points to a file in `docs/migration/specs/`, ask which spec, listing the ones not yet ✅ in the tracker.

Say which spec you're building in one line before starting.

## 2. Check it's ready to build

Read `TRACKER.md`. Stop and explain (don't build) if:
- the spec is already ✅ (ask whether they want to redo or extend it);
- an **earlier** spec in the tracker isn't ✅. Specs build on each other (for example checkout needs cart, wallet and coupons). Name what's missing. If the user explicitly says to go ahead anyway, do so and note it in the PR;
- the spec isn't `00-foundation` and the my-shop repo doesn't have the foundation yet (no `apps/api`, `apps/web`, `packages/shared`).

Check the my-shop working tree: it must be clean and on `main`. Run `git -C <new> pull --ff-only`. If it's dirty or diverged, stop and show `git status`, because those are the user's changes.

Check the "Open owner decisions" table in the tracker. For any decision this spec depends on, use the default written in the spec and list it in the PR description under "Defaults used". Don't stop to ask unless the spec itself says the decision must be made first.

Set the spec's tracker row to 🚧 with the branch name (local edit for now; it's committed at the end).

## 3. Read before writing

Read, in this order:
1. The spec, all of it.
2. `00-architecture.md` and `01-data-model.md`. They set conventions the spec doesn't repeat (error format, auth, ids instead of array positions, money in whole rupees, Zod in `packages/shared`, legacy-compatible schemas).
3. Every **legacy source file** the spec lists (controllers, models, AND **legacy EJS views** under `views/user/*.ejs` / `views/admin/*.ejs` plus referenced theme CSS in `public/style.css`, `public/css/*`, `public/admin-assets/css/main.css`), so you know both the real backend behaviour AND the exact UI/UX layout, styling, and user flow.
4. The existing my-shop code you'll touch, so you follow its patterns rather than inventing parallel ones.

If the legacy code contradicts what the spec says the legacy app does, the code is right: fix the spec's description (in `first_project`) and mention it in the PR. If you want to **deviate** from a spec decision, don't do it silently. Either follow the spec, or stop and ask.

## 4. Build

Create the branch: `git -C <new> switch -c spec/<NN>-<name>` (for example `spec/02-catalog`).

Build in this order, because the pages depend on real endpoints and the rules must hold on the server whatever the page does:
1. **Shared:** Zod schemas, types and constants in `packages/shared`.
2. **API:** model changes (add-only), service (business rules), controller, routes, mounted under `/api/v1`. Admin routes go on the admin router, which already requires admin.
3. **API tests:** one or more tests per acceptance criterion that the API can check. Use mongodb-memory-server; never a real database.
4. **Web:** pages, components, server-side data fetching, loading, empty and error states, redirects from legacy URLs listed in the spec — built for **1:1 UI and UX parity** with `first_project`:
   - Match the exact visual appearance, layout, colors, typography, navigation structure (`views/user/header.ejs`, `footer.ejs`, `userSidebar.ejs`, `views/admin/sideNav.ejs`, `header.ejs`), component hierarchy, and step-by-step UX flows of the corresponding `first_project` `.ejs` templates (Limupa storefront styling from `public/style.css` + `public/css/*` for storefront pages; Evara admin styling from `public/admin-assets/css/main.css` for `/admin/*` pages).
   - Keep Next.js App Router React state, JSX XSS escaping, server-authoritative pricing/totals, and Zod validation intact; implement interactive widgets (carousels, zoom/gallery, tabs, confirmation dialogs) as clean React components rather than running jQuery DOM-mutating plugins (`owl.carousel`, `nice-select`, `meanmenu`) over React-managed DOM.
   - Replace broken legacy patterns noted in the spec (e.g. unauthenticated client mutations or missing error handling) without changing the visual design or user journey unless a defect table entry explicitly requires a UX change.
5. **Web tests:** Playwright for the criteria that are about pages.

Stay inside this spec's scope. If it needs something from a later spec, build the smallest stub that later spec can replace, and say so in the PR. Don't port code that the spec says to drop.

Don't commit secrets, `.env` files, or real customer data. Don't point anything at the production database.

Commit in logical steps as you go (for example "api: catalog endpoints", "web: shop page"). Every commit message ends with:

```
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 5. Verify locally

From the my-shop root run `npm run lint`, `npm run typecheck`, `npm test` and `npm run build` (and the Playwright tests if this spec added any). Fix failures properly. Don't skip, delete or weaken a test to get green; if a test is wrong, say why when you change it.

Then go through the spec's acceptance criteria one by one and note which test covers each. Any criterion with no test either gets one, or is listed in the PR as "checked manually: how" (only for things a test really can't check).

## 6. Open the pull request

Push: `git -C <new> push -u origin spec/<NN>-<name>`.

Load the GitHub tools with ToolSearch (query `+github-personal pull request`), then confirm with `get_me` that you're acting as **gopakumar-k-a**. If it's another account, stop.

Create the PR into `main`. Title: `Spec <NN>: <title from the spec heading>`. Body:

```markdown
Implements [docs/migration/specs/<file>](https://github.com/gopakumar-k-a/first_project/blob/main/docs/migration/specs/<file>).

## What's in it
- API: … (endpoints added)
- Web: … (pages added, noting legacy `.ejs` view parity)
- Shared: …

## Acceptance criteria
- [x] <criterion> (test: `<file> › <test name>`)
- [x] …

## Legacy defects fixed
<IDs from the spec, one line each>

## Defaults used for open decisions
<or "None">

## Not in this PR / follow-ups
<stubs, anything deferred, spec corrections made in first_project>

🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## 7. Wait for checks, then merge

Read the PR's check status through the MCP server. If checks are still running, wait (run `sleep 90` with `run_in_background` and re-check when it finishes) for up to about 20 minutes.

- **Failing:** read the failure, fix it on the branch, push, and wait again. Same rule as before: fix the cause, don't weaken the test.
- **Still not finished after ~20 minutes, or failing for a reason you can't fix** (for example a missing repository secret): don't merge. Leave the PR open, set the tracker row to ⏸️ with the reason, and tell the user what's needed.
- **All passing** (or the repo has no checks yet, which is only expected before spec 00 adds CI): **squash-merge** the PR through the MCP server, with the PR title as the commit title.

The user asked for merging to be part of this skill, so merge without asking again **when checks are green**. Never merge with failing checks, and never force-push `main`.

After merging: `git -C <new> switch main && git -C <new> pull --ff-only`, then delete the branch locally and on GitHub (`git -C <new> push origin --delete spec/<NN>-<name>`).

## 8. Update the tracker

In `first_project`, set the spec's row in `docs/migration/TRACKER.md` to ✅ with the branch, the PR link (`[#N](https://github.com/gopakumar-k-a/my-shop/pull/N)`), today's date, and a short note if anything was deferred. If the phase is now complete, say so in the Notes column of its last spec.

Commit only the docs changes (the tracker plus any spec corrections) to `first_project` `main`, with a message like `docs(migration): spec 02 catalog merged (my-shop#N)` and the same Co-Authored-By trailer, and push. If `first_project` has other uncommitted changes, leave them alone and stage only `docs/migration/`.

## 9. Report

Reply briefly:
- PR link and merge status.
- Which acceptance criteria are covered by tests, and anything checked manually.
- Defaults used for open decisions, stubs left for later specs, spec corrections.
- The next spec in the tracker.
