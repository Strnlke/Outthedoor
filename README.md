# Out the Door v2.0.3 — one Bob and construction cleanup

## Previous release: v2.0.1 — audio, vacuum and Meet Bob hotfix

Recovered from the complete v2.0 release ZIP; deploy all nine files at the root of the same GitHub Pages repository. Keep the database name, browser/site origin, and schema version unchanged. Back up from Settings before deployment. The feature-cycle ID is still 2.0, so the free new themes and QA previews remain available. No changes to scoring, Morning Time Study, existing rental prices, or disaster catalog.

- Startup audio is scheduled only on a running AudioContext, routed through a cancellable intro bus. If autoplay is denied, a short prompt offers Start with sound or Continue silently; the intro proceeds silently after 2.5 seconds without input. Skip cancels the intro sound. Ordinary sound effects cannot queue on a suspended context. Device/browser autoplay policy still applies.
- Startup vacuum uses a dedicated higher interaction layer, 60px touch target, pointer capture, direct two-axis movement and temporary scroll lock; scroll is restored on release/cancel. The You clean preview enables manual control rather than automatic cleaning. The original vacuum remains through cleanup and Bob's off-screen departure. The 30-second idle timer restarts after manual interaction. Rotation during an incident still ends that scene safely.
- Bob's Used Vacuums has a persistent local stand/inventory, open/closed/sold-out states, randomized customers and 15–25-second interested interactions. Passersby can ignore the stand. Interested visitors buy with a 60% probability. Only a successful handoff records a sale; work takes priority and closes the stand. Walking and idle poses are separate, with direction-aware buyers. The stand is hidden during destruction and cleanup, when ambient activity is off, and while a sale preview is displayed.
- Profile > Meet Bob opens Bob's own location/activity, career level, cash, lifetime earnings, current vehicle, business status, construction and vacuum statistics, and the latest 100 financial transactions. All money is fictional; tips, completed new projects and successful sales are worth $10 each. Vehicle upgrades use the original 5/10/20/35/50/75/100 progression thresholds in $10 units, with upgrade cost deducted from cash. Existing v2.0 tip/sale counts and gambling-reset balance migrate to a matching vehicle tier; historical earnings are not fabricated. Bob's daily routine and casino outcomes are evaluated locally while the app is running; it does not execute a background simulation while closed. Construction timing remains as before. Test-only sale/cleanup previews never credit real inventory or income.
- QA performed on a rendered mobile-sized Chromium page with simulated storage: initial startup, Profile navigation, running audio bus/cancel, mocked suspended audio no-queue path, manual vacuum visibility and two-axis drag/release, randomized sale success/failure with controlled random values and accelerated animation time, closed stand during building, and validation of saved state. Direct navigation was blocked in this environment, so actual IndexedDB, installed PWA, Android touch and audible timing remain device QA items.

---

# Out the Door v1.9.4 — Morning study & avatar refinements

- Remove Bring Crumb downstairs and Clean up after Zira from the active study template, including when upgrading from older saves. Previously captured task snapshots, entries and notes remain in backups and the raw study export; retired rows are hidden in the daily UI and unlogged retired tasks do not block sample completion. The 10-workday target remains unchanged.
- All three export types (study Excel, regular Excel, JSON backup) display a four-second dismissible confirmation when generation succeeds and a download is requested. Success requests a 45 ms vibration when vibration effects are enabled and supported by the browser. A generation failure displays an error instead. Browser download completion itself is not observable by this app.
- Vehicle tires and hubs stay fixed to their axles; only centered spokes rotate. Their rate follows the crossing duration and vehicle wheel radius. Reverse travel mirrors the vehicle and wheel rotation together.
- Programmatically drawn pet artwork updated using reference photos: lean striped Crumb, gray-point Zoey with a purple collar, and cream/white Zira with upright ears and two eye colors. Zira is slightly larger than the cats and pauses during background walks. Existing background encounter rate and construction-cat behavior remain intact. No photographs or generated sprites are bundled.
- No new destruction events, themes, buildings, commentary or scoring changes. No reward price or core check-in changes.
- QA: JavaScript syntax checks; mobile-sized Chromium with simulated database and download/vibration calls verified historical study snapshot preservation, seven-task future template, completed-workday count, export confirmations/errors and anchored wheels in motion. Browser navigation is blocked in the test environment, so real IndexedDB migration, hardware vibration, downloads and service-worker upgrade remain device QA items.

Back up your data and deploy all nine files to the same site origin. Use Settings → Check for updates. Do not upload private backups to the public repository.

---

# Out the Door v1.9.1 — Physics & animation hotfix

## Install
Export your JSON backup. Upload all nine files to the same GitHub Pages repository and use Settings → Check for updates after deployment. Keep the same app origin and do not clear browser data.

