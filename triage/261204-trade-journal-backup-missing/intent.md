# Intent (open, from the daily check)

Status: open. Written by `tools/collect_status.py` at 2026-12-04T16:04:13Z. Ty triages: accept (it becomes a work item) or dismiss with a reason.

**Trade Journal Drive backup** (Mac job, Trade-Journal `docs/backup.md`): `trade-journal-backup-2026-12-01.json.gz` was not in Drive `09 Trading/Trade Journal/Backups/` on 2026-12-04.

Likely causes: the Mac was off since the 1st, the launchd job is unloaded, or the backup Action failed. The check only reports. It changed nothing.
