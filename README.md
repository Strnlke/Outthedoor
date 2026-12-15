# Out the Door v1.4.0 — Chaos Control

Deploy all nine files in this archive to the same GitHub Pages repository root. Export a JSON backup before updating. Use Settings > App updates > Check for updates after deployment. Do not clear browser data or change the site URL. No private records are included in this archive.

## New in v1.4
- Floating lightning button opens Chaos Control on any tab. Ten one-shot effects: Tornado, Tsunami, Earthquake, Alien Invasion, System Failure, Crumb Attack, Gravity Failure, Disco Fever, Fireworks, Revenge on Claire. Each costs 1 point in paid mode or 0 in test mode. Five uses total per local calendar day, including test uses; no overlapping effects. A successful save records the purchase before playing. Effects last 5–6.5 seconds and may be skipped; they never alter check-in fields. Reduced-motion preference substitutes a brief static announcement. Optional consumable sounds default off; share the volume setting.
- A local consumable ledger tracks dates, costs and daily use; spending does not alter performance points. Ledger survives reload and is included in backups. Old backups default to an empty ledger. Restoring an older backup replaces the ledger along with other saved state.
- Retro intro now features an original wilted flower with falling dew. Both startup melodies extended to roughly 2.8 seconds; sounds still default off. Startup sounds can play independently of intro animations.
- Clear all check-in fields clears only the selected day's times/hygiene after confirmation, including the baseline if explicitly selected. Day type, other days and purchases remain. Clearing a scored departure changes earned points, so the wallet can become negative if points were already spent.
- Clear all features pauses equipped rentals without removing entitlements or changing expiry. Reset shop testing deletes only free trial rentals; paid purchases, consumable spending and the daily cap are retained.
- New theme-aware commentary popup appears when a workday check-in transitions to complete. It fades after six seconds, can be dismissed, and remains readable on the check-in page. Claire’s Silence suppresses it. New dialogue is not listed here.
- v1.3.1 legacy rental compatibility retained. No database name or schema version change. Existing records, settings and rental histories remain supported.

## Verification
JavaScript syntax checked. Desktop Chromium interface smoke tests using injected HTML/CSS/JS and a mocked save function exercised all ten effects and early cleanup, legacy rental validation, cap and paid balance accounting, simulated state reload, Retro intro, clear features, clear check-in and commentary. Local HTTP/file navigation was blocked by the environment; real IndexedDB/service-worker updates, Android audio and mobile animation quality still require device QA. 

# Out the Door v1.3.1 — compatibility hotfix

Fixes v1.3 rejecting valid v1.2 Budget Cuts rentals during database loading. Retired rental IDs remain valid in history; active Budget Cuts rentals unlock the renamed Retro Edition without a new charge or reset of expiry. Existing original Retro rentals also unlock Retro Edition. Where both are active, access lasts until the later expiry. Historical costs and durations are preserved. The shop still has six visible rewards. No database name or version change. All v1.3 features remain. Free 24-hour testing mode is unchanged.

Deploy all nine files at the root of the existing GitHub Pages repository. Once deployed, Settings > Check for updates; if necessary close/reopen or reload online. Do not clear site data or restore a blank export from the broken version. If the saved data cannot be opened, backup export is blocked to avoid a misleading blank backup.

# Out the Door · v1.2
Mobile-first local-only morning accountability tracker. No dependencies, build step, accounts, analytics or cloud database.

## GitHub Pages setup
1. Create a public repository named `Out-the-Door` (or any name).
2. Extract the ZIP. Upload all files directly to the root of the repository (index.html should be at the root). Commit.
3. Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save.
4. Open the Pages URL shown by GitHub on your Android phone. In Chrome, menu → Install app / Add to Home screen. First load must be online. The service worker caches the app for offline use.

## Daily use
Use the native time picker or tap Now for wake, departure and arrival (never while driving). Mark shower and teeth. Every completed change saves to IndexedDB automatically. Mark days off explicitly. History allows edits and date navigation. Progress displays weekly totals, averages, streaks and a departure trend.

## Data and assumptions
- Dec 15, 2026 is the baseline date. Import the separately provided private backup from Settings if desired. Scoring begins Dec 16. Never upload the private backup to GitHub.
- Shower schedule defaults to Dec 15 as an off day; correct the reference in Settings if needed. Alternates calendar days including weekends.
- Scores: through 6:50 +5; through 7:00 +4; through 7:10 +2; through 7:20 zero; later −1. No departure or day off = no score. Hygiene separate.
- Past unlogged weekdays break streaks but receive no points penalty. Off days and unlogged weekends skipped. Weekly maximum based on logged scored days.
- Code is public, but records are not uploaded. IndexedDB is browser/origin-specific. Changing device/browser/site origin or clearing site data can erase access. Keep JSON backups. Excel export is for analysis, not restore. Restore validates the backup and replaces existing data after confirmation.
- Use one device/browser at a time. Avoid concurrent edits in multiple tabs. Protected storage can be requested but is not guaranteed.
- For updates, keep the same Pages URL and IndexedDB name; increment cache version in sw.js. Never commit personal backups to GitHub.

## Manual update checks (v1.1)
Settings → App updates → Check for updates. If a newer release is found, tap Update; the app saves your data, refreshes the service worker and reloads. No reinstall needed. The version check requires internet and bypasses offline caches. For each future release, bump APP_VERSION in app.js, the version in version.json and the CACHE in sw.js together; commit the full release at once. Keep the same site origin and database.

## Feature Shop (v1.2)
Seven working rewards. Test mode is on by default (toggle in Settings). Each free activation lasts 24 hours and can be renewed after expiry without deducting points. Turning test mode off does not end an active trial. Paid rentals use earned scores minus costs; wallet may go negative if missed goals or later edits reduce earned points. No spending beyond balance; baseline and days off excluded. One equipped theme and voice at a time; pause or switch from the Shop, with expiry unchanged. Confetti on an on-time departure recorded for today, or via preview in Shop. Commentary appears after arrival on logged workdays. Rentals and test settings autosave in the existing IndexedDB record and are included in JSON backup/restore. Older backups without shop data remain valid; restoring replaces shop data too. Roaming pets and arcade are not implemented in this release.
