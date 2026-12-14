# Specification: Haiku `location_server`

## 1. Overview & Objective

`location_server` is a lightweight, generic system daemon for Haiku OS (and compatible runtimes such as Hokku) providing system-wide coarse geolocation awareness.

It operates independently of any specific framework (e.g. SEN), functioning as an OS-level service analogous to `notification_server` or `time_server`. It resolves the machine's approximate geographic location, handles subscriber registration, and broadcasts location changes via native Haiku messaging (`BMessage` / `BMessenger`).

## 2. Architectural Role & Principles

* **Pure In-Memory & Message-Driven:** The server does not write BFS attributes or maintain file entities. State is held in-memory and communicated strictly via Haiku IPC (`BMessage`).
* **Publish-Subscribe (Pub/Sub):** Consumers (like `sen_server`, context engines, weather applets, or Tracker add-ons) register their `BMessenger` with `location_server`.
* **Zero Configuration / Keyless Bootstrap:** Defaults to IP-based coarse resolution using an open, keyless endpoint (`ip-api.com` or `freeipapi.com`), requiring no developer token or GPS hardware.
* **Pluggable & Extensible Provider Backend:** Provider implementations sit behind a common interface, allowing future upgrades (e.g., beaconDB Wi-Fi scanning, manual mock coordinate overrides, or future GPS hardware).
* **Portability:** Network calls must rely on standard POSIX sockets or `libcurl` to ensure immediate compilation on both native Haiku and Hokku/Linux (avoiding hard dependencies on `BNetworkRoster`).

```mermaid
flowchart LR
    subgraph External["External Geolocation Services"]
        GEO["IP Geolocation Providers<br/>(ipwho.is / geojs.io / ipinfo.io)"]
    end

    subgraph OS["Haiku OS Service Layer"]
        Daemon["location_server<br/>(application/x-vnd.basho-location_server)"]
        Config["~/config/settings/location_server"]
        Cache["~/config/cache/.../last_fix"]
    end

    subgraph Consumers["Subscribers & Consumers"]
        SEN["sen_server<br/>(Context Engine)"]
        Deskbar["Deskbar / Weather Applet"]
        CLI["location CLI"]
    end

    GEO -->|HTTPS JSON| Daemon
    Config -.-> Daemon
    Cache <--> Daemon
    Daemon -->|BMessage: LOCATION_CHANGED| SEN
    Daemon -->|BMessage: LOCATION_CHANGED| Deskbar
    CLI <-->|BMessage: Query / Override| Daemon
```

## 3. Communication Protocol & Message Constants

### Application Signature

* `application/x-vnd.Haiku-location_server` (or generic `application/x-vnd.location-server`)

### Command & Notification What-Codes

```cpp
enum {
    // Client Requests
    LOCATION_SUBSCRIBE          = 'LCSB', // Register caller for broadcasts
    LOCATION_UNSUBSCRIBE        = 'LCUB', // Unregister caller
    LOCATION_GET_CURRENT        = 'LCGC', // Synchronous/Asynchronous query
    LOCATION_FORCE_REFRESH      = 'LCFR', // Force fresh provider lookup
    LOCATION_SET_OVERRIDE       = 'LCSO', // Inject mock/manual coordinates
    LOCATION_CLEAR_OVERRIDE     = 'LCCO', // Revert to provider lookup

    // Server Broadcasts & Replies
    LOCATION_CHANGED            = 'LCHG', // Broadcast to all registered subscribers
    LOCATION_CURRENT_REPLY      = 'LCRP', // Direct reply to LOCATION_GET_CURRENT
    LOCATION_ERROR              = 'LCER'  // Provider failure or no connectivity
};

```

### BMessage Payload Schema

A `LOCATION_CHANGED` or `LOCATION_CURRENT_REPLY` payload contains:

| Field Name | Type Code | Description | Example |
| --- | --- | --- | --- |
| `latitude` | `B_DOUBLE_TYPE` | Latitude in decimal degrees | `48.2082` |
| `longitude` | `B_DOUBLE_TYPE` | Longitude in decimal degrees | `16.3738` |
| `accuracy` | `B_FLOAT_TYPE` | Estimated accuracy radius in meters | `15000.0f` |
| `city` | `B_STRING_TYPE` | Detected city name | `"Vienna"` |
| `region` | `B_STRING_TYPE` | Administrative state/subdivision | `"Vienna"` |
| `country` | `B_STRING_TYPE` | ISO 3166-1 alpha-2 country code | `"AT"` |
| `timestamp` | `B_INT64_TYPE` | POSIX timestamp (seconds since epoch) | `1731085920` |
| `provider` | `B_STRING_TYPE` | Active provider source | `"ip-api"` or `"manual"` |


## 4. Server Behavior & Workflows

