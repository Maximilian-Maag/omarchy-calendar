# Changelog

All notable changes to omarchy-calendar are documented here.

## [0.3.8] — 2026-12-11

### Fixed
- **One event with a malformed `DTSTART` no longer hides the whole calendar.** `_events_from_ics`
  guarded `DTEND` but called `ics_datetime` on `DTSTART` bare, so an out-of-range stamp
  (`20241301T090000Z`) or a truncated one raised out of the function: `list` and `combine` died with
  a traceback, and the events already parsed for that store were lost with it. The `DTSTART` call is
  now wrapped like the `DTEND` one and the bad VEVENT is skipped (#13).

## [0.3.7] — 2026-12-11

### Fixed
- **The profile-finder unit test no longer reads the host's `~/.thunderbird`** (#11).
  `test_find_profile_ignores_non_default_dirs_without_ini` redirected only `XDG_CONFIG_HOME`, so
  `find_profile()`'s second base — `pathlib.Path.home() / ".thunderbird"` — was the real home and the
  case failed on every machine that has a Thunderbird profile, including this one: `make check` was
  red on `master` before any change. The test now points `HOME` at the same throwaway tree, and a new
  case pins the `~/.thunderbird` fallback at a fixture home so the isolation cannot hide a dead
  fallback.

## [0.3.6] — 2026-11-15

### Added
- **`install.sh --uninstall` takes back exactly what the install added** (#9). `install.sh`
  persists changes — a `/usr/local/bin` symlink, the theme-set hook, a `calendar-bindings.lua`
  fragment and a `require` block appended to `hyprland.lua` — with no way to reverse them.
  `--uninstall` now removes each one, and only its own: the CLI symlink goes only when it points
  into this checkout, the require line is removed by exact content together with its
  `-- omarchy-calendar keybindings` marker and the blank line above it (never `sed -i`), and the
  CLI's own data is left untouched. New `tests/shell/test_uninstall.sh` proves the install/uninstall
  round trip leaves the user's `hyprland.lua` byte-identical (sha256), that a hand-added require line
  is not eaten, and that a foreign file or symlink is left alone and reported.

## [0.3.5] — 2026-11-15

### Fixed
- **`combine --apply` silently dropped every Thunderbird-store addition** (#5).
  `put_events` only wrote events carrying a raw `ics` body, so events loaded from a
  Thunderbird store (which never set `ics`) were dropped while the plan printed and the
  command exited 0. `put_events` now synthesises a minimal VEVENT when an event lacks
  `ics`, so the write actually happens. Regression test drives `put_events` with a
  TB-shaped event and a fake `dav_put_event`.

## [0.3.4] — 2026-11-15

### Fixed
- **`combine` and `promote` ignored the `disabled` gate that `list` honoured** (#4).
  `list` skips a disabled non-default calendar, but `combine` still mined it for events
  to copy into the default and `promote` still wrote INTO it. Both commands now apply the
  same rule (`disabled and not include_disabled and id != default_id`), with a new
  `--include-disabled` opt-in; `promote`'s CalDAV write loop is gated on the filtered
  target set too. Regression tests drive a synthetic profile whose disabled Archive
  calendar must not be read from or written to.

## [0.3.3] — 2026-10-28

### Fixed
- **The applied theme name came from a stale hook stamp** (#3). `applied_theme_name()`
  preferred the theme-set hook's stamp over Omarchy's authoritative
  `<state>/omarchy/current/theme.name` (rewritten on every theme change, no hook needed)
  and over the live colour match. Resolution is now: `current/theme.name` → colour match →
  hook stamp. New tests, incl. that a stale stamp no longer wins.

## [0.3.2] — 2026-10-28

### Fixed
- **The theme-set hook stamped `active-theme` into a file nothing read** (#2). The hook
  exists only to write `<state>/omarchy-calendar/active-theme` (its own comment says "so a
  long-running or cached view can notice a theme change and refresh"), but no code — and no
  long-running view — ever consumed it. The `theme` command now names the applied theme,
  preferring the hook's recorded value and falling back to matching the applied colours
  against the installed theme dirs (as omarchy-docker/-mpv/-tmux do), so the stamp is
  finally read. New unit + integration tests for the recorded-wins, colour-match and
  JSON-`name` paths.

## [0.3.1] — 2026-10-28

### Fixed
- **Monthly recurrence ignored BYDAY, so ordinal rules landed on the wrong day** (#1).
  `FREQ=MONTHLY;BYDAY=2TU` ("second Tuesday") expanded on the series master's
  day-of-month (the 6th, say) instead of the second Tuesday — silently wrong dates with
  no error, while `README.md` documents BYDAY support. `_monthly_occurrences` now takes
  the parsed `BYDAY` and selects the right days: a plain weekday (`TU` = every Tuesday),
  an ordinal weekday (`2TU`, `-1FR` = last Friday), and — when both are present — the
  intersection with `BYMONTHDAY` (the RFC 5545 "Friday the 13th" form). A five-Monday
  rule now correctly produces nothing in a four-Monday month. Covered by five unit tests.

## [0.3.0] — 2026-10-11

### Added
- **Writing back to Nextcloud over CalDAV.** When the default (or a promote target) is a
  Nextcloud calendar, `combine`/`promote` now `PUT` the event's iCalendar object into it
  instead of only touching Thunderbird stores — so "the default overwrites the other
  calendars" holds for the CalDAV calendars too. `PUT` is create-or-replace keyed by UID,
  so an existing event is overwritten in place and a missing one is added. Dry-run stays
  the default; `--apply` writes. `--days` selects the window (default 3650).
- Each parsed CalDAV event keeps its **raw iCalendar block** (`ics`) so write-back is
  byte-faithful rather than re-serialised.

Verified end to end against a live Nextcloud: MKCALENDAR 201 → PUT 201 → GET 200
(body carried the event) → DELETE 204, on a throwaway calendar that was then removed.

## [0.2.0] — 2026-10-11

### Added
- **Nextcloud (CalDAV) calendars as a read source.** With a `nextcloud` block in the
  config, `sources` lists the account's CalDAV calendars next to the Thunderbird ones
  and `list` merges their events into the same view (the default calendar still wins on
  a UID collision). Calendar data is fetched with a `REPORT` calendar-query and parsed
  from iCalendar (DTSTART/DTEND/DURATION, all-day, TZID/UTC/floating, RRULE, EXDATE,
  RDATE, and `RECURRENCE-ID` detached exceptions).
- Credentials come from a `password_command` (stdout used, optional base64 decode) —
  which is how the Nextcloud desktop client's app password is read from the keyring
  (`secret-tool lookup server Nextcloud …`), so no secret is stored in the config.
- `dav_request` is an injectable seam: every CalDAV test runs network-free.

### Fixed
- **CalDAV `calendar-data` extraction matched a hard-coded `c:` prefix.** Nextcloud /
  Sabre answers with `<cal:calendar-data>`, so every calendar returned **zero** events
  with a 207 status while the raw body carried hundreds (measured: 212 in *Persönlich*,
  67 in *Arbeit*). The match is now prefix-agnostic.
- Tests no longer read the user's real `~/.config/omarchy-calendar/calendar.json`
  (a machine's Nextcloud config was leaking into the e2e and integration runs).

## [0.1.3] — 2026-10-11

### Fixed
- **The theme-set hook overwrote other plugins' theme-set hook.** `omarchy-hook-install`
  names a hook after the *basename* of the file it is given, and every plugin that
  ships a `hooks/theme-set` installs to the same `~/.config/omarchy/hooks/theme-set.d/theme-set`
  — so installing this plugin clobbered omarchy-thunderbird's theme hook (and vice
  versa). The hook is now named `hooks/calendar-theme-set` and installs alongside the
  others. If you installed 0.1.0–0.1.2, re-run `install.sh` (and re-install any hook
  that was overwritten).

## [0.1.2] — 2026-10-11

### Fixed
- **Negative `BYMONTHDAY` was silently dropped.** An RRULE such as
  `FREQ=MONTHLY;BYMONTHDAY=-1` (last day of the month) produced no occurrences, so the
  event fell back to its master date: `date(..., day=-1)` raised and the day was
  skipped. It now resolves against the month length, leap years included
  (`-1` in Feb 2028 is the 29th). `_last_day_of_month` is now `calendar.monthrange`,
  which also removes a branchy leap-year calculation that had two equivalent mutants.
- Added unit coverage for `BYMONTHDAY=1` and `BYMONTHDAY=-1`.

## [0.1.1] — 2026-10-11

### Fixed
- **`combine --apply` and `promote --apply` were silent no-ops.** Both printed the
  plan, returned success, and wrote nothing — the store was byte-identical
  afterwards. They now perform the write: an item is copied between Thunderbird
  stores by moving all of its rows verbatim (cal_events, cal_properties,
  cal_recurrence, cal_alarms, cal_attendees, cal_relations, cal_attachments),
  changing only `cal_id`, so the copy stays in Thunderbird's own schema. `promote`
  deletes the destination's rows for the item first (the default is authoritative).
  Both refuse to write while Thunderbird is running (it holds the store lock) unless
  `--force` is given.
- **`default <name>` baked the shipped defaults into the user's config.** It saved the
  whole merged config, so `aggregate`/`combine` were pinned in
  `~/.config/omarchy-calendar/calendar.json` and any later change to the shipped
  defaults would be silently overridden. It now persists only the key it changes.
- **`config.aggregate` was documented but never read**, and `config.combine` was a
  knob nothing consumed. `aggregate` (default `true`) now really controls the `list`
  view's deduplication (`--no-aggregate` overrides it per run); the dead `combine`
  block is gone.
- **The shell test quoted a variable on the left of `[[ ]]`**, which the policy check
  warns on.

## [0.1.0] — 2026-10-11

### Added
- **Aggregated calendar view.** `omarchy-calendar list` merges upcoming events from
  every calendar Thunderbird knows (local, CalDAV/e-mail, Nextcloud), with the default
  calendar's copy winning when the same event appears more than once.
- **Configurable default calendar.** `omarchy-calendar default <name|id>` records the
  choice in `~/.config/omarchy-calendar/calendar.json`.
- **`combine`** — dry-run by default, copies events that exist only in non-default
  calendars into the default (union, deduplicated by UID).
- **`promote`** — dry-run by default, makes the default authoritative by overwriting
  the same UID in every other calendar.
- **`sources`** — lists every calendar with its store, type, size and default flag.
- **Theme-aware output** — colours come from the applied Omarchy theme's
  `colors.toml`, read live, so all 22 stock themes are supported with no per-theme code.
- **Hyprland keybinding** — `Super+Shift+Alt+C` shows the next two weeks.
- Reads the Thunderbird calendar store directly (microsecond timestamps, expanded
  recurrence incl. detached exceptions), copying the store so a running Thunderbird's
  lock never blocks it.
- Full test harness: unit, regression, integration, e2e, shell and mutation kinds, all
  run from `make test` (or `tools/run_tests.sh`), plus policy as code.