## Changes
- Released rewards are locked to regular earned-point pricing. Existing free rentals retain their original expiry; all past purchases, free activations and construction history remain valid. Older backups are accepted and migrated to paid mode. No retroactive charges. The global free-testing and reset-trials controls are no longer exposed.
- Partial destruction divides large panels into smaller, independently targetable pieces. Detached background tiles are lightweight and do not jam other loose pieces; direct impacts can still detach them. Controls remain separate.
- Gravity uses pitch-corrected screen-axis projection, a lateral dead zone, and smoothing. Settings → Chaos physics includes calibrate and reset controls; hold the phone upright and level before calibrating. The calibration is stored locally. Physical sensor response depends on the device.
- Bob's disaster body and building fragments originate at the actual construction site, not a fallback viewport position. For an off-screen construction site, the aftermath can scroll to it using View Bob / Back to event. Phone and photograph remain with Bob. Black Hole retains its intentional automatic-rebuild cinematic.
- Bob's phone is angled against his ear, his family photo is held near his chest, and photo visits are more frequent. Cats stretch, climb down and walk off the screen at the end of ordinary site visits rather than disappearing. Disaster evacuation remains separate.
- Core check-in, scoring, hygiene, history, export, backups, existing themes and all 14 destruction events retained. No new events, themes, buildings or commentary in this hotfix.

## QA and limitations
JavaScript syntax and targeted Chromium tests at a 412×830 mobile-size viewport passed: upright simulated gravity with large gamma, neutral calibration, save validation and paid-mode migration (preserved free rental and 20 records), off-screen site origin and scroll jump, photograph state, tiled partial firework destruction (max tested tile 95×71 px), and cat departure/removal. No page errors during these tests. A simulated storage adapter was required because localhost navigation is blocked in this environment. Actual IndexedDB persistence, GitHub Pages deployment, hardware sensor calibration and touch performance still require Android QA. Collision geometry remains approximate; partial destruction still pauses check-in editing until Rebuild. Off-screen construction aftermath uses a separate local physics region to avoid teleporting Bob into the current viewport.

---

## Earlier release notes

# Out the Door v1.9.0 — Impact & motion refinement

## Install
Export a JSON backup first. Replace the nine files in the existing GitHub Pages repository, allow deployment to complete, then use Settings → Check for updates. Do not clear app or browser storage. Existing database name, schema, check-ins, purchases and scoring rules are unchanged.

## Changes
- Black Hole is a one-point, automatically restored cinematic rather than a duration-tier purchase. Visible UI and construction artwork spiral inward, followed by a black screen, a white screen, and Bob falling in and pressing Rebuild. An interrupted cinematic restores on reopening. Existing historical black-hole charges are preserved.
- Partial destruction now targets visible cards, headings, labels, controls, navigation and building fragments. The relevant impact, collision, radius, or tap must occur before an object detaches. Fast falling debris may knock other objects loose. Rebuilding restores the original interface. Surviving controls are visually preserved but editing is paused during the physics sandbox, as in v1.8.
- Wrecking Ball has a fixed pivot, visible chain, momentum, touch pull and release, adjustable chain length, tilt response and impact vibration when enabled. The swing is constrained to the viewport. Grab the ball itself rather than tapping arbitrary controls.
- Ambient people and animals have articulated walk cycles; vehicle wheels rotate. A small dedicated lane above the navigation keeps them grounded and avoids covering functional controls. Activity remains low by default, non-interactive and optional. Bob's construction arrival is aligned with the site and remains exclusive of ambient appearances. Existing character artwork is stylized, not a verified likeness.
- Two secret buildings and 45 new commentary lines (15 per voice). No new consumables.

## QA and limits
Desktop Chromium tests with simulated persistence: all 14 destruction effects launched and rebuilt; black-hole blackout, white phase and automatic rebuild; fireworks left some elements fixed after impact; pendulum touch release and impact; frozen heading fragmentation; ambient walking rig and evacuation; new building purchase, day off and state validation. JavaScript syntax checked. The collision system uses bounding-box/circle approximations, not a full polygon rigid-body engine. Actual Android frame rate, physical sensor feel, IndexedDB upgrade and service-worker deployment require device QA. All game spending is local and free in testing mode.

---

## Prior release notes

# Out the Door v1.8.0 — Neighborhood & impact refinement

## Install
Export a JSON backup from the existing installed app, then upload all nine files to the same GitHub Pages repository. Do not clear browser data or reinstall. After deployment, use Settings → Check for updates. The existing IndexedDB name, backup schema version, rental history and scoring rules are retained.

