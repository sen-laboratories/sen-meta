# Specification: SEN Research Graph, Citations & `paperboy` Extraction

## 1. Overview & Architectural Principles

This specification defines the ontology, storage layout, enrichment workflow, and navigation behavior for SEN's Research Graph—covering **Research Institutions**, **Logical References vs. Concrete Publications**, **Temporal Affiliations**, and **Extracted Citations**.

### Core Principles
* **Technical vs. Semantic Typing (`BEOS:TYPE` vs. `META:TYPE`):** Concrete files retain their native technical MIME type in `BEOS:TYPE` (e.g., `application/pdf`, `application/epub+zip`) so format-specific tools (`toji`, PDF outline extractors) work untouched. The semantic ontology class is stored separately in `META:TYPE`.
* **Two-Tier Work/Instance Model (FRBR / Schema.org):** Abstract intellectual works live as lightweight logical entities in `References/`. Concrete files (preprints, final PDFs, EPUBs, printed editions) live in `Publications/` and link to their logical work via `exampleOfWork`.
* **Data-Local Citation Storage:** `paperboy` persists extracted citations immediately as a compact, flattened `BMessage` in the source file's relation attribute—storing only primary coordinates and metadata (no raw API JSON dumps).
* **Filesystem Assumption:** Targets Haiku BFS natively (and modern xattr-capable filesystems such as Btrfs/ZFS; any Linux xattr compatibility constraints are delegated to the Hokku layer).

---

## 2. Entity & Library Architecture

### 2.1 Library Folder Split

| Folder | Layer | Semantic Role | Standard Class |
| :--- | :--- | :--- | :--- |
| **`References/`** | Logical Work | Abstract bibliographic entity (title, DOI, authors, abstract). Stable hub for citations, affiliations, topics, and notes. | `schema:ScholarlyArticle` / `fabio:Work` |
| **`Publications/`** | Concrete Instance | Specific format, revision, or edition (arXiv preprint PDF, final journal PDF, EPUB, physical book). | `schema:DigitalDocument` / `fabio:Manifestation` |
| **`Institutions/`** | Organization | Universities, national labs, institutes, and corporate R&D centers. | `schema:ResearchOrganization` |

### 2.2 `ResearchInstitution` Entity (`sen-oni` LinkML)

* **MIME / `META:TYPE`:** `entity/x-vnd.sen-labs.entity.research-institution`
* **Enrichment APIs:** ROR (`https://api.ror.org/organizations`) & OpenAlex (`https://api.openalex.org/institutions`).

| LinkML Slot | BFS Attribute | Type | Standard URI | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `ror_id` | `SEN:ROR_ID` | `B_STRING_TYPE` | `dcterms:identifier` | Primary persistent ID (e.g., `https://ror.org/04d836q62`). |
| `openalex_id` | `SEN:OPENALEX_ID` | `B_STRING_TYPE` | `dcterms:identifier` | OpenAlex key (e.g., `I145847075`). |
| `wikidata_id` | `SEN:WIKIDATA_ID` | `B_STRING_TYPE` | `owl:sameAs` | Wikidata Q-ID for cross-referencing. |
| `acronym` | `SEN:ACRONYM` | `B_STRING_TYPE` | `schema:alternateName` | Compact display label (e.g., `"TU Wien"`). |
| `institution_type` | `SEN:INSTITUTION_TYPE` | `B_STRING_TYPE` | ROR / OpenAlex enum | `education`, `facility`, `government`, `nonprofit`, `company`, `healthcare`, `funder`, `archive`. |
| `country_code` | `SEN:COUNTRY_CODE` | `B_STRING_TYPE` | `schema:addressCountry` | ISO 3166-1 alpha-2 (e.g., `"AT"`). |
| `works_count` | `SEN:WORKS_COUNT` | `B_INT32_TYPE` | OpenAlex | Indexed publication count (sortable in Akita). |
| `cited_by_count` | `SEN:CITED_BY_COUNT` | `B_INT32_TYPE` | OpenAlex | Total citation count (sortable in Akita). |

---

## 3. First-Class Relation Schemas (LinkML)

All relations inherit from `Relation` and define `forward_label` / `inverse_label` annotations so `sen-core` stores a single directional relation while Akita/Tracker renders the contextual direction.

