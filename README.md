# NEXORA — Your Personal Operating System

A mobile-first Progressive Web App for GitHub Pages. Data is stored in the browser's local storage on the device.

## Deploy / update on GitHub Pages
1. Extract this ZIP.
2. Upload **all files inside the `NEXORA` folder** to the root of your existing `Nexora` GitHub repository, replacing the old `index.html` and adding/replacing `manifest.webmanifest`, `icon.svg`, and `sw.js`.
3. Commit the changes to the `main` branch.
4. Open **Settings → Pages** and confirm deployment from `main` / root.
5. Open the published site in Chrome. Refresh once; if an older cached version appears, close the app and reload after clearing the site's cached data.

## Included
- Home dashboard and daily quote
- Tasks, recurring habits, goals and subgoals
- Finance transactions and loan payments
- Assets, liabilities and net-worth summary
- Edit existing tasks, habits, goals, transactions, assets and liabilities
- Date-range report with Word export and browser print-to-PDF
- JSON backup/restore and CSV exports
- Optional PIN lock and offline PWA cache

## Report exports
- **Word:** downloads a Word-compatible `.doc` report.
- **PDF:** opens the browser print dialog. Choose **Save as PDF** (on Android Chrome: printer/destination → Save as PDF).

## Important limitations
- Data remains in this browser profile on this device. It does not sync across devices or connect to banks.
- Export JSON backups regularly. Clearing browser/site data may erase records.
- The PIN is an access lock, not database encryption. Do not store passwords or sensitive credentials.
- Word export is a Word-compatible HTML `.doc`; PDF uses the browser's built-in print-to-PDF function.
