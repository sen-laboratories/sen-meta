# Review: research-library-spec.md against SEN 1.0 Beta 9 (2026-12-04)

The spec (`specs/research-library-spec.md`) compared with the ontologies (`sen-oni/schema`, branch `1.0-sophia`), the relation storage of `sen-core`, Paperboy and the conventions of the
developer guide. Decided by the user: OpenAlex `referenced_works` is used in Beta 10 (with the PDF), and CiTO is adopted.

## Decisions (user, 2026-12-04)

All recommendations accepted, with these changes: (3.3) the coordinates that a citation gives (pinpoint page, page range) locate in the **cited** work and are kept as relation
properties for navigation; local first: the PDF is parsed first, OpenAlex only when enriching entities or when parsing gives no usable citations (3.7). (3.4) Semantic Scholar
intents are extracted in Beta 10. (3.1) The work entity is **Reference**; existing PDFs stay where they are, their relations move to the Reference; bonus: the title page as the PDF's thumbnail.
The plan is `plan/beta10.md` section 1.

## 1. Already built in Beta 9 (keep the existing names)

| Spec | Existing | Note |
| --- | --- | --- |
| `entity/x-vnd.sen-labs.entity.research-institution` | `entity/x-vnd.sen-labs.entity.institution` (Institution, `schema:ResearchOrganization`) | Renaming would break Beta 9 files, packages and SEN Campus. |
| `SEN:ROR_ID` | `dc:identifier` (bare ROR id, indexed) | The key a paper finds its institution by. |
| `SEN:OPENALEX_ID`, `SEN:WIKIDATA_ID` | `schema:sameAs` (list of IRIs: ROR, Wikidata, Wikipedia, OpenAlex, ISNI, GRID) | |
| `SEN:ACRONYM` | `schema:alternateName` (list) | |
| `SEN:INSTITUTION_TYPE` | `SEN:institutionType` (list: a university can be Education and Funder) | |
| `SEN:COUNTRY_CODE` | `schema:addressCountry` | |
| `SEN:WORKS_COUNT`, `SEN:CITED_BY_COUNT` | `SEN:worksCount`, `SEN:citationCount` | Not indexed: shown and sorted only (sorting needs no index). |
| Affiliation (`relation.affiliation`) | `relation/x-vnd.sen-labs.relation.person.affiliation` (since, until, role, note; stored at the person) | Spec extras `department`, `is_primary`: optional. |
| InstitutionalProduction (`relation.produced-by`) | Source Institution, `relation/x-vnd.sen-labs.relation.source-institution` (*produced at* / *produced*, Confidence, stored at the paper) | The spec's inverse *published* with `dcterms:publisher` is wrong: the publisher is the journal or press. Extras `author_count`, `is_corresponding`: cheap from OpenAlex. |
| ResearchFocus (`relation.researches`) | `relation/x-vnd.sen-labs.relation.institution.research-focus` | Not populated yet (Topics are no files yet). |
| InstitutionalHierarchy (`relation.part-of-institution`) | Part Of, `relation/x-vnd.sen-labs.relation.institution.part-of` | `relationship_kind` (related, successor) would be `SEN:REL:Kind`, as for Dependency. |
| InstitutionalLocation (`relation.located-at`) | not needed | Reuse the spatial relation (`relation.spatial.located-near`) and the City link; no new type. |

## 2. Conventions the spec has to follow

- **Attribute names:** established vocabulary first (`dc:`, `dcterms:`, `schema:`, `foaf:`, now `cito:`), else `SEN:` in lower camel case (`SEN:worksCount`); never `SEN:ROR_ID`. Relation properties are `SEN:REL:<name>`.
- **LinkML annotations:** `mime` (not `mime_type`), `label` / `inverse_label` as words the user reads (*cites*, *cited by*; not `cited_by`), `class_uri` for the forward URI, `source_types` / `target_types`
  instead of `attributes: source/target`, relation properties as `rel_*` slots. No separate `sen-research-relations` schema: institutions and affiliations live in `sen-people.yaml`, papers and citations in `sen-papers.yaml`.
- **Settings** are BMessage based and shown in the plugin's settings page (`PaperSettingsForm`), not INI files: `materialize_references = lazy|eager` becomes a Paperboy setting.
- **Relations are written by the server** (`sen::cmd::kRelationAdd`): it owns `SEN:REL:*`, `SEN:TO`, the inverse direction, Trash and Check & Repair. A plugin never writes a relation attribute itself.

## 3. New parts and how they fit

### 3.1 Work and instance (References / Publications / WorkExample)

