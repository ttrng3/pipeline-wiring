# Intent (open, from the daily check)

Status: open. Written by `tools/collect_status.py` at 2026-12-12T16:02:05Z. Ty triages: accept (it becomes a work item) or dismiss with a reason, which tunes `bands.yaml`.

**Pipeline Wiring** (`ttrng3/pipeline-wiring`): scheduled run 2026-12-11T16:00Z left no heartbeat after 24.0h (limit 24h).

- Heartbeat: 2026-12-10T16:02:09Z (2.0d old)
- Cron (UTC): `0 16 * * *`; watchdog 9d

The check only reports. It changed nothing; the fix, if any, comes as a PR.