## Changes
- Crumb follows a randomized route; only buttons contacted by his body detach. Fireworks use localized, timed explosions. The rest of the interface remains visually intact. Claire has a visible, randomized dialogue and impact vibration. Haptics respect the existing setting.
- Damaged buttons can dangle, sway, spark, or be pulled free. Building fragments use cropped sections of the actual artwork. Finished structures still require a new purchase after demolition; incomplete projects restart with their purchased speed improvements. Rebuilding animates interface pieces home.
- Black Hole, Wrecking Ball, Deep Freeze and Industrial Magnet are new destruction effects. They use the existing 1/10/20-point tiers and free testing mode. Touch interactions work independently of motion sensor permission.
- Bob’s Day Off costs five points (free in testing) and pauses an active construction project for one hour. The construction timer, including the break, is stored locally.
- Ambient activity defaults to Low, and can be disabled or adjusted in Settings. Aaron, Geoff, Ace, Zira, Crumb, Zoey, Bob and assorted pedestrians/cyclists make occasional non-interactive appearances. Character artwork is deliberately stylized rather than a verified likeness. Bob’s fictional vehicle progression follows cumulative tips; an occasional simulated loss resets that progression only, never the user's wallet. A new project has an arrival sequence, and active Bob cannot appear as a random ambient pedestrian. Ambient characters evacuate at the start of destruction. Existing construction-site cat visits remain separate.
- Two new secret structures and 45 new commentary messages. No spoilers.

## QA and limitations
Desktop Chromium smoke tests use in-memory storage and simulated elapsed time. Physical Android haptics, motion handling, actual IndexedDB persistence and GitHub deployment require device QA. The unchanged portions of a partially destroyed UI remain visually intact, but check-in editing remains paused until Rebuild. Individual positions of debris are not serialized; timed aftermaths reconstruct from saved event metadata. Ambient animations and soft-body / rigid-body effects are stylized approximations. The more elaborate rare repair gag and additional character-specific idle interactions are not included in this build.

---

Previous release documentation follows for reference.

# Out the Door v1.7.0 — Animation and physics refinement

Upgrade: export a JSON backup, upload all nine files to the existing GitHub Pages repository, then check for updates. The IndexedDB database name and saved schema remain unchanged. No personal data is included in this package.

- One continuous scene: visible UI elements are cloned at their measured screen positions and dimensions before the live controls are hidden. The clones move into the debris pile rather than spawning a separate pile. Event-specific force patterns drive the same physics scene. Only visible elements are captured; after a reload the timed aftermath is reconstructed, not restored pixel-for-pixel.
- Earthquake and Revenge on Claire use shaking and collapse; tornado uses a vortex; tsunami sweeps elements sideways; alien and gravity lift them; Crumb and fireworks impart local impulses. Disco uses flexible-looking CSS deformation and a reverse reassembly animation, not a full soft-body solver. System Failure progressively removes controls and displays a fictional black/green terminal with randomized in-universe messages. No external data, network requests, or real family information are accessed by the effect.
- Bob remains faceless and wordless. Separate shoulders, elbows, hips, knees, torso and head move with spring-smoothed procedural poses responsive to motion and drag. This is an approximation of ragdoll behavior rather than a fully constrained multi-body physics engine. Worksite limbs now animate separately. Existing phone/photo, tips, construction lifecycle, cat behavior and motion settings remain.
- All existing prices, tiers, timers and free testing remain. Two new surprise structures and 45 new dialogue lines are included.
- QA: JavaScript syntax passed. Desktop Chromium with injected HTML/CSS/JS and simulated storage passed all ten launch/rebuild smoke tests; full initial-to-aftermath sequences exercised for earthquake, disco and system failure; changing Bob joint transforms, a pointer drag, terminal replacement, Disco deformation and backup validation checked. No uncaught browser errors in these runs. Real Android frame rate, appearance of the handoff across themes, sensors/vibration, actual IndexedDB and deployment are not verified in this release. Existing user-tested sensor and vibration logic was retained.

---

# Out the Door v1.6.0 — Interactive aftermath

**Upgrade:** back up your JSON first, replace all nine files in the existing GitHub Pages repository, then check for updates. The local database name and schema version are unchanged. Existing v1.x records, rentals (including legacy Budget Cuts), and consumables are supported.

