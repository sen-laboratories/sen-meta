# Technical Specification: SEN Google Calendar Import Plugin (`sensei-gcal`)

## 1. Overview & Architectural Fit

`sensei-gcal` is a one-way, deterministic import plugin for the **sensei** framework. It connects to the Google Calendar API v3, pulls a user-selected calendar and its events within a configurable time span (or all events), and materializes them as native BFS files typed as `entity/calendar` with indexed extended attributes.

* **One-Way Snapshot Model:** Follows SEN's no-sync principle—no bidirectional conflict resolution or background polling loops. Re-running an import uses `etag` / `iCalUID` matching via `BQuery` to update existing entities cleanly without duplicating files.


* **Portability:** Uses `libcurl` for HTTP/TLS and `nlohmann/json` for parsing (avoiding Haiku-only `BNetworkRoster` dependencies) so the plugin compiles cleanly on both native Haiku and Linux/Hokku.


* **Query Readiness:** All temporal attributes are written as Unix epoch integers (`B_TIME_TYPE` / `B_INT64_TYPE`) rather than ISO strings, ensuring immediate compatibility with `BQuery` and Tracker/Akita date-range searches.



---

## 2. Google Calendar API v3 Integration

### 2.1 Authentication (OAuth 2.0 Desktop Flow)

* **Scope:** `[https://www.googleapis.com/auth/calendar.readonly](https://www.googleapis.com/auth/calendar.readonly)`
* **Flow:** OAuth 2.0 Authorization Code Flow with **PKCE** and a local loopback redirect (`[http://127.0.0.1](http://127.0.0.1):<ephemeral_port>`).
* **Token Storage:** Refresh and access tokens are stored in `~/config/settings/SEN/gcal_tokens.json` (permissions `0600`).

### 2.2 Required Endpoints

