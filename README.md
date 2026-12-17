# NEXORA v2 — Planner & Reports

Includes all existing NEXORA modules plus:
- Planner with visual timeline and a 24-hour hourly table.
- Schedule entries for tasks, appointments, attendance, renewals, payments and follow-ups.
- Date and time, start/end, and reminder lead time.
- On-device notifications while the app is open and permission is granted.
- Service-worker Web Push event handlers for a future backend.
- Distinct reports for Tasks, Habits, Goals, Finance, Assets/Liabilities, Planner, and overall.
- Word-compatible DOC export, browser Print / Save as PDF, plus CSV and JSON exports.

## Deploy
Extract this ZIP and upload the CONTENTS of the `NEXORA` folder to the root of `vamshiarts/Nexora` on branch `main`, replacing existing files. Do not upload a nested NEXORA folder.

## Reminder reliability
Local reminders are checked while the app is open. Android/Chrome may suspend the page when closed or sleeping; exact-time background reminders are not guaranteed. Cloud push requires a separate backend with VAPID keys, subscription storage, scheduling and push sending. The service worker can display incoming push messages, but this static GitHub Pages app does not itself send or schedule cloud pushes.

## Data
Existing local browser data is preserved by the localStorage data migration. Export a JSON backup before replacing files. No cloud sync or encryption-at-rest is provided.
