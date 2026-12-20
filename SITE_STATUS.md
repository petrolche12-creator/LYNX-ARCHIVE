# Site deployment

The public catalogue is the root `index.html`.

## One-time setup required in GitHub

The connected publishing integration can commit files and run Actions, but cannot enable the repository's Pages setting. Before the first deployment, the repository owner must:

1. Open **LYNX-ARCHIVE → Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **GitHub Actions**.
3. Save the setting.

After that, the workflow in `.github/workflows/pages.yml` will deploy on pushes to `main`. A failed first attempt before this setting is enabled is expected; run the workflow again after enabling Pages, or push a new commit.

## Site features

- Responsive static archive catalogue.
- Search filters catalogue cards locally in the visitor's browser.
- No authentication, analytics, cookies, external scripts, or visitor data collection.
- Source records are hosted in the separate public `LYNX-RECORDS` repository.

## Current status

The site code and workflow are committed. **The public Pages URL is not yet confirmed as live.** Once deployment succeeds, GitHub will show the canonical address under **Settings → Pages** and in the workflow deployment environment.

The site is an in-fiction ARG archive. All names, records, organizations and events are fictional.

## Progressive recovery page

- Added `recovery.html`, a player-facing overview of six broad archive-processing phases.
- Added links from the main catalogue and archive information page.
- The page preserves the approved early-2010s visual language: Verdana, Georgia wordmark, white background, grey section bars, blue text links, narrow layout and plain lists.
- The page is static and informational. Phase status updates are manual until a secure backend exists; no client-side secret validation or personal-data collection is implemented.
- The page describes the staged restoration concept without exposing answer keys or future puzzle solutions.
