# Intent (open, from the daily check)

Status: open. Written by `tools/collect_status.py` at 2027-01-02T16:02:08Z. Ty triages: accept (it becomes a work item) or dismiss with a reason, which tunes `bands.yaml`.

**Ops-Dashboard** (`ttrng3/Ops-Dashboard`): scheduled run 2027-01-01T06:00Z left no heartbeat after 34.0h (limit 24h).

- Heartbeat: 2026-12-15T06:07:36Z (18.4d old)
- Cron (UTC): `0 6 1,15 * *`; watchdog 20d

The check only reports. It changed nothing; the fix, if any, comes as a PR.
