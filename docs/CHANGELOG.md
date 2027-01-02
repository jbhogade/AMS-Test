# AMS-Test change log

## 2027-01-02 — Audit pass 2: docs sync (idle auto-logout, password rules, SQL backup)

- **Docs** (`README.md`, `docs/README.md`): added the Idle auto-logout paragraph (Settings > General, 5-10 min, `portalPrefs.idleTimeoutMinutes`, shared watcher from `initLayout`) so the docs match the shipped feature.
- **Mirrored to AMS-v4-0** in the same pass: `sqlBackup` hidden from the Access Rights checklist and Role Access matrix (`js/role-access.js`, `js/access-rights.js`), `amsApiFetch` 403 stale-guard parity (`js/dummy-data.js`), missing `sql-backup` `PAGE_TITLES` entry (`js/layout.js`), `AmsConfig.ready()` backup folder init (`server/ams_django/ams/apps.py`), README/docs sync (no more "no password field" text), and cache-bust bumps (`layout.js?v=pw4`, `dummy-data.js?v=el7` / `?v=wr3`, `role-access.js?v=fz4`, `access-rights.js?v=fz4`; `pages/log-report.html` main.css `pw2`).
- **Verification**: JS syntax OK both repos; harnesses idle_logout 27, password_gate 18, error_log 45, refresh 31, pw_checklist 37, mobile_report 51, mobile_history 17, warranty_asset 23, warranty_mobile 15, prefs_unit2_v4 all green on both repos; Django sqlite suite 134 tests both repos (same 7 sandbox-only `PasswordChangeGateTests` failures, 7 skipped); SQL schema 36 tables, columns identical across repos, no duplicate indexes, 0 broken local HTML refs.
- **Restart the Django** server and hard-refresh (`Ctrl+F5`).

## 2027-01-02 — Audit fixes: AMS-v4-0 user Site parity, SQL duplicate indexes, dead code

- **AMS-v4-0 user Site backend parity** (`server/ams_django/ams/db.py`, `views.py`, `database/AMS-v4-0.sql`): the v4 frontend already required a Site on User Master create/edit and read `sess.site`, but the v4 schema and API never stored or returned it. Added nullable `site NVARCHAR(200)` to `dbo.ams_users` and `dbo.ams_user_profiles` (CREATE + idempotent ALTER guards in both `db.py` and the SQL script), `site` in `_USER_COLUMNS`/`_row_to_user`/`users` TableDef, `create_user(..., site, display_name)` and `update_user(..., site=None)`, `site` in login / `profile_dict` / `user_summary` payloads, `site` required on `POST /api/auth/users`, and `site` persisted on user update. **Re-run `database/AMS-v4-0.sql` (or start the API, which applies the ALTER guards) to add the `site` columns to an existing AMS-v4-0 database.**
- **AMS-v4-0 SQL duplicate indexes** (`database/AMS-v4-0.sql`): removed a duplicated `IX_ams_mobiles_status` / `_type` / `_site` block and a duplicated `Employees` section comment.
- **AMS-Test backup view dead code** (`server/ams_django/ams/views.py`): removed an unreachable duplicate `return` and duplicated `except Exception` block in `backup()`.
- **Tests**: new `UserSiteTests` (5) in both repos' `ams/tests/test_security.py`; Django sqlite suite now 134 tests (same 7 sandbox-only `PasswordChangeGateTests` failures, 7 skipped); idle harness 27/27 both repos; schema audit: `db.py` TableDefs vs SQL columns and SQL columns across both repos now identical, no duplicate indexes, no broken local HTML refs, all JS syntax OK.
- **Restart the Django** server on AMS-v4-0 and re-run `database/AMS-v4-0.sql` so existing databases get the `site` column.

## 2027-01-01 — Idle auto-logout (admin global 5-10 minutes)

- **Admin global setting** (`pages/settings.html`, `js/settings.js`, `js/dummy-data.js`): new `Auto-logout after inactivity (minutes)` select in Settings > General, visible only to Super Root / Supreme Root. Options 5..10 minutes (default 10); values are clamped to 5..10 on read and save. Stored in the SQL `portalPrefs` document (`idleTimeoutMinutes`) so one choice applies to every user and browser; the General form saves portal name + timeout in a single PUT.
- **Idle watcher** (`js/dummy-data.js`, started from `initLayout` in `js/layout.js`): listens for `mousemove`, `mousedown`, `keydown`, `wheel`, `scroll`, `touchstart`, `click`, `input`; throttled activity resets the countdown, and the last-activity stamp is shared across tabs via `localStorage` (`ams_idle_last_activity`, cleared on logout/session clear). On expiry it calls `amsLogout()` with no warning dialog. A reduced admin timeout takes effect on the next prefs refresh without a reload. The login page does not start the watcher.
- **API guard** (`server/ams_django/ams/views.py`): `PUT /api/collection/portalPrefs` only lets Super Root / Supreme Root change `idleTimeoutMinutes` (other roles keep the admin value), always clamps to 5..10, and preserves the stored timeout when the key is omitted.
- **Seeds**: `portalPrefs` default in `server/ams_django/ams/db.py` and `database/AMS-TEST.sql` now includes `"idleTimeoutMinutes":10`.
- **Cache-bust**: `dummy-data.js?v=el6` / `?v=wr2` (assets, mobiles), `layout.js?v=pw3` (all pages), `settings.js?v=sql2`.
- **Tests**: new JSDOM harness `/tmp/opencode/idle_logout_unit.mjs` 27/27 on both repos; new `IdleTimeoutSettingTests` (5) in `ams/tests/test_security.py`; Django sqlite suite 129 tests (same 7 sandbox-only `PasswordChangeGateTests` failures, 7 skipped); existing harnesses all green on both repos.
- **Restart the Django** server, then hard-refresh (`Ctrl+F5`).

## 2026-12-31 — Warranty badges + Replaced-not-working status (Assets & Mobiles)

- **Shared helpers** (`js/dummy-data.js`, block `6a`): `amsTodayIsoDate` (local-timezone today, not UTC), `amsWarrantyInfo` -> `{ key, label, badge }` (`Warranty Expired` red / `Warranty Active` green / `No Warranty Date` grey), `amsWarrantyBadgeHtml`, `amsIsNotWorkingReason` (Damaged / Faulty, Not Working), `amsReplacedReasonOf` (reads `replacesReason` or the `Replaced by ...` history note `Reason: ...`), `amsWasNotWorkingBeforeReplace` (`previousStatus`), `amsIsReplacedNotWorking`, `amsExtraStatusBadgesHtml`, `amsAssetRowClass`, `amsIsWrittenOffAsset`, `amsIsInStockAssetItem`.
- **Assets + Mobiles tables** (`js/assets.js`, `js/mobiles.js`): Warranty End cell now shows the date plus a state pill; Status cell shows the existing pill plus a red **Not Working** pill beside **Replaced** when the old unit was replaced for Damaged / Faulty (or was already marked Not Working before it was replaced); the row gets a subtle tint (red for replaced-not-working, amber for warranty expired). View modal shows the warranty pill, the extra status pill and a `Replacement Condition` row.
- **Stock summary** (`renderAssetStockSummary`, both pages): `Retired/Scrapped + Not Working` now also counts the replaced-not-working units (they are never "In Stock"); plain `Replaced` (e.g. Upgrade) is unchanged.
- **Replace flow** (`js/assets.js`, `js/mobiles.js`): when the old unit was `Not Working` at replace time, `previousStatus = "Not Working"` is stored on it so old records without a reason note still classify correctly.
- **Styles** (`css/assets.css`): `.status-cell .badge + .badge`, `.warranty-cell .badge`, `.ams-row-replaced-nw` / `.ams-row-warranty-expired` row tints (+ hover variants).
- **Cache-bust**: `assets.css?wr1` (assets, mobiles, asset-distribution, sim-cards), `dummy-data.js?v=wr1` (same 4 pages), `assets.js?v=wr1`, `mobiles.js?v=wr1`.
- **Tests**: new JSDOM harnesses `/tmp/opencode/warranty_asset_unit.mjs` (23) and `warranty_mobile_unit.mjs` (15) pass on both repos; existing harnesses still green (assign_no_old_record 50, mobile_report 51, mobile_history 17, error_log 45, refresh 31, pw_checklist 37, password_gate 18); `node --check` clean.
- **Restart the Django** server, then hard-refresh (`Ctrl+F5`).

