# Time zones for events (`SEN:timeZone`) — draft, 2026-12-06

Status: draft for discussion, nothing implemented. Written after checking what the VM actually stores.

## What is stored today (checked in the VM, zone of the VM = GMT+1)

`schema:startDate` / `schema:endDate` are `B_TIME_TYPE`, 8 bytes, seconds since 1970 UTC (`SenTimeAttributes.h`). Akita and Shoji convert with `localtime_r`;
a typed time without a zone is read in the zone of the computer. No attribute says which zone an event happened in.

Calendar extractor (current build, `--describe`), the same wall clock 2026-12-25 10:00 in different forms:

| ICS                               | stored instant (UTC)   | note                                             |
|-----------------------------------|------------------------|--------------------------------------------------|
| `DTSTART:20261225T100000Z`        | 2026-12-25T10:00:00Z   | correct                                          |
| `DTSTART;TZID=Asia/Tokyo:...`     | 2026-12-25T01:00:00Z   | correct instant, **the zone is dropped**         |
| `DTSTART;TZID=America/New_York:`  | 2026-12-25T15:00:00Z   | correct instant, **the zone is dropped**         |
| `DTSTART:20261225T100000` (float) | 2026-12-25T09:00:00Z   | read in the zone of the computer, text kept      |
| `DTSTART;VALUE=DATE:20261225`     | 2026-12-24T23:00:00Z   | **local midnight of the computer**               |

Values found:

1. **Two conventions for a day.** A day typed in Shoji (EDTF `2026-12-25`) is stored as **UTC** midnight (start 2026-12-25T00:00:00Z, end 23:59:59Z, inclusive; checked with
   `SenEdtf.h`). The extractor stores an all-day event as **local** midnight, and its end as the next midnight (exclusive). So the extractor's `SEN:startDateEdtf` text does
   not give the stored moment, and `FuzzyText()` treats the text as stale and ignores it (not yet looked at in Akita: expect the time `00:00` instead of the date).
   Its README says "the zone of this computer"; the beta 4 notes say days are midnight UTC and shown as dates.
2. Old events in the Research library (1969-08-25 birthdays) hold UTC midnight with an end of 23:59:59 on the **next** day (DTEND is exclusive in ICS): they were made by an
   older extractor and span one day too many. A re-run of the extractor fixes them once the day convention below is decided.
3. Nothing, not the Place either, carries a zone. The location service cannot say "this is Tokyo, so the clock there is UTC+9".

## Proposal

**Instants stay UTC** (`B_TIME_TYPE`; queries, sorting, the indices and the temporal navigator are untouched). The zone is information for reading and writing, not for
storing.

1. **`SEN:timeZone`**, a string, the IANA id (`Asia/Tokyo`), in the temporal ontology next to `schema:startDate` (slot `time_zone`, title "Time zone", viewable, not indexed).
   Allowed values: the zone ids (`SEN:ATTR:VALUES`, free text allowed so that an unknown id from a file is not lost). Same name on an Event (any file with a start) and on a Place
   (the zone of the place). Absent means unknown: shown in the zone of the viewer, as today.
2. **A day is a date, not an instant.** Convention for every writer: start = UTC midnight of the day, end = the last second of the last day (inclusive), `SEN:startDateEdtf`
   / `SEN:endDateEdtf` hold the day text, no zone needed; shown as a date in every zone. This is what Shoji and the old files already do. The extractor changes (DTEND is
   exclusive: subtract a day).
3. **A time with a zone** stores the instant in UTC and `SEN:timeZone`. The extractor writes the `TZID` when it is an IANA id (Windows names of Outlook map to one; a
   private VTIMEZONE id with no IANA name leaves it unset). Google import writes `dateTime.timeZone`. `Z` times have no zone (UTC is an offset, not a place).
4. **A floating time** (no `Z`, no `TZID`): unchanged (read in the zone of the computer, the EDTF text with the time is kept), no `SEN:timeZone`, because writing the
   computer's zone would claim a fact that the file does not say.
5. **Display and editing** (Akita column, Shoji form, `EditText`): with `SEN:timeZone` set and different from the viewer's zone show the event's clock and the id
   (`10:00 Asia/Tokyo`), the viewer's local time in the tooltip; the edit text is in the event's zone and `Store()` reads it back in that zone. Without it: as today.
6. **Contexts and the location service:** a context bound to a place takes the zone of the place; "today", "this week" are computed at the zone of the context, so that
   Tokyo's Saturday is Tokyo's Saturday. A new event made in such a context gets the zone of the place.
7. **Place gets its zone** from Wikidata (P421 "located in time zone") in the Place enricher, or from the coordinates later (time zone boundary data in the location service,
   the Basho spec does not mention zones yet). Until then the user sets it, or a `SEN:timeZone` is taken from an event at that place.

## What it needs in code

- `SenTimeZone.h` (sento, Haiku and any system that has ICU, header only): `sen::tz::Zone(id)` with `Known()`, `OffsetAt(utcSeconds)`, `UtcFromWall(wallSeconds)` and
  `WallFromUtc`, on the ICU C++ API (see "Offsets: decided" below). `SenEdtf.h` takes the offset function as `std::function<long long(long long)>` instead of the raw
  function pointer `LocalOffset` (source compatible, a zone can then be captured); the viewer's zone stays the default.
