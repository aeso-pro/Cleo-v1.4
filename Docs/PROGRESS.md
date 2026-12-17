# Cleo Overhaul — Progress
MODE: GATED          LAST UPDATED: 2026-11-19 07:10 Asia/Manila
PLATFORM: current stack · Supabase (prod: ntbkbvlsgymupjdpuvob, staging: none yet) · Hostinger (plan: see CURRENT_STATE.md)

The loop's instructions are in [`Docs/overhaul/SUPERPROMPT.md`](overhaul/SUPERPROMPT.md). To resume in a new session, paste that file into Claude Code at the repository root.

| # | Phase               | Branch                                   | Status      |
|---|---------------------|------------------------------------------|-------------|
| 1 | System Architecture | cleo-overhaul/phase-1-architecture       | IN_PROGRESS (paused: owner prioritised the frontend) |
| 2 | Frontend            | cleo-overhaul/phase-2-frontend           | DONE — merged to `main` by the owner 2026-11-20; Apache 301 check still needs a staging subdomain |
| 3 | Functions           | cleo-overhaul/phase-3-functions          | NOT_STARTED |
| 4 | Backend             | cleo-overhaul/phase-4-backend            | NOT_STARTED |
| 5 | Database            | cleo-overhaul/phase-5-database           | NOT_STARTED |
| 6 | Cybersecurity       | cleo-overhaul/phase-6-security           | NOT_STARTED |
Statuses: NOT_STARTED, IN_PROGRESS, WAITING (hard gate), BLOCKED, DONE

## CONFIG (resolved)
| Key | Value | Source |
|---|---|---|
| MODE | GATED | Owner, 2026-11-19 |
| PRODUCTION_URL | https://cleopos.online (Hostinger) | Owner, 2026-11-19. The app is live on GitHub Pages in the meantime (interim host). |
| STAGING_URL | none yet | Owner creates a Hostinger staging subdomain before Phase 2 |
| SUPABASE_PROD_REF | ntbkbvlsgymupjdpuvob | `supabase/config.toml:2` |
| SUPABASE_STAGING_REF | none yet | Owner creates a staging project or enables branching before Phase 2 |
| SUPABASE_PLAN | see `Docs/architecture/CURRENT_STATE.md` | Read from the dashboard in Phase 1 |
| HOSTINGER_PLAN | see `Docs/architecture/CURRENT_STATE.md` | Read from hPanel in Phase 1 |
| HOSTINGER_DEPLOY | see `Docs/architecture/CURRENT_STATE.md` | `Docs/DEPLOY_HOSTINGER.md` documents a File Manager ZIP upload |
| MAIL_DOMAIN | cleopos.online | |
| ARCHITECTURE | `Docs/architecture/Cleo-POS-System-Architecture-Design.pdf` | Copied from the owner's file, 2026-11-19 |
| BRANCH_PREFIX | cleo-overhaul | |

## REPOSITORY CONVENTIONS FOR THIS LOOP
- **`docs/` means `Docs/`.** The repository keeps its documents in `Docs/` (capital D). Windows treats both spellings as one folder and `.htaccess` blocks both, so every `docs/...` path in the superprompt is written to `Docs/...`.
- **The repository is public.** GitHub Pages serves the repository's files, including `Docs/`. Exploitable security detail (live settings, specific weaknesses with file and line) goes in the git-ignored `Docs/private/` folder. Committed documents refer to those items as `S-n` with a severity and an owning phase.
- **No build, lint or type-check exists yet.** `index.html`, `cleo-edge.html`, `cleo-platform.html`, and `admin/index.html` are built files edited directly; after editing them, run `node tools/update-security.js`. Tests: `supabase/tests` (`npm test`).

