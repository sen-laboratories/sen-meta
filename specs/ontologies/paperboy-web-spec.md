# Add-On Specification: `paperboy` Web Article Reference Resolver

## Scope & Objective

This add-on extends `paperboy` to resolve **non-DOI web references** (research blogs, lab announcements, technical essays, e.g., *"An Alien Mind"* by Pachocki et al., 2026) from minimal citation coordinates `(author, title, year)` into canonical URLs, structured SEN attributes, and deduplicated logical entities in `References/`.

This module runs **only as a fallback** when a citation has no resolvable DOI / OpenAlex Work ID.

## Discovery Sources (Replacing Public SearXNG Defaults)

Drop public SearXNG mirrors from the default config (keep SearXNG strictly for **self-hosted** instances) and use these instead:

| Provider | Auth / Cost | Endpoint | Best Role in `paperboy` |
| --- | --- | --- | --- |
| **Context.dev** | **Keyless** (no signup required) | `POST [https://api.context.dev/v1/web/search](https://api.context.dev/v1/web/search)` | **Best zero-config general default.** Returns clean JSON results (and also offers a keyless `/v1/web/scrape` endpoint if a site blocks direct HTML fetches). |
| **DuckDuckGo HTML** | **Keyless** | `POST [https://html.duckduckgo.com/html/](https://html.duckduckgo.com/html/)` (`q=...`) | **Strong desktop fallback.** Unlike datacenter IPs, residential desktop IPs rarely trigger DDG's `202` soft rate-limit as long as `paperboy` paces requests (2–3 s delay, no parallel bursts). |
| **Marginalia Search** | **Keyless (`public`)** or free non-commercial key via email | `GET [https://api2.marginalia-search.com/search?query=](https://api2.marginalia-search.com/search?query=)...` (`API-Key: public`) | **Independent essays & small blogs.** Excels at personal/academic sites that commercial engines bury, though it won't index big JS-heavy corporate blogs like `openai.com`. |
| **Serper / Exa / Tavily** | Free account (no card) | REST JSON | **Opt-in high-reliability tier.** Serper gives 2,500 Google-backed JSON queries at signup (no card); Exa and Tavily give recurring monthly free credits. |

*Note on **Rogue Scholar**:* Missing *"An Alien Mind"* is expected—it only indexes participating independent science blogs that opt in for DOIs, not corporate lab blogs (OpenAI, Anthropic, DeepMind). Keep it as a fast, high-precision check before general web search.

## Fixing the Citoid Date Bug (`2026-12-03` vs. `2026-09-06`)

*"An Alien Mind"* was published on **September 6, 2026**. Citoid likely picked up a CMS redeploy/edit timestamp (`dateModified` / `Last-Modified` on `2026-12-03`) or fell back to an access/cache date when `openai.com` served a JS/Cloudflare-gated page.

Since **Wayback works reliably**, you can fix this deterministically in `paperboy` using two rules:

1. **Strict Field Precedence:** Never fall back from `datePublished` / `article:published_time` to `dateModified` or Citoid's `accessDate`.
2. **Wayback CDX Earliest-Capture Upper Bound:** Query the keyless CDX API for the **first `200 OK` capture** of the canonical URL:
```text
GET https://web.archive.org/cdx/search/cdx?url={canonical_url}&output=json&filter=statuscode:200&fl=timestamp&limit=1
```