## 2026-12-31 — Warranty badges + Replaced-not-working status (Assets & Mobiles)

- **Shared helpers** (`js/dummy-data.js`, block `6a`): `amsTodayIsoDate` (local-timezone today, not UTC), `amsWarrantyInfo` -> `{ key, label, badge }` (`Warranty Expired` red / `Warranty Active` green / `No Warranty Date` grey), `amsWarrantyBadgeHtml`, `amsIsNotWorkingReason` (Damaged / Faulty, Not Working), `amsReplacedReasonOf` (reads `replacesReason` or the `Replaced by ...` history note `Reason: ...`), `amsWasNotWorkingBeforeReplace` (`previousStatus`), `amsIsReplacedNotWorking`, `amsExtraStatusBadgesHtml`, `amsAssetRowClass`, `amsIsWrittenOffAsset`, `amsIsInStockAssetItem`.
- **Assets + Mobiles tables** (`js/assets.js`, `js/mobiles.js`): Warranty End cell now shows the date plus a state pill; Status cell shows the existing pill plus a red **Not Working** pill beside **Replaced** when the old unit was replaced for Damaged / Faulty (or was already marked Not Working before it was replaced); the row gets a subtle tint (red for replaced-not-working, amber for warranty expired). View modal shows the warranty pill, the extra status pill and a `Replacement Condition` row.
- **Stock summary** (`renderAssetStockSummary`, both pages): `Retired/Scrapped + Not Working` now also counts the replaced-not-working units (they are never "In Stock"); plain `Replaced` (e.g. Upgrade) is unchanged.
- **Replace flow** (`js/assets.js`, `js/mobiles.js`): when the old unit was `Not Working` at replace time, `previousStatus = "Not Working"` is stored on it so old records without a reason note still classify correctly.
- **Styles** (`css/assets.css`): `.status-cell .badge + .badge`, `.warranty-cell .badge`, `.ams-row-replaced-nw` / `.ams-row-warranty-expired` row tints (+ hover variants).
- **Cache-bust**: `assets.css?wr1` (assets, mobiles, asset-distribution, sim-cards), `dummy-data.js?v=wr1` (same 4 pages), `assets.js?v=wr1`, `mobiles.js?v=wr1`.
- **Tests**: new JSDOM harnesses `/tmp/opencode/warranty_asset_unit.mjs` (23) and `warranty_mobile_unit.mjs` (15) pass on both repos; existing harnesses still green (assign_no_old_record 50, mobile_report 51, mobile_history 17, error_log 45, refresh 31, pw_checklist 37, password_gate 18); `node --check` clean.
- **Restart the Django** server, then hard-refresh (`Ctrl+F5`).

## 2026-12-29 — Live password condition checklist (red -> green)

- **Shared validator + checklist** (`js/dummy-data.js`): `amsPasswordChecks`, `amsIsValidPassword`, `AMS_PW_MESSAGE` (mirrors `server/ams_django/ams/passwords.py`: 8-128 chars, uppercase, lowercase, digit, symbol), `amsPasswordChecklistHtml`, `amsPasswordChecklistUpdate`, `amsPasswordChecklistBind`. Each rule row starts red with an x and turns green with a check as soon as the typed password meets it; the confirm row (`Passwords match`) only appears where a confirm field exists.
- **Where shown**: Profile > Change Password (`pages/profile.html`, `js/profile.js`), the forced "Set a new password" overlay (`js/layout.js`, on every page), and User Master Add / Edit password field (`js/master-table.js`). User Master and the gate now also block weak passwords client-side before calling the API (User Master previously had no pre-check; Profile already had one, now uses the shared helper/message).
- **Styles** (`css/main.css`): `.ams-pw-checks` / `.ams-pw-check` (red until met, green when met, x -> check glyph).
- **Tests**: new JSDOM harness `/tmp/opencode/pw_checklist_unit.mjs` 30/30 (helper, Profile, gate, User Master red->green states and client blocking); existing harnesses still green (`mobile_report_unit` 51, `mobile_history_unit` 17, `error_log_unit` 45, `password_gate_unit` 18, `refresh_unit` 31, `assign_no_old_record` 50); Django sqlite 124 tests (7 `PasswordChangeGateTests` still need SQL Server).
- Cache-bust: `dummy-data.js?v=el5`, `main.css?v=pw2`, `layout.js?v=pw2`, `master-table.js?v=fz4`, `profile.js?v=pw2` (all pages).
- **Restart the Django** server, then hard-refresh (`Ctrl+F5`).

## 2026-12-29 — Assign To (Subordinate / Actual User) in Mobiles history + Mobile Report

- **Mobile Report** (`js/mobile-report.js`): new sortable column **Assign To (Subordinate / Actual User)** after `Holder / Replacement`; `actualUser` on every row (`Purchase`/`Assigned` resolve the current subordinate, spare/e-scrap/replaced rows blank). User Master subordinate renders `Name (CompanyEmpId)` via `amsGetEmployeeByAmsId` / `amsGetEmployeeDisplayId`; free-text "Other / Not in User Master" renders `text (Other / Not in User Master)`. Holder column becomes `Direct -> Actual` when the actual name differs. Search includes `actualUser`; new KPI card + print summary line `Assigned - Other / Not in User Master` (`amsMobileReportCounts().otherActualUser`).
- **History snapshot** (`js/dummy-data.js`, `js/mobiles.js`, `server/ams_django/ams/db.py` already stored `assigned_to_subordinate` / `assigned_sub_text`): every mobile history push now carries `assignedToSubordinate` / `assignedSubText` at event time — assign/update, no-old-record, replace (old + new), swap, return, transfer, not-working, retired/scrapped, exit return, and SIM-master issue — so the ledger keeps who actually held the mobile after the mobile record's fields are cleared. `amsPushItemHistory` also snapshots the current holder for any mobile event missing the fields.
- **Mobile ID Record modal + Excel download** (`js/mobiles.js`): new `Assign To (Subordinate / Actual User)` column (after Department) using `amsHistoryActualUserText`; table colspan 9 -> 10.
- **Tests**: `/tmp/opencode/mobile_report_unit.mjs` extended to 51 checks (User Master name+ID, free-text flagged, KPI, search by actual user, print summary, 11-column table); `/tmp/opencode/mobile_history_unit.mjs` 17/17; `node --check` clean.
- Cache-bust: `dummy-data.js?v=el4` (all pages), `mobiles.js?v=anr3` (`pages/mobiles.html`), `mobile-report.js?v=el3` (`pages/reports.html`).
- **Restart the Django** server, then hard-refresh (`Ctrl+F5`). AMS-v4-0 mirror pending user confirmation.

## 2026-12-28 — Mobile history table (`dbo.ams_mobile_history`)