- `SenTimeAttributes.h`: `ZoneOf(node)`, `Store(node, attribute, text, zoneId)`, `EditText(node, attribute, seconds)` using the zone.
- sen-oni: slot `time_zone` in `sen-temporal.yaml` (Event) and in `sen-spatial.yaml` (Place), `SenOntoTemporal.h` regenerated, revision bump.
- Calendar extractor: day convention, write `SEN:timeZone` from TZID; tests with the five rows of the table above, Windows zone names, a zone change (DST) inside a series.
- Shoji (Event, Place forms), Akita (column, `WidgetAttributeText`), temporal navigator (nothing: instants).
- Tests: `timetest` for the new `Store`, the five cases in the calendar extractor tests, a Tokyo event viewed from two zones; the zone helper itself with the ICU of the
  Mac (Homebrew `icu4c`) and in the VM, including the gap and the overlap of a change of the clock.

## Questions

1. The day convention (UTC midnight, inclusive end) changes what the extractor stores: any objection, or should days carry the zone of the event as well (Tokyo's 25 Dec
   as 2026-12-24T15:00Z)? The date convention keeps queries by day simple (`startDate` between two UTC midnights) and needs no zone; the zone variant is more
   "physical" but a day then moves with the zone it is read in.
2. Floating times: leave them without a zone (above), or ask once on the first import which zone they mean?
3. Is the zone of a Place worth a Wikidata call per place, or only on demand (a button, like the other enrichment)?

## Offsets: decided (checked in the VM, 2026-12-06)

The open question was how to get the offset of an arbitrary IANA zone at an arbitrary instant, and to turn a wall clock in a zone into an instant. Result: **use ICU directly**
(`icu::TimeZone`, `icu::BasicTimeZone`), not `BTimeZone` and not `TZ`.

| Way                          | Verdict                                                                                                                                       |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `BTimeZone` (Locale Kit)     | Only `OffsetFromGMT()` **now** and names; no offset at an instant. `InitCheck()` is `B_OK` for an unknown id (it becomes `Etc/Unknown`).      |
| `TZ` + `localtime_r`         | Works (it is ICU underneath, `libroot-addon-icu`), but `TZ` is process wide (not thread safe), an unknown id is silently GMT, `mktime` is wrong before 1970 (`haiku-issues.md`). Stays only in the extractor's fallback. |
| ICU C++ (`icu74_devel` is in the VM) | Right offsets, thread safe, any instant, rules of the past (1939), gap and overlap handled, unknown ids found, Windows ids mapped. **Chosen.** |

What ICU 74 gave in the VM (tz data 2023c):

- Offset at an instant, `TimeZone::createTimeZone(id)->getOffset(utcMs, false, raw, dst, status)`: Tokyo +9 h all year; New York -5 h / -4 h; Vienna +1 h / +2 h; London
  0 / +1 h; Kolkata +5:30; Lord Howe +11 / +10:30 (30 minute DST); 1939: Vienna +1 h, Lord Howe +10 h.
- Wall clock to instant, `BasicTimeZone::getOffsetFromLocal(wallMs, UCAL_TZ_LOCAL_FORMER, UCAL_TZ_LOCAL_FORMER, raw, dst, status)`: Vienna 2026-12-25 10:00 is
  09:00Z, Tokyo 10:00 is 01:00Z. A time in the gap (Vienna 2026-03-29 02:30, which does not exist) becomes 01:30Z, that is 03:30 on the new clock; a time that happens twice
  (2026-10-25 02:30) is the first one, 00:30Z. This is the usual rule of calendars and is what the extractor needs for a series across a change of the clock.
- **Unknown ids:** `createTimeZone` never fails, it returns `Etc/Unknown` (offset 0): the helper must compare the id that it gets back. `Foo/Bar` and a bare `Vienna` are unknown.
  Renamed zones are known (`Europe/Kyiv` and `Europe/Kiev` both work).
- **Windows names** (Outlook): `TimeZone::getIDForWindowsID("W. Europe Standard Time", region, ...)`: `Europe/Berlin` for the world region `001` (give the country of the
  event if it is known to get `Europe/Vienna`); `Tokyo Standard Time` gives `Asia/Tokyo`. This replaces the extractor's own table.
- **A list for the popup of Shoji:** `BLocaleRoster::Default()->GetAvailableTimeZones()` gives 637 ids (with old aliases such as `ACT`), `...ForCountry(&msg, "JP")` the ones of a
  country (3 for Japan, aliases included). Show the ids that contain a `/` and offer the zone of the Place and the viewer's own first.

Consequences:

- **Dependency:** `libbe` itself needs `libicui18n/uuc/data/io` 74 (checked with `readelf`), so ICU is on every Haiku. The package of an app that uses it requires
  `lib:libicui18n`, `lib:libicuuc` (`>= 74`) in `.PackageInfo`, and builds with the headers of `icu74_devel`. The soname is versioned: when Haiku moves to ICU 75 the apps
  must be rebuilt (the `abi-check.sh` of Akita finds it), exactly as with Haiku's own libraries.
- **tz data is as old as Haiku's ICU** (2023c here): a rule that a government changed since is wrong until Haiku updates ICU. A file that brings its own `VTIMEZONE` keeps
  being read with its own rules by the extractor (it does that already); the instant is stored once, so old events do not move.
- **The Mac tests** can use Homebrew `icu4c` with the same source (the helper includes `<unicode/...>` only); no fake zone table is needed.
- **Closed:** the "Open" point under "What it needs in code" is decided; the questions below (day convention, floating times, Place zone) stay with the owner.