*(CDX returns a header row at index `0` and the earliest `YYYYMMDDHHMMSS` capture at index `1`; use a 40–60 s timeout or run it asynchronously.)*
* **Reconciliation rule:** If `extracted_date > wayback_first_capture`, `extracted_date` is guaranteed to be a post-publication modification date—discard it and use `wayback_first_capture` (or the citing paper's extracted `year` if it matches).

```ini
[web_resolver]
enabled = true

# Ordered discovery waterfall:
#   pdf_links     = offline PDF /URI annotations
#   rogue_scholar = keyless DOI-backed science blogs
#   context_dev   = keyless general web search JSON API
#   ddg_html      = keyless paced HTML search (2-3s delay between requests)
#   marginalia    = independent/non-commercial web essays (API-Key: public or personal key)
#   searxng       = self-hosted SearXNG only (leave empty unless you run your own)
#   exa / serper  = optional account-backed APIs (skipped if key is empty)
providers = pdf_links, rogue_scholar, context_dev, ddg_html, marginalia, searxng, exa

# Pacing delay in ms for keyless HTML providers (prevents DDG HTTP 202 rate limits)
ddg_delay_ms = 2500

# Marginalia API key ("public" for testing; request free non-commercial key for regular use)
marginalia_api_key = public

# Self-hosted SearXNG base URL (do not rely on public instances due to HTTP 429)
searxng_instances =

# Optional API keys (skipped if empty)
exa_api_key =
serper_api_key =

# Wayback Availability + CDX earliest-capture date sanity check
wayback_lookup = true
wayback_cdx_date_check = true
wayback_cdx_timeout_sec = 45

```

## Stage 1 — URL Discovery Waterfall

Given a parsed reference `{ title, authors[], year, raw_url? }`, `paperboy` executes providers in order until a candidate URL passes validation:

### PDF Link Annotations (`pdf_links`, Offline)

* Inspect `/URI` link annotations intersecting the reference's bounding box in the source PDF (`poppler` / `mupdf`).
* If a valid `http(s)://` URL is present and not a DOI resolver (`doi.org`, `arxiv.org`), promote it directly to Stage 2.

### Rogue Scholar (`rogue_scholar`, Keyless REST)

* Targets archived science blogs (which often mint DOIs).
* **Endpoint:** `GET https://rogue-scholar.org/api/records?q={urlencoded_query}&size=5`
* **Query Format:** `"{title}" {first_author_surname}`
* **Match:** Parse `hits.hits[]`; extract `metadata.title`, `metadata.publication_date`, `links.self_html`, and `pids.doi.identifier` (if a DOI is found, hand back to the standard OpenAlex/DOI pipeline).

### SearXNG (`searxng`, Keyless FOSS Metasearch)

* **Endpoint:** `GET {instance_url}/search?q={urlencoded_query}&format=json&categories=general`
* **Query Format:** `"{title}" {first_author_surname} {year}` (drop *"et al."*; omit `{year}` if unknown).
* **Failover Behavior:**
* On `HTTP 403` (JSON disabled), `HTTP 429`, `5xx`, or connection timeout, mark the instance temporarily unhealthy for the current batch and advance to the next URL in `searxng_instances`.
* Extract top 5 `results[]` (`title`, `url`, `content`, `publishedDate`).

### Exa (`exa`, Optional Account / API Key)

* Executed only if `exa_api_key` is non-empty and earlier providers returned no accepted match.
* **Endpoint:** `POST https://api.exa.ai/search`
* **Headers:** `x-api-key: {exa_api_key}`, `Content-Type: application/json`
* **Body:** `{ "query": "{title} {first_author_surname} {year}", "numResults": 5, "type": "auto" }`

### Candidate Scoring

Score each returned candidate `(0.0 – 1.0)` using:

* Normalized token/Levenshtein similarity between candidate title and reference `title` (weight `0.70`).
* Author surname presence in snippet/URL/author field (weight `0.20`).
* Year match in `publishedDate` or URL path (weight `0.10`).
* Penalize known aggregator/scraper domains when an original publisher domain is present.
* Accept the highest-scoring candidate $\ge$ `min_match_score`.

## 4. Stage 2 — Structured Metadata Extraction & Canonicalization

Once a URL is selected, fetch the target page (`User-Agent: SEN-Paperboy/1.0 (+https://sen-labs.org)`) and extract metadata deterministically—**never scraping arbitrary prose**:

### 4.1 Extraction Priority

1. **Schema.org JSON-LD** (`<script type="application/ld+json">` with `@type` in `Article`, `BlogPosting`, `NewsArticle`, `TechArticle`):
* `headline` / `name` $\rightarrow$ `title`
* `author[].name` $\rightarrow$ `authors`
* `datePublished` $\rightarrow$ `published_date` / `year`
* `publisher.name` $\rightarrow$ `publisher`
* `description` $\rightarrow$ `abstract`
2. **Highwire / Dublin Core `<meta>` tags:** `citation_title`, `citation_author`, `citation_publication_date`, `DC.title`, `DC.creator`.
3. **OpenGraph `<meta>` fallback:** `og:title`, `og:description`, `og:site_name`, `article:published_time`.
4. **Wikimedia Citoid Fallback (Optional):** If HTML yields no title/author (e.g., JS-heavy or non-standard markup), query:
* `GET https://en.wikipedia.org/api/rest_v1/data/citation/mediawiki/{urlencoded_url}`

* **Publish date priority:** `JSON-LD datePublished` $\rightarrow$ `citation_publication_date` $\rightarrow$ `article:published_time` $\rightarrow$ Citoid `date` (ignoring `accessDate` and `dateModified`).
* **Date sanity check:** If `wayback_cdx_date_check = true` and `wayback_first_capture < candidate_date`, replace `candidate_date` with `wayback_first_capture` (and preserve the original value only if needed in a debug log). If the citing paper also supplies a `year`, verify `wayback_first_capture.year == cited_year` before accepting.

### Canonical URL Normalization (Deduplication Key)

1. Prefer `<link rel="canonical" href="...">` (fallback: `og:url`, then final HTTP redirect URL).
2. Normalize the URL:
* Strip tracking query parameters (`utm_*`, `ref`, `fbclid`, `gclid`).
* Strip trailing slashes (except root `/`) and URL fragments (`#...`).
* Note: Locale-prefixed paths (e.g., `https://openai.com/de-DE/index/an-alien-mind/`) collapse automatically when the site's `<link rel="canonical">` points to `https://openai.com/index/an-alien-mind/`.

### Link-Rot Protection (Optional)

If `wayback_lookup = true`:

* `GET https://archive.org/wayback/available?url={canonical_url}`
* If `archived_snapshots.closest.available == true`, store `closest.url` in `SEN:ARCHIVE_URL`.

## Stage 3 — SEN Storage

Add two optional fields to the existing enrichment message:

| Field Name | Type Code | Required | Description |
| --- | --- | --- | --- |
| `url` | `B_STRING_TYPE` | No | Normalized canonical URL (primary deduplication key when `doi` is absent). |
| `archive_url` | `B_STRING_TYPE` | No | Optional Wayback Machine snapshot URL. |

### Logical Entity in `References/`

* **`META:TYPE`:** `entity/x-vnd.sen-labs.entity.web-article` (LinkML `is_a: Reference`, `class_uri: schema:BlogPosting` / `schema:Article`).
* **Deduplication Lookup (`BQuery`):**
1. Match by `SEN:DOI` (if resolved via Rogue Scholar).
2. Otherwise match by `SEN:URL == "{canonical_url}"` (requires `mkindex -t string SEN:URL`).

* **Attributes Written:** `SEN:URL` (`schema:url`), `SEN:ARCHIVE_URL` (`schema:archivedAt`), `SEN:PUBLISHER` (`schema:publisher`), `SEN:PUBLISHED` (`B_TIME_TYPE`), `SEN:TITLE`, `SEN:AUTHORS`.