## CURRENT PHASE CHECKLIST (Phase 2 — Frontend)
Skills: Impeccable (critique, audit; then distill, quieter, typeset, layout, animate, polish, harden), Taste Skill `design-taste-frontend`, Emil Kowalski `apple-design`, `animate`, `review-animations` — installed. **Not installed:** UI/UX Pro Max (`/ui-ux-pro-max`), Emil `choreograph` and `animation-performance`; continuing without them (superprompt Phase 2 allows this).
- [x] 1a. Inventory every gridbox pattern and the current fonts → `Docs/design/GRIDBOX_REMOVAL.md`
- [x] 1b. Before-screenshots at 375, 768, 1024, 1440 px, light and dark (landing, sign-in, Owner, Back Office, Terminal, setup/plans) → `Docs/design/BEFORE/` (44 images, demo data only)
- [x] 1c. Impeccable critique (dual-agent) and audit → `Docs/design/AUDIT_BEFORE.md` (app 26/40 + 12/20; landing 22/32 + 14/20; snapshots in `.impeccable/critique/`)
- [x] 2. `Docs/design/DESIGN_GUIDELINES.md` (sections A–F, page structure, route map, checklist; AA pairs computed)
- [x] 3. Token stylesheet; remove every gridbox pattern and its unused CSS/JS (remaining items moved into step 4)
  - [x] 3a. `styles/tokens.css` written from the guidelines (fonts, type, space, radii, light/dark/system colours, glass with all four fallbacks, motion, browser surfaces). **Not linked into any page yet.**
  - [x] 3b. `styles/tokens.css` linked from `index.html`, `landing.html`, `admin/index.html`; added to `sw.js` FILES and to `tools/build-app-web.js` (Electron/Android copies). The app's and admin's old `:root` token blocks are replaced by aliases of the new tokens (no new colours); `applyBrand` now sets `--accent-pressed`, `--accent-text`, `--accent-fill`. The landing aliases its tokens but stays dark until its rebuild.
  - [x] 3c (app). Removed from `index.html`: `Ripple`, `ambient` (lit grid), `gridMark`, `emblem3d` (WebGL), `LiquidGlass` (SVG refraction), the pointer sheen, grain, rim bevels, accent glows and every call site (~74 KB). Loading screen = static emblem + spinner (default wait 3.4 s → 1.2 s); sign-in art = static emblem on wide screens. `node --check` passes on all inline scripts; `update-security.js --check` passes; headless check: sign-in, Owner (charts render), Back Office, Terminal, landing load in light and dark.
  - [x] 3c (rest) done in step 4: selection rings, the framed Terminal stage, plan tier looks and the old landing grid/trace/ports are gone. Owner direction later brought back Liquid Glass refraction and, on the landing's last page only, the lit grid with its ripple and lit logo (justified in `Docs/design/AUDIT_AFTER.md`).