- Chaos duration selector: 1 point / 1 minute; 10 points / 10 minutes; 20 points / until Rebuild or a new app session. No daily cap; testing remains free. The countdown starts after the effect animation (approximately five to seven seconds). Rebuild is always available and does not refund points. Timed sessions reconstruct the wreckage from the saved deadline on reopening; unlimited sessions end on a fresh load. Individual debris positions are not saved.
- Wreckage contains inert visual clones of actual UI components. Drag and throw them with touch or mouse; gravity, approximate collisions and friction run locally during the aftermath. Motion sensors and earthquake vibration are optional; hardware support depends on browser/device settings. Theme and disaster sounds remain off by default.
- Bob is faceless and wordless. His disaster reactions vary by construction progress. He can be dragged; he calls his family and holds a photo, drops them on strong tilts or shakes and searches for them. When the app is restored he lands at the construction site or leaves if the finished building was lost.
- Tip Bob once per point for ten minutes off construction, up to ten tips per project (20 minutes minimum project duration). Tips are free in testing, persist locally and survive unfinished-project destruction. Weather and Crumb Attack from Check-in still damage construction. Unfinished projects restart at app restoration with the same structure; completed ones require a new purchase.
- Construction-site cats disappear during chaos and return if the building remains; full-page roaming cats are not implemented. Skyscraper construction grows from the base. Two new surprise buildings and 45 new commentary lines.

**QA:** desktop Chromium with injected HTML/CSS/JS and simulated storage: tested real pointer dragging, synthetic sensor events, timed restoration, build tips and demolition, and save validation. Direct page navigation was blocked, so actual Android PWA/IndexedDB persistence, service worker update, vibration, real sensors, and performance remain device QA.

---

# Out the Door v1.5.0 — A Little World

Deploy all nine files to the existing GitHub Pages repository root. Export a JSON backup before updating. Use Settings > App updates > Check for updates after deployment. Do not clear browser data or change the site URL.

## New in v1.5
- Little Builder now lives directly on the bottom of Check-in, with transparent scenery. The skyscraper grows to the height of the scrollable Check-in content, behind the usable controls. No builder card on Shop.
- Construction uses a separate saved start timestamp; older purchases migrate from their original purchase timestamp. The two-hour clock runs while the app is closed.
- Tornado, tsunami, earthquake and Crumb Attack damage construction when triggered on Check-in. Unfinished projects restart the same building at no additional charge. Completed structures are retired permanently on destruction and the worker leaves; a new project requires a new purchase (1 point or free in testing). Tapping a completed structure demolishes it without a separate charge. Other tabs do not damage the building. Non-destructive effects leave it alone. Visible debris lasts several seconds.
- Crumb and Zoey visit the construction site, sit or nap, and occasionally knock it down. Only one visits at a time; visits happen while Check-in is open, with a small chance of destruction and a five-minute grace period for newly completed buildings. Full app-wide roaming pet rentals remain a future feature. Cat encounters do not consume points.
- Two new secret building designs join the existing pool, with weighted rarity and no immediate repeat. 45 fresh commentary lines have been added across all scoring tiers and voices. Future feature releases should expand both pools without revealing the surprises.
- Existing check-ins, rental entitlements, purchase ledger, scores and testing preferences are preserved. Construction lifecycle fields are included in JSON backup. Use v1.5 or later to restore a v1.5 backup without losing the new construction fields.

## v1.5 QA
JavaScript syntax and desktop Chromium interface tests with simulated saves and elapsed time passed: all seven building artwork types, v1.4.1 ledger migration, progress and state reload, storm destruction and aftermath, skyscraper height, completed tap demolition, cat rendering and cat demolition, off-tab safety, repurchase guard and point charge, and simulated failed-save rollback. No uncaught browser errors in these tests. Actual Android PWA appearance, audio, IndexedDB persistence and deployed service-worker upgrade are not verified by this test. Random cat timing and the two-hour duration were simulated rather than observed in real time.

---

# Out the Door v1.4.1 — Chaos & Construction

Deploy all nine files in this archive to the same GitHub Pages repository root. Export a JSON backup before updating. Use Settings > App updates > Check for updates after deployment. Do not clear browser data or change the site URL. No private records are included in this archive.

## New in v1.4.1
- Unlimited Chaos Control: free in testing, one point per use in paid mode, with the normal balance guard. Old consumable history is retained; backups with more than five entries per day now validate.
- Destructive effects have a 3.5-second aftermath stage with broken interface pieces, or black plate shards for Crumb Attack. Skip restores immediately. Disco and fireworks retain their original timing.
- Little Builder: choose the construction reward in Chaos Control. One point (free in testing) starts one random cottage, skyscraper, lighthouse, cabin or workshop. The builder walks and hammers in a collapsible scene on Check-in and Shop; progress uses elapsed wall-clock time over two hours. Closing the app does not pause construction. The completed building remains visible until the next project. Only one project may run at once; consecutive building types differ. The project is saved in the existing local ledger and included in JSON backup.
- More hidden commentary lines.
- Same IndexedDB database, version-1 backup format, scoring, and existing rental entitlements. Backups containing new rewards or more than five daily uses require v1.4.1 or later.

