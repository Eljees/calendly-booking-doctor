# Changelog

## 1.0.0 - 2026-12-21

Initial release.

* Offline audit of one Calendly invitee and event CSV
  export, one booking per row. Only one of Start Time,
  Invitee Email, or Event Type is required; a file with
  none is rejected with exit 2. Header matching is
  case-insensitive and folds underscores, hyphens, and
  parentheses to spaces, with aliases for common export
  spellings (Event Name, Email, Timezone, Organizer,
  Booked At, and similar). Intake answers come from
  Answer or Response columns, a combined Questions and
  Answers column, or question columns alone when no
  answer columns exist. Absent optional columns switch
  their checks off.
* Dates accept ISO 8601 and common export forms. A value
  with an explicit UTC offset or Z converts to UTC; a
  value with no offset reads as the host clock, which
  defaults to UTC and moves with --host-utc-offset.
  Invitee time zones accept explicit offsets, zone names
  through an approximate standard-time offset table
  (daylight saving ignored), and abbreviations.
* Errors: double bookings on one host calendar (every
  booking reads as one calendar when there is no host
  column, and a missing end assumes 30 minutes), end
  before start, missing start time, unreadable dates,
  missing or invalid invitee email, bookings created
  after they start, canceled flag and status
  contradictions, unreadable canceled flags, empty or
  duplicate booking ids, malformed rows.
* Warnings: gaps under the buffer between meetings,
  cancellations that never rebooked, repeat
  cancellations with nothing completed, three-cancel
  reschedule loops (one cancellation finding per invitee,
  by strength), event types canceling 40 percent or more
  of at least five bookings, invitee local starts before
  7am or at or after 10pm or nine plus hours from the
  host clock, missing or unknown invitee time zones,
  blank intake answers, disposable email domains, missing
  or placeholder invitee names, bookings outside working
  hours or on weekends, short and long booking lead
  times, same invitee and event type twice in a day, past
  events still marked active, missing end times, zero or
  over four hour durations, missing event type or host,
  unknown statuses. Canceled bookings skip the checks
  that only matter for a meeting that will happen.
* Report: active, canceled, completed, and upcoming
  counts, health score (100 minus (100 times errors plus
  20 times warnings) divided by bookings, floored at 0),
  audit date, buffer, working hours and host clock,
  overall cancellation rate, cancellation rate by event
  type and by weekday, unique and repeat invitees, double
  booking and no-buffer counts, median duration and lead
  time, bookings per host, per-booking health table
  ranked riskiest first, findings by code, findings
  grouped by code.
* Flags: `--format text|json|csv`, `--json`, `--check`,
  `--strict`, `--fail-on error|warning|never`,
  `--buffer-minutes`, `--work-start`, `--work-end`,
  `--host-utc-offset`, `--min-lead-hours`,
  `--max-lead-days`, `--as-of`, `--verbose`,
  `--max-examples`, `--out`. Exit codes 0 clean at the
  fail level, 1 findings at or above it, 2 file or usage
  error.
* Samples: `examples/clean.csv` (8 bookings, health 100,
  exit 0), `examples/warnings-only.csv` (13 bookings, 0
  errors, 12 warnings, health 82, exit 0 by default and 1
  with `--strict`), `examples/sample.csv` (37 data rows,
  one malformed, 36 bookings, 12 errors, 24 warnings,
  health 54, exit 1), all run with `--as-of 2026-12-21`.
* Judgment calls: canceled bookings skip future-meeting
  checks; one cancellation finding per invitee by
  strength; rebooked means an active booking after the
  canceled one; no host column means one calendar; a
  missing end assumes 30 minutes; named zones use
  approximate standard offsets; thresholds are strict,
  exactly at the limit is not flagged.
* Zero dependencies, Python 3.9 or newer. 144 tests.