- **New table `dbo.ams_mobile_history`** (append-only mobile lifecycle ledger: `event_date`, `action`, `mobile_id`, `display_id`, `ams_asset_id`, `assigned_to`, `emp_id`, `emp_name`, `emp_dept`, `assigned_to_subordinate`, `assigned_sub_text`, `accessories`, `status_after`, `item_id_full`, `reason`, `remarks`, `note`, `source`, `actor_username`, `actor_role`, `data_json`, `updated_at`) with indexes `IX_ams_mobile_history_mobile(mobile_id, event_date)` and `IX_ams_mobile_history_action(action)`. Added to `server/ams_django/ams/db.py` (`SCHEMA_TABLES_SQL` / `SCHEMA_INDEXES_SQL`) and idempotently in a `GO` batch in `database/AMS-TEST.sql`.
- **Collection `mobileHistory`** (`ALLOWED_KEYS`, writes Standard User+, `access.py` + `TABLE_DEFS` in `db.py`): frontend records every mobile history push (`amsPushItemHistory` when `kind === "mobile"`) into `AMS_MOBILE_HISTORY` (`amsMobileHistoryRecord` / `amsMobileHistoryPushEvent`), persisted with `amsDbSave("mobileHistory")` via `amsFlushMobileHistorySave()` (serialised, also flushed before any other mobile save). `js/mobile-report.js` now reads per-mobile history from `AMS_MOBILE_HISTORY` first (full/display/AMS ID match, chronological) and falls back to `data_json` `history[]` when the table has no rows for that mobile.
- **Backfill (old data)**: `AmsDb.backfill_mobile_history()` runs once from `initialize()` while the table is empty, copying each `ams_mobiles.data_json` `history[]` event (`build_mobile_history_record` mirrors the frontend shape, extracts `Reason:` text, computes `mobileId` via `displayId`/leading-ID prefix). `database/AMS-TEST.sql` has the matching one-time `OPENJSON` backfill batch. Client-side `amsBackfillMobileHistory()` is the fallback when the API load comes before/without the server backfill. Re-running the SQL batch or restarting Django never duplicates rows.
- **Tests**: `ams/tests/test_engine.py` adds `MobileHistoryTests` (collection/column promotion, display-ID prefix, reason parsing, record shape); Django suite 117 OK (124 total, 7 `PasswordChangeGateTests` fail only without SQL Server `ams_users`, 7 skipped). New JSDOM harness `/tmp/opencode/mobile_history_unit.mjs` 17/17; existing harnesses still green (`mobile_report_unit.mjs` 41/41, `error_log_unit.mjs` 45/45, `password_gate_unit.mjs` 18/18, `refresh_unit.mjs` 31/31).
- **Upgrade steps on an existing database**: run `database/Setup-AMS-TEST.bat` (or let Django startup create the table/backfill), **restart the Django** server, hard-refresh (`Ctrl+F5`). Cache-bust: `dummy-data.js?v=el3`, `mobile-report.js?v=el2`.
- AMS-v4-0 mirror pending user confirmation.

## 2026-12-28 — Mobile Report (Reports Master)

Per `docs/superpowers/specs/2026-12-28-mobile-report-design.md`:

- **New Report Master tab `Mobile Report`** (`pages/reports.html` `data-report="mobile"`, `panel-mobile`; `js/mobile-report.js`). Computed live from `DUMMY_MOBILES` + each mobile's `history[]`/`lifecycleNotes[]`; no backfill, no schema change, so it covers both old rows and future entries.
- **Categories**: `Purchased` (every mobile row; date = `purchaseDate`, else first `Added to Inventory*` history date, else blank `-`), `Assigned` (status `Assigned` / `In Repair` or `assignedTo` set; holder resolved via `amsGetEmployeeByAmsId`, date = `assignedDate` else last assign history), `Spare` (`In Store` and unassigned), `Replaced - With Reason` / `Replaced - Without Reason` (normal Replace and `NO OLD RECORD` replacements, each replacement counted once; reason parsed from `reason:` in history/lifecycle note, bare/blank counts as *Without Reason*), `E-scrap` (`Not Working` + `Retired / Scrapped`). Multi-category mobiles appear once per applicable category (Purchase always, plus current status/replacement events).
- **UI**: KPI stat cards, Search (ID / IMEI1 / IMEI2 / make/model / site / status / holder / reason), Category / Site / From-To date filters, sortable/column-filterable table (full mobile ID via `amsComputeFullId`), Print (company letterhead + summary/scoped filters via `amsPrintDocument`), Export CSV (`amsExportTableToCsv`), Export Excel (`amsExportTableToXlsx`). Refreshes through `amsRefreshReportsPage`.
- **Permission**: registry key `report.mobile` (label `Report: Mobile Report`) added to `AMS_PAGE_REGISTRY` and `AMS_ROLE_ACCESS_RECOMMENDED` (Standard/Admin/Super/Supreme `full`, Viewer `view`); existing role-access UIs list it automatically, no backend change.
- **Tests**: JSDOM harness `/tmp/opencode/mobile_report_unit.mjs` 41/41 (classification counts, reason parsing, old-row blank dates, filters, KPIs, search by IMEI 2, print summary, CSV extraction, Viewer tab `view` vs `none`, live refresh). `node --check` clean on all edited JS; Django suite 107 OK / 7 skipped (sqlite override settings; 7 `PasswordChangeGateTests` fail only because `test_security.py` needs SQL Server `ams_users`).
- Cache-bust: `reports.js?v=el2`, `mobile-report.js?v=el1`.
- AMS-v4-0 mirror pending user confirmation.

## 2026-12-25 — Error Log (server + browser errors, Actor Role = System Log)

Follow-up: Database-unavailable toasts that `amsNotify` wrote into the Activity Log under the signed-in role (e.g. Super Root) now display and persist as **System Log**. Schema init auto-creates `dbo.ams_error_log` on existing databases and backfills leftover activity/notification rows. Cache-bust `dummy-data.js?v=el2`, `log-report.js?v=el2`.


Per `docs/superpowers/specs/2026-12-24-error-log-design.md`:

- **New table `dbo.ams_error_log`** (`error_id` identity PK, `error_time` default `SYSUTCDATETIME()`, `source` server|browser, `level` error|warning, `category`, `page`, `actor_role` always `System Log`, `actor_username` real operator, `endpoint`, `message`, `detail`, `ip_address`) and index `IX_ams_error_log_time` on `(error_time DESC)`. Added to `server/ams_django/ams/db.py` (`SCHEMA_TABLES_SQL` / `SCHEMA_INDEXES_SQL`) and idempotently in its own `GO` batch in `database/AMS-TEST.sql`.
- **`ams/errors.py`** (new): `classify_db_error()` maps pyodbc failures to `db_connection`, `db_missing`, `schema`, `data_type`, `db_constraint` or `db_error`; `summarize_exception()`; `normalize_category()`; `make_entry()` always files `actorRole = "System Log"`, truncates to column limits; JSONL fallback store (`server/ams_django/error-log-fallback.jsonl`, outside the frontend root, so errors still survive when the DB itself is down).
- **Backend capture**: `_db_error(ex, request)` now records the real exception before returning the unchanged 503 `DB_UNAVAILABLE_MSG` (no SQL text leaked to normal clients); every `except pyodbc.Error:` call site passes the exception and request. `db.AmsDb.log_error()` / `list_errors()` / `clear_errors()`; if the insert fails it falls back to the JSONL file. `ams.middleware.ErrorLogMiddleware` (registered in `settings.MIDDLEWARE`) records uncaught exceptions as `unexpected` and 4xx/5xx `/api/` responses as `api_error` (skips `/api/errors`, 401 and 403 `password_change_required`).
- **API `/api/errors`** (`ams/views.py`, `ams/urls.py`): `GET` (Super Root / Supreme Root only, merges fallback rows first, forces `actorRole = "System Log"` on every row, returns `dbUnavailable: true` if the DB read fails); `POST` (browser reports, authenticated or anonymous for the login page, body <= 16 KB, 30 reports / 5 min per IP -> 429, `source` forced `browser`, category normalized to `client_api` / `client_save` / `client_js` / `client_other`, `actor_role` forced `System Log` even for a Supreme Root caller); `DELETE` (Supreme Root only, clears table + fallback file, logs security event `error_log_clear`).
- **Frontend capture `js/error-log.js`** (included on every page incl. `login.html`): `amsReportError()` POSTs with `keepalive: true`, dedupes same category+message within 5 s, caps 20 reports/page, drops reports targeting `/api/errors` (no recursion), redacts password/token keys, never throws; global `error` and `unhandledrejection` listeners report `client_js`. `js/dummy-data.js`: `amsApiFetch` reports `client_api` for network failures and 4xx/5xx (skips `/api/errors`, 401, `password_change_required`); `amsPersistCollection` / `amsReplayPendingWrites` report `client_save`.
- **UI**: Log Report (`pages/log-report.html`, `js/log-report.js`, `css/role-gate.css`) gains an **Activity Log / Error Log** tab bar. Error Log tab: Search, Source, Category, Page, From/To filters, Apply, Clear filters, Export Excel, Clear Error Log (Supreme Root only); columns Time, Source, Category, Actor Role (always System Log), Page, Endpoint, Message, Detail (View modal with full detail); refreshes through `amsOnDataRefresh`. Same role gate (Super Root / Supreme Root); no Super Root visibility-split on Error Log rows.
- **Tests**: `ams/tests/test_errors.py` (30 tests: classification, fallback store, POST validation/forcing/rate limit, GET role gate + System Log forcing + fallback merge + `dbUnavailable`, DELETE Supreme-Root-only, `_db_error` recording, middleware). Full suite 114 OK / 7 skipped (no SQL Server in sandbox); JSDOM `/tmp/opencode/error_log_unit.mjs` 42/42; existing JSDOM harnesses 18/18, 31/31, page smoke 4/4.
- Cache-bust: `dummy-data.js?v=el1`, `error-log.js?v=el1`, `log-report.js?v=el1` on all pages.
- AMS-v4-0 mirror pending user confirmation.


## 2026-12-24 — User password management (Full Name, forced change, reuse check)

Password management per `docs/superpowers/specs/2026-12-20-password-management-design.md`:

- **Full Name required**: User Master Add/Edit now requires a **Full Name** (maps to `dbo.ams_users.display_name`). `POST /api/auth/users` rejects a blank `displayName` with 400 `Full Name is required.`; `PUT /api/auth/me` and `PUT /api/auth/users/<username>` only overwrite profile fields that are actually present in the body (partial updates no longer blank them).
- **Forced password change**: `dbo.ams_users` gains `must_change_password BIT NOT NULL DEFAULT 0`; every new account and every admin password reset is flagged. Login returns `mustChangePassword`; while flagged `require_auth` blocks every endpoint except `GET /api/auth/me`, `PUT /api/auth/me` with `newPassword`, and `POST /api/auth/logout` (including `/api/auth/refresh`), answering `403 {"code":"password_change_required","error":"Password change required."}`. The frontend shows a blocking "Set a new password" overlay on every page (`js/layout.js`, `ams-pw-gate` in `css/main.css`); submitting `currentPassword` + `newPassword` stores the replacement token, clears the flag and reloads. A self change clears the flag; a rejected change leaves flag and history untouched.
- **Password reuse rule**: new table `dbo.ams_password_history` (last 3 entries per username); every password received (create, admin reset, self change) is recorded and the history is trimmed to the latest 3. `passwords.is_reused()` rejects a new password that matches the current hash or any of the last 3 stored hashes (Argon2id and legacy PBKDF2), after the existing strength rule. Message: `New password cannot be the same as one of the last 3 passwords.`
- **Migration**: existing databases get the column/table/index idempotently (`db.py` `SCHEMA_ALTERS_SQL`/`SCHEMA_TABLES_SQL` and `database/AMS-TEST.sql`); existing accounts are flagged except the seed accounts (`operator.sys`, `testadmin`, and `admin` when present); the history table is backfilled once from each user's current hash/salt. `delete_user` also removes the user's history rows.
- **Cache-bust**: `dummy-data.js?v=pw1`, `layout.js?v=pw1`, `main.css?v=pw1`, `login.js?v=pw1` across all pages.
- **Tests**: `ams/tests/test_security.py` adds reuse and `require_auth` gate tests (84 tests OK, 7 skipped without SQL Server).

## 2026-12-21 — Live data refresh (auto-sync open pages from SQL Server)

Pages now refresh their data from SQL Server automatically, without a hard
reload, so a record saved on another tab, browser or workstation appears on
already-open pages. `js/dummy-data.js` adds an ETag-conditional refresh loop
(`amsDbRefresh`, `amsStartLiveRefresh`, `amsFetchAllCollectionsFresh`,
`amsRefreshDeferred` handling): 30 s interval plus tab focus,
visibilitychange and a manual topbar refresh button; `304` responses are a
cheap no-op, `200` payloads update the shared arrays in place and repaint the
current page through `amsOnDataRefresh` callbacks. Refreshes defer while a
save is in flight, a modal is open, the tab is hidden or pending writes need
replaying, and the session cache is now written only after a payload is
applied so a skipped render can never be hidden behind a `304`. Saves
(`amsPersistCollection`) trigger a follow-up refresh so edits converge across
tabs. `js/layout.js` adds the topbar `#liveRefreshBtn` (spinning busy state,
"last synced HH:MM" tooltip); `css/main.css` styles it. Repaint hooks added to
dashboard, assets, mobiles, employees, sim-cards, master-table (consumables,
spare parts, accessories, vendors, user master), access-rights, role-access,
log-report, reports (preserves filter selections), asset-distribution,
company and label-pass-print. Cache-bust: `dummy-data.js?v=sql3`,
`layout.js?v=sql2`, `main.css?v=glass2` and bumped page scripts. Spec:
`docs/superpowers/specs/2026-12-21-live-data-refresh-design.md`. Page/form width: `.app-content` max-width raised 1600 -> 1920 px (2400 px on screens from 2200 px), default modal 560 -> 720 px, `.modal-lg` 760 -> 1040 px, Company form card 760 -> 1180 px, `.form-sheet` 820 -> 1040 px (`main.css`, `company.css`, `employees.css`; cache-bust `employees.css?v=ex6`, `company.css?v=wide1`).

## 2026-12-20 — Assign modal: "Replaced with Old Asset (NO OLD RECORD)" checkmark

The Assign / Edit Assignment modal on Assets and Mobiles now has a
"Replaced with Old Asset (NO OLD RECORD) - no old asset record in system"
checkbox. Ticking it reveals a required Reason for Replacement (same 6
options as the Replace modal) and an optional Replacement Note. Confirming
records the normal assignment, then marks the asset/mobile as the
replacement record (`noOldRecord = true`, `replacesReason`, `replacesNote`,
cleared `replacesAssetId`/`replacesPurchaseDate`), appends the replacement
lifecycle remark and the history action `Replaced old asset (NO OLD RECORD) -
replacement recorded`. In Edit mode the checkbox and fields prefill from the
record; unticking clears the replacement fields while keeping existing
history. The shared helper is `amsApplyNoOldRecordReplacement` in
`js/dummy-data.js`, also used by the Replace flow's no-old-record option.
`js/assets.js` / `js/mobiles.js` cache-bust bumped to `?v=anr1`. Spec:
`docs/superpowers/specs/2026-12-20-assign-no-old-record-design.md`.

