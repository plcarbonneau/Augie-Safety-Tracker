# Augustana Campus Safety Log Tracker & Archive

**Live Dashboard:** [plcarbonneau.github.io/Augie-Safety-Tracker](https://plcarbonneau.github.io/Augie-Safety-Tracker/)  
**Built for:** [*The Augustana Mirror*](https://www.augiemirror.news/)  
**Created by:** [Parker Carbonneau](https://plcarbonneau.github.io/) (Editor-in-Chief, *The Augustana Mirror*)

---

## Why This Project Exists

Under the federal Clery Act, universities publish daily campus safety and crime logs — but those logs are often scattered, difficult to search across semesters, or roll off public web pages over time.

Directly inspired by my Spring 2026 [**Sioux Falls Spatial Crime Audit**](https://youtu.be/pT736mlIj44) (a 5-year ArcGIS Pro analysis of Sioux Falls Police Department data), I built this public-service tracker for *The Augustana Mirror* to permanently archive Augustana University's daily safety logs and make them accessible to students, reporters, and the community.

## Features

- **Interactive Campus Map:** Plots reported campus incidents by location so readers can see spatial patterns at a glance.
- **Event & Timeframe Filtering:** Filter entries by incident category, location, and date range.
- **Automated Daily Archive:** A scheduled GitHub Actions workflow runs every day at `06:00 UTC` (`.github/workflows/update-data.yml`) to fetch the latest public campus safety log entries, preserve historical records in `public/archivedData.json`, and redeploy automatically.
- **Public CSV Download:** Export the underlying dataset directly from the web app for independent verification or data reporting.

## Data Pipeline & Schema

Each daily run executes `scripts/updateData.ts`, parses public log entries, normalizes dates and campus locations, and updates `public/archivedData.json` (plus `public/data/` and `src/data/`).

Each archived incident record includes:

| Field | Description |
| :--- | :--- |
| `id` | Deterministic unique identifier for deduplication |
| `date` | Normalized ISO date (`YYYY-MM-DD`) |
| `rawDateStr` | Original date label from the published log |
| `time` | Reported incident time (when listed) |
| `type` | Incident type as reported in the campus log |
| `rawLocation` | Original location string from the source log |
| `locationName` | Standardized campus building or area name |
| `address` | Street address (when provided) |
| `category` | High-level incident category for filtering |
| `description` | Narrative summary from the published log |
| `isNothingToReport` | Boolean flag for days with no reported incidents |

## Methodological Notes

- **Source of Record:** All records reflect publicly posted entries from Augustana University Campus Safety logs. Reported incidents represent initial campus safety log entries, not criminal convictions or final judicial outcomes.
- **Related Reporting:** See [*Alcohol referrals double, crime falls in safety report*](https://plcarbonneau.github.io/stories/alcohol-referrals.html) for annual federal Clery Act context.

## Tech Stack

- **Frontend:** TypeScript, Vite, interactive mapping & client-side filtering
- **Automation & Hosting:** GitHub Actions (daily `06:00 UTC` cron scraper) + GitHub Pages

---

*More investigative & data journalism projects: [plcarbonneau.github.io](https://plcarbonneau.github.io/)*