## New in v1.4
- Floating lightning button opens Chaos Control on any tab. Ten one-shot effects: Tornado, Tsunami, Earthquake, Alien Invasion, System Failure, Crumb Attack, Gravity Failure, Disco Fever, Fireworks, Revenge on Claire. Each costs 1 point in paid mode or 0 in test mode. No daily use limit in either mode; no overlapping short effects. A successful save records the purchase before playing. Effects last 5–6.5 seconds; destructive effects add a 3.5-second aftermath with visible rubble. All may be skipped; they never alter check-in fields. Reduced-motion preference substitutes a brief static announcement. Optional consumable sounds default off; share the volume setting.
- A local consumable ledger tracks dates, costs and daily use; spending does not alter performance points. Ledger survives reload and is included in backups. Old backups default to an empty ledger. Restoring an older backup replaces the ledger along with other saved state.
- Retro intro now features an original wilted flower with falling dew. Both startup melodies extended to roughly 2.8 seconds; sounds still default off. Startup sounds can play independently of intro animations.
- Clear all check-in fields clears only the selected day's times/hygiene after confirmation, including the baseline if explicitly selected. Day type, other days and purchases remain. Clearing a scored departure changes earned points, so the wallet can become negative if points were already spent.
- Clear all features pauses equipped rentals without removing entitlements or changing expiry. Reset shop testing deletes only free trial rentals; paid purchases and consumable spending are retained.
- New theme-aware commentary popup appears when a workday check-in transitions to complete. It fades after six seconds, can be dismissed, and remains readable on the check-in page. Claire’s Silence suppresses it. New dialogue is not listed here.
- v1.3.1 legacy rental compatibility retained. No database name or schema version change. Existing records, settings and rental histories remain supported.

## Verification
v1.4.1 QA: JavaScript syntax checked. Desktop Chromium with simulated saves passed ten consecutive activations, backup validation above the old cap, earthquake aftermath hold and auto-restore, one active construction limit, simulated halfway/completion and reload, and paid point deduction. No uncaught page errors in these tests. Two-hour wall-clock duration was tested by changing the saved timestamp, not by waiting two hours. Actual Android PWA, IndexedDB and service-worker deployment remain device QA tasks.

Earlier v1.4 QA: Desktop Chromium interface smoke tests using injected HTML/CSS/JS and a mocked save function exercised all ten effects and early cleanup, legacy rental validation, cap and paid balance accounting, simulated state reload, Retro intro, clear features, clear check-in and commentary. Local HTTP/file navigation was blocked by the environment; real IndexedDB/service-worker updates, Android audio and mobile animation quality still require device QA. 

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

## v1.9.2 — Temporary Morning Time Study

- From December 16, 2026, open the collapsible Morning Time Study on Check-in. The target is 10 completed workday samples, not a calendar deadline. Mark days off using the existing workday/day-off control; days off and incomplete study days do not count. Actual workdays can include weekends when you work them.
- Use the normal wake, departure and arrival fields; they are reused without duplicate entry. Tap Now at the end of each checkpoint, optionally Start for a measured task duration, or Skip when not applicable. Edit times manually if needed. Checkpoints can be completed in any order; interval calculations use chronological finish times. If any checkpoint is missing, interval estimates are withheld. All times use local minute precision.
- Add, remove or reorder custom checkpoints before logging a new study day. Each logged day's task list is preserved. Optional shower override and interruption notes are local-only. The study does not change scores, rewards, hygiene, or construction.
- Export Time Study generates a separate Excel workbook with Daily log, Checkpoints, Averages and Read me sheets. Averages include complete workdays only, with actual shower / non-shower groups, sample count, mean, minimum and maximum; unknown shower status appears only in the all-workdays group. The existing regular check-in Excel export is unchanged. JSON backups now also contain study data; pre-study backups are accepted with an empty study. The study can remain available after 10 samples and never deletes automatically. Remove in a future release only after the user's confirmed export.
- QA: Chromium with simulated database storage (localhost navigation blocked) verified real UI Now/Start/Skip, saved-state validation and simulated restore, old-format migration, off-day/incomplete/future-day exclusions, sample averages, and generated XLSX ZIP/XML contents. Actual Android persistence, service worker update and device download remain device QA items.
- No new consumables, buildings, commentary, or themes; core features and normal reward pricing remain unchanged.

## v1.9.3 — Checklist visibility hotfix
- Show the full checklist before the study begins, as a read-only preview; customization remains available.
- Open the study panel by default. Date limits, 10-workday goal and scoring remain unchanged.
- Explicitly exclude pre-study dates from completed sample counts.

## v2.0.0 — Profile, themes & QA

Deploy all nine files over the v1.9.4 release. Back up real records before replacing files. This release retains the existing IndexedDB database, scoring thresholds, 14 disaster types, reward ledger and temporary 10-workday study. The live study checklist and its configuration filter the two retired checkpoints by identifier and label; the historical snapshots and raw export are retained. Bob's arrival now moves the same site SVG worker into its work position before changing gait to construction.

