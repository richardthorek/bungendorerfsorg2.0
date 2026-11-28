# Monthly check, November 2026

## Dependabot PRs

- **#133** bumps `follow-redirects`, a transitive dependency pulled in through the HTTP client stack.
- **#134** bumps `msal-node` in `/api`, the Microsoft auth library used by the Functions layer.

Both are superseded by the dependency changes on branch `claude/optimistic-archimedes-evii81`. The owner should close them or merge them after this branch lands. Neither has been merged by this work.

## Audit gate failure

The root `npm audit --omit=dev --audit-level=moderate` gate in CI failed on `main` because of advisories against `body-parser` and `qs`. That blocks the production deploy job, since the gate runs before it.

On this branch the root audit passes: `npm audit --omit=dev --audit-level=moderate` reports 0 vulnerabilities in the working tree. Status: fixed on branch `claude/optimistic-archimedes-evii81`, pending review. It is not merged.

## What the branch changes

- Dependency updates in the root and `/api` package manifests and lockfiles.
- Node 22 for the API runtime (`apiRuntime` pin in the SWA platform settings).
- Docs: `master_plan.md` reconciled (axe-core step is advisory, service worker lifecycle verified locally, maintenance status added) and the Lighthouse local baseline in `docs/current_state/ui-baseline.md` section 6.

Open items before merge:

- The new `/api` audit step is advisory (`continue-on-error`). Its three moderate `@opentelemetry/instrumentation-http` findings have no non-breaking fix. Making it blocking again needs the owner to choose an override tested in staging, or a recorded accepted-risk note.
- CI and the weekly audit now run Node 22, and the `/api` audit step is in `ci.yml`.

## Verified locally (2026-11-28)

- Service worker: headless Chromium via Playwright against `node server.js` on localhost:3000. The worker reached `activated` and controlled the page. Cache `bungendore-rfs-shell-v3` was created with the app-shell assets. An offline reload (`setOffline(true)`) rendered the header, nav and main content.
- `/sw.js` served locally with `Cache-Control: public, max-age=0`. The production SWA config (`public/staticwebapp.config.json`) sets `no-cache` for this route. The local header is not the same.
- Lighthouse 13.6.0 against the same local serve (not the deployed site, not comparable to production). Results are in `docs/current_state/ui-baseline.md` section 6.
- Root audit gate: passes on the working tree (see above).

## Owner actions still needed

- Preview deploy smoke test of the branch: home page, members' area sign-in, live fire-data feeds.
- Merge order and the Dependabot close-or-merge decision for #133 and #134.
- Production Lighthouse run and the production axe-core scan (both still open in the baseline).
- Twilio Studio widget cut-over, Logic App and connection teardown, and removal of `AZURE_CALENDAR_WEBHOOK_URL`, as listed in `master_plan.md`.
- TfNSW Live Traffic Hazards key (`TFNSW_API_KEY`), which needs a human sign-up.
- Deletion of the disabled `formHandler` Logic App. Marked overdue in `master_plan.md`.
