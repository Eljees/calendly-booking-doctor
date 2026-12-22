# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a second-file diff mode

Title: Add a diff mode comparing two invitee exports

Description: Add a `--diff OLD.csv` flag that compares two
exports by booking id and reports bookings added, bookings
removed, and bookings whose start, status, canceled flag,
or event type changed since the old export. A weekly
calendar cleanup then answers "what got booked, what
canceled, and what moved" without a spreadsheet VLOOKUP
session. The normal audit of the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the sample against the clean
file lists the added and removed booking ids; a start or
status change on a shared id is reported with old and new
values; JSON gains a `diff` block; running without
`--diff` is byte-identical to today; tests cover added,
removed, changed and unchanged.

## 2. Break cancellation patterns down by host

Title: Report cancellation rate, loops and never-rebooked counts per host

Description: The summary counts cancellations by event
type and weekday, but not whose calendar they sit on, so
one host with a reschedule-loop problem hides inside the
team total. Report per host: bookings, cancellation rate,
invitees who canceled and never rebooked, and reschedule
loops, in the text and JSON reports. That is the table
that decides whose booking page gets fixed first.

Difficulty: Easy

Acceptance criteria: a fixture with two hosts reports the
exact per-host counts; files without a host column report
exactly as before; JSON gains a `by_host_cancellations`
block only when the column exists; tests cover the
two-host fixture and the absent column.

## 3. Read real timezone offsets with daylight saving

Title: Use zoneinfo for named time zones when it is available

Description: Named invitee time zones use an approximate
standard-time offset table and ignore daylight saving
time, so a flagged local start can be an hour off near a
boundary. When the standard library `zoneinfo` module and
its timezone data are available, resolve named zones for
the booking date properly, falling back to the built-in
table when they are not. The finding should say which
offset was used either way.

Difficulty: Medium

Acceptance criteria: a July booking for America/New_York
resolves to UTC-04:00 with zoneinfo data present and
UTC-05:00 without it; explicit offsets in the export
still win; the three bundled samples report exactly as
before at their December dates; tests cover the fallback
by forcing the table path.

## 4. Warn on hosts carrying several double bookings

Title: Flag hosts with several double bookings or no-buffer gaps

Description: The audit flags double bookings and missing
buffers one meeting at a time, but not the host behind
them: a host double-booked three times in one export has
a calendar settings problem no single finding shows. Add
a host-level warning when one host has at least three
double bookings or at least three no-buffer gaps in the
export, naming the host and the booking ids.

Difficulty: Easy

Acceptance criteria: a fixture with three double bookings
for one host warns once at host level with the exact
booking ids; two stays quiet; the three bundled samples
report exactly as before unless a sample crosses the
threshold, in which case README numbers are updated in
the same change; tests cover the threshold boundary and
the absent host column.