- Profile replaces the History navigation tab; History remains accessible inside Profile. Available points include once-only achievement credits/debits, while lifetime earned is the sum of positive departure scores and positive achievement credits before expenses and penalties. Historical positive milestones are recognized; existing negative milestones are marked without retroactive deductions. The commemorative four-negative-unlock badge has no additional deduction.
- Three new themes (360 Edition, Midnight Observatory, Paper & Ink) have original graphics and synthesized sounds. All are free to enable during the 2.0 feature cycle. Theme previews are separate from paid rentals; patch releases retain access, and a major/minor version change expires this release's preview access. Existing paid rentals remain intact. Every fresh launch plays the active intro; browser autoplay policy may mute sound until an interaction. Sounds are independently configurable; achievement sounds default off.
- The randomized startup scene is scheduled 15–45 days after initialization and each real incident. It runs only on eligible fresh launches and does not use points. The vacuum remains visible until Bob takes it off-screen. Real theft increments Bob's fictional inventory; he keeps the first and can sell later stock during an ambient encounter. Proceeds increase fictional vehicle wealth, not the user's points. Settings includes no-cost preview triggers for this feature cycle; these do not change the incident schedule, finances or achievement history.
- Developer Mode: tap Installed version seven times in Settings, confirm, then test in a cloned, unsaved state for up to ten minutes, three sessions per local day. Exiting restores the original in-memory state; export, restore and update operations are disabled while in QA. The quota is a self-control aid, not a security boundary. The full-release test buttons are separate from permanent Developer Mode. No hidden achievement requirements or secret building catalog are shown in normal UI.
- Two secret structures and 45 additional commentary lines added; no spoilers.

Testing: JavaScript syntax checks and rendered Chromium tests using simulated IndexedDB calls passed the retired-checkpoint migration, historical snapshot preservation, positive achievement point and profile, free theme activation, QA isolation, vacuum persistence/exit, and continuous worker movement. Direct navigation was blocked by the browser environment, so service-worker update, real storage persistence, actual audio autoplay, Android vibration and touch performance require device QA. The startup sale animation and character reach are simplified; verify on the device. No new disaster types. Do not retire the time study until final export is confirmed.

## v2.0.2 — Cleanup and organization hotfix
- Vacuum incident now advances one phase per animation frame, with independent timing. The same nozzle, canister and hose remain visible after manual cleaning, through Bob's approach, pickup and continuous exit. Test scenes do not add inventory or earnings. An explicit preview close, destructive event or viewport-width change can still cancel a scene.
- Bob wears his recognizable orange work shirt and yellow hard hat at the stand and uses the same walking artwork as cleanup. Gambling losses are under Personal finances, with construction statistics separate from vacuum sales.
- Startup audio uses the existing Theme / startup sounds setting; blocked audio is skipped without a prompt or delayed playback.
- Check-in has a compact available-points indicator; departure score remains unchanged.
- Shop and Settings now have category pages. Existing controls, rewards, prices, history, local storage and feature-cycle preview permissions are retained. Developer Mode is still accessed by tapping the installed version seven times under Settings > About Out the Door.
- Morning Time Study remains available; its export can also be reached from Data & Backups.

## v2.0.3 — One Bob and construction cleanup
- The original articulated Bob rig now supplies the Meet Bob portrait for every location, the stand, sale, startup cleanup, construction, lounge and walking character. Clothing and hard hat no longer change based on whereabouts. Vehicle art remains the existing simplified vehicle illustration.
- Newly damaged buildings leave a persistent 24-piece rubble field on Check-in, including incomplete construction damage. Historical demolitions do not create new rubble. Drag the free front-end loader to scoop up to eight pieces, drive its bucket off the right edge, then reverse for another pass. Each dumped load is saved; undumped pieces return to the pile if the view is interrupted. The yard is a separate deterministic illustration of the demolished building's rubble rather than a continuation of the chaos physics bodies.
- Hire Bob for 1 point (free in the existing reward test mode) to clear a rubble field. A paid job lasts up to about 18 seconds and adds $10 to Bob's fictional earnings, not to the user's points. The cost and job state are saved together; jobs finish if the application is closed beyond the deadline, and are not charged again. Bob's stand closes while he cleans and his profile reflects cleanup duty. Existing construction timer continues unchanged.
- Ambient NPCs and customers now have randomized height, build, skin, hair, clothing, accessories and walking variants. Geoff and Zira have a dedicated joint walking encounter, with a leash and brief nervous pauses. Sleeping ambient cats enter, rest, rise/stretch and walk off-screen, rather than fading out. Ambient Off and reduced-motion restrictions remain.
- Startup theme audio waits up to 450 ms for the AudioContext to enter running state, starting visuals and sound together. No permission prompt. If autoplay stays blocked, the intro plays silently, without queued or delayed startup sound. Settings audio toggle and theme replay remain. Browser/OS policy cannot be overridden by the app.
- No new chaos events. All previous scoring, check-in study, rewards, preview permissions, and Developer Mode remain. New cleanup purchases and rubble state require v2.0.3 or later to restore; retain a pre-update backup if rolling back.
- QA: syntax, mobile-sized rendered Chromium (simulated IndexedDB), shared Bob identity across location strings and actual profile/stand, random NPC variants, three-pass manual pointer cleanup, scroll release, paid cleanup debit and ledger validation, tab changes, job expiry recovery, ambient cat/Geoff-Zira journeys, mocked asynchronous audio resume/blocked fallback, real user-gesture audio context replay. No physical Android test, actual IndexedDB reload or service-worker deployment test.

