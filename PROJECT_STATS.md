# Project statistics — Preparatı Yoxla

**Snapshot date:** 14 December 2026  
**Repository:** https://github.com/nurlan-bagirli/preparati-yoxla

This file separates dataset statistics, maintainer-reported adoption, and platform metrics. They measure different things and must not be presented as interchangeable.

## 1. Dataset statistics

Source file: `data.json`  
Source register date recorded by the application: **1 September 2026**

| Metric | Count |
|---|---:|
| Total records | 3,670 |
| Pesticides | 2,197 |
| Agrochemicals | 1,473 |
| Dataset records labelled “Aktiv” | 3,650 |
| Dataset records labelled “Müddəti bitib” | 20 |

These figures were calculated directly from the repository's current `data.json` file. They describe the committed dataset, not a live AQTA feed. The status labels are the values stored in that snapshot and should not be treated as a real-time regulatory determination.

## 2. User adoption

| Metric | Current information | Measurement type |
|---|---|---|
| Colleagues using the application | Approximately 5–6 | Maintainer-reported estimate |
| Public access | Yes | Repository/application owner statement |
| Account registration | No sign-in or registration flow found in the current app | Code inspection |
| Unique visitors | Not available | No central analytics |
| Sessions / page views | Not available | No central analytics |
| Monthly active users | Not available | No central analytics |

The 5–6 colleague figure was supplied by the project maintainer. It has not been independently measured. The application stores search history and favourites in browser `localStorage`, separately on each device. It does not currently aggregate those values across users.

## 3. GitHub repository metrics

Observed on **14 December 2026** from the public GitHub repository:

| Metric | Value |
|---|---:|
| Stars | 0 |
| Forks | 0 |

These are point-in-time values and may change. They do not measure application visitors or workplace usage.

## 4. How to obtain reliable user analytics

To report unique visitors, sessions, page views, and monthly active users, the deployed website needs a privacy-conscious analytics service or a first-party event collection endpoint. GitHub repository stars, forks, and the browser's local history cannot provide those numbers.

No visitor tracking has been added as part of this statistics report. Any future analytics integration should disclose what is collected, minimize personal data, and follow applicable privacy requirements.
