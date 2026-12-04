OUTBACK PRODUCTION MANAGER 0.5.1 — Dedicated station terminals
Stop the old server and back up the entire existing folder. Replace server.py,
index.html, Start-Outback.bat and README.txt only. Keep production.sqlite3.
Run Start-Outback.bat. Manager: http://localhost:8765/manager
Open Departments to launch independent station pages. On other LAN computers
replace localhost with the host's IPv4 address. Bookmark each station; F11 full screen.
Station queues refresh every 3 seconds. Start marks progress without employee labor.
Complete closes existing task labor sessions and releases the next workflow wave.
Finishing requires parts confirmation. Upcoming blocked tasks are collapsed.
Employee identity/PIN and security are deferred. Test data only; no payroll integration.

AUDIT UPDATE: audit_log.txt is appended after successful API writes. Keep your existing log when upgrading again. Events also persist in SQLite audit_events. JSON lines include request metadata and changed values, not document binary content. Employee identity is not authenticated. If text writing fails, the server prints a warning and the database retains the event. No historical backfill.