## v2.0.4 — Special Editions Update

Deploy all nine files together. Export a JSON backup before upgrading. Version/cache: 2.0.4. Data remains local. Older builds do not understand the new rewards and garage fields; keep the pre-update backup for rollback.

- Only Azure Edition, Blocky Edition, Graphite, Evergreen, Blueprint and Ember are free feature previews. Previous free previews expire without a charge; ordinary paid rentals retain their existing dates and cost. 360 Edition, Midnight Observatory and Paper & Ink return to 20 points / 14 days. Azure and Blocky normally cost 25 points / 14 days after testing; four simple themes normally cost 8 points / 7 days. Existing Developer Mode stays isolated and restricted; its original test actions are available inside it, not unrestricted public previews.
- Full-screen startup art hides the ordinary header/interface while saved theme loads. Fresh launch is silent, while theme activation and replay can play original synthesized sound if enabled and allowed by the browser. Theme-specific fade, zoom-out or stepped reveal. Android may show its own PWA splash first.
- Shop groups permanent and special editions. A persisted rotation scheduler and optional in-app return alerts are prepared but deliberately inactive until six non-preview rotating editions are present. Five special editions exist in this release. Existing rentals remain valid while unavailable. No background/device push notifications are implemented.
- Bob's vehicle progression is one purchase per cooldown: 14–42 days plus substantially higher fictional purchase prices. Migrated Bob keeps his existing cash and vehicle, with a 21-day cooldown. A second work vehicle becomes possible; the garage shows both. Previously owned high-end vehicles are grandfathered. Casino visits have a 14-day minimum interval; losses usually affect only a portion of cash, but rare total losses remain possible. Sunday church/family activities take precedence over idle activities, never paid construction/cleanup. Sunday encounters occur while the app is open and ambient animations are enabled; they do not run while closed. Bob's family can walk before he owns a car.
- Ambient overflow/scroll anchoring corrections; two rare NPC accessory encounters, 45 commentary additions and two secret buildings. No additional chaos events or changes to study/scoring.
- QA performed: node syntax check; rendered mobile-sized Chromium with simulated storage, preview migration, free/paid display, saved theme reload and silent cold boot, actual unlocked AudioContext on Blocky activation, full-viewport intro and skip, old truck/cash preservation, cooldown and single upgrade, Sunday location, shop alert setting, Crumb preview scroll unchanged at 400px. Physical Android PWA, real IndexedDB/service-worker deployment, audio audibility on device, and long-running progression/rotation require device QA.

## v2.0.5 — Azure Edition visual hotfix

This patch is deliberately limited to Azure's presentation. The v2.0.4 PS2-inspired introduction and gesture-triggered activation sound are unchanged. The near-black and silver interface uses two soft, feathered ribbon layers, wider than the viewport at every point in their slow drift. The background is decorative, fixed, non-interactive and does not change the layout, button targets, five bottom tabs, data or ambient actor positions. Lighter system-font weights, translucent panels, silver selection highlights, and direction-aware 330ms tab transitions replace the previous blue-heavy styling. Reduced-motion preference and the existing Theme animations setting stop the decorative movement and tab transitions. Tab transitions are cancelled before rerendering or capturing rubble.

Version and service-worker cache updated to 2.0.5. This is a hotfix; the six v2.0.4 free previews remain active, and all paid rentals, Bob data, study, scoring, achievements and event mechanics are unchanged. Back up before deployment and replace all nine files together.

QA: Node syntax checks, isolated tab-transition logic tests (direction, cancellation, same-tab, theme/reduced-motion/chaos guards), original source comparison, SVG XML and package verification. Local Chromium's binary is not installed in this workspace; actual viewport, movement, contrast, performance and Android/PWA rendering still need device QA.


