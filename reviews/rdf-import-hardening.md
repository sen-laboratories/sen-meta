# Review: Hardening SEN's RDF / JSON-LD Importer

**Guiding principle:** Postel's Law — *"Be tolerant in what you receive, and strict in what you send."*

SEN's exporter (`WriteJsonLd()` / `WriteNQuads()` + `ToQuads()`) already emits clean, canonical RDF 1.1. However, testing a realistic externally authored JSON-LD dataset (*History of Computing & Hypertext*, 32 entities + 54 relations) revealed that SEN's importer currently rejects or silently drops virtually all non-SEN-native input.

This document records the empirical dry-run results, prioritized findings with exact code locations, and a phased hardening roadmap.

---

## 1. Empirical Dry-Run Results

Both the original external JSON-LD and a sanitised SEN-native version (`sen-meta/drafts/history-of-computing-hypertext.sen.jsonld`) were passed through SEN's actual header-only pipeline (`sen::rdf::ParseJsonLd()` → `sen::exchange::FromQuads()`, compiled standalone with `c++ -std=c++17`):

| Metric | Original external JSON-LD | Sanitised `.sen.jsonld` | Round-trip (`ToQuads` → `WriteJsonLd` → `ParseJsonLd` → `FromQuads`) |
| :--- | ---: | ---: | ---: |
| `LooksLikeJson()` | `true` | `true` | `true` |
| `ParseJsonLd()` skipped | `0` | `0` | `0` |
| Quads parsed | `540` | `522` | `522` |
| Dataset title | `""` | `"History of Computing & Hypertext"` | `"History of Computing & Hypertext"` |
| Ontologies | `0` | `5` | `5` |
| **Entities imported** | **`0`** | **`32`** | **`32`** |
| **Relations imported** | **`0`** | **`54`** | **`54`** |
| Ignored quads | `449` *(+91 `rdf:type` dropped silently)* | `0` | `0` |
| Bad `xsd:dateTime` values | — | `0` | `0` |

> **Key UX symptom:** In `sen-core/src/ui/ExchangeWindows.cpp` (line 806), `ImportWindow::_Read()` only treats `quads.empty()` as `B_BAD_DATA`. Because the original file parsed into 540 quads, the Import window would accept it without error and present **0 entities / 0 relations**.

**First 5 ignored quads reported by `FromQuads()` on the original dataset:**
```text
<urn:sen:demo:place:vienna> <https://sen-labs.org/ontology/mimeType> "entity/x-vnd.sen-labs.entity.place" .
<urn:sen:demo:place:vienna> <http://schema.org/name> "Vienna" .
<urn:sen:demo:place:vienna> <http://schema.org/alternateName> "Wien" .
<urn:sen:demo:place:vienna> <http://schema.org/address> _:j1 .
_:j1 <http://schema.org/addressLocality> "Vienna" .
```

**Sanitised dataset breakdown (all verified with `sen::id::IsValid()` and valid endpoints):**
- **Entities (32):** 6 Places, 5 Topics, 8 Institutions, 7 People, 5 References (`fabio:Work`), 1 Book.
- **Relations (54):** 17 Associations (Person/Work → Topic), 9 Affiliations, 7 ResearchFocus, 7 LocatedNear, 6 Authorships, 5 SourceInstitutions, 2 Citations, 1 Reference (`Lovelace 1843 → Babbage`).

---

## 2. Prioritized Findings

### P0 — Core Interoperability (Blockers for External RDF/JSON-LD)

