# NEXORA — Your Personal Operating System

A mobile-first Progressive Web App starter designed for GitHub Pages.

## Deploy to GitHub Pages
1. Create a GitHub repository named `nexora` (or any name).
2. Upload all files from this folder to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. Wait for the published URL. Open it in Chrome on Android.
7. Chrome menu → **Install app** or **Add to Home screen**.

If the repository is named `username.github.io`, the site URL is at the root. For a project repository, GitHub Pages handles the project path because all asset links are relative.

## Included
- Dashboard with net worth, assets, liabilities and cash-flow snapshot
- Tasks and recurring daily habits
- Goals, subgoals and progress updates
- Income, expenses and loan / EMI payment records
- Assets and liabilities
- Date-range report summary
- JSON backup / restore and CSV export
- Optional PIN screen lock
- Offline cache / installable PWA
- Daily built-in quote rotation

## Important limitations in this starter
- Data is stored in the browser's local storage on this device and browser profile. It does not automatically sync across devices.
- Export JSON backups regularly. Clearing browser/site data can erase records.
- PIN is an access lock only; the stored data is not encrypted. Do not store highly sensitive credentials or account numbers.
- Habit-to-goal linking currently aggregates recorded habit quantities into the linked goal. For a goal with a different period or unit, configure matching units and targets.
- Loan payment entry reduces liability by the principal portion and records the total payment as an expense. Review your accounting treatment before relying on reports.
- This starter does not connect to banks, send notifications, or provide biometric authentication.

## Next recommended development phase
Add IndexedDB + encrypted local vault, full transaction-to-account/project relationships, proper period-aware goal rollups, detailed loan amortization schedules, recurring task scheduling, and optional cloud sync.