## v2.0.6 — Theme graduation and offline Developer Mode activation
- Azure and Blocky: 25 pts / 14 days. Graphite, Evergreen, Blueprint and Ember: 8 pts / 7 days. Free feature-cycle preview entitlements expire without a charge. Existing paid rentals and expiry dates are preserved. These themes remain available for isolated testing in Developer Mode.
- Settings > About Out the Door: tap Installed version seven times. Three standard ten-minute sessions per local calendar day. After the third, the activation dialog shows the next unused Batch A request code. Copy it to Claire and supply the matching response from the previously issued private recovery PDF. The dialog accepts case-insensitive codes with or without dashes. Cancel or an incorrect code consumes nothing.
- Each valid response grants a single additional ten-minute isolated session. Redemption is saved before the session starts; the standard daily counter is separate. Batch A has 100 pairs; standard sessions still work after the batch is exhausted. The ZIP contains request codes and SHA-256 response verifiers, not plaintext responses. Keep the private recovery PDF offline; do not deploy it to GitHub.
- Redemption history is included in local state and JSON backups. Restoring a backup merges it with the current local history and retains the greater allowance count for the same day. A fresh browser can only know what its imported backup contains; clearing storage, restoring elsewhere or editing source can bypass a local honor-system restriction. It is not DRM or remote authentication.
- Deployment: export a current JSON backup, replace all nine files in the same repository, then check for updates. Same database and schema; service-worker cache and app version 2.0.6.


## v2.0.7 — Developer Mode survives app closure
- Admission starts a fixed ten-minute wall-clock deadline. Closing, reopening, refreshing or backgrounding OTD never restarts the timer or consumes a new admission. The remaining time is checked on startup, focus, page restoration and visibility changes.
- The disposable sandbox is saved separately in browser localStorage, with an admission deadline also recorded in real IndexedDB state. Reopening while both records match and the deadline is in the future restores the sandbox, including the currently tested theme and sound/animation preferences, before the normal cold-start animation runs. Cold opens remain silent as before.
- Explicit Exit, expiry or stale/missing sandbox data discards the test snapshot and clears the real admission marker. The original real state remains separate; backups and updates stay protected in Developer Mode. The existing three-per-day allowance and Batch A code repository are unchanged. If browser storage is unavailable/full at admission, the attempt is not consumed; a subsequent sandbox-save failure is reported.
- Deploy all nine files after exporting a JSON backup; database name/schema and backup format remain unchanged. Service worker cache and version: 2.0.7. The QA snapshot is disposable and not included in JSON exports.


## v2.0.8 — Theme startup-to-interface transitions
- The actual startup scenes, their duration, artwork and original audio are unchanged. 360 Edition retains the existing transition exactly. Graphite, Evergreen, Blueprint and Ember also retain their existing transition.
- Retro: show the bare theme background for approximately one second after the intro fades, then reveal randomly shuffled interface modules in waves of one or two, with an old desktop-style snap into place.
- Golden Morning: warm golden light sweeps across the dashboard as modules gently rise into place.
- Midnight Observatory: stars briefly shimmer over the dark background while the modules resolve gradually from a quiet blur.
- Paper & Ink: the central page gently uncurls with a subtle perspective bend; surrounding controls fade in.
- Azure Edition: the background is revealed first, followed by a deliberate pause and a soft interface-wide fade.
- Blocky Edition: slower stepped chunks reveal individual interface modules with a stagger, instead of the preceding rapid whole-screen clip.
- Custom reveal animations clean themselves up on completion, page hiding, skip, exit from Developer Mode, a new intro, or a main-view replacement. Animation-disabled and reduced-motion paths remain unchanged. The cold-start sound policy remains silent. Deploy all nine files after exporting a JSON backup; cache/version 2.0.8, no database changes.


## v2.0.9 — Startup lifecycle and Chief QA pass
- All theme intros and planned transitions are preserved. One boot controller cancels old timers, overlays, animation handles and visibility flags on skip, replacement, backgrounding and interruption. Interrupted reveals replay when returning to the app. In QA only, returning after at least half a second in the background also replays the current theme's silent cold intro.
- Retro uses explicit visibility per randomized module wave. Full redraws are deferred during handoffs; direct module replacements inherit their prior slot's elapsed reveal instead of ending the entire transition. This addresses the premature reveal path in v2.0.8.
- On first launch, a one-time isolated three-hour Chief QA session starts automatically, replacing or extending a previous QA session without touching ordinary daily use or the 100 recovery codes. Its wall-clock deadline and grant-used marker persist locally; exit or expiry restores real data. Restore merges the grant-used marker with existing local history. The normal ten-minute restriction returns after the pass.
- Back up your JSON, then deploy the nine files to the same URL. Database and backup schema unchanged; cache/version 2.0.9.
