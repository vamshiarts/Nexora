# NEXORA V3.5.1 — VAMSHI ARTS OS Phase 1 Refinement

Mobile-first Progressive Web App for personal operating system workflows plus the VAMSHI ARTS business acquisition module.

## VAMSHI ARTS OS — Phase 1
- Business dashboard with account, opportunity, pipeline and follow-up summaries.
- Target account management with six-part qualification score (100 points).
- Contact management linked to target accounts.
- Opportunity tracking across Identified, Researched, Contacted, Interested, Qualified, Site Visit / Discussion, Quotation Submitted, Negotiation, Won and Lost.
- Follow-up scheduling, completion and overdue tracking.
- Interaction history for calls, WhatsApp, email, LinkedIn, meetings and referrals.
- Business data stored separately under `nexora_data.business`; existing personal NEXORA collections are retained.

## Deploy to GitHub Pages
1. Keep a backup of the current repository and export a NEXORA JSON backup before updating.
2. Extract this ZIP.
3. Upload all files in the ZIP to the root of the existing `Nexora` repository, replacing files with the same names.
4. Commit the changes to the `main` branch.
5. In repository Settings → Pages, keep **Deploy from a branch**, `main`, and `/(root)`.
6. Open `https://vamshiarts.github.io/Nexora/` after GitHub Pages finishes deploying.
7. On Android Chrome, open the live URL and refresh. If the old app remains, close the installed app and reopen the URL; the service-worker cache has been versioned to V3.5.0.

## Data and backup
- Personal and business records are stored locally in the browser's `localStorage`.
- Business data is part of the existing NEXORA JSON backup and restore object.
- Photos, videos and audio remain in IndexedDB and are not included in the JSON backup; download important media separately.
- Clearing site data, uninstalling the PWA, or changing browser profile can remove local data.
- The PIN is an access lock, not database encryption.
- This release does not provide cloud synchronisation or guaranteed closed-app alarms.

## Existing NEXORA functionality
The existing personal modules (tasks, habits, goals, finance, assets, liabilities, planner, reminders, ideas, album, reports, settings and My Routine) remain in the application. VAMSHI ARTS OS is added as a separate module and stores its records under its own `business` namespace.

## V3.5.1 refinement notes
- Editing a completed follow-up preserves its completion state.
- Account qualification dimensions are clamped to their scoring limits.
- Contact-account selection guidance is clarified.
- Interaction-created next actions include a selectable due date.
- Follow-up completion records a completion date.
