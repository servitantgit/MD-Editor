# Next steps (after Vite phase 1)

**Status checked against `main` at `140ab50e35c4d39a8e58bcd6e9444978700d8d6e`.**
The migration hygiene items below have been reviewed against the current source.
This is a source/documentation check, not a claim that production environment
settings or the live deployment were tested.

## Priority A — migration hygiene

1. **User-facing core-library error copy — reviewed**
   - The previous CDN-specific error wording was not found in the current
     `js/app.js` source. Core libraries are imported through `js/vendor.js`
     and Vite. Reopen this item only if a regression reintroduces CDN wording.

2. **CI workflows — verified**
   - `.github/workflows/test.yml` starts Vite, installs Playwright Chromium,
     waits for port 8080, then runs `python e2e_smoke_test.py`.
   - No separate `.github/workflows/e2e.yml` exists on the current branch.

3. **E2E CDN mocks — reviewed**
   - There is no `CDN_MOCKS` list for the core libraries.
   - The harness injects a Mammoth test double for DOCX viewer checks. The
     application itself lazy-loads Mammoth and SheetJS from npm-built Vite
     chunks; no runtime CDN is required. The obsolete Mammoth jsDelivr route
     has been removed from the harness.

4. **Architecture and migration documentation — updated**
   - README, landing-page footer, and this detail file now describe Vite,
     npm-loaded core libraries, lazy Mammoth/SheetJS chunks, and browser-based
     Print / Save as PDF consistently.
   - Historical html2pdf regression notes remain in `AGENTS-DETAIL.md`, but
     are explicitly marked as historical and not current implementation advice.

## Priority B — product / quality

5. **Independent E2E scenarios — implemented**
   - `e2e/harness.py` provides `run_isolated()`.
   - `e2e/scenarios_main.py` and `e2e/scenarios_commit_search.py` run as
     separate browser sessions through `e2e_smoke_test.py`.

6. **On-demand office libraries — implemented**
   - Mammoth and SheetJS are lazy-loaded with Vite dynamic imports from npm.
   - `html2pdf` is unused; PDF output uses `js/print-export.js` and the
     browser print dialog.

7. **Preview OAuth environment — documentation present; dashboard unverified**
   - `README-CLOUDFLARE.md` documents the Preview variables and callback URLs.
   - The repository does not expose Cloudflare dashboard secret values, so
     actual `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` configuration for
     Preview cannot be verified from source. Check in the Cloudflare dashboard
     when changing or validating deployment configuration.

## Priority C — Vite phase 2 (optional, not part of migration hygiene)

8. Replace remaining `window.EasyMDE` / `window.marked` / … usage with real
   ES imports module-by-module.
9. Tree-shaking / drop unused highlight.js languages if bundle size matters.
10. Consider `experiment/cm6` only after a separate assessment; do not mix it
    into migration-hygiene work.

## Separation rules

| Track | Why separate |
|---|---|
| Migration hygiene | Reviewed and synchronized on current `main`; reopen only for a concrete regression |
| Vite phase 2 | Touches editor call sites and needs its own tests |
| CM6 experiment | Feature work; must not destabilize the stable editor |

## Phase 1 closure

- [x] Core libraries load through Vite/npm, not a runtime CDN.
- [x] Unit and browser test workflows use the Vite dev server.
- [x] E2E scenarios use isolated browser sessions.
- [x] Mammoth and SheetJS use lazy npm chunks; html2pdf is no longer used.
- [x] README, landing-page footer, and agent documentation match the current
      architecture and PDF export path.
- [ ] Verify Preview OAuth secrets in the Cloudflare dashboard when access to
      that dashboard is available.