1. **List Calendars (Selection UI):**
`GET [https://www.googleapis.com/calendar/v3/users/me/calendarList](https://www.googleapis.com/calendar/v3/users/me/calendarList)`
*Extracts:* `id`, `summary`, `description`, `timeZone`, `backgroundColor`, `foregroundColor`, `accessRole`.
2. **Fetch Color Palette (Labels & Colors):**
`GET [https://www.googleapis.com/calendar/v3/colors](https://www.googleapis.com/calendar/v3/colors)`
*Why:* Google Calendar events only return a numeric `colorId` (e.g., `"1"`–`"11"`), not hex values. This endpoint resolves `colorId` to exact `background` and `foreground` hex codes (and maps to Google's standard color labels like *Lavender*, *Sage*, *Tomato*).
3. **Fetch Events (Paginated):**
`GET [https://www.googleapis.com/calendar/v3/calendars/](https://www.googleapis.com/calendar/v3/calendars/){calendarId}/events`
*Query Parameters:*
* `timeMin` / `timeMax`: RFC3339 timestamps (e.g., `2026-01-01T00:00:00Z`). Omitted when importing **all** events.
* `singleEvents`: `true` (expands recurring series into concrete event instances; set `false` if you prefer storing raw `RRULE` strings).
* `orderBy`: `startTime` (valid when `singleEvents=true`).
* `maxResults`: `2500` (API maximum per page).
* `pageToken`: Used to iterate until `nextPageToken` is absent.



---

## 3. Entity & Attribute Mapping (`entity/calendar`)

All placeholder attribute names below use the `SEN:CAL_*` namespace and can be swapped with your `sen-oni` LinkML-generated constants.

### 3.1 Core & Temporal Attributes

| Google JSON Field | SEN Attribute (Placeholder) | BFS Type | Indexed? | Notes |
| --- | --- | --- | --- | --- |
| `id` | `SEN:CAL_EXT_ID` | `B_STRING_TYPE` | **Yes** | Google event ID (used for idempotent re-imports). |
| `iCalUID` | `SEN:CAL_ICAL_UID` | `B_STRING_TYPE` | **Yes** | RFC 5545 globally unique UID. |
| `etag` | `SEN:CAL_ETAG` | `B_STRING_TYPE` | No | Skip attribute rewrites if `etag` is unchanged. |
| `summary` | `SEN:CAL_TITLE` | `B_STRING_TYPE` | **Yes** | Event title; also used to sanitize the filename. |
| `description` | `SEN:CAL_DESCRIPTION` | `B_STRING_TYPE` | No | Full text/HTML body (can also be written as file content). |
| `start.dateTime` / `start.date` | `SEN:CAL_START` | `B_TIME_TYPE` | **Yes** | Unix epoch (`int64_t` / `time_t`) for `BQuery`.

 |
| `end.dateTime` / `end.date` | `SEN:CAL_END` | `B_TIME_TYPE` | **Yes** | Unix epoch (`int64_t` / `time_t`) for `BQuery`.

 |
| *(derived)* | `SEN:CAL_ALL_DAY` | `B_BOOL_TYPE` | No | `true` if `start.date` is present instead of `dateTime`. |
| `start.timeZone` | `SEN:CAL_TIMEZONE` | `B_STRING_TYPE` | No | IANA timezone (e.g., `Europe/Vienna`). |
| `recurrence[]` | `SEN:CAL_RRULE` | `B_STRING_TYPE` | No | Semicolon-joined RFC 5545 rules (if `singleEvents=false`). |
| `created` / `updated` | `SEN:CAL_UPDATED` | `B_TIME_TYPE` | No | Last modification timestamp on Google's side. |

### 3.2 Labels, Colors, Status & Confirmation

| Google JSON Field | SEN Attribute (Placeholder) | BFS Type | Notes |
| --- | --- | --- | --- |
| `colorId` | `SEN:CAL_COLOR_ID` | `B_STRING_TYPE` | Raw Google ID (`"1"`–`"11"`), falls back to calendar color. |
| *(resolved via `/colors`)* | `SEN:CAL_COLOR_HEX` | `B_STRING_TYPE` | Resolved background hex (e.g., `#dc2127`). |
| *(mapped)* | `SEN:CAL_COLOR_LABEL` | `B_STRING_TYPE` | Human label (e.g., `"Tomato"`, `"Sage"`, `"Peacock"`). |
| `status` | `SEN:CAL_STATUS` | `B_STRING_TYPE` | Event-level status: `confirmed`, `tentative`, `cancelled`. |
| `attendees[self].responseStatus` | `SEN:CAL_MY_CONFIRMATION` | `B_STRING_TYPE` | User's own RSVP: `accepted`, `declined`, `tentative`, `needsAction`. |
| `eventType` | `SEN:CAL_EVENT_TYPE` | `B_STRING_TYPE` | `default`, `outOfOffice`, `focusTime`, `workingLocation`, `birthday`. |
| `visibility` | `SEN:CAL_VISIBILITY` | `B_STRING_TYPE` | `default`, `public`, `private`, `confidential`. |
| `transparency` | `SEN:CAL_BUSY_STATUS` | `B_STRING_TYPE` | `opaque` (Busy) vs. `transparent` (Free). |

### 3.3 Location, Conferencing & Attendees

| Google JSON Field | SEN Attribute (Placeholder) | BFS Type | Notes |
| --- | --- | --- | --- |
| `location` | `SEN:CAL_LOCATION` | `B_STRING_TYPE` | Raw address or venue name (candidate for `Basho` / Nominatim linking).

 |
| `conferenceData.entryPoints[]` | `SEN:CAL_CONFERENCE_URL` | `B_STRING_TYPE` | Primary video/phone join URI (Google Meet, Zoom, etc.). |
| `organizer.email` / `displayName` | `SEN:CAL_ORGANIZER` | `B_STRING_TYPE` | Formatted `"Name <email>"`. |
| `attendees[]` (emails) | `SEN:CAL_ATTENDEES` | `B_STRING_TYPE` | Comma-separated list for quick Akita column display & substring queries. |
| `attendees[]` (full payload) | `SEN:CAL_ATTENDEES_JSON` | `B_STRING_TYPE` | Full JSON array preserving `email`, `displayName`, `responseStatus`, `optional`, `resource`, and `comment`. |
| `htmlLink` | `SEN:CAL_SOURCE_URL` | `B_STRING_TYPE` | Deep link back to Google Calendar web UI. |
| `reminders.overrides[]` | `SEN:CAL_REMINDERS_JSON` | `B_STRING_TYPE` | JSON array of `{method, minutes}`. |

> **Future SEN Graph Hook:** Because `SEN:CAL_LOCATION` and `SEN:CAL_ATTENDEES_JSON` are preserved losslessly, a post-import `sensei` pass can deterministically link these events to existing `Place` and `People` entities in the filesystem, or attach them via SEN's `Inside` / `contains` relation to a parent Calendar container.
> 
> 

---

## 4. Import Workflow & Idempotency

1. **Resolve Color Map:** Fetch `/colors` once per sync run and cache `colorId -> {hex, label}`.
2. **Target Directory:** Ensure target folder exists (e.g., `/boot/home/SEN/Calendars/<CalendarName>/`).
3. **Paginated Fetch:** Loop `GET /events` until `nextPageToken` is empty.
4. **Upsert Check:**
* Query BFS (`BQuery`) for `SEN:CAL_EXT_ID == "<event.id>"` on the target volume.
* **If found:** Read `SEN:CAL_ETAG`. If identical, skip. If changed, overwrite attributes.
* **If not found:** Create a new file `<YYYY-MM-DD>_<SanitizedTitle>.cal`, set `BEOS:TYPE` to `entity/calendar`, write all attributes, and optionally write `description` as the file's text body.



---

## 5. Sample Code (C++ / Haiku Storage Kit + `libcurl` + `nlohmann/json`)

### 5.1 Header (`GCalSynchroniser.h`)

```cpp
#ifndef _SEN_GCAL_SYNCHRONISER_H_
#define _SEN_GCAL_SYNCHRONISER_H_

#include <String.h>
#include <Path.h>
#include <SupportDefs.h>

#include <map>
#include <string>
#include <vector>

struct GCalColorInfo {
    std::string backgroundHex;
    std::string foregroundHex;
    std::string label;
};

struct GCalSyncConfig {
    std::string accessToken;
    std::string calendarId;       // e.g. "primary" or specific calendar ID
    std::string timeMinRFC3339;   // Empty = no lower bound (import all)
    std::string timeMaxRFC3339;   // Empty = no upper bound (import all)
    bool expandRecurring = true;  // Maps to singleEvents=true
    BPath targetDirectory;        // Destination folder for entity/calendar files
};

class GCalSynchroniser {
public:
    GCalSynchroniser(const GCalSyncConfig& config);
    ~GCalSynchroniser() = default;

    // Main entry point: fetches colors + events and writes SEN entities
    status_t RunImport(int32* outImportedCount = nullptr);

private:
    status_t _FetchColorPalette();
    status_t _HttpGet(const std::string& url, std::string& outBody);
    status_t _WriteEventEntity(const void* jsonEventPtr); // nlohmann::json*

    time_t      _ParseTimestamp(const std::string& isoStr, bool isAllDay);
    std::string _SanitizeFilename(const std::string& title, time_t startEpoch);

    GCalSyncConfig fConfig;
    std::map<std::string, GCalColorInfo> fEventColors;
    std::string fDefaultCalendarColorHex;
};

#endif // _SEN_GCAL_SYNCHRONISER_H_

```

### 5.2 Implementation (`GCalSynchroniser.cpp`)

```cpp
#include "GCalSynchroniser.h"

#include <Directory.h>
#include <Entry.h>
#include <File.h>
#include <Node.h>
#include <NodeInfo.h>
#include <TypeConstants.h>

#include <curl/curl.h>
#include <nlohmann/json.hpp>

#include <algorithm>
#include <ctime>
#include <iomanip>
#include <sstream>

using json = nlohmann::json;

namespace {

// Placeholder SEN MIME type & attribute constants
constexpr const char* kMimeEntityCalendar   = "entity/calendar";
constexpr const char* kAttrExtId            = "SEN:CAL_EXT_ID";
constexpr const char* kAttrIcalUid          = "SEN:CAL_ICAL_UID";
constexpr const char* kAttrEtag             = "SEN:CAL_ETAG";
constexpr const char* kAttrTitle            = "SEN:CAL_TITLE";
constexpr const char* kAttrDescription      = "SEN:CAL_DESCRIPTION";
constexpr const char* kAttrStart            = "SEN:CAL_START";
constexpr const char* kAttrEnd              = "SEN:CAL_END";
constexpr const char* kAttrAllDay           = "SEN:CAL_ALL_DAY";
constexpr const char* kAttrTimezone         = "SEN:CAL_TIMEZONE";
constexpr const char* kAttrStatus           = "SEN:CAL_STATUS";
constexpr const char* kAttrMyConfirmation   = "SEN:CAL_MY_CONFIRMATION";
constexpr const char* kAttrEventType        = "SEN:CAL_EVENT_TYPE";
constexpr const char* kAttrVisibility       = "SEN:CAL_VISIBILITY";
constexpr const char* kAttrBusyStatus       = "SEN:CAL_BUSY_STATUS";
constexpr const char* kAttrColorId          = "SEN:CAL_COLOR_ID";
constexpr const char* kAttrColorHex         = "SEN:CAL_COLOR_HEX";
constexpr const char* kAttrColorLabel       = "SEN:CAL_COLOR_LABEL";
constexpr const char* kAttrLocation         = "SEN:CAL_LOCATION";
constexpr const char* kAttrConferenceUrl    = "SEN:CAL_CONFERENCE_URL";
constexpr const char* kAttrOrganizer        = "SEN:CAL_ORGANIZER";
constexpr const char* kAttrAttendees        = "SEN:CAL_ATTENDEES";
constexpr const char* kAttrAttendeesJson    = "SEN:CAL_ATTENDEES_JSON";
constexpr const char* kAttrSourceUrl        = "SEN:CAL_SOURCE_URL";

// Standard Google Calendar event colorId -> human label mapping
const std::map<std::string, std::string> kGoogleColorLabels = {
    {"1", "Lavender"},  {"2", "Sage"},      {"3", "Grape"},
    {"4", "Flamingo"},  {"5", "Banana"},    {"6", "Tangerine"},
    {"7", "Peacock"},   {"8", "Graphite"},  {"9", "Blueberry"},
    {"10", "Basil"},    {"11", "Tomato"}
};

size_t CurlWriteCallback(void* contents, size_t size, size_t nmemb, void* userp) {
    size_t totalSize = size * nmemb;
    static_cast<std::string*>(userp)->append(static_cast<char*>(contents), totalSize);
    return totalSize;
}

void WriteStringAttr(BNode& node, const char* attr, const std::string& val) {
    if (!val.empty()) {
        node.WriteAttr(attr, B_STRING_TYPE, 0, val.c_str(), val.size() + 1);
    }
}

void WriteTimeAttr(BNode& node, const char* attr, time_t epoch) {
    if (epoch > 0) {
        int64 val = static_cast<int64>(epoch);
        node.WriteAttr(attr, B_TIME_TYPE, 0, &val, sizeof(val));
    }
}

void WriteBoolAttr(BNode& node, const char* attr, bool val) {
    node.WriteAttr(attr, B_BOOL_TYPE, 0, &val, sizeof(val));
}

} // namespace

GCalSynchroniser::GCalSynchroniser(const GCalSyncConfig& config)
    : fConfig(config),
      fDefaultCalendarColorHex("#039be5") {}

status_t GCalSynchroniser::_HttpGet(const std::string& url, std::string& outBody) {
    CURL* curl = curl_easy_init();
    if (!curl) return B_NO_MEMORY;

    struct curl_slist* headers = nullptr;
    std::string authHeader = "Authorization: Bearer " + fConfig.accessToken;
    headers = curl_slist_append(headers, authHeader.c_str());
    headers = curl_slist_append(headers, "Accept: application/json");

    curl_easy_setopt(curl, CURLOPT_URL, url.c_str());
    curl_easy_setopt(curl, CURLOPT_HTTPHEADER, headers);
    curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, CurlWriteCallback);
    curl_easy_setopt(curl, CURLOPT_WRITEDATA, &outBody);
    curl_easy_setopt(curl, CURLOPT_TIMEOUT, 30L);

    CURLcode res = curl_easy_perform(curl);
    long httpCode = 0;
    curl_easy_getinfo(curl, CURLINFO_RESPONSE_CODE, &httpCode);

    curl_slist_free_all(headers);
    curl_easy_cleanup(curl);

    if (res != CURLE_OK || httpCode < 200 || httpCode >= 300) {
        return B_IO_ERROR;
    }
    return B_OK;
}

status_t GCalSynchroniser::_FetchColorPalette() {
    std::string body;
    status_t err = _HttpGet("https://www.googleapis.com/calendar/v3/colors", body);
    if (err != B_OK) return err;

    auto root = json::parse(body, nullptr, false);
    if (root.is_discarded() || !root.contains("event")) return B_BAD_DATA;

    for (auto& [colorId, colorObj] : root["event"].items()) {
        GCalColorInfo info;
        info.backgroundHex = colorObj.value("background", "");
        info.foregroundHex = colorObj.value("foreground", "");
        auto it = kGoogleColorLabels.find(colorId);
        info.label = (it != kGoogleColorLabels.end()) ? it->second : ("Color " + colorId);
        fEventColors[colorId] = info;
    }
    return B_OK;
}

status_t GCalSynchroniser::RunImport(int32* outImportedCount) {
    create_directory(fConfig.targetDirectory.Path(), 0755);
    _FetchColorPalette(); // Non-fatal if offline/fails; falls back to defaults

    std::string pageToken;
    int32 imported = 0;

    do {
        std::ostringstream url;
        url << "https://www.googleapis.com/calendar/v3/calendars/"
            << fConfig.calendarId << "/events?maxResults=2500";

        if (fConfig.expandRecurring) {
            url << "&singleEvents=true&orderBy=startTime";
        }
        if (!fConfig.timeMinRFC3339.empty()) {
            url << "&timeMin=" << fConfig.timeMinRFC3339;
        }
        if (!fConfig.timeMaxRFC3339.empty()) {
            url << "&timeMax=" << fConfig.timeMaxRFC3339;
        }
        if (!pageToken.empty()) {
            url << "&pageToken=" << pageToken;
        }

        std::string responseBody;
        status_t err = _HttpGet(url.str(), responseBody);
        if (err != B_OK) return err;

        auto root = json::parse(responseBody, nullptr, false);
        if (root.is_discarded()) return B_BAD_DATA;

        if (root.contains("items") && root["items"].is_array()) {
            for (const auto& item : root["items"]) {
                if (_WriteEventEntity(&item) == B_OK) {
                    imported++;
                }
            }
        }
        pageToken = root.value("nextPageToken", "");
    } while (!pageToken.empty());

    if (outImportedCount) *outImportedCount = imported;
    return B_OK;
}

status_t GCalSynchroniser::_WriteEventEntity(const void* jsonEventPtr) {
    const auto& ev = *static_cast<const json*>(jsonEventPtr);

    std::string title = ev.value("summary", "Untitled Event");
    bool isAllDay = ev.contains("start") && ev["start"].contains("date");

    std::string startStr = isAllDay
        ? ev["start"].value("date", "")
        : ev["start"].value("dateTime", "");
    std::string endStr = isAllDay
        ? ev["end"].value("date", "")
        : ev["end"].value("dateTime", "");

    time_t startEpoch = _ParseTimestamp(startStr, isAllDay);
    time_t endEpoch   = _ParseTimestamp(endStr, isAllDay);

    // Build file path (production version should check BQuery for SEN:CAL_EXT_ID first)
    BPath filePath(fConfig.targetDirectory);
    filePath.Append(_SanitizeFilename(title, startEpoch).c_str());

    BFile file(filePath.Path(), B_READ_WRITE | B_CREATE_FILE | B_ERASE_FILE);
    if (file.InitCheck() != B_OK) return file.InitCheck();

    // Write description as file body so standard viewers/editors can read it
    std::string description = ev.value("description", "");
    if (!description.empty()) {
        file.Write(description.data(), description.size());
    }

    // Set SEN MIME Type
    BNodeInfo nodeInfo(&file);
    nodeInfo.SetType(kMimeEntityCalendar);

    // Core & Temporal Attributes
    WriteStringAttr(file, kAttrExtId,       ev.value("id", ""));
    WriteStringAttr(file, kAttrIcalUid,     ev.value("iCalUID", ""));
    WriteStringAttr(file, kAttrEtag,        ev.value("etag", ""));
    WriteStringAttr(file, kAttrTitle,       title);
    WriteStringAttr(file, kAttrDescription, description);
    WriteTimeAttr(file,   kAttrStart,       startEpoch);
    WriteTimeAttr(file,   kAttrEnd,         endEpoch);
    WriteBoolAttr(file,   kAttrAllDay,      isAllDay);
    WriteStringAttr(file, kAttrTimezone,    ev.contains("start") ? ev["start"].value("timeZone", "") : "");
    WriteStringAttr(file, kAttrStatus,      ev.value("status", "confirmed"));
    WriteStringAttr(file, kAttrEventType,   ev.value("eventType", "default"));
    WriteStringAttr(file, kAttrVisibility,  ev.value("visibility", "default"));
    WriteStringAttr(file, kAttrBusyStatus,  ev.value("transparency", "opaque"));
    WriteStringAttr(file, kAttrLocation,    ev.value("location", ""));
    WriteStringAttr(file, kAttrSourceUrl,   ev.value("htmlLink", ""));

    // Colors & Labels
    std::string colorId = ev.value("colorId", "");
    if (!colorId.empty() && fEventColors.count(colorId)) {
        WriteStringAttr(file, kAttrColorId,    colorId);
        WriteStringAttr(file, kAttrColorHex,   fEventColors[colorId].backgroundHex);
        WriteStringAttr(file, kAttrColorLabel, fEventColors[colorId].label);
    } else {
        WriteStringAttr(file, kAttrColorHex, fDefaultCalendarColorHex);
    }

    // Conference / Video Link
    if (ev.contains("conferenceData") && ev["conferenceData"].contains("entryPoints")) {
        for (const auto& ep : ev["conferenceData"]["entryPoints"]) {
            if (ep.value("entryPointType", "") == "video") {
                WriteStringAttr(file, kAttrConferenceUrl, ep.value("uri", ""));
                break;
            }
        }
    }

    // Organizer
    if (ev.contains("organizer")) {
        std::string orgName  = ev["organizer"].value("displayName", "");
        std::string orgEmail = ev["organizer"].value("email", "");
        std::string formatted = orgName.empty() ? orgEmail : (orgName + " <" + orgEmail + ">");
        WriteStringAttr(file, kAttrOrganizer, formatted);
    }

    // Attendees & User Confirmation (RSVP)
    if (ev.contains("attendees") && ev["attendees"].is_array()) {
        std::string flatAttendees;
        std::string myConfirmation = "accepted"; // Default if user is sole organizer

        for (const auto& att : ev["attendees"]) {
            std::string email = att.value("email", "");
            if (!flatAttendees.empty()) flatAttendees += ", ";
            flatAttendees += email;

            if (att.value("self", false)) {
                myConfirmation = att.value("responseStatus", "needsAction");
            }
        }
        WriteStringAttr(file, kAttrAttendees,      flatAttendees);
        WriteStringAttr(file, kAttrAttendeesJson,  ev["attendees"].dump());
        WriteStringAttr(file, kAttrMyConfirmation, myConfirmation);
    }

    return B_OK;
}

time_t GCalSynchroniser::_ParseTimestamp(const std::string& isoStr, bool isAllDay) {
    if (isoStr.empty()) return 0;
    std::tm tm = {};
    std::istringstream ss(isoStr);
    if (isAllDay) {
        ss >> std::get_time(&tm, "%Y-%m-%d");
    } else {
        ss >> std::get_time(&tm, "%Y-%m-%dT%H:%M:%S");
    }
    return ss.fail() ? 0 : timegm(&tm);
}

std::string GCalSynchroniser::_SanitizeFilename(const std::string& title, time_t startEpoch) {
    char datePrefix[16] = "0000-00-00";
    if (startEpoch > 0) {
        std::tm* tmPtr = gmtime(&startEpoch);
        strftime(datePrefix, sizeof(datePrefix), "%Y-%m-%d", tmPtr);
    }
    std::string safe = title;
    std::replace_if(safe.begin(), safe.end(), [](char c) {
        return c == '/' || c == ':' || c == '*' || c == '?' || c == '"' || c == '<' || c == '>' || c == '|';
    }, '_');
    if (safe.size() > 64) safe.resize(64);
    return std::string(datePrefix) + "_" + safe + ".cal";
}

```

---

## 6. BFS Index Setup (Terminal / Package Post-Install)

To make the imported `entity/calendar` files immediately searchable via `BQuery` and Akita's Find dialog, create the matching BFS indices on the target volume:

```sh
mkindex -t string SEN:CAL_EXT_ID
mkindex -t string SEN:CAL_ICAL_UID
mkindex -t string SEN:CAL_TITLE
mkindex -t llong  SEN:CAL_START
mkindex -t llong  SEN:CAL_END

```
