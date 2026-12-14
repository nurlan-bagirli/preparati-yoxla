# Preparatı Yoxla

**Preparatı Yoxla** is a lightweight, mobile-friendly Azerbaijani web app for searching and checking pesticide and agrochemical preparation records extracted from publicly available Azerbaijan Food Safety Agency (AQTA) registers.

The project is designed to make registry information easier to search in day-to-day plant-health and phytosanitary work. It is an informational aid, not an official registry and not a substitute for the original AQTA publications.

## Current dataset

Dataset snapshot: **1 September 2026**.

| Measure | Records |
|---|---:|
| Total records | 3,670 |
| Pesticides | 2,197 |
| Agrochemicals | 1,473 |
| Records labelled active in the dataset | 3,650 |
| Records labelled expired in the dataset | 20 |

These counts describe the committed `data.json` snapshot. They are not live registry totals. The status values in the dataset should be checked against the latest official AQTA register before making regulatory or operational decisions.

## Features

- Search by product name, active ingredient, manufacturer, or registration number.
- Tolerant matching for spelling and transliteration variations.
- Filter by product category and registration status.
- View registration details and source references.
- Separately check the expiry date (EXP) printed on a product package.
- Barcode / QR scanning where the browser supports the required camera and Barcode Detection APIs.
- Batch lookup and a shareable inspection summary.
- Local search history and favourites.
- Dataset summary statistics.
- Progressive Web App (PWA) manifest and service-worker caching for offline fallback.

## Project structure

| File | Purpose |
|---|---|
| `index.html` | Application interface and client-side search logic |
| `data.json` | Structured registry dataset |
| `manifest.webmanifest` | PWA metadata |
| `sw.js` | Service worker and offline cache behaviour |
| `LICENSE` | MIT license for the software code |

## Run locally

The app is a static web project and does not require a build step.

1. Clone or download this repository.
2. Open a terminal in the project directory.
3. Start a local HTTP server, for example:

```bash
python -m http.server 8000
```

4. Open [http://localhost:8000](http://localhost:8000).

Opening `index.html` directly with a `file://` URL may prevent the browser from loading `data.json`. Use a local HTTP server instead.

For deployment, publish the repository files together on a static HTTPS host. HTTPS is required by browsers for service workers and is generally needed for camera access.

## Usage and adoption

The project is publicly accessible. The maintainer reports that **approximately 5–6 colleagues** use it in their work environment.

This is a maintainer-reported estimate, not an analytics measurement. The current application does not send visitor events to a central analytics service. Search history and favourites are stored in each user's browser via `localStorage`; they are not aggregated across users. Therefore, verified totals for unique visitors, sessions, page views, or monthly active users are currently unavailable.

GitHub repository metrics observed on **14 December 2026**:
- Stars: 0
- Forks: 0

See [PROJECT_STATS.md](PROJECT_STATS.md) for the dated statistics and measurement limitations.

## Data sources and accuracy

The dataset was prepared from AQTA pesticide and agrochemical registers dated **1 September 2026**. The application links users to AQTA's official register pages:

- [AQTA pesticide register](https://afsa.gov.az/az/pestisidler-bioloji-preparatlar-ve-aqrokimyəvi-maddeler/pestisidler)
- [AQTA agrochemical register](https://afsa.gov.az/az/pestisidler-bioloji-preparatlar-ve-aqrokimyəvi-maddeler/aqrokimyəvi-maddələr)

The dataset is a structured technical extraction. Parsing and transcription errors may occur. Where a discrepancy exists, the original AQTA publication is the source of truth. Registration expiry and the EXP date printed on a particular package are different checks; the package EXP date must be read from the package itself.

## Privacy

The current static application has no account-registration or sign-in flow. Search history and favourites are stored locally in the browser on the device being used. The repository does not currently contain a central user database or cross-user usage analytics.

## License and data notice

The MIT License in this repository applies to the **software code**. It does not grant additional rights to third-party material or automatically establish a license for the extracted registry dataset in `data.json`. The dataset is attributed to AQTA public registers; users should independently verify the applicable source terms before redistributing or commercially reusing the dataset.

## Contributions

Bug reports, corrections, and improvements are welcome through GitHub Issues and Pull Requests. When reporting a data discrepancy, include the product name or registration number and, where possible, the relevant official AQTA source reference.