#### 1. Scheme-sensitive prefix matching (`http://schema.org/` vs `https://schema.org/`)
- **Location:** `sento/src/cpp/include/SenRdf.h` — `Prefixes()` (line 137) and `Compact()` (lines 233–247).
- **Root cause:** `Prefixes()` lists only `"https://schema.org/"`. External datasets overwhelmingly use `"http://schema.org/"` (still standard in many JSON-LD examples, Schema.org dumps, and Wikidata/ORCID tooling).
- **Impact:** Every `http://schema.org/*` predicate fails `Compact()` and is silently dropped.
- **Fix:** Support canonical aliases in `Compact()` (normalize `http://schema.org/` → `https://schema.org/`, and optionally `https://xmlns.com/foaf/0.1/` / `https://purl.org/dc/...` for read tolerance). Keep `WriteJsonLd()` / `Expand()` strictly emitting `https://schema.org/`.

#### 2. JSON-LD `@context` ignores `"@type": "@id"` (and term coercions)
- **Location:** `sento/src/cpp/include/SenRdf.h` — `JsonLdReader::ReadContext()` (lines 970–993) and `ReadValue()` (lines 1003–1065).
- **Root cause:** For object term definitions like `"source": { "@id": "sen_rel:source", "@type": "@id" }`, `ReadContext()` extracts only `@id` and discards `@type`.
- **Impact:** String values like `"source": "urn:sen:..."` are emitted as `Kind::kLiteral` strings instead of `Kind::kIri`, causing `FromQuads()` (line 654) to skip them. Also note that `for (auto& entry : prefixes) entry.second = Expand(...)` runs only one pass, so chained prefix definitions depend on map iteration order.
- **Fix:** Store term definitions in a small struct `{ std::string id; std::string type; std::string language; std::string container; }`. When `term.type == "@id"` or `"@vocab"`, parse string values via `NodeTerm()` / `Expand(..., true)` as IRIs. Iterate prefix expansion until convergence (with a small depth cap).

#### 3. No `sen:mimeType` inference from `rdf:type` (`class_uri`)
- **Location:** `sento/src/cpp/include/SenExchange.h` — `FromQuads()` (lines 677–680).
- **Root cause:** Any subject lacking `sen:mimeType` and `sen:semanticType` is skipped immediately, even when it has an unambiguous `rdf:type` such as `schema:Person`, `foaf:Person`, `schema:Place`, `schema:Book`, `schema:ResearchOrganization`, `schema:ScholarlyArticle`, or `schema:DefinedTerm`.
- **Impact:** Topics, People, and the Book in the test dataset were completely invisible even before namespace mismatches.
- **Fix:** When `sen:mimeType` is absent, resolve `rdf:type` IRIs against an optional type-mapping table (built from installed `sen-oni` `class_uri` annotations in `sen-core`, with a minimal built-in fallback table for core vocabularies in `SenExchange.h`). Prefer the most specific matching class (e.g., `schema:ResearchOrganization` over `foaf:Organization`; `schema:ScholarlyArticle` → `entity/x-vnd.sen-labs.entity.reference`).

#### 4. Relation nodes require the `urn:sen:rel:` IRI prefix
- **Location:** `sento/src/cpp/include/SenExchange.h` — `FromQuads()` (line 647) and `IsRelationIri()` (line 265).
- **Root cause:** Relation detection is gated strictly on `IsRelationIri(iri)` (`urn:sen:rel:`).
- **Impact:** Reified relation nodes with any other valid IRI (e.g., `urn:sen:demo:rel:...`, `https://example.org/rel/1`, or blank nodes typed `cito:Citation` / `schema:OrganizationRole`) are never parsed as relations.
- **Fix:** Recognize a subject as a relation if **either** `IsRelationIri(iri)` **or** it has `sen:relationType` / `rdf:type sen:Relation` / a known reified relation class (`cito:Citation`, `schema:OrganizationRole`) with resolvable source and target predicates (`sen:source`/`sen:target`, `cito:hasCitingEntity`/`cito:hasCitedEntity`, etc.). Derive `relation.index` deterministically when multiple edges share `(from, type, to)`.