## 2026-12-19 — Replace with Old Asset (NO OLD RECORD)

The Replace flow on Assets and Mobiles now has a `Replaced with Old Asset
(NO OLD RECORD)` option for a previous asset that has no record in the
system (e.g. an old printer held by a team or ex-employee). Submitting it
keeps the current (new) asset's assignment/status, sets `noOldRecord`, records
the reason/note in lifecycle history (`Replaced old asset (NO OLD RECORD) -
replacement recorded`) and leaves the new asset as the replacement record. The
View modal shows the NO OLD RECORD marker and Reports/Distribution classify the
event as Replace. Spec:
`docs/superpowers/specs/2026-12-19-replace-old-asset-no-record-design.md`.

## 2026-12-19 — Theme, sidebar pin, notifications in SQL Server

Theme and desktop sidebar Show/Hide are no longer authoritative in
`localStorage`. Each user's preference lives in `dbo.ams_user_preferences`
(`GET/PUT /api/auth/preferences`, also returned by login and `/api/auth/me`),
validated against the 7 glass themes (`obsidian` default; unknown theme -> 400).
Sidebar pin is `sidebarPinned` in the same row. Session mirrors both so every
page renders the right appearance immediately; SQL is the source of truth.

The bell notification list is now a Standard+ collection (`notifications`,
`dbo.ams_notifications`, one row per notification) instead of browser storage.
The bell keeps only an in-memory mirror (max 50); `amsNotifications` is never
written back to `localStorage`.

Legacy localStorage keys (`ams-theme-by-user`, `ams-sidebar-show-by-user`,
`ams_notifications`) are one-time migration inputs: they seed the SQL row only
when it still holds defaults, are never allowed to overwrite an existing
non-default server preference, and are removed after a successful save. The
login page keeps the shared `ams-theme` fallback for display only.

Spec: `docs/superpowers/specs/2026-12-19-sql-user-preferences-notifications-design.md`.
## 2026-12-08 — SIM/Mobile actual-holder sync

A mobile issued to a subordinate (or free-text actual user) now carries that
holder onto its company SIM, and the reverse link does the same. SIM Card Master
previously showed only the manager's name because the mobile-to-SIM sync copied
just the direct employee.

- Mobile Master -> SIM: `amsSyncMobileToSimNumber` copies
  `assignedToSubordinate` / `assignedSubText` when it issues the linked SIM.
- SIM Master -> Mobile: `amsSyncSimChoiceToMobile` copies the same fields onto
  the linked mobile (when it issues it to the same employee).
- Mobile swap relinks and SIM returns now carry/clear the holder fields, so a
  returned SIM cannot keep a stale subordinate.
- On load, `amsReconcileSimMobileAssignmentHolders()` repairs existing linked
  pairs by filling only the side that is missing holder data; it never
  overwrites an existing value, and the network load persists the fix.

## 2026-12-08 — Argon2id password hashing

New passwords in the Django backend are hashed with
**Argon2id** (64 MiB memory, 3 passes, 2 lanes) instead of PBKDF2-SHA256.
Hashes are stored as a PHC string in `ams_users.password_hash`:
`$argon2id$v=19$m=65536,t=3,p=2$<salt>$<digest>` (base64, no padding). The
`password_salt` column still holds the 32-char hex salt for schema/seed
compatibility.

- Uses Python `argon2-cffi` 25.1.0; verified with a fixed test vector.
- **Legacy PBKDF2-SHA256 rows still verify** (100 000 iterations, 32-byte
  digest, upper-case hex), so existing logins keep working without a reset.
- Seed-account detection now recognises Argon2 hashes, so a real seeded
  password is not overwritten on every restart.
- `ams_django/requirements.txt` adds `argon2-cffi`.

Security hardening in the same pass:

- Django's frontend file view blocks `/server`, `/database`, `.git`,
  dotfiles and `SQL-DB-Backup`/`*.bak`.
- The guard blocks any dotfile segment (not just a leading one) and the
  backup folder.
- Django `/api/backup` no longer echoes SQL/exception text to the client; it
  logs details server-side and returns a generic message.

## 2026-11-15 — Graphite Teal appearance and split login

Default Theme is **Graphite Teal**. Nine palettes (graphite, midnight,
slate-blue, forest, plum, gold, ice, paper, contrast). Inter font.
Dark sidebar + light content. Split login (hero left, form right).
Apple / macOS / iOS / iPadOS Style UI is unlinked (`css/ui-styles.css`
kept on disk, not loaded). Old saved names map: dark-grey -> graphite,
lite -> paper, purple -> plum, dark-gold -> gold. Cache-bust `?v=gt1`.
Hard-refresh (Ctrl+F5).

## 2026-11-12 — A4 sticker grid for Display ID labels

Display ID Number print uses a fixed A4 sheet: 7 columns x 16 rows.
Margins 0.7cm top/bottom and 0.5cm left/right, 0.3cm gaps between
the 7 columns (6 gaps), no row gaps, rounded sticker cells.
Sticker size is 26mm x 17.6875mm so the grid fills A4 exactly
(ruler 2.5cm x 1.7cm). Gate Pass print is unchanged.

## 2026-11-12 — Company address on Gate Pass only

Company address prints only on Laptop Gate Pass. It is not shown on
Asset / Mobile / SIM Issue Forms, Asset Handover Form, Report Master
prints, or Report Appearance.

## 2026-11-12 — SQL Server instance auto-detect (removed)

The startup auto-detect feature was removed. The backend now reads
`AMS_DB_SERVER` from `.env`.

## 2026-11-11 — Dropdown A-Z sort with PIN-first

Dropdowns sort alphabetically. Assign To (Subordinate) keeps None and
Other / Not in User Master pinned at the top. Same for SIM Assign
Subordinate. Other name lists (sites, types, departments, vendors,
employees, master-table selects) are A-Z.

## 2026-11-11 — Laptop Gate Pass print text

Gate Pass print uses: Laptop Gate Pass; Serial No., Asset Code No.
(Display ID), Employee Name, Employee ID, Company Address from Company
Master; Stamp & Signature.

## 2026-11-11 — Asset Issue Form remark Display IDs

Remarks on Asset Issue Form now use the full Display ID (Site +
Department shortnames) for assigned non-legacy assets and mobiles.
Legacy / custom IDs stay unchanged.

## 2026-11-11 — Full Display ID site/department shortnames

Assigned non-legacy assets and mobiles now show Site + Department
shortnames on the Display ID (including Label/Pass Print). Lookup is
case-insensitive and uses Department Master plus the employee AMS ID
when needed. Legacy / custom IDs stay unchanged.

## 2026-11-11 — Label/Pass Print button

Print sits next to Download on both tabs. It prints the selected
Display IDs, repeating each by Copies. Label size and Gate Pass extra
text are still placeholders.

## 2026-11-11 — Label/Pass Print tile picker

Label/Pass Print Master shows Display IDs as tiles (not a list). Each
tile: Display ID, Name, Model, Assigned to, checkbox. Sections still
have Select all and Copies. Download Excel is unchanged.

## 2026-11-11 — Label/Pass Print Display ID picker

Label/Pass Print Master now lists Display IDs. Display ID Number:
Asset Master by type (Laptop, Desktop, Printer, Scanner, then others)
plus Mobiles. Gate Pass: laptops only. Each section has Select all,
checkboxes, and Copies. Hover a row for Assigned to, Name, Model.
Download exports the selection as Excel. Print size/text still later.

## 2026-10-28 — Default Style is Apple

