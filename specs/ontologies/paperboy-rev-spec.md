# Design Note: Revision/Retraction Detection & Pinpointed Context Anchors in `paperboy`

## 1. Objective & Architectural Fit

Extend `sensei/plugins/paperboy` to borrow two high-value provenance ideas without introducing NAOME's heavy protocol or wire overhead:

1. **Revision, Erratum & Retraction Tracking:** Detect when a cited or enriched work has been retracted, corrected, or superseded by a newer revision, and materialize non-destructive status attributes and directional relations.
2. **Pinpointed Context Anchors:** Capture exact local citation coordinates (`page`, `section`, `ref_index`, `fragment`, and a bounded surrounding quote/context snippet) on `Citation` edges during PDF/text extraction so navigator plugins can jump straight to the cited passage.

### Alignment with Current `sensei` / `paperboy` Conventions

- **Language & Runtime:** Core plugin logic stays in native **C++17** using Haiku Storage/App Kit (`BNode`, `BMessage`, `BQuery`, `BMimeType`) and `libcurl` / `poppler-cpp` (no external Python runtime dependency inside `plugins/paperboy`).
- **Technical vs. Semantic Typing:** Source PDFs keep `BEOS:TYPE = application/pdf` (or `document/scientific-paper` / `META:TYPE = entity/x-vnd.sen-labs.entity.scientific-paper` per SEN's semantic type split) so `toji` and `Shoji` templates continue dispatching cleanly.
- **Two-Tier Work/Instance Preservation:** Abstract works in `References/` remain the stable hub for `Citation`, `supersedes`, and `retracts` relations; concrete files/revisions live in `Publications/` linked via `exampleOfWork` (`instance_of` ↔ `has_instance`).
- **Data-Local `'SCIT'` Cache:** Extracted citations and context anchors remain stored in the source file's flattened `'SCIT'` `BMessage` attribute (never re-parsing PDFs or hitting APIs when opening relation menus/folders).

## 2. Ontology & Schema Extensions (`sen-oni` LinkML)

Extend `sen-research-relations` with standard **CiTO**, **Dublin Core (`dcterms:`)**, **PROV-O**, and **Web Annotation (`oa:`)** properties:

### 2.1 New Revision & Integrity Relations

| **Relation Class** | **MIME Type (META:TYPE)** | **Forward ↔ Inverse Labels** | **Backing URIs** | **Attributes** |
| --- | --- | --- | --- | --- |
| **`WorkSupersession`** | `relation/x-vnd.sen-labs.relation.supersedes` | `supersedes` ↔ `superseded_by` | `dcterms:replaces` ↔ `dcterms:isReplacedBy` (`prov:wasRevisionOf`) | `relation_kind` (`revision_update`, `version_of_record`, `erratum_for`, `preprint_to_published`), `effective_date` (`B_TIME_TYPE`), `notice_doi` |
| **`WorkRetraction`** | `relation/x-vnd.sen-labs.relation.retracts` | `retracts` ↔ `retracted_by` | `cito:retracts` ↔ `cito:isRetractedBy` (`prov:wasInvalidatedBy`) | `retraction_date` (`B_TIME_TYPE`), `reason` (`string`), `notice_doi` |

(Mirrors the `DocumentSupersession` pattern already used in `sensei-hw` for datasheet revisions and errata.)

### 2.2 Entity Status Attributes (`References/` & `Publications/`)

| **BFS Attribute** | **BFS Type** | **Indexed?** | **Standard URI** | **Purpose** |
| --- | --- | --- | --- | --- |
| `SEN:WORK_STATUS` | `B_STRING_TYPE` | **Yes** | `bibo:status` / `prov:wasInvalidatedBy` | `active` (default), `corrected`, `superseded`, `retracted` |
| `SEN:NOTICE_DOI` | `B_STRING_TYPE` | No | `dcterms:relation` | DOI of the retraction/erratum notice or newer version |
| `SEN:VERSION_LABEL` | `B_STRING_TYPE` | No | `pav:version` | e.g., `"v1"`, `"v2"`, `"2"`, `"vor"` |

### 2.3 Pinpointed Context Fields on `Citation` (`'CITE'` Sub-Message)

Extend the existing `'CITE'` item inside the `'SCIT'` `BMessage` with bounded local context anchors (keeping raw payloads out of attributes):

| **Field Name** | **Type Code** | **Required** | **Description** |
| --- | --- | --- | --- |
| `page` | `B_INT32_TYPE` | No | 1-based page number of the in-text citation marker (existing) <br> |
| `ref_index` | `B_STRING_TYPE` | No | In-text marker, e.g. `"[12]"` or `"(Pachocki, 2026)"` (existing) <br> |
| `section` | `B_STRING_TYPE` | No | Nearest preceding section heading (e.g. `"3.2 Evaluation"`) |
| `fragment` | `B_STRING_TYPE` | No | PDF destination / Web Annotation selector (e.g. `#page=4&search=...` or `TextQuoteSelector` prefix/exact/suffix) |
| `context_quote` | `B_STRING_TYPE` | No | Clipped sentence/window around the in-text marker (\$\\le 280\$ UTF-8 bytes) representing the citing claim |
| `work_status` | `B_STRING_TYPE` | No | Cached status of the cited target (`active`, `corrected`, `superseded`, `retracted`) for zero-cost menu warnings |

## 3. Data Sources & Enrichment Pipeline in `paperboy`

### 3.1 Revision, Erratum & Retraction Lookup (Stage 2 Enrichment)

Keep OpenAlex and arXiv as `paperboy`'s primary resolvers, and add a lightweight integrity/version pass when a DOI or arXiv ID is present:

1. **OpenAlex Work Payload (Zero Extra HTTP Call):**
   - Inspect `is_retracted` (`bool`) and `type` (`"retraction"`, `"erratum"`, `"paratext"`) directly on the OpenAlex `/works` response already fetched by `paperboy`.
   - If `is_retracted == true`, set `SEN:WORK_STATUS = "retracted"`.
2. **Crossref `update-to` / `updated-by` Check (Keyless REST, Polite `User-Agent`):**
   - Query `GET [https://api.crossref.org/works/](https://api.crossref.org/works/){urlencoded_doi}` (or inspect `message["updated-by"]` / `message["update-to"]` if Crossref fallback already ran).
   - Crossref's `updated-by` array surfaces publisher corrections, errata, expressions of concern, and Retraction Watch retraction notices with `type` (`retraction`, `correction`, `erratum`), `DOI`, and `updated.date-time`.
   - Also check `relation["is-preprint-of"]` / `relation["has-preprint"]` in Crossref to link arXiv/preprint stubs to their Version of Record via `WorkSupersession` (`relation_kind = "preprint_to_published"`).
3. **Versioned DOI & arXiv Suffix Detection (Offline / Zero-API):**
   - **arXiv:** Parse `2311.00492v1` vs. `2311.00492v2` into base ID `2311.00492` + `SEN:VERSION_LABEL`. When a newer `vN` is enriched, link `vN` \$\\xrightarrow{\\text{supersedes}}\$ `v(N-1)` in `Publications/` while keeping both attached via `exampleOfWork` to the single logical work in `References/`.
   - **Versioned DOIs (e.g. ORE `10.12688/openreseurope.14983.2`, Zenodo):** Parse trailing `.N` version suffixes when the base DOI resolves to the same parent concept/work.

### 3.2 Pinpointed Context Extraction (Local PDF Pass)

During `paperboy`'s PDF reference extraction (when `poppler-cpp` is already open on the document):

1. **Build Bibliography Key Map:** Map each parsed bibliography entry (`ref_index`: numeric `[12]` or author-year `Garfield & Priest, 2003`) to its `'CITE'` index.
2. **Scan Body Pages for In-Text Markers:**
   - Track current section heading using font-size/numbering heuristics (e.g., `^\d+(\.\d+)*\s+[A-Z]`).
   - Match in-text citation markers (`\[\d+(?:,\s*\d+)*\]` or `\(Author[^)]*20\d\d\)`) per page.
   - On the first (or primary) occurrence of `ref_index`:
     - Record 1-based `page` and active `section`.
     - Extract a \$\\pm 120\$-character sentence window around the marker, normalize whitespace, and store in `context_quote` (UTF-8 safe truncation at 280 bytes).
     - Construct a deterministic `fragment` string (`page={page}&quote={urlencoded_first_32_chars}`) for navigator plugins (`toji`).
3. **Fallback When Full-Text Marker Is Absent:** Leave `page`, `section`, `fragment`, and `context_quote` unset; the `'CITE'` item remains a clean whole-work reference.

## 4. Materialization & UI Integration

### 4.1 Non-Destructive Relation & Status Materialization

- **Never delete or overwrite historical records:** When `paperboy` detects a retraction or superseding revision:
  1. Update `SEN:WORK_STATUS` on the target logical entity in `References/` (and propagate `work_status` onto cached `'CITE'` entries during lazy/eager sync).
  2. Materialize (or BQuery-deduplicate by `SEN:DOI`) the notice or newer revision work in `References/`.
  3. Write the `WorkRetraction` (`retracts` ↔ `retracted_by`) or `WorkSupersession` (`supersedes` ↔ `superseded_by`) relation linking the two logical entities.
- **Menu & Shoji Visibility:**
  - Akita's `cites` menu can prefix `work_status != "active"` items (e.g., `[RETRACTED]` or `[SUPERSEDED]`) directly from the cached `'SCIT'` `BMessage` with zero extra disk reads.
  - `Shoji`'s `document/scientific-paper` template displays `SEN:WORK_STATUS` and `SEN:NOTICE_DOI` as read-only/editable status fields.

### 4.2 Navigator Plugin Hand-off (`toji`)

When the user opens a `Citation` relation from Akita:

1. `sen_server` invokes the `relation/x-vnd.sen-labs.relation.citation` navigator plugin.
2. If the user opens the **citing context** (or inspects the relation row in the virtual relation folder), `page` and `fragment` resolve the exact passage in the citing PDF via `toji`.
3. If the user follows the target link to the **cited work**, `sen_server` resolves `target_id` \$\\rightarrow\$ `has_instance` in `Publications/` (preferring the latest non-retracted `version_of_record` instance when multiple versions exist) and opens it in `toji`.

## 5. Configuration (`paperboy` Settings)

Ini, TOML

```
[paperboy]
# Existing reference materialization mode: lazy | eager
materialize_references = lazy

# Query Crossref for updated-by (errata, retractions, newer versions) when DOI is present
check_work_updates = true

# Extract in-text citation page, section, fragment, and context_quote from local PDFs
extract_citation_context = true
max_context_quote_bytes = 280
```

## 6. Incremental Implementation Checklist

1. **`sen-oni` / MIME DB:** Register `relation/x-vnd.sen-labs.relation.supersedes` and `relation/x-vnd.sen-labs.relation.retracts`, plus indexed `SEN:WORK_STATUS` (`mkindex -t string SEN:WORK_STATUS`).
2. **`'SCIT'` Serializer in `paperboy`:** Add optional `section`, `fragment`, `context_quote`, and `work_status` fields to `'CITE'` sub-messages (preserving backward compatibility with `version = 1` messages where these fields are optional).
3. **PDF Body Scanner:** Add a single-pass `poppler-cpp` page scanner in `paperboy` that populates `page`, `section`, `fragment`, and `context_quote` for matched `ref_index` keys during PDF enrichment.
4. **Update/Retraction Pass:** Inspect OpenAlex `is_retracted` and Crossref `updated-by` / `is-preprint-of` on DOI resolution, setting `SEN:WORK_STATUS` and creating deduplicated `WorkRetraction` / `WorkSupersession` relations.
5. **Re-Check Action (`Sact`):** Expose a `"check_updates"` semantic action on `document/scientific-paper` so existing library papers can be re-checked for post-import retractions or newer versions on demand.