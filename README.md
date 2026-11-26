# HOLY BUILDERS SDN BHD — official website

**Live:** https://holy-builders-sdn-bhd.web.app/ · Firebase Hosting project `holy-builders-sdn-bhd`

This repository mirrors the deployed website — snapshot **26 Nov 2026** (all files referenced by the site, plus `robots.txt` / `sitemap.xml` and the two `noindex` pages).

## Contents

- `index.html` — the public one-page site (Home · Why Us · Services · Projects · Gallery · Contact) — inline CSS/JS; the logo is `logo.png`
- `images/gallery/<project>/` — project photo albums: Abaittoir · CMS-packing-cement · M&E · Mutirara-fencing · NL Travellator · oil-and-gas · sandblasting · sdg-ibs · semi-d-mutiara · tg-batu-beach (208 images)
- `portal.html` — HBSB Sub-Contractor Portal (`noindex`)
- `contract-evaluation.html` — Contract Evaluation sheet (`noindex`)
- `robots.txt`, `sitemap.xml`

## Updating the site

Edit the files here (or in the local staging copy), then deploy to Firebase Hosting:

```bash
firebase deploy --only hosting --project holy-builders-sdn-bhd
```

Deploy from a folder that holds **all** files — a hosting deploy replaces the release (missing files would 404).

## Notes

- Snapshot: 211 files · 75 MB · taken from the live site on 26 Nov 2026.
- Branding: navy `#1a1a2e` / gold `#d4a017`.