Default Theme stays **Dark Grey**. Default Style is now **Apple**
(was Plain). HTML `data-ui-style="apple"`. Users with no saved Style
get Apple. Saved per-user Style is unchanged. Cache-bust `?v=t9c`.
Hard-refresh (Ctrl+F5). If Style still shows Plain, pick Apple once.

## 2026-10-27 — Optional Apple / macOS / iOS / iPadOS Styles

Appearance Style: **Plain**, **Apple**, **macOS**, **iOS**,
**iPadOS**. Topbar and login have a Style dropdown next to Theme;
Settings > Appearance has a Style card. CSS chrome only. Nine themes
and page layout are unchanged. Saved per user (`ams-ui-style-by-user`).
Hard-refresh (Ctrl+F5).

## 2026-10-27 — User Master Site (Step 1)

User Master create/edit requires **Site** (Site Master list). Stored on
`dbo.ams_users.site` and the `ams_user_profiles` mirror. Login session
includes `site`. Super Root / Supreme Root still see all records (no
site filter yet). Seed accounts may stay without a site until edited.

## 2026-10-26 — Nine themes (Dark Grey default)

Theme list is nine palettes. Default is **Dark Grey**. Look and layout
are unchanged. Removed names still stored in `ams-theme` map to a kept
theme (see `THEME_ALIASES` in `js/theme.js`). Hard-refresh (Ctrl+F5).

## 2026-10-23 — Django HTTPS packages

`server/ams_django/requirements.txt` now includes `uvicorn==0.34.2` and
`cryptography==50.0.2` so HTTPS can be installed with
`pip install -r requirements.txt`. `runserver` stays HTTP-only;
`runserver_plus` is not available. Also added `cryptography` (and
`PyJWT` where it was missing) to `requirements-2*.txt`.
`run-django.bat` upgrades pip first when a newer release is available.
HTTPS: run `run-django-https.bat` (creates `cert.pem` / `key.pem`) and open
`https://127.0.0.1:8000/`.

## 2026-10-21 — Mobile Master labels, Model Number, Swap Mobile

Mobile Master user-facing text now says Mobile (not Asset): IDs, types,
stock, transfer/replace/history, issue form, notifications. Internal field
IDs are unchanged.

Optional **Model Number** sits beside Mobile Model on Add/Edit. It shows in
View, CSV, table Make/Model, print Type/Make/Model, import/export. SQL column
`ams_mobiles.model_number`.

New **Swap** action (Replace is unchanged): Assigned↔Assigned or Assigned↔In
Store. Holders are exchanged. If either phone has a SIM, you must choose
**Move SIM with holder** or **Keep SIM in this phone**. History is written
on both phones and on SIMs when a SIM is involved. Swap includes optional
**Common / Supportive Accessories**, saved on the mobile the original holder
receives.

Hard-refresh (Ctrl+F5).

## 2026-10-20 — SIM Assign To (Subordinate / Actual User)

SIM Assign / Reassign / Edit Issue now has **Assign To (Subordinate /
Actual User)** matching Asset Assign: optional employee, Other (free
text), and + quick-add. Table shows `Direct → Holder`. View, CSV, print
(Issued vs For Reference), owned/team counts, and Exit follow the same
rules as assets and mobiles.

Hard-refresh (Ctrl+F5).

## 2026-10-20 — Exit checklist includes mobiles and SIMs; print remarks use base IDs

Employee Exit now lists mobiles and SIM cards to return (same as assets),
and counts them on subordinate handover. Issue / Handover **Remarks /
Notes** use the base ID (`LT25SLPD`, `SIM-000001`) instead of appending
site/department (`LT25SLPDSLPRD`, `undefinedPRD`).

Hard-refresh (Ctrl+F5).

## 2026-10-20 — Mobile Issue Form print scope

Mobile Master **Print Issue Form** now asks Direct / Team / Both before
printing, matching Asset Master: directly assigned mobiles only, plus
team mobiles, or team only. SIM sections follow the same choice.

Hard-refresh (Ctrl+F5).

## 2026-10-19 — Print mobile remarks with asset remarks

When an employee also has mobiles assigned, the Issue Form **Remarks /
Notes** section now lists each mobile's on-record remarks in the same
style as assets (`Mobile ID - Remarks (on record)`). Applies to Asset
Master and Employee Master prints. Handover already included returned
mobiles.

Hard-refresh (Ctrl+F5).

## 2026-10-19 — One SIM Card per mobile

Mobile Master no longer lists a SIM that is already linked to another
phone. Add / Edit **Mobile No (SIM Card)** and Assign hide those numbers
(the current phone's own SIM stays selectable). Saving a taken number is
blocked.

Hard-refresh (Ctrl+F5).

## 2026-10-19 — Print Date of Issue on subordinate holdings

The **Date of Issue** column now also appears on Assets / Mobiles / SIM Cards
Currently Assigned to Subordinates (For Reference), using each item's last
assignment date.

Hard-refresh (Ctrl+F5).

## 2026-10-19 — Print accessories are only those selected at assignment

The Issue Form **Accessories / Items Included** section previously listed
every Accessory Master option for the issued asset types (with assigned
ones ticked). It now lists only the accessories ticked in Assign / Replace
**Common / Supportive Accessories (optional)**. If none were selected, the
section is omitted.

Hard-refresh (Ctrl+F5).

## 2026-10-19 — Print Date of Issue moved to the issued-items table

The Issue Form header no longer has a single **Date of Issue** box (that
could not show different dates for different items). Each issued row now
has its own **Date of Issue** column.

- Asset Issue Form (Asset Master, Employee Master): column on Assets Issued.
- Mobile Issue Form: column on Mobiles Issued.
- SIM Card Issue Form: column on SIM Cards Issued.
- Shared mobile/SIM sections on the employee form use the same column.
- Date still comes from that item's last assignment (`assignedDate` /
  `issueDate`, else newest Assigned / Reassigned / Assignment updated
  history row). **Date Generated** in the letterhead is unchanged.
- Handover Form is unchanged (no Date of Issue column).

Hard-refresh (Ctrl+F5).

## 2026-10-18 — Print Date of Issue uses the assignment date

Asset Issue Form / SIM Card Issue Form previously put today's date in
**Date of Issue**, so a print taken later than the assignment showed the
wrong handover date.

- **Date of Issue** now comes from the item's last assignment (`assignedDate`
  / `issueDate`, else the newest "Assigned" / "Reassigned" / "Assignment
  updated" history row).
- **Date Generated** in the letterhead is still the day the form is printed.
- Applies to Asset Master, Mobile Master, SIM Card Master, and Employee
  Master issue prints. Handover Form is unchanged (Date of Exit + Form
  Generated).

Hard-refresh (Ctrl+F5).

## 2026-10-18 — Faster startup data load and Replace accessories

Startup no longer pays ~28 sequential queries for the business collections.

- **Bulk endpoint:** `GET /api/collections` returns every collection in a
  single SQL round-trip (`db.get_all_collections`). The frontend uses it once
  and falls back to per-collection loads if it fails.
- **ETag / 304:** the bulk response carries an `ETag` built from row counts and
  newest `updated_at`, and the frontend keeps the payload in `sessionStorage`,
  so moving between pages revalidates with a 304 instead of re-downloading.
- **Parallel account load:** `/api/auth/users` is fetched at the same time as
  the collections instead of after them.
- **Earlier kickoff:** the load starts as soon as `dummy-data.js` runs when a
  session exists, overlapping the rest of the page boot.
- **Response compression:** gzip/brotli enabled for API and static responses.
- **Seed accounts:** startup skips the two expensive PBKDF2 re-hashes when the
  seeded rows already verify, so the API reaches "ready" noticeably sooner.
