# Specification 2: ActivityPub Handle Lookup via WebFinger (Fediverse / Mastodon)

## 1. Overview & Objective

This specification defines a `sensei` enricher plugin for resolving Fediverse handles (e.g., `@user@instance.social` or `acct:user@instance.social`) across Mastodon, Pixelfed, Lemmy, and other ActivityPub-compliant platforms using the standard **WebFinger (RFC 7033)** protocol.

## 2. Protocol & Architecture

* **Standardized Discovery:** WebFinger allows querying user identity and profile endpoints across decentralized servers without platform-specific API keys.
* **Two-Step Resolution:**

1. Query the domain's WebFinger resource endpoint to discover the user's ActivityPub Actor URL.
2. Fetch the Actor JSON-LD document to retrieve profile details, display names, and avatars.

## 3. API Query Workflow

### Step 1: WebFinger Discovery

* **Parse Handle:** Split `@user@instance.social` into Username (`user`) and Domain (`instance.social`).
* **Endpoint:** `GET https://{domain}/.well-known/webfinger?resource=acct:{username}@{domain}`
* **Headers:** `Accept: application/jrd+json, application/json`
* **Response Example:**

```json
{
  "subject": "acct:alice@example.social",
  "aliases": [
    "https://example.social/@alice"
  ],
  "links": [
    {
      "rel": "self",
      "type": "application/activity+json",
      "href": "https://example.social/users/alice"
    }
  ]
}

```

### Step 2: Fetch ActivityPub Actor Profile

* **Endpoint:** `GET {href}` (extracted from the `self` link where type is `application/activity+json`).
* **Headers:** `Accept: application/activity+json, application/ld+json`
* **Response Example:**

```json
{
  "@context": [
    "https://www.w3.org/ns/activitystreams",
    "https://w3id.org/security/v1"
  ],
  "id": "https://example.social/users/alice",
  "type": "Person",
  "preferredUsername": "alice",
  "name": "Alice Example",
  "summary": "<p>Just an example account.</p>",
  "url": "https://example.social/@alice",
  "icon": {
    "type": "Image",
    "url": "https://files.example.social/accounts/avatars/..."
  }
}
