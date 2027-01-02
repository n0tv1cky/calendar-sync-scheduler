# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Syncs the MSDSM class schedule (a raw `.xlsx` on Drive) into a Google Calendar, creating/updating/deleting events as the sheet changes. Runs unattended by the automation hub (`projects/automation-hub`, manifest `calendar-sync.json`), which owns the schedule, pausing, locking and keep-awake; this script has no time checks of its own and writes the hub's standard result to `$HUB_RESULT_FILE`. Its runnable settings are edited from the hub page.

Unlike the sibling `zoom-recordings`/`attendance` projects, this one had **no prior git history** — it was created directly in the split-out `projects/` layout on 2026-08-27, so its single initial commit already reflects the scrubbed-config convention described below; there's no pre-split history to worry about here.

**Git workflow:** this repo has a real GitHub remote (`origin`, `n0tv1cky/calendar-sync-scheduler`). Commit as normal, but **never push without being explicitly asked** — a push here is visible to whoever has access to that GitHub repo.

## Secrets (read before touching config or docs)

`config.json` in this repo contains only **placeholder** values (`<YOUR_...>`) for anything sensitive — the schedule-sheet ID, the Google Calendar ID, the live Zoom meeting link/meeting ID/passcode, the reading-material Drive folder link, and the institute email. The real values live in `config.local.json`, which is gitignored and deep-merged over `config.json` at load time by `lib/configLocal.mjs` (see `loadConfig()` in `sync-schedule.mjs` and `inspect-calendar.mjs`).

**Never put a real Sheet/Calendar/Drive ID, the real Zoom meeting link, meeting ID, or passcode directly into `config.json`, code, or docs** — put it in `config.local.json` instead, following the existing keys there as the pattern for any new sensitive field. Note the live Zoom credentials end up embedded in every synced calendar event's `description` field (see `lib/calendarEvents.mjs`'s `buildDescription`) — that's expected (the point is for you to see them on the calendar event), but it means those values are already visible to anyone with access to the calendar, independent of this repo's own secrecy.

`oauth-client.json` (Google Cloud "Desktop app" OAuth client secret) is gitignored and has never been committed.

## Commands

Plain Node ESM script — no build step, no bundler, no lint config, no test suite.

```bash
npm install
npm run sync              # node sync-schedule.mjs
npm run sync:dry          # --dry-run: always implies --force, shows what would change, no writes
npm run sync:force        # --force: bypass the active-hours/interval gate and sync now
node inspect-calendar.mjs [calendarId ...]  # one-off read-only inspector, not part of the sync pipeline -- see its header comment
```



## OAuth credentials

`oauth-client.json` sits in the repo root, gitignored, never committed — treat it as a secret if you ever touch it.

Cached user token lives outside the repo, at `~/.calendar-sync/google-oauth-token.json`. This is an OAuth **testing-status** app token — Google can expire it (commonly after ~7 days unused, or without periodic re-consent), which shows up as an auth failure requiring one interactive re-login, not a code bug.

Change-summary emails (sent only when a sync run actually creates/updates/deletes something, never one-per-event) go out via the Gmail API using the *same* token as the Calendar/Drive scopes above — `sendChangeEmail` in `lib/notify.mjs` deliberately sets `from` = `toEmail` without an extra `gmail.users.getProfile` lookup, since that call needs a broader scope than what's granted (confirmed live: "insufficient authentication scopes").

## Architecture

**Pipeline:** read the schedule workbook off Drive (`drive.files.get(alt=media)` + `xlsx`, same pattern as the sibling `attendance` project) → parse the timetable and the course legend → cross-check `config.json`'s `subjectCodeMap` against the legend's own abbreviations, warning (not failing) on drift → build the desired set of Calendar events → reconcile against the calendar (create/patch/delete) → email a change summary if anything actually changed.

Key design points:

- **Idempotent reconciliation** (`lib/calendarEvents.mjs`): every event is tagged with `extendedProperties.private.{source, key}` (`key` = `subjectCode|isoDay|slotLabel`), so a second run with no sheet changes makes zero API writes. `colorId` is explicitly set to `null` (not left `undefined`) when a course wants no color — `undefined` gets silently dropped by `JSON.stringify` and `patch()` could never actually *clear* a stray colorId, which was a real bug (a hand-made template event had one left over).
- **User cancellations** (`lib/cancellations.mjs`): deleting a class event on the calendar cancels that class. Tagged events are listed with `showDeleted: true`. A tombstone with no live event for its key, and not in `deletedBySync` (every id this tool deletes, recorded just before the delete), is a user cancellation. It goes into `~/.calendar-sync/cancellations.json`, isn't recreated, and doesn't count toward "Session N". Restoring the event un-cancels it. The sibling `attendance` project keeps an identical copy of the module and writes the same file, so edit both together.
- **Schedule download** is skipped when Drive's `md5Checksum` matches the cached copy (`fetchScheduleWorkbookCached`, `~/.calendar-sync/schedule-cache.xlsx`).
- **Adopting pre-existing events**: ~60 events on the target calendar were created by hand before this tool existed, so they carry none of the tagging above. `findAdoptableEvent` looks for an untagged event occupying a desired event's exact time slot and adopts it (tags + updates it) instead of inserting a duplicate — but only when exactly one untagged candidate is found; zero or multiple candidates are left alone rather than guessed at.
- **Timezone-correct comparisons**: event start/end times are always compared and written with a real UTC offset (`withOffset()` in `lib/calendarEvents.mjs`), not a bare local-time string — Calendar's API always returns offset-inclusive datetimes, so comparing against a bare string never matched and caused every single event to be re-patched on every run (confirmed live: "updated: 139" for a sheet with zero actual changes).
- **Exams** (`buildDesiredExamEvents`): only mid-term/end-term/quiz cells that name a course become events, at the cell's own time if it gives one ("at 9:30 pm"). The sheet fills exam weeks with bare "Mid Term"/"End Term" cells; those stay off the calendar until they name a course. A quiz is never a class and takes no session number.
- **`inspect-calendar.mjs`** is a one-off, read-only debugging tool (not part of the sync pipeline) used to learn the existing hand-made events' color/description conventions before `lib/calendarEvents.mjs` was written to match them — deliberately avoids `calendarList.list()`/`colors.get()` since those need broader scopes than the real sync ever requests.

There is no `README.md` in this repo yet beyond what's here and in code comments — the `.mjs`/`.sh` file headers carry most of the "why," each the result of a real bug found live (see the comments cited above for the specifics).

## Switching terms (done for Term 2 on 2026-12-01)

- `config.local.json`: new `scheduleFile.id`, Zoom link (term 2 has only a registration link, so `meetingId`/`passcode` are blank and left out of event descriptions), `readingMaterialFolder` (blank until known). Term 1's copy is at `~/.calendar-sync/config.local.term1.json`.
- `config.json`: `term`, `scheduleFile.sheetName` (term 2's tab is "Time Table"), `subjectCodeMap`, and a **new `calendar.sourceTag` per term**. The sync deletes every event with its tag that the sheet no longer lists, so reusing the old tag on a new sheet would delete all of the previous term's events.
- Term 2 sheet quirks handled in `lib/schedule.mjs`: dates read as "December 1, 2026"; IIT classes are prefixed "IIT Indore" (only a bare "IIT Indore"/"IIM Indore" is a placeholder); DSM 205-207 have no abbreviation (written as "dsm 206 (2)" or just "207 (1)", titled with the code). `buildDesiredEvents` reads every slot column on every day, because immersion weekdays (Dec 14-28) use the daytime columns. The daytime slots are labelled `Daytime-I..IV`, so keys never clash with the evening `Session-I/II`.