#### 5. Direct entity-to-entity triples are not converted into SEN relations
- **Location:** `sento/src/cpp/include/SenExchange.h` — `FromQuads()` (lines 669–672, 697–705).
- **Root cause:** Direct triples `<subject> <predicate> <object>` are ignored (or marked `used` only when an explicit `urn:sen:rel:...` node already exists for the same endpoints).
- **Impact:** Standard linked-data assertions (`schema:author`, `schema:affiliation`, `schema:location`, `schema:knowsAbout`, `schema:about`, `schema:sourceOrganization`, `schema:citation`, `cito:cites`) are lost on import. In the test dataset, **33 of the 54 relations** (all 6 Authorships, all 17 Topic Associations, 1 Reference, 2 un-reified ResearchFocus links, plus redundant mirrors) were only expressed directly.
- **Fix:** After loading entities and explicit relation nodes, inspect remaining entity-to-entity IRI triples and synthesize `Relation` records using a predicate → `(relationType, reverseDirection?)` map derived from `sen-oni` `class_uri` definitions (for example, `schema:author` reverses direction to `Person → Work` for `authorship`). Deduplicate against any explicit relation node with the same `(from, type, to)`.

---

### P1 — Data Preservation & Ergonomics

#### 6. Multi-valued attribute arrays silently drop values 2..N
- **Location:** `sen-core/src/exchange/ExchangeApply.cpp` — `AddMissing()` (lines 191–195).
- **Root cause:** `AddMissing()` checks `node.GetAttrInfo(attribute.name, &info) != B_OK` before writing. For repeated RDF statements sharing the same predicate (from JSON-LD arrays like `"sen:institutionType": ["education", "funder"]` or `"schema:sameAs": [...]`), the first call creates the BFS attribute and every subsequent call is skipped.
- **Impact:** Silent data loss on all list-valued attributes (`schema:sameAs`, `SEN:institutionType`, `dc:subject`, `dc:creator`, `schema:alternateName`, `dc:language`).
- **Fix:** Group attributes by name per entity before writing. If the target attribute is marked `SEN:is_list = true` in `META:ATTR_INFO` (respecting `SEN:list_separator`, defaulting to `", "`), join distinct values into a single list string. For non-list attributes, keep the first value and record a note.

#### 7. Strict `xsd:dateTime` parsing rejects `xsd:date` and partial ISO dates
- **Location:** `sento/src/cpp/include/SenExchange.h` — `IsoToTime()` (lines 195–232) and `ValueOf()` (lines 448–468).
- **Root cause:** `ValueOf()` only maps `xsd:dateTime` to `Value::kTime`, and `IsoToTime()` requires full `YYYY-MM-DDTHH:MM:SS`.
- **Impact:** Real-world dates like `"1815-12-10"` (`schema:birthDate`), `"1945-07"` (`schema:datePublished`), and `"1843"` (`schema:startDate`) import as plain strings instead of `B_TIME_TYPE`, breaking sorting, date pickers, and queries in Akita/Shoji.
- **Fix:** Recognize `xsd:date`, `xsd:gYearMonth`, and `xsd:gYear` in `ValueOf()`, and extend `IsoToTime()` to accept `YYYY`, `YYYY-MM`, and `YYYY-MM-DD` (defaulting missing components to `01-01T00:00:00Z`). In `ExchangeApply.cpp`, when `META:ATTR_INFO` declares `B_TIME_TYPE`, attempt `IsoToTime()` coercion on incoming `Value::kString` values.

