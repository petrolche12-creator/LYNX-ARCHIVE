# Site deployment

The public catalogue lives in `index.html` at the repository root.

## Publishing
A GitHub Actions workflow in `.github/workflows/pages.yml` deploys the root directory to GitHub Pages whenever a commit is pushed to `main`, and can also be started manually.

After the first successful workflow run, the Pages URL appears in the repository's **Settings → Pages** area and in the workflow deployment environment.

## Current scope
- Static, responsive catalogue.
- Search filters catalogue cards locally in the visitor's browser.
- No authentication, analytics, cookies, external scripts, or visitor data collection.
- Source records are hosted in the separate public `LYNX-RECORDS` repository.

The site is an in-fiction ARG archive. All names, records, organizations and events are fictional.
