# Changelog

## 2026-12-12

### Forwarding and edits

- Serialize copies and edits per source chat and message. An edit arriving
  while a copy is in progress now waits for the target IDs to be stored.
  Different source messages can still be processed concurrently.
- Hold the latest early edit for up to five seconds, with a limit of 128
  source messages. Apply filters to it before the original is copied.
  An unknown edit alone never creates a target message.
- When a message becomes excluded, remove mappings only for active targets
  whose deletion completed. Preserve paused targets and retry failed deletions
  on later excluded edits. Log deletion errors and omit message previews.
- Expire the in-memory mapping cache in insertion order. Updates move records
  to the end and reads do not extend their lifetime. The SQLite schema and
  persistent edit mappings are unchanged.

### Scheduling and configuration

- Check queued keep-alives against the current rule. Skip obsolete or disabled
  jobs and preserve any replacement already scheduled during a send.
- Validate the time zone, reload interval, scheduled times and finite jitter
  during configuration loading. Invalid reloads retain the running snapshot.
  Time parsing is shared by the configuration store and both command interfaces.
- Replace the configuration file atomically from a sibling temporary file.
  A failed write leaves the previous complete file on disk. A time change on
  a paused keep-alive now reports that it remains paused.
- Apply Ruff formatting to tracked Python files. No new settings are required.

### Verification

Regression tests cover concurrent and out-of-order edits, paused and failed
deletions, cache replacement order, stale jobs, failed writes and invalid reloads.
Run `python -m unittest discover -s tests`, `ruff check .`, `ruff format --check .`
and `mypy bot.py telegram_forwarder` from the repository root.