- Fits the technical vs semantic type rule: PDFs keep `BEOS:TYPE`, their `META:TYPE` stays `document/scientific-paper`.
- **Name of the work entity:** the spec's `entity/x-vnd.sen-labs.entity.scientific-paper` has the same words as the document type, so users would see two "Scientific Paper" types.
  Proposal: **Reference** (`entity/x-vnd.sen-labs.entity.reference`, plural *References* = the spec's folder). The core relation is titled *Generic Reference* (label *references*), so the names stay apart; alternative: *Work*.
- **Publications/:** Library folders exist per *entity* type (`SenLibrary.h`); PDFs are no entities, and SEN does not move files that the user keeps elsewhere.
  Proposal: `Publications/` holds what SEN itself adds (a downloaded open-access PDF, *Add to Library* of a PDF); existing PDFs stay where they are and are linked to their work wherever they are.
- **WorkExample** (`relation/x-vnd.sen-labs.relation.example-of-work`, `schema:exampleOfWork`; labels e.g. *version of* / *versions*): stored at the instance and the work; `version_stage` from OpenAlex locations
  and arXiv (preprint, accepted manuscript, version of record).
- **Which file holds the relations:** citations go work to work (spec). Source Institution is stored at the PDF since Beta 9 and should move to the work: a migration step of the server (`sen --migrate`) or a re-enrich.
- **IDs:** the work and its instances share the DOI (`dc:identifier`); a lookup returns both and the caller picks by type (the work for relations, an instance for opening).
- **Shoji:** a two-column template for the work (fields; lists: authors, topics, same as, versions).

### 3.2 Storage of extracted citations (spec section 4)

The spec defines a citation-only container (`'SCIT'`, `item` list with `target_id` inside). SEN stores every relation type the same way:

```
SEN:REL:x-vnd.sen-labs.relation.citation   (B_MESSAGE_TYPE)
  <targetId> = { properties }        // resolved: SEN:TO has the target, the server wrote the inverse
```

A separate format would be invisible to the graph window, Akita's relation views, Trash handling and Check & Repair. Proposal: extend the generic format with **unresolved items** in the same attribute,
under one reserved field (e.g. `_pending`), each with its properties, a key (`doi:…`, `arxiv:…`, `openalex:W…`, else a hash of the citation) and `SEN:REL:Label`. Materialising moves an item to a
normal `<targetId>` entry, adds `SEN:TO` and writes the inverse. Generic, so other plugins can use it (the staged rule).

Field mapping: `label` → `SEN:REL:Label`; `doi`, `openalex_id`, `title`, `authors`, `year` → properties named like the attributes of the work (`dc:identifier`, `SEN:openAlexId`, `dc:title`, `dc:creator`, `dc:date`),
so materialising copies them 1:1; `extractor`, `extracted_at` → `prov:wasAttributedTo`, `prov:generatedAtTime` (provenance is already used); `source_id`, `version`, the `what` codes: not needed (the file is the source).

### 3.3 Where a citation occurs (`page`, `fragment`, `ref_index`)

These locate the citation in the **citing** paper. SEN's Web Annotation selectors locate in the **target** (docref). So:
- store the in-text position as a selector of the citing document under its own property (`oa:FragmentSelector` `page=N`, plus `oa:TextQuoteSelector` of the citing sentence when known), and the marker (`[12]`, `Garfield2003`) next to it;
  a work cited in several places gets several property sets (supported: they get a relation id);
- spec section 6 passes `page`/`fragment` to the **cited** work's viewer: that would open the cited work at the page where the citing paper cites it. Opening a citation opens the cited work (its preferred instance) from the start;
  *Show where it is cited* opens the citing paper at the position (Toji already takes page targets).
- Only PDF parsing gives positions; OpenAlex gives none.

### 3.4 CiTO (adopted)

- Citation: `class_uri: cito:cites`, inverse `cito:isCitedBy`; labels *cites* / *cited by* (as now).
- The intent is CiTO's citation characterization, stored as `SEN:REL:Kind` (as Dependency kinds) with CiTO terms as stored values (`cito:supports`) and words as shown values (*supports*), through the enum mapping of
  Beta 9 (`ShownText`/`StoredText`); a popup with the common terms (cites, citesAsEvidence, citesForInformation, obtainsBackgroundFrom, usesMethodIn, usesDataFrom, usesConclusionsFrom, supports, extends, updates,
  agreesWith, disagreesWith, critiques, discusses, reviews, citesAsDataSource), custom values allowed; default `cito:cites`.
- A materialised relation file is a `cito:Citation`: `SEN:REL:ID` / `SEN:REL:TO` are `cito:hasCitingEntity` / `cito:hasCitedEntity`.
- Nothing extracts intents yet. Option: Semantic Scholar (Paperboy already asks it) gives per citation `intents` (background, methodology, result) and `isInfluential`; they map to
  `cito:obtainsBackgroundFrom`, `cito:usesMethodIn`, `cito:usesConclusionsFrom`.

### 3.5 Lookup keys and indices

- Local first, on all volumes (not only `References/`): DOI (`dc:identifier`, indexed), then arXiv id, then OpenAlex id. OpenAlex `referenced_works` gives only W ids, so a local match needs that index too.
- New indexed attributes: `SEN:arxivId`, `SEN:openAlexId` (the spec does not mention arXiv). Only the first predicate of a query needs an index; each key is its own query.

### 3.6 Navigation

- The first *Open related › Citations* of an unextracted paper must reach Paperboy: Paperboy becomes the app (navigate) of the Citation relation; opening targets stays generic.
- Opening a work: its preferred instance (version of record, else accepted, else preprint) with its application; Shoji when there is none (exists: Akita opens entities by `META:TYPE`).

### 3.7 Sources of citations in Beta 10

PDF parsing and OpenAlex `referenced_works`, merged: OpenAlex gives IDs, the PDF gives positions and markers and works offline and for papers OpenAlex does not know.

## 4. Out of scope

- The xattr/Linux line (Hokku): not for 1.0.

## 5. Size

The work/instance split makes this the largest Beta 10 item: ontology (work entity, WorkExample, CiTO kinds, two indices), server (unresolved items, materialise, a migration), Paperboy (reference parser, OpenAlex merge,
work entities, materialise, enrich of works), Shoji (template), Akita (open the preferred instance).
