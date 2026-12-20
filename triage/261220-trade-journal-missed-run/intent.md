# Intent (open, from the daily check)

Status: open. Written by `tools/collect_status.py` at 2026-12-20T16:02:01Z. Ty triages: accept (it becomes a work item) or dismiss with a reason, which tunes `bands.yaml`.

**Trade Journal** (`ttrng3/Trade-Journal`): scheduled run 2026-12-19T04:00Z left no heartbeat after 36.0h (limit 24h).

- Heartbeat: 2026-12-18T04:09:06Z (2.5d old)
- Cron (UTC): `0 4 * * 2-6`; watchdog 4d

The check only reports. It changed nothing; the fix, if any, comes as a PR.