```mermaid
sequenceDiagram
    autonumber
    participant App as Client / sen_server
    participant Srv as location_server
    participant Core as Change Tracker
    participant Net as External Provider (HTTPS)

    Note over App,Srv: 1. Registration
    App->>Srv: BMessage(LOCATION_SUBSCRIBE, granularity="city")
    Srv-->>App: BMessage(LOCATION_CHANGED, cached fix)

    Note over Srv,Net: 2. Periodic Refresh or Network Change
    Srv->>Net: HTTPS lookup (ipwho.is -> geojs.io -> ipinfo.io)
    Net-->>Srv: Raw fix (lat, lon, city, country)
    Srv->>Core: Register candidate fix
    alt Candidate confirms previous fix (2 agreeing in a row)
        Core-->>Srv: Confirmed move detected
        Srv->>Srv: Filter against user max_precision
        Srv->>App: BMessage(LOCATION_CHANGED, fix)
    else First jitter / single spike
        Core-->>Srv: Held pending confirmation
    end
```

### 4.1 Subscription Handling

1. A client sends `BMessage(LOCATION_SUBSCRIBE)` to `location_server`.
2. The server extracts the `BMessenger` from the message (`message->ReturnAddress()` or specified in a field) and adds it to its subscriber list.
3. Upon registration, the server immediately replies with the latest cached `LOCATION_CHANGED` message so the client does not have to wait for the next refresh cycle.
4. If a subscriber process dies, the server detects the invalid `BMessenger` on subsequent broadcasts and removes it automatically.
5. On `LOCATION_UNSUBSCRIBE`, the subscriber is purged from the list.

### 4.2 Polling & Broadcast Trigger

* The server performs a coarse resolution upon daemon launch.
* Subsequent lookups occur on an interval timer (e.g. every 15–30 minutes) to respect external provider rate limits.
* If a new lookup detects that coordinates have drifted beyond a threshold (or city/region changes), it dispatches `LOCATION_CHANGED` to all registered messengers.

### 4.3 On-Demand Query (`LOCATION_GET_CURRENT`)

* When receiving `LOCATION_GET_CURRENT`, the server replies immediately with `LOCATION_CURRENT_REPLY` using its cached fix.
* If `bool force = true` is passed and the rate limit allows, it triggers a synchronous or deferred re-query.


## 5. Client Library / C++ Wrapper (`liblocation`)

Clients link against a lightweight convenience class:

```cpp
#ifndef _LOCATION_CLIENT_H_
#define _LOCATION_CLIENT_H_

#include <Handler.h>
#include <Messenger.h>
#include <Message.h>
#include <String.h>

class LocationClient {
public:
    LocationClient();
    ~LocationClient();

    // Pub/Sub
    status_t StartWatching(const BMessenger& target);
    status_t StopWatching(const BMessenger& target);

    // Synchronous Request
    status_t GetCurrentLocation(double* lat, double* lon, BString* city, bigtime_t timeout = 2000000);

    // Development / Override
    status_t SetManualLocation(double lat, double lon, const char* city);
    status_t ClearManualLocation();

private:
    BMessenger fServerMessenger;
};

#endif

```


## 6. Downstream Integration Example: `sen_server`

```mermaid
flowchart TD
    ChangeMsg["BMessage(LOCATION_CHANGED)<br/>lat, lon, accuracy, city, country, stale"] --> Handler["sen_server::MessageReceived()"]
    Handler --> Validate{"Is fix stale or<br/>accuracy too coarse?"}
    Validate -->|Yes| Drop["Ignore fix"]
    Validate -->|No| Query["Query BFS Place entities<br/>(box contains lat/lon)"]
    Query --> Resolve["Rank matching contexts<br/>(Smallest bounding box first)"]
    Resolve --> Policy{"User Setting:<br/>SEN › Core"}
    Policy -->|suggest (default)| Prompt["Notification:<br/>'You seem to be in Vienna: switch context?'"]
    Policy -->|switch| AutoSwitch["Auto-activate context"]
    Policy -->|off| DoNothing["Do nothing"]
```

1. `sen_server` starts up and calls `LocationClient::StartWatching(BMessenger(this))`.
2. `sen_server::MessageReceived(BMessage* msg)` listens for `LOCATION_CHANGED`:
* Reads `latitude`, `longitude`, and `city`.
* Evaluates active spatial contexts (e.g., query for context nodes whose target region contains the new coordinates).
* Automatically activates or toggles matching location-bound contexts (e.g. activating "Travel to Berlin" when entering coordinates within 40 km of Berlin).


### The Name: Basho

Matching the Japanese aesthetic of Haiku, SEN, Sensei, Shoji, and Toji[cite: 4, 7]:

**Basho (場所)**
* **Meaning:** "Place", "Location", or "Venue". 
* **Cultural Resonance:** Also the name of Matsuo Bashō, the most famous poet in Japanese history, who wandered extensively and elevated the **haiku** art form. A location daemon named after Bashō walking across the realm is the ultimate homage to Haiku OS[cite: 4].
  * **Backronym:** **B**oundary-**A**ware **S**patial **H**elper for **O**S.

**Basho** fits Haiku's poetic heritage, directly means "Place/Location", and stands out naturally beside `sensei` and `akita`[cite: 1, 4, 7].

**Backronym**: *B*ackground *A*mbient *S*patial *H*aiku *O*bserver