```yaml
id: [https://sen-labs.org/schemas/research-relations](https://sen-labs.org/schemas/research-relations)
name: sen-research-relations
title: SEN Research Graph Relations Ontology
imports:
  - linkml:types
  - sen-core-relations
  - sen-research-institution
prefixes:
  schema: [http://schema.org/](http://schema.org/)
  cito: [http://purl.org/spar/cito/](http://purl.org/spar/cito/)
  org: [http://www.w3.org/ns/org#](http://www.w3.org/ns/org#)
  dcterms: [http://purl.org/dc/terms/](http://purl.org/dc/terms/)
  sen_rel: [https://sen-labs.org/relations/](https://sen-labs.org/relations/)

default_prefix: sen_rel

classes:
  # 1. Temporal Affiliation (Person <-> ResearchInstitution)
  Affiliation:
    is_a: Relation
    class_uri: schema:OrganizationRole
    description: >-
      Time-bounded affiliation linking a Person to a ResearchInstitution.
      Models career mobility and concurrent appointments without duplicating nodes.
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.affiliation
      forward_label: affiliated_with
      inverse_label: has_member
      forward_uri: schema:affiliation
      inverse_uri: schema:member
    attributes:
      source: { range: Person, required: true }
      target: { range: ResearchInstitution, required: true }
      start_date:
        range: date
        slot_uri: schema:startDate
        description: "Serialized as B_TIME_TYPE (Unix epoch) for native BQuery range filtering."
      end_date:
        range: date
        slot_uri: schema:endDate
        description: "Serialized as B_TIME_TYPE. Omitted/null indicates an ongoing affiliation."
      role: { range: string, slot_uri: schema:roleName }
      department: { range: string, slot_uri: schema:department }
      is_primary: { range: boolean }

  # 2. Citation (Work <-> Work)
  Citation:
    is_a: Relation
    class_uri: cito:Citation
    description: >-
      Directed bibliographic citation from a citing work to a cited logical work.
      Carries local context (page, WebAnnotation fragment, citation intent).
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.citation
      forward_label: cites
      inverse_label: cited_by
      forward_uri: cito:cites
      inverse_uri: cito:isCitedBy
    attributes:
      source: { range: ScientificPaper, required: true }
      target: { range: ScientificPaper, required: true }
      page: { range: integer, description: "1-based page number where the citation occurs." }
      fragment: { range: string, description: "Optional WebAnnotation / PDF destination fragment." }
      section: { range: string, description: "Section heading or reference index (e.g., '[12]')." }
      intent:
        range: CitationIntent
        description: "Optional CiTO rhetorical intent (e.g., supports, extends, disagrees_with)."

  # 3. Work Manifestation (Publication <-> Reference)
  WorkExample:
    is_a: Relation
    class_uri: schema:Role
    description: >-
      Links a concrete file or edition in Publications/ to its abstract logical
      entity in References/.
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.example-of-work
      forward_label: instance_of
      inverse_label: has_instance
      forward_uri: schema:exampleOfWork
      inverse_uri: schema:workExample
    attributes:
      source: { range: DigitalDocument, required: true }
      target: { range: ScientificPaper, required: true }
      version_stage:
        range: VersionStage
        description: "Publication lifecycle stage (preprint, accepted_manuscript, version_of_record)."
      format: { range: string, description: "Technical format or medium (PDF, EPUB, print)." }
      edition: { range: string }

  # 4. Institutional Output (ScientificPaper <-> ResearchInstitution)
  InstitutionalProduction:
    is_a: Relation
    class_uri: schema:Role
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.produced-by
      forward_label: produced_by
      inverse_label: published
      forward_uri: schema:sourceOrganization
      inverse_uri: dcterms:publisher
    attributes:
      source: { range: ScientificPaper, required: true }
      target: { range: ResearchInstitution, required: true }
      author_count: { range: integer }
      is_corresponding: { range: boolean }

  # 5. Research Domain (ResearchInstitution <-> Topic)
  ResearchFocus:
    is_a: Relation
    class_uri: schema:Role
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.researches
      forward_label: researches
      inverse_label: researched_by
      forward_uri: schema:knowsAbout
    attributes:
      source: { range: ResearchInstitution, required: true }
      target: { range: Topic, required: true }
      works_count: { range: integer }
      relevance_score: { range: float }

  # 6. Institutional Hierarchy (ResearchInstitution <-> ResearchInstitution)
  InstitutionalHierarchy:
    is_a: Relation
    class_uri: org:OrganizationalCollaboration
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.part-of-institution
      forward_label: part_of
      inverse_label: has_unit
      forward_uri: schema:parentOrganization
      inverse_uri: schema:subOrganization
    attributes:
      source: { range: ResearchInstitution, required: true }
      target: { range: ResearchInstitution, required: true }
      relationship_kind: { range: HierarchyKind }

  # 7. Geospatial Anchoring (ResearchInstitution <-> Place)
  InstitutionalLocation:
    is_a: Relation
    class_uri: schema:Place
    annotations:
      mime_type: relation/x-vnd.sen-labs.relation.located-at
      forward_label: located_at
      inverse_label: hosts_institution
      forward_uri: schema:location
    attributes:
      source: { range: ResearchInstitution, required: true }
      target: { range: Place, required: true }
      is_headquarters: { range: boolean }

enums:
  CitationIntent:
    permissible_values:
      cites:
      supports:
      extends:
      uses_method_in:
      disagrees_with:
      critiques:
  VersionStage:
    permissible_values:
      preprint:
      accepted_manuscript:
      version_of_record:
      erratum:
  HierarchyKind:
    permissible_values:
      child:
      related:
      successor:
````

## 4. `BMessage` Storage Format for Extracted Citations

To preserve data locality and avoid re-extracting citations when the user opens a relation menu or relation folder, `paperboy` writes extracted citations directly into the source file's relation attribute as a flattened `BMessage`.

### Container Message

- **Attribute Name:** Standard SEN relation attribute for `relation/x-vnd.sen-labs.relation.citation`
- **Attribute Type:** `B_MESSAGE_TYPE`
- **`what` Code:** `'SCIT'` (`SEN_MSG_CITATIONS`)

| **Top-Level Field** | **Type Code** | **Description** |
| --- | --- | --- |
| `version` | `B_INT32_TYPE` | Schema version (initially `1`). |
| `source_id` | `B_STRING_TYPE` | `SEN:ID` of the citing work. |
| `extracted_at` | `B_INT64_TYPE` | Unix epoch timestamp of extraction. |
| `extractor` | `B_STRING_TYPE` | Source of extraction (e.g., `"paperboy/openalex"`, `"paperboy/pdf"`). |
| `item` | `B_MESSAGE_TYPE` | Repeated sub-message (one per cited work). |

### Per-Citation Sub-Message (`item`, `what = 'CITE'`)

Stores only primary coordinates and display fields—never raw API JSON payloads.

| **Field Name** | **Type Code** | **Required** | **Description** |
| --- | --- | --- | --- |
| `label` | `B_STRING_TYPE` | Yes | Pre-formatted menu label (e.g., `"Garfield & Priest (2003) — Nagarjuna and the Limits of Thought"`). |
| `target_id` | `B_STRING_TYPE` | No | `SEN:ID` of the materialized logical entity in `References/` (empty until materialized). |
| `doi` | `B_STRING_TYPE` | No | Normalized DOI (primary deduplication key, e.g., `"10.1353/pew.2003.0004"`). |
| `openalex_id` | `B_STRING_TYPE` | No | OpenAlex Work ID (secondary deduplication key, e.g., `"W2045678901"`). |
| `title` | `B_STRING_TYPE` | Yes | Title of the cited work. |
| `authors` | `B_STRING_TYPE` | No | Repeated string field (`AddString`) or compact display string (e.g., `"Garfield, J. L.; Priest, G."`). |
| `year` | `B_INT32_TYPE` | No | Publication year. |
| `ref_index` | `B_STRING_TYPE` | No | In-text citation marker (e.g., `"[12]"` or `"Garfield2003"`). |
| `page` | `B_INT32_TYPE` | No | 1-based page number in the citing document (if extracted). |
| `fragment` | `B_STRING_TYPE` | No | Optional WebAnnotation / PDF destination fragment. |
| `intent` | `B_STRING_TYPE` | No | Optional CiTO intent (`"cites"`, `"supports"`, `"extends"`, etc.). |

## 5. `paperboy` Enrichment & Materialization Workflow

### Configuration Flag

Ini, TOML

```
[paperboy]
# lazy  = store citation BMessage on source file; materialize stubs in References/ on folder open or navigation
# eager = store citation BMessage AND immediately materialize/deduplicate stubs in References/
materialize_references = lazy
```

### Execution Flow

1. **Extract & Store (First Pass):**
   - `paperboy` extracts references (via OpenAlex or PDF parsing) and writes the `'SCIT'` `BMessage` to the source file's relation attribute.
   - If `materialize_references == eager`, it immediately runs Step 3 for all items.
2. **Relation Menu Display (Zero-Cost):**
   - Akita/Tracker reads the `label` fields directly from the cached `'SCIT'` `BMessage`—no network calls or PDF re-parsing.
3. **Materializing the Relation Folder / Target Stubs:**
   - When the user opens the `cites` relation folder (or follows a specific citation):
     1. For each `item` without a `target_id`, query `References/` via `BQuery` by `SEN:DOI` (fallback: `SEN:OPENALEX_ID`).
     2. If a matching logical entity exists, link to its `SEN:ID`.
     3. Otherwise, create a lightweight metadata-only stub file in `References/` with `META:TYPE = entity/x-vnd.sen-labs.entity.scientific-paper` and populate its core attributes (`title`, `doi`, `year`, `authors`).
     4. Write the resolved `target_id` back into the `'SCIT'` `BMessage` so subsequent opens are instant.
   - Materialize the temporary relation files in the relation view with `Citation` attributes (`page`, `fragment`, `intent`, `ref_index`) editable in place; edits write back to the corresponding `item` in the source `'SCIT'` `BMessage`.

## 6. Navigation & Opening Semantics (`sen_server` & `Shoji`)

1. **Opening a `Citation` Relation:**
   - `sen_server` selects the registered navigator plugin for `relation/x-vnd.sen-labs.relation.citation`.
   - The navigator resolves `target_id` to the logical entity in `References/`.
   - If the logical entity has a linked concrete instance (`has_instance` in `Publications/`), the navigator launches the preferred instance with its default app (e.g., `toji`) and passes relation properties (`page`, `fragment`) to jump directly to the target location.
   - If no concrete instance exists yet (metadata-only stub), it falls back to opening the logical entity in `Shoji`.
2. **Opening an Abstract Entity (`References/` or `Institutions/`):**
   - Launches **`Shoji`**, which inspects `META:TYPE` and renders the corresponding semantic template for viewing and editing attributes.