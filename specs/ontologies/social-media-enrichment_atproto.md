# Specification 1: AT Protocol Username Lookup (Bluesky / ATProto)

## 1. Overview & Objective

This specification defines a keyless `sensei` enricher plugin for resolving AT Protocol handles (e.g., `sen-labs.org` or `user.bsky.social`) into persistent decentralized identifiers (DIDs) and fetching basic actor profile metadata to populate `foaf:OnlineAccount` and `foaf:Person` entities in SEN.

## 2. Protocol & Architecture

* **Decentralized Identity:** AT Protocol uses DIDs (`did:plc:...` or `did:web:...`) as immutable primary keys, while handles function as human-readable pointers resolved via DNS TXT records or HTTPS well-known endpoints (`/.well-known/atproto-did`).
* **Keyless Public API:** Unlike X (Twitter), AT Protocol XRPC endpoints are entirely open and do not require developer accounts, bearer tokens, or paid credit tiers.
* **Default PDS Entryway:** Public queries can be routed through the primary public relay/PDS (`[https://public.api.bsky.app](https://public.api.bsky.app)` or any self-hosted PDS).

## 3. API Query Workflow

### Step 1: Resolve Handle to DID

* **Endpoint:** `GET [https://public.api.bsky.app/xrpc/com.atproto.identity.resolveHandle?handle=](https://public.api.bsky.app/xrpc/com.atproto.identity.resolveHandle?handle=){handle}`
* **Parameters:**
* `handle`: The user handle string (e.g., `sen-labs.org`).
* **Response Example:**

```json
{
  "did": "did:plc:z72i7hdynmk6r22z27h6tvur"
}

```

### Step 2: Fetch Actor Profile Metadata

* **Endpoint:** `GET [https://public.api.bsky.app/xrpc/app.bsky.actor.getProfile?actor=](https://public.api.bsky.app/xrpc/app.bsky.actor.getProfile?actor=){did}`
* **Parameters:**
* `actor`: The resolved DID (or raw handle).
* **Response Example:**

```json
{
  "did": "did:plc:z72i7hdynmk6r22z27h6tvur",
  "handle": "sen-labs.org",
  "displayName": "SEN Labs",
  "description": "Building open standards-based semantic infrastructure...",
  "avatar": "https://cdn.bsky.app/img/avatar/plain/...",
  "banner": "https://cdn.bsky.app/img/banner/plain/..."
}