- **Replace Accessories:** the Replace modal on Assets and Mobiles now has an
  optional Common / Supportive Accessories checklist with the usual quick-add.
  It pre-fills from the selected replacement asset (falling back to the old
  asset) and is saved onto the replacement record.

Restart the API, then hard-refresh (Ctrl+F5).

## 2026-09-30 — Django PyJWT dependency fix

`crypto.py` imports `jwt` at load, but the uploaded `requirements-2*.txt`
files omitted `PyJWT`, so `python manage.py migrate` / `runserver` failed
with `ModuleNotFoundError: No module named 'jwt'`. `PyJWT==2.13.0` is now
in every requirements file. Install with `pip install -r requirements.txt`.

## 2026-09-27 — Unused connections and page links

Sidebar, Profile, and login redirects now resolve from both the dashboard
and `/pages/` (`amsHref`). Unused CORS policy removed (UI is same-origin).
Settings no longer has Reset Demo Data. Stale "not connected" comments
updated. Hard-refresh (Ctrl+F5).

## 2026-09-24 — Vector glassy login pane, gold-to-charcoal backdrop

Login card uses Vector pane glass (theme tokens, no Halo SVG field).
Backdrop is a smooth accent-to-charcoal gradient instead of the lattice.
Username / password only. Hard-refresh (Ctrl+F5).

## 2026-09-23 — Platinum default, clearer glass, Django migrate

Default Theme stays Platinum. Glass panels are more transparent.
Django `DATABASES.OPTIONS` includes `extra_params: TrustServerCertificate=yes`
so `python manage.py migrate` works with ODBC Driver 18. README Django
steps include migrate. Hard-refresh (Ctrl+F5).

## 2026-12-10 — SQL database backup enabled

The SQL Database Backup tab is now visible to Super Root and Supreme Root
in System Administrator Master. SQL Server writes the `.bak` straight into
`SQL-DB-Backup` as `AMS-Test-<date-time>.bak`; the API grants the SQL
service account temporary write access to that folder for the backup and
revokes it afterwards, so no Program Files read is needed. Restart the API
and hard-refresh (Ctrl+F5).

## 2026-09-19 — SQL database backup (Super Root / Supreme Root)

SQL Database Backup stays in the codebase for a later host-folder copy
fix. The System Admin tab is hidden for every role, including Super Root
and Supreme Root. Restart the API and hard-refresh (Ctrl+F5).

## 2026-09-18 — Date field typing and month/year jump

Glass calendar stays. Type in the date box as before. Open the calendar
from the icon on the right (or Alt+ArrowDown). Click the month or year
in the calendar header to jump, then pick a day. Hard-refresh (Ctrl+F5).

## 2026-09-17 — Theme and sidebar pin are per user

Theme and desktop sidebar Show/Hide are stored per signed-in username
(`ams-theme-by-user`, `ams-sidebar-show-by-user`). Switching accounts
loads that user's last Theme and sidebar pin. Login page still uses the
shared Theme picker until someone signs in. Hard-refresh (Ctrl+F5).

## 2026-09-17 — Platinum default, Blue removed, login follows Theme

Blue is gone from the Theme list. Default is Platinum. Login uses the
same saved Theme (glass card, lattice, ribbons) and has its own Theme
dropdown. Hard-refresh (Ctrl+F5).

## 2026-09-17 — Date dropdowns follow Theme / glass

Native OS date calendars ignore CSS, so every `<input type="date">`
(Asset, Mobile, SIM, Employees, Reports, Profile, Consumables, Spare
Parts, master-table Add/Edit) now opens a viewport-fixed glass calendar
that uses the current Theme. Hard-refresh (Ctrl+F5).

## 2026-09-17 — Row Actions menus under glass

Glass blur on `.card` made `position:fixed` Actions menus attach to the
card and get clipped, so the button looked dead. Cards / modals now blur
via a pseudo-element; the menu stays viewport-fixed. Hard-refresh (Ctrl+F5).

## 2026-09-17 — One Theme dropdown, always-on glass

Theme and Style are no longer separate. The topbar and Settings >
Appearance now have one Theme control. Frosted glass is always on
(more transparent, accent-tinted edge). The portal background is a
local dark geometric lattice (no hotlinked image).

Default is Dark Gold. Extra palettes: Obsidian, Ice, Teal, Emerald,
Wine, Rose Gold, Copper, Platinum. Saved `ams-theme` values that still
exist keep working; old Style keys are ignored.

Hard-refresh (Ctrl+F5).

## 2026-09-17 — Dark Gold theme + Gold Glass style

Login glass look is now available across the portal as a second pair:

- Theme **Dark Gold** (`dark-gold`) - dark surfaces, gold accent
- Style **Gold Glass** (`gold-glass`) - frosted panels with a gold edge

Dark Grey + Default stays the first default. Saved Theme / Style are
unchanged. Pick Dark Gold (or Gold Glass) from the topbar or
Settings > Appearance; if the other control is still on its first
default, both apply together. Mix with any other theme or style as usual.

Hard-refresh (Ctrl+F5).

## 2026-09-17 — Glass login (gold ribbons, no Sign Up)

Login page restyled to a dark frosted-glass card with a gold edge,
transparent username / password fields, a crystal Sign In button, and
slow gold light ribbons in the background. Auth is unchanged
(username + password to `/api/auth/login`). No Sign Up, no Google /
Apple. Password field has a Show / Hide control.

Hard-refresh (Ctrl+F5) on `login.html`.

## 2026-09-17 — Import dates blank in Asset / Mobile / SIM Edit

After bulk import, Edit showed Purchase Date and Warranty End Date blank
even though the template had values. Excel turns those cells into real
dates, so import stored `13/07/2026`, `7/13/2026`, or already-ISO
`2026-07-13`. The old parser either left those as-is or swapped ISO into
`dd-mm-yyyy`. `<input type="date">` only accepts `yyyy-mm-dd`, so the
fields stayed empty.

`amsParseDMY` now normalises template, slash/dot, already-ISO, named
month, Excel serial, and Date-object values to `yyyy-mm-dd`. Edit fills
those fields through the parser (Asset, Mobile, SIM activation, generic
master-table date fields). Excel import also reads date cells as dates
instead of locale text.

The same blank-on-Edit check was applied to the rest of the Edit
modals. Date fields now go through `amsSetDateInput` (Purchase /
Warranty, SIM activation, Assign date, master-table dates, profile
DOB). Select fields that import can leave off the option list
(Site, Status, Department, Manager, Assigned To) now go through
`amsSetSelectValue`, which adds the stored value if missing so Edit
never shows blank when the record still has it.

Hard-refresh (Ctrl+F5). Re-import is not required for already-imported
rows: opening Edit now recovers the stored value.

## 2026-09-16 — "For Reference" holdings no longer cascade up the chain