#### 8. Nested Schema.org wrapper blank nodes are dropped
- **Location:** `sento/src/cpp/include/SenExchange.h` — `Reader::ReadProperties()` (lines 579–603).
- **Root cause:** `ReadProperties()` only recurses into child IRIs matching `<node>/<name>[.n]` (SEN's nested `BMessage` encoding). Anonymous blank nodes (`_:j1`, …) produced from nested JSON-LD objects are discarded.
- **Impact:** `schema:address` (`PostalAddress` with `addressLocality`, `addressRegion`, `addressCountry`), `schema:geo` (`GeoCoordinates` with `latitude`, `longitude`), and `schema:isPartOf` (`Periodical` with `name`, `volumeNumber`) are lost.
- **Fix:** Add targeted flattening in `sen-core` (or an opt-in pre-pass before `FromQuads()`) for common Schema.org wrapper types:
  - `schema:PostalAddress` → promote `addressLocality`, `addressRegion`, `addressCountry`, `postalCode` onto the parent entity.
  - `schema:GeoCoordinates` → promote `latitude`, `longitude`, `elevation` onto the parent entity.
  - `schema:Periodical` → format `dcterms:isPartOf` as `"<name>, <volumeNumber>[(<issueNumber>)][, pp. <pagination>]"`.

#### 9. `FileNameOf()` falls back to raw ID instead of human-readable name
- **Location:** `sen-core/src/exchange/ExchangeApply.cpp` — `FileNameOf()` (lines 173–185).
- **Root cause:** If `sen:fileName` is omitted, `FileNameOf()` uses `entity.id`.
- **Impact:** Files appear in Akita as opaque IDs/TSIDs, and Topics fail to deduplicate by name (line 298 checks `BEntry(&directory, base.c_str())`).
- **Fix:** Fall back in order: `sen:fileName` → `dc:title` → `foaf:name` → `schema:name` → `rdfs:label` → `entity.id`, sanitized for BFS filenames (`/` and `:` replaced with `-`, trimmed, length-capped).

#### 10. Common attribute predicate synonyms are ignored
- **Location:** `sen-core/src/exchange/ExchangeApply.cpp` (or ontology mapping pass in `sen-core/src/exchange/`).
- **Root cause:** Incoming predicates are written verbatim under their compacted name. External datasets commonly use `schema:name`, `schema:description`, `schema:url`, `dcterms:identifier`, `schema:roleName`, etc., whereas `sen-oni` schemas use `dc:title` / `foaf:name`, `dc:description`, `foaf:homepage`, `dc:identifier`, `SEN:REL:Role`.
- **Impact:** Imported entities open in Shoji with blank primary fields even when the data exists on disk under a synonym attribute.
- **Fix:** Maintain a small per-entity-type synonym table (checking if the canonical `sen-oni` attribute is missing before mapping): e.g., `schema:name` → `foaf:name` (Person/Institution/Org) or `dc:title` (Place/Topic/Work); `schema:description` → `dc:description`; `schema:url` → `foaf:homepage` (Person/Institution); `schema:datePublished` → `dc:date`; `schema:inLanguage` → `dc:language`; `schema:roleName` → `SEN:REL:Role`.

---

### P2 — Robustness, Diagnostics & Hygiene

#### 11. External non-TSID entity IRIs leak into `SEN:ID` and `urn:sen:rel:`
- **Location:** `sento/src/cpp/include/SenId.h` (`FromIri()`, lines 210–219) and `sen-core/src/exchange/ExchangeApply.cpp`.
- **Root cause:** `id::FromIri("urn:sen:demo:place:vienna")` returns `"demo:place:vienna"`, which fails `id::IsValid()` and embeds extra colons inside `RelationIri()`.
- **Impact:** Non-TSID IDs break assumptions in downstream tools and make `urn:sen:rel:` URIs ambiguous to split.
- **Fix:** During import, remap any `entity.id` that fails `id::IsValid()` (unless a matching entity already exists locally via `schema:sameAs` / `dc:identifier`) to a fresh TSID (`id::New()`), rewrite all relation endpoints consistently, and preserve the original external IRI in `schema:sameAs`.

#### 12. Weak import validation and silent drops in `ImportWindow`
- **Location:** `sen-core/src/ui/ExchangeWindows.cpp` — `_Read()` (lines 794–808) and `sen-core/src/exchange/ExchangeApply.cpp` (lines 260–263).
- **Root cause:**
  - `ImportWindow::_Read()` sets `B_BAD_DATA` only when `quads.empty()`, not when `entities.empty()`.
  - `dataset->ignored` and `dataset->notes` are not surfaced prominently before the user clicks Import.
  - `FromQuads()` (line 700) silently skips all `rdf:type` quads without counting or logging unknown classes.
  - `ExchangeApply.cpp` (line 260) silently skips `document/*` entities when no `.files/` binary blob is attached (so `document/scientific-paper` imported from metadata-only RDF vanishes instead of degrading or warning).
- **Fix:** Show a clear warning/summary in `ImportWindow` when `entities.empty()`, `ignored > 0`, or unknown `rdf:type` / `mimeType` values are encountered (with a tooltip or expandable list of the first few skipped triples). Add an option or clear message when metadata-only `document/*` nodes lack file bytes.

#### 13. JSON-LD `@set` and `@list` containers are skipped
- **Location:** `sento/src/cpp/include/SenRdf.h` — `JsonLdReader::ReadValue()` (lines 1044–1049).
- **Root cause:** Objects containing `@set` or `@list` increment `skipped` and abort the value.
- **Fix:** Unwrap `@set` and `@list` arrays identically to plain JSON arrays so multi-valued properties from strict JSON-LD processors import cleanly.

#### 14. Case-insensitive / prefix-tolerant enum normalization
- **Location:** `sen-core/src/exchange/ExchangeApply.cpp` (when writing attributes whose `META:ATTR_INFO` or schema specifies a closed enum).
- **Root cause:** External data uses `"education"` / `"funder"` and `"extends"` / `"cites"`, while `sen-oni` expects `"Education"` / `"Funder"` (`InstitutionType`) and `"cito:extends"` / `"cito:cites"` (`CitationIntent`).
- **Fix:** When a target slot defines an enum in `sen-oni`, match permissible values case-insensitively and check bare local names against prefixed enum values (e.g., `"extends"` → `"cito:extends"`).

---

## 3. Recommended Implementation Roadmap

| Phase | Scope | Where | Items | Effort |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1 — Quick Wins (Pure C++)** | Header-only parsing tolerance + better tests | `sento/src/cpp/include/SenRdf.h`, `SenExchange.h` | #1 (scheme aliases), #2 (`@type: @id` & multi-pass `@context`), #4 (relax `urn:sen:rel:` check), #7 (`xsd:date` / partial ISO dates), #13 (`@set` / `@list`) | Small |
| **Phase 2 — Diagnostics & List Safety** | Prevent silent data loss & misleading UI | `sen-core/src/exchange/ExchangeApply.cpp`, `ExchangeWindows.cpp` | #6 (join `is_list` values), #9 (`fileName` fallback), #12 (`ImportWindow` warnings on 0 entities / ignored quads) | Small–Medium |
| **Phase 3 — Ontology-Aware Import** | Turn arbitrary external linked data into native SEN objects | `sen-core/src/exchange/` (new mapping pass using `sen-oni` schemas / `META:ATTR_INFO`) | #3 (`rdf:type` → `mimeType`), #5 (direct triples → relations), #8 (Schema.org blank-node flattening), #10 (attribute synonyms), #11 (external IRI → TSID + `schema:sameAs`), #14 (enum normalization) | Medium |

### Test Coverage to Add When Implementing
- **`sento/tests/SenRdfTest.cpp`:**
  - `http://schema.org/` compacts identically to `https://schema.org/`.
  - `@context` term definitions with `"@type": "@id"` produce `Kind::kIri` objects.
  - `@set` and `@list` unwrap properly without incrementing `skipped`.
- **`sento/tests/SenExchangeTest.cpp`:**
  - Reified relation nodes without `urn:sen:rel:` prefix are parsed via `sen:relationType`.
  - `IsoToTime()` handles `YYYY`, `YYYY-MM`, and `YYYY-MM-DD`.
  - Importing the unmodified original fixture (`history-of-computing-hypertext` external JSON-LD) after Phase 1–3 yields all 32 entities and 54 relations with zero data loss.