- **Resume point:** Phase 2 is complete locally and waits for owner review. Next: the owner creates the Hostinger staging subdomain (then run the `curl -sI` table in `Docs/design/CLEAN_URLS.md`), or says to resume Phase 1 / start Phase 3. Tooling notes: AFTER captures used a headless-Edge CDP script (demo sign-in with any password and any 6-digit code except 000000; wait for `#lg-email`; register the Terminal by clicking `.bcard[data-id="bgc"]` then `[data-reg]` when "Register this terminal" shows; staff `[data-s="c1"]`, PIN as key events, `[data-open]`). Do not run `tools/update-security.js` while a capture runs: `tools/serve.js` reads the CSP from `.htaccess` on every request.
- [x] 4. Rebuild `landing.html` and `index.html` (keep IDs, data attributes, form names and Supabase calls; selling screens never block on Supabase)
  - [x] 4a. **Landing rebuilt** (895 KB → 83 KB): follows the system theme; glass nav bar; specific headline ("The point of sale that keeps selling offline."); the real Terminal shown large with three drifting, draggable glass panes that refract it; Terminal / Owner Dashboard / Back Office rows with fresh screenshots of the restyled app (`assets/landing/*-{light,dark}.jpg`, ~110 KB each, demo data) and a larger-screen viewer; offline demo, pricing (identical solid cards, one "Recommended" with the filled button), feature comparison, downloads, FAQ, closing, footer with the Aeso logo. Removed: lit grid, trace, ports, ripples, lit-matrix marks, DOM screen captures (`#screen-data`), the always-dark ground, outward arrows on same-site links. Pricing, comparison, menu, offline toggle and release-version logic kept. Checked at 1440 and 375 px in light and dark: no horizontal overflow, no script errors. `tools/capture-screens.js` (wrote the old `#screen-data`) is now unused.
  - [x] 4b. App components: red-ring selection → tinted fill and accent label (8 controls; the setup step's current dot is a filled accent circle); **the Terminal fills the window** (no device bezel; the preview bar only with `?dev`; the canvas follows the window at 94–150% of the 1280×800 design, at least 1024×640 logical: Charge measured 360×60 at 1280×800, 338×56 at 1024×768, 486×81 at 1920×1080); plan tier looks removed (identical cards; the plan tab no longer drawn in sidebars or the Terminal rail); quick cash amounts sorted ascending after "Exact"; success badge and calendar chip without coloured glow or side stripe. The gridbox search (GRIDBOX_REMOVAL §6) now finds nothing in `index.html` or `landing.html`. Impeccable detector after: 15 findings (landing: device-frame shadows and pane padding are deliberate or false positives; skeleton shimmer and status dot false positives), the coloured glows, empty image source and side stripe fixed.
  - [ ] 4c (optional polish, not blocking; deferred, see AUDIT_AFTER "Open items"): KPI strips as large numbers grouped by spacing; payment sheet with tender first and tip behind a setting (tip behaviour is a Phase 3 decision).
- [x] 5. Clean URLs in `.htaccess` with 301s from every `.html`; internal links, canonical, sitemap, service worker; Auth redirect URL list (staging values; production values for the owner) → `Docs/design/CLEAN_URLS.md`. Checked locally on `tools/serve.js` (all routes, 301s with query kept, 404 page, service worker install through 301s, 67/67 database tests). **Pending staging:** the same `curl -sI` table on Apache and a password-reset email end to end; Supabase redirect URLs are listed for the owner, not applied (production read-only).
- [x] 6. Verify DONE WHEN → `Docs/design/AUDIT_AFTER.md`, screenshots in `Docs/design/AFTER/` (54 + 3 forced colours; 0 sideways overflow, 0 `.html` links, no exceptions). Gridbox search: only owner-directed items remain (Liquid Glass refraction; the last page's lit grid and ripple). AA: 119 of 128 token pairs pass; the 9 others are `--label-3` (disabled/decorative only) and the dark brand red as a labelled fill. Auth return paths: `node tools/check-auth-paths.mjs` 18/18. Re-audit: app 26→28/40 and 12→15/20, landing 22→26/32 and 14→18/20; every detector finding fixed or justified. Fixed during verification: legal reader links, admin return address, signal lines over phone text, background-tab grid error, forced-colours support (new), heading order, four text tokens. **Waiting:** 301s on Apache (no staging subdomain).
- Blocked until the owner creates them: Hostinger staging subdomain (301 tests on Apache) and a Supabase staging project (Auth redirect URLs). Local checks run on `tools/serve.js` in the meantime.

## PHASE 1 CHECKLIST (paused — System Architecture)
- [x] 0. Create the branch from `origin/main` (ffdef82), copy the architecture PDF into `Docs/architecture/`, save the superprompt as `Docs/overhaul/SUPERPROMPT.md`, ignore `Docs/private/`, create this file
- [x] 1. Read the architecture end to end (pdftotext + pymupdf tables and page renders; all 28 pages)
- [x] 2. Write `Docs/architecture/CLEO_ARCHITECTURE.md` (faithful Markdown + "Platform mapping")
- [~] 3. Write `Docs/architecture/CURRENT_STATE.md` — repository inventory, public DNS/headers and public Auth settings done; live dashboard and hPanel passes deferred (list in CURRENT_STATE §9)
- [ ] 4. Write `Docs/architecture/GAP_ANALYSIS.md` (7 principles + 12 modules, ordered by risk)
- [ ] 5. Write ADR-011 to ADR-015 in `Docs/architecture/adr/`
- [x] 6. Write `CLAUDE.md` at the repository root
- [ ] 7. Verify DONE WHEN, write the phase report, push the branch

## DECISIONS AND CONFLICTS LOG
The nine conflict decisions from the owner's *Cleo Change Plan and Execution Prompts* (v2.0, section 5) are carried by the superprompt. Recorded here so every phase can cite them:
- 2026-11-19 · all · **Cloud POS vs offline-first** — back office and owner's dashboard stay cloud-first on Supabase; terminal screens keep selling offline through a local outbox that syncs through Edge Functions — Principle 1, ADR 001 — ADR-011.
- 2026-11-19 · all · **Architecture's NestJS, Redis, containers, Terraform and React Native vs the fixed platform** — current stack, Supabase and Hostinger are fixed; principles apply through the platform mapping; a real limitation is gate G6 — Section 11, ADR 008 (superseded) — ADR-012.
- 2026-11-19 · all · **"Never store sensitive data in the browser" vs offline sales and the login session** — only pending sale records in IndexedDB, cleared after cloud acknowledgement; the Supabase session follows a documented policy; never passwords, card data or ID numbers — Sections 5.2, 9.3 — ADR-013.
- 2026-11-19 · 2 · **Liquid Glass vs readable text** — glass on navigation and overlays only; content stays solid; solid fallbacks for reduced transparency, more contrast and browsers without backdrop-filter — Section 3.2.
- 2026-11-19 · 4 · **Removing unused code vs functions not yet built** — delete only items the Functions audit marks REMOVE or that are proven unused; database objects only through migrations; never drop financial or audit tables — ADR 002.
- 2026-11-19 · all · **Scanning the live server vs production safety** — Hostinger and Supabase production are read-only to Claude; Claude deploys to staging only; each phase ends with production steps for the owner — Section 10.2.
- 2026-11-19 · 6 · **"Never expose API keys" vs Supabase's browser key** — the frontend holds only the project URL and the publishable key; secret keys live in Edge Function secrets, Vault or a local `.env`; Phase 6 moves to the new key types — Section 9.4.
- 2026-11-19 · 5 · **Capacity targets vs the current Supabase plan** — load test on staging; if the plan or compute falls short, document it and stop at G8; PITR and read replicas are owner decisions — Sections 7.6, 14.1.
- 2026-11-19 · 6 · **Hostinger mail as the Supabase Auth sender** — a dedicated Hostinger mailbox as custom SMTP with SPF, DKIM and DMARC; check sending limits, G6 if too low — Section 9.3.

Phase 1 entries:
- 2026-11-19 · 1 · **`docs/` vs `Docs/`** — the superprompt names `docs/`; the repository uses `Docs/` and the filesystem is case-insensitive — all handoff documents go in `Docs/`.
- 2026-11-19 · 1 · **ADR folder** — the architecture (section 12) suggests `docs/adr/NNN-title.md`; the superprompt says `docs/architecture/adr/` — ADRs go in `Docs/architecture/adr/`, numbered from 011 to continue the architecture's 001–010.

## OWNER DECISIONS
- 2026-12-18 · **Cleo Ecosystem & Edge Beta (`cleo-overhaul/cleo-edge-beta`):** Rebranded the POS product to **Cleo Edge** (`1.4.2-beta.1`), renamed `landing.html` → `cleo-edge.html` (`/` and `/edge`), added the parent Cleo platform page `cleo-platform.html` (`/cleo`), and defined the upcoming network modules (**Cleo Reach**, **Cleo Flow**, **Cleo Core**, **Cleo Mesh**, and **Cleo Arx** CLI/intelligence layer).
- 2026-11-20 · **Merge:** "merge it to the main branch at github and main folder in my local." The owner reviewed Phase 2 and had `cleo-overhaul/phase-2-frontend` (stacked on the Phase 1 branch, so the Phase 1 documents come along) fast-forwarded into `main` on GitHub and in the local `main` folder. GitHub Pages, which serves `main`, now shows the new design. Later phases still work on their own branches and merge only on the owner's word.
- 2026-11-19 · **Priority:** "Prioritize the frontend for now." Phase 1 is paused with the live inventory, the gap analysis and the ADRs still open; Phase 2 (Frontend) starts on `cleo-overhaul/phase-2-frontend`, stacked on the Phase 1 branch. Phase 1 resumes afterwards.
- 2026-11-19 · **Loop mode:** GATED — stop after every phase for review and merge.
- 2026-11-19 · **Git:** commit on stacked `cleo-overhaul/phase-N-*` branches and push those branches to GitHub; never push to `main` or merge. This replaces the earlier "push every change to main" rule for overhaul work.
- 2026-11-19 · **Public repository:** push the branches, but keep live security findings out of committed files (git-ignored `Docs/private/`).
- 2026-11-19 · **Production:** https://cleopos.online on Hostinger. GitHub Pages (the current live site) is an interim host to retire.
- 2026-11-19 · **Live inventory:** read the Supabase dashboard and hPanel in the built-in browser, read-only (no settings changed, no keys revealed).
- 2026-11-19 · **Phase 2 direction, third update:** Cleo logo a little larger on sign-in (corner lockup 42 px; scene emblem 176–270 px) and on the loading screen (emblem 92 px wide, wordmark 34 px tall); a third sign-in glass pane, a rounded rectangle; dark mode uses dark grey (`#161618` / `#232326` / `#2e2e32`), not pure black.
- 2026-11-19 · **Phase 2 direction, second update:** sign-in glass is movable and in motion; every glass panel refracts like real glass (not an outline); loading screen = motion graphic with only the Cleo and Aeso logos and floating glass panes (no grid spinner, no text); other loading screens use skeletons; Cleo logo proportions adjusted; light mode has no gradient backgrounds, dark mode keeps one accent glow at the top; no text on the floating glass panes. See DESIGN_GUIDELINES §K.
- 2026-11-19 · **Phase 2 direction, update:** "Add subtle interactable animations on the login page… incorporate heavily the rounded rectangles, rounded ends in charts, and liquid glass theme all throughout the system." Aeso: remove "Made by"/"Built by", logo wordmark only; owner chose **white in dark, black in light**. This supersedes the superprompt's "glass only on navigation and overlays" rule for Cleo (recorded in DESIGN_GUIDELINES §B, J, K).
- 2026-11-19 · **Phase 2 design direction** (after the before-audit): (1) Cleo's signature is **the real product** — actual Terminal and dashboard screens shown large; the emblem stays a small static mark. (2) **Plans differ by content only** — identical solid cards, the recommended plan gets the one filled button and a "Recommended" label; the plan tab leaves the working sidebar. (3) **Keep both** Owner Dashboard extras (26-week Activity heatmap and the receipt trivia), restyled to the new system. (4) The **Terminal follows the device** appearance (light/dark from the system), switchable in Settings.

## OWNER PRODUCTION DEPLOY STEPS (per phase)
- Phase 1: none. Documentation only; review and merge the branch when ready.
- Phase 2 (when the site moves to Hostinger; the owner does these):
  1. Run `node tools/update-security.js --check` (must say "Up to date").
  2. Upload the web files to `public_html`: `index.html`, `cleo-edge.html`, `cleo-platform.html`, `404.html`, `.htaccess`, `sw.js`, `manifest.webmanifest`, `sitemap.xml`, `robots.txt`, `admin.html`, `admin/`, `assets/`, `styles/`, `legal/`, `content/`. Not `Docs/`, `supabase/`, `backend/`, `tools/`, `apps/`.
  3. Supabase › Authentication › URL Configuration: Site URL `https://cleopos.online/`; add `https://cleopos.online/app**`; keep `https://cleopos.online/index.html**` and the Windows, Android and GitHub Pages entries for now (`Docs/design/CLEAN_URLS.md`).
  4. Check: `curl -sI https://cleopos.online/index.html` answers `301` with `Location: /app`; the other rows of the table in `CLEAN_URLS.md` likewise.

## PHASE REPORTS
### Phase 1 — paused 2026-11-19 (resume notes)
- Done: architecture PDF in the repo and converted to `Docs/architecture/CLEO_ARCHITECTURE.md`; `CURRENT_STATE.md` (repository, public DNS, headers and Auth settings); `CLAUDE.md`; this file; superprompt saved with CONFIG.
- Open: live Supabase dashboard and hPanel read-only passes (CURRENT_STATE §9 lists each screen); `GAP_ANALYSIS.md`; ADR-011 to ADR-015.
- Draft findings to carry into the gap analysis (evidence in CURRENT_STATE.md):
  - Lost sales: the Terminal outbox is in memory only (`index.html:12628-12644`); invoices, e-journal and fiscal counters live only in device `localStorage`; the server keeps a sale summary with `sold_at` = upload time and no `business_date` (`202611180008_plans_branches_staff.sql:485-528`); no store hub (architecture ADR 007, fix 1).
  - BIR: no server-side numbering continuity, grand total, Z-readings or e-journal copy; the Terminal has a **Training mode** (`TR-` series, `index.html:8870-8910,13023,15579-15586`) and an **"Open drawer without a sale"** action behind a manager PIN (`index.html:5917,15092`) — both conflict with the standing rule "no training mode and no 'no sale' mode" and architecture fix 7. Removal goes on the Phase 3 REMOVE list (gate G2).
  - Double counting: sale upload ignores a repeat without comparing payloads; most write RPCs take no idempotency key; money is stored as `numeric(14,2)`, whole-peso `integer`, JSON numbers and JS floats rounded to 2 dp (`index.html:8813`).
  - Data protection: security items S-1 to S-8 in the git-ignored `Docs/private/SECURITY_GAPS.md`.
  - Platform: everything in `public` (no module schemas); no partitions, cron, queues, health function, monitoring or CI tests; no staging; production domain still parked.
  - Card data: met — the card tender records brand, approval code and last 4 digits only (`index.html:14110-14138`).
- Questions for the owner when Phase 1 resumes: the in-store hub (ADR 007) cannot run in a browser tab — defer it, or build hub mode into the Electron desktop app later?; at-rest encryption equivalent to SQLCipher for IndexedDB on terminals.

### Phase 2 — Frontend, complete locally 2026-11-20 (waiting for owner review and staging)
- **What changed:** an Apple-based design system in `styles/tokens.css` (one stylesheet for app, landing and admin); the gridbox world removed from the app; the landing rebuilt (owner-directed through several rounds: Linear-close layout, signal-line top, interactive counter and figures, Apple devices coming soon, the original lit grid on the last page, column footer); the Terminal fills the window; clean URLs with 301s; forced-colours support; AA text tokens.
- **Evidence:** `Docs/design/AUDIT_AFTER.md` (DONE WHEN table, contrast table, detector triage, scores), `Docs/design/AFTER/` (57 captures and `_log.txt`), `Docs/design/CLEAN_URLS.md` (route checks), `node tools/check-auth-paths.mjs` (18/18), `cd supabase/tests && npm test` (67/67), `node tools/update-security.js --check` (up to date).
- **Open issues:** 301s untested on Apache (no staging); Supabase redirect URLs listed, not applied (production read-only); app type scale (543 `px` font sizes) and the Terminal on phones (scaled canvas) deferred; keyboard shortcuts, help and undo belong to Phase 3. The owner's earlier request "add more interactive UX in the dashboard" is not started.
- **Notes for Phase 3:** the counter's VAT maths on the landing (integer centavos, VAT-inclusive, `round(total × 100 / 112)`) mirrors the receipt; usability items in AUDIT_AFTER "Open items"; `redirectUrl()` in the `backend/supabase.js` section now depends on the address (logged in `Docs/FRONTEND_BACKEND_HANDOFF.md`).
- **Production deploy steps:** see OWNER PRODUCTION DEPLOY STEPS › Phase 2.

## FINAL ACCEPTANCE RESULTS
(after Phase 6)
