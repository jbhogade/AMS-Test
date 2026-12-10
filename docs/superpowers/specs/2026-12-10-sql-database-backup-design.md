# SQL Database Backup Design

Date: 2026-12-10

## Goal

Enable the SQL Database Backup option that already exists in code but is
deliberately hidden, and port it to AMS-v4-0 so both repositories and both
backends (`server/AMS.API` and `server/ams_django`) behave identically.

The feature lets a Super Root or Supreme Root take a full SQL Server backup. The
backup is written first to SQL Server's default backup folder, then copied
(copy-paste) into the project's `SQL-DB-Backup/` folder. There is no browser
download.

## Background

The backup stack was built earlier but kept hidden because the original host
could not copy the `.bak` from the SQL Server backup folder into
`SQL-DB-Backup`. That deferral is recorded in `README.md` (SQL database backup
line) and `docs/CHANGELOG.md` (2026-09-19). This design removes the deferral and
makes the two-step flow explicit and reliable.

Current state:

- AMS-Test: page (`pages/sql-backup.html`), script (`js/sql-backup.js`), .NET
  controller (`server/AMS.API/Controllers/BackupController.cs`) and Django view
  (`views.backup` + `api/backup` route) all exist. The feature is hidden in
  three places: `js/sql-backup.js` hardcodes `const allowed = false;`,
  `js/system-admin.js` forces the `sqlBackup` tab hidden, and
  `js/dummy-data.js` forces page access to `none`.
- AMS-v4-0: only `AmsDb.BackupDatabaseAsync` / `EnsureBackupFolder` /
  `GetSqlBackupDirectoryAsync` exist on the .NET side. There is no page, no
  script, no .NET controller, no Django `backup_database`, no Django view and no
  route. The CSS classes (`.sql-backup-progress*`) already exist.

## Behavior

### Endpoint

`POST /api/backup`

- Authentication required. Unauthenticated: `401`.
- Role gate: only `Super Root` or `Supreme Root`. Any other role: `403
  {"error":"Only Super Root and Supreme Root can take a SQL backup."}`.
- Any method other than `POST` on the Django route: `405`.

### Backup flow (two steps)

1. Resolve SQL Server's default backup directory
   (`SERVERPROPERTY('InstanceDefaultBackupPath')`, falling back to the
   `BackupDirectory` registry value).
2. Run `BACKUP DATABASE [<dbName>] TO DISK = N'<sqlDir>/<prefix>-<yyyyMMdd-HHmmss>.bak'
   WITH COPY_ONLY, COMPRESSION, INIT;`. If the edition rejects compression
   (`SqlException` / `pyodbc.Error`), retry without `COMPRESSION`.
3. Copy the completed `.bak` from the SQL Server backup folder into
   `<projectRoot>/SQL-DB-Backup/` (folder created if missing).
4. On success, write the `backup` security-log event and return the result.

Filename prefix is repository-specific: `AMS-Test-` in AMS-Test, `AMS-v4-0-` in
AMS-v4-0 (matches the existing `BackupDatabaseAsync` in each repo).

### Copy-failure behavior

The point of the feature is the file landing in `SQL-DB-Backup`. If the copy
from the SQL Server folder fails (permissions, locked file), the request returns
`500` with a clear message stating the SQL backup succeeded, the real SQL path,
and the copy error. No silent success and no 200 that leaves the file only in the
SQL folder. The message never echoes connection strings or credentials.

### Success payload

```json
{
  "ok": true,
  "fileName": "AMS-Test-20261210-143000.bak",
  "folder": "SQL-DB-Backup",
  "path": "<projectRoot>/SQL-DB-Backup/AMS-Test-20261210-143000.bak",
  "sqlPath": "<sqlDir>/AMS-Test-20261210-143000.bak",
  "bytes": 12345678,
  "compressed": true,
  "note": ""
}
```

`note` carries the uncompressed fallback message when compression is
unavailable.

## UI

- System Administrator Master gains a visible "SQL Database Backup" tab for
  Super Root and Supreme Root; hidden for every other role.
- The page shows the signed-in role, a "Take SQL Backup" button with a
  confirmation prompt, a progress bar, and a status line with the saved file
  name and any note.
- Page-access registry: `sqlBackup` = `full` for Super Root and Supreme Root,
  `none` otherwise.

## Files

### AMS-Test (enable only; backends already complete)

- `js/dummy-data.js`: registry label, default access map, and the
  `amsAccessLevelForUserPage` special case that currently forces `none`.
- `js/system-admin.js`: remove the `if (key === "sqlBackup") allowed = false;`
  override.
- `pages/system-admin.html`: drop `style="display:none;"` from the tab button.
- `js/sql-backup.js`: replace `const allowed = false;` with the role check
  (`Super Root` / `Supreme Root`).
- `server/AMS.API/Data/AmsDb.cs`: change copy-failure to throw (500) instead of
  returning success with a note.
- `server/ams_django/ams/db.py`: same copy-failure change.
- `README.md`, `docs/CHANGELOG.md`: remove the "hidden/deferred" notes and
  document the enabled feature.

### AMS-v4-0 (port the feature)

- `pages/sql-backup.html`, `js/sql-backup.js`: copy from AMS-Test, prefix
  `AMS-v4-0-`.
- `server/AMS.API/Controllers/BackupController.cs`: new controller (mirror
  AMS-Test).
- `server/AMS.API/Data/AmsDb.cs`: copy-failure change (methods already exist).
- `server/ams_django/ams/db.py`: add `from datetime import datetime`,
  `ensure_backup_folder`, `backup_database`, `_sql_backup_directory`.
- `server/ams_django/ams/views.py`: add `backup` view.
- `server/ams_django/ams/urls.py`: add `api/backup` route.
- `js/dummy-data.js`, `js/system-admin.js`, `pages/system-admin.html`: same
  registry/tab/gate edits as AMS-Test.

## Testing

- Django unit tests: role gate (`403` for non-root, `405` for non-POST), success
  path with a mocked DB, and copy-failure returning `500`.
- .NET: `dotnet build server/AMS.API/AMS.API.csproj -c Release` with 0 warnings
  and 0 errors.
- `node --check js/*.js` in both repos.
- Parity diff of the two backends' backup code and messages.

## Non-goals

- No browser download of the `.bak`.
- No scheduled/automatic backups.
- No retention or cleanup of old `.bak` files.
