<h1 align="center">GitHub Work Activity</h1>

<p align="center">
  A minimal, auto-updating contribution card for your profile README.<br/>
  Show the activity from your <b>work account</b> on your <b>personal profile</b>.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/work-contributions-dashboard-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/work-contributions-dashboard-light.svg">
    <img alt="Preview of the activity card (sample data)" src="docs/work-contributions-dashboard-light.svg">
  </picture>
</p>
<p align="center"><sub>Sample data. Follows GitHub's light and dark theme automatically.</sub></p>

## Why

Most of your real engineering work may live on a separate work account, so your personal profile looks quiet. This tool reads that account's **public** contribution calendar and renders it as a clean SVG card you can drop into any README, without sharing private repos or handing out tokens.

- **Zero dependencies.** One Node script (Node 18+). No `npm install`.
- **No secrets.** It never sends cookies or tokens, only reads what a logged-out visitor can see.
- **Native look.** GitHub's own heatmap colours and fonts, light and dark.
- **Fails safe.** If the data is incomplete, stale or malformed, it publishes nothing instead of wrong numbers.
- **Self-updating.** A scheduled GitHub Action refreshes it daily.

## Quick start

### 1. Make the work account's activity visible

On the **work** account, open *Profile → Contribution settings* and enable **Include private contributions on my profile**. Counts show up on the calendar without exposing repo names or details. (Accounts whose profiles are not public, such as some managed enterprise accounts, can't be read.)

### 2. Add it to your profile repo

Copy these into your `<username>/<username>` repository, keeping the same paths:

```
scripts/generate-work-graph.mjs
tests/work-graph.test.mjs
.github/workflows/update-activity-card.yml
```

Add these markers to your `README.md` where the card should appear:

```md
<!-- WORK-CONTRIBUTIONS:START -->
<!-- WORK-CONTRIBUTIONS:END -->
```

### 3. Configure and run

In your repo go to *Settings → Secrets and variables → Actions → Variables* and add:

| Variable | Required | Description |
| --- | --- | --- |
| `WORK_GITHUB_USERNAME` | yes | The work account's GitHub username |
| `WORK_GRAPH_START_YEAR` | no | First year to show (default `2025`) |
| `CARD_TITLE` / `CARD_SUBTITLE` | no | Custom heading and sentence under it |

Until this variable exists the workflow skips itself. Then open the *Actions* tab and run **Update activity card** once. It will generate `assets/work-contributions-dashboard-{light,dark}.svg`, fill the README markers and keep them fresh every day.

> If the run can't push, check *Settings → Actions → General → Workflow permissions* allows the workflow to write to the repo.

## Run it locally

```bash
node scripts/generate-work-graph.mjs <work-username> --start-year 2025
npm test            # unit tests
npm run demo        # render sample data into docs/ (offline)
```

| Flag | Default | Description |
| --- | --- | --- |
| `--start-year` | `2025` | First year to render, newest shown first |
| `--output` | `assets` | Where the SVGs are written |
| `--readme` | `README.md` | README whose marker block is updated |
| `--title` | `Professional activity` | Card heading (or env `CARD_TITLE`) |
| `--subtitle` | a short sentence about a separate work account | Line under the heading (or env `CARD_SUBTITLE`) |
| `--demo` | | Use deterministic sample data, no network |

## How it works

1. Fetches `github.com/users/<name>/contributions` for each year (public, unauthenticated).
2. Validates every day: real dates, consistent counts and levels, complete range, fresh data.
3. Renders one SVG per theme and swaps the README block between the markers.

## Notes

- This reads a public web page, not an official API. If GitHub changes the markup, the script fails safely and your last good card stays up.
- The card exposes daily activity *counts* of the work account. Make sure that's fine with you and your employer.

## License

Copyright 2026 [Utkarsh Tiwari](https://github.com/Utkarsh-123github). Licensed under the [Apache License 2.0](LICENSE).

You're free to use, modify and share this project, including commercially, as long as you:

- **Keep the notices.** Include the [LICENSE](LICENSE) and [NOTICE](NOTICE) files, and keep the copyright headers in the source files.
- **Mark your changes.** Say clearly which files you modified.
- **Don't imply endorsement.** You may not use the author's name or trademarks to promote your version, or present the original work as your own.

This is a plain-language summary, not legal advice. The license text is what applies.
