# HisabKhata
Offline-first personal finance PWA for Bangladesh. Currency BDT (৳).

## Features
- IndexedDB local storage (Dexie)
- Income, expenses, savings transfers and withdrawals
- Dashboard, monthly charts and reports
- Savings goals
- Dark/light mode; Bengali/English labels
- JSON backup/restore and CSV export
- Print report / Save as PDF
- Installable PWA and offline asset caching

## Run
Requires Node.js 20+.
```bash
npm install
npm run dev
```
Build: `npm run build` (output: `dist/`). Tests: `npm test`.

## GitHub Pages
Upload the project contents to the repository root. The included `.github/workflows/deploy.yml` builds and deploys on push to `main`. In repository Settings > Pages, set Source to GitHub Actions. Keep HTTPS enabled.

## Android
Open the deployed HTTPS URL in Chrome > menu > Install app / Add to Home screen.

## Data safety
Financial data stays in this browser's IndexedDB. There is no cloud sync. Export JSON backups regularly. Clearing browser storage can erase records.

## Accounting
Income adds cash; expenses reduce cash; savings transfers move cash to savings without counting as expenses; withdrawals move savings back to cash. Amounts are stored as integer poisha.