Assets / Mobiles / SIM Cards held via a manager showed on the Asset Issue
Form of that manager AND on every manager above them. Example: an asset
issued to A under B (B is custodian, A the actual user) appeared under
"For Reference" on B's form - and also on C's (B's manager) and D's.

The "subordinate holdings" lists now include only what a direct
subordinate PERSONALLY holds. Assets a subordinate is merely custodian of
(whose real user is a deeper subordinate or free-text holder) are skipped,
so each item appears at exactly one level. This also corrects the
Owned / Team counters and the Employee profile team list, which used the
same helpers.

Hard-refresh (Ctrl+F5). Applies to the printed Asset Issue Form, Employee
Master and Reports.

## 2026-09-11 — Mobile export name + Save persist (ID collision)

Mobile Master Export downloaded as `Asset_Master_export`; SIM Card Master
used `SIM_Cards_*`. Export / Template filenames now match their master:
Mobile, Asset, SIM Card, Employee, and the generic master-table pages
(Consumable, Spare Parts, lookups).

Fixed the Asset/Consumable Save/Update persist bug. Auto IDs were
generated with `count + 1`, so deleting a row made the next new record
reuse an existing ID. The API stores one row per record keyed on that
natural ID, so a duplicate made the whole wholesale PUT fail with 409
and nothing saved. IDs now use `max + 1` in Consumable Master, Spare
Parts Master, and Exit records (matching the Asset/Mobile generators).

Bulk import generated IDs before pushing the new row, so two new rows
in one file got the same ID. Import now pushes first, then generates,
for the master-table engine, Asset import, and Mobile import.

The hidden AMS Asset ID (the stable key linking a SIM card to its
mobile) also used `count + 1`; it now uses `max + 1` within the same
type + timestamp so two rows created in the same second cannot share it.

Hard-refresh (Ctrl+F5).

## 2026-09-11 — Desktop sidebar hide (icon-only)

Desktop sidebar can collapse to a 64px icon rail so lists get more width.
Hover or keyboard focus peeks master names over the page; the peek
closes on leave unless Show is pinned (`localStorage` `ams-sidebar-show`).
Collapsed and peek keep Main / People / Inventory / Admin as a short
line so icons do not jump. Default is collapsed. Mobile hamburger
drawer is unchanged.

Hard-refresh (Ctrl+F5). Use the topbar rail button next to the page title.

## 2026-09-10 — Load speed + light chrome (Approach C)

List pages skip SheetJS until Import / Export / Template. Shared scripts
use `defer`. Type-in column filters wait ~150ms before re-drawing.

- Menu, bell, caret, lock, and dashboard KPI icons are SVG, not emoji.
- List toolbar and stock/KPI tiles are a little tighter.
- Dashboard KPI row shows a skeleton until numbers load.
- Import / Export / Template headers were checked against form fields;
  no header changes. Spec:
  `docs/superpowers/specs/2026-09-10-ui-performance-c-design.md`.

Hard-refresh (Ctrl+F5). Open Assets, type in a column filter, then use
Template / Export once (first Excel click may pause while the library
loads).

## 2026-09-09 — Excel filters: type-in only

Column filters keep the type-in row under headers. The funnel dropdown
button and unique-values checklist are removed. Click-to-sort on the
header is unchanged. Clear filters still empties the type-in row.
Hard-refresh (Ctrl+F5).

## 2026-09-09 — Appearance Style (surface look)

Color Theme and Style are independent. Mix any of the 11 themes with a
surface look: Default, Liquid Glass, Glassmorphism, Claymorphism,
Neomorphism, Skeuomorphism, Minimalism.

- Topbar: Style dropdown next to Theme. Settings > Appearance: Style gallery.
- Saved in the browser as `ams-ui-style`. Default is the current solid look.
- Layout, tables, Excel filters, and Role Access are unchanged.
- Quick-add (+) popovers stay opaque. Excel type-in filter inputs
  follow Theme and Style.
- Spec: `docs/superpowers/specs/2026-09-09-appearance-style-design.md`.

Hard-refresh (Ctrl+F5). Try Dark Grey + Glassmorphism, then Default.

## 2026-09-08 — Excel-style column filters

Every list table can be filtered by any data column.

- Type-in row under headers (contains; numbers also accept = > < >= <= != and n-m).
- Funnel on each header: unique-values checklist, like Excel AutoFilter.
- Toolbar keeps Status + Site (Active on lookup masters). Extra dropdowns
  (Department, Type, Make, Operator, Plan) moved into the columns.
- Click-to-sort is unchanged. Actions columns are not filterable.
- Settings, Company, Profile, Add/Edit forms, and Role Access (edit
  matrix) are unchanged. Spec:
  `docs/superpowers/specs/2026-09-08-excel-column-filters-design.md`.

Hard-refresh (Ctrl+F5). On Employees, type a designation or use the
funnel on Owned / Team. Clear filters resets the column row. Funnel
Select All / OK uses the full unique list (not only the search-visible
boxes). Unchecking every value hides all rows. Exports and report print
follow the on-screen column filters. Log, Access Rights, and each
Report panel have Clear filters.

## 2026-09-08 — Opaque quick-add (+) popovers

Department / Designation (+) on Add/Edit Employee used `--bg-surface`,
which was removed in the theme rename. The popover had no background and
showed the form through it.

- Employee popover and import banner now use `--bg-elevated`.
- Same solid panel on Assets, Mobiles, SIM, Vendor, and master-table (+)
  popovers so they sit above the modal instead of blending into it.
- Replace-modal selected-asset box: leftover `--primary` / `--bg-soft`
  mapped to `--accent` / `--bg-elevated`.

Hard-refresh (Ctrl+F5). Open Add Employee and click + beside Department
or Designation; the small panel should be fully opaque.

## 2026-09-08 — Role Access Recommended matrix (None / View / Full)

Role Access Master uses the Recommended sheet from
`docs/AMS-Role-Access-Matrix.xlsx`. No SQL schema change: the matrix is
JSON in `ams_documents` (`record_key` = `roleAccess`).

- Levels: **None** (hidden), **View** (open, cannot save), **Full**.
- Viewer is View on operational pages; Settings stays Full (theme/font).
- Admin gets lookup masters + User Master; not Company, Log, or security pages.
- Super Root adds Company + Log. Supreme Root only: Access Rights and Role Access.
- Legacy true/false maps migrate to this matrix on next load and are saved
  back to `ams_documents`. Hard-refresh (Ctrl+F5). Sign in as Supreme Root
  and open Role Access Master to confirm. Reset to Suggested Defaults if a
  custom map should be replaced.

## 2026-09-08 — Asset Type by Category (Used on)

Assets Master and Mobile Master only offer Asset Types that belong to
Categories tagged for that page.

- **Asset Type Master:** required **Asset Category**. SQL `ams_asset_types.category`.
- **Asset Category Master:** required **Used on** (`Assets` / `Mobiles` / `Both`).
  SQL `ams_asset_categories.used_on`.
- **Assets Master:** Types whose Category Used on is Assets or Both
  (IT Hardware, IT Materials). **Mobile Master:** Mobiles or Both
  (Communication).
- Add/Edit cascade: Category (page-scoped) → Type → Make. Category sits
  above Type on the form.
- **Plus (+):** `+ Category` saves Used on for the current page.
  `+ Type` inherits the selected Category. `+ Make` still inherits Type.
- Untagged Types/Categories stay in their master lists but are hidden on
  Assets/Mobiles until tagged.
- Spec: `docs/superpowers/specs/2026-09-08-asset-type-by-category-design.md`.

Restart the API or re-run `database/AMS-TEST.sql`, then hard-refresh
(Ctrl+F5). Tag Categories (Used on) and Types (Category) before they
appear on Add Asset / Add Mobile.

## 2026-09-08 — Asset Make by Asset Type

Asset Make Master works like Accessory Master: each Make belongs to one
Asset Type. Add Asset / Add Mobile Make lists only Makes for the selected
Type.

- Uniqueness: Make Name + Asset Type (Dell + Desktop and Dell + Laptop
  are two rows). Hidden `makeCode` (`MAKE-000001`).
- Untagged legacy Makes stay in Make Master but are hidden in dropdowns
  until you pick a Type.
- SQL: `ams_asset_makes.make_code`, `asset_type`; `record_key` is
  `makeCode`. Index `IX_ams_asset_makes_asset_type`.
- Spec: `docs/superpowers/specs/2026-09-08-asset-make-by-type-design.md`.
