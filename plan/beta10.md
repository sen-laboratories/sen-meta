# Beta 10 plan

Beta 10 is the last beta before SEN 1.0. Scope (2026-12-02/04): GTS import/export, the music ontology (refactor or remove: release blocker), the Deskbar plugin menu by feature,
Fotoshi photos for places, account lookup in Shoji, and the citation graph of papers (promised in the Beta 9 release notes). This file plans the citation graph first.

## 1. References and citations (decided 2026-12-04)

Spec: `specs/research-library-spec.md`; review and decisions: `reviews/research-library-spec-review.md`. The rule for all plugins: resolve in stages (IDs, then flat
open data, entities only on demand), local before remote.

### Model (sen-oni, `sen-papers.yaml`)

- **Reference** (`entity/x-vnd.sen-labs.entity.reference`, `fabio:Work`, plural *References*): the work. One Reference can have several publications (PDF, EPUB, an online version).
  Slots: title, creator, date, identifier (DOI), arXiv id, OpenAlex id, venue, citation count, open access status, subject, abstract, publisher, language, kind, url, content url,
  bibliographic citation (`dcterms:bibliographicCitation`). Icon: the scientific paper icon until there is one of its own.
- **Publication** (`relation/x-vnd.sen-labs.relation.example-of-work`, `schema:exampleOfWork`): stored at the file, both directions; *publication of* (from the PDF) / *published as*
  (from the Reference); property version stage (preprint, accepted manuscript, version of record, erratum).
- PDFs keep `BEOS:TYPE` and `META:TYPE document/scientific-paper` and their attributes; they are not moved. Their relations to the work (citations, Source Institution) move to the Reference.
- **Citation** (`relation/x-vnd.sen-labs.relation.citation`): CiTO (`cito:cites` / `cito:isCitedBy`), Reference to Reference (the broad source and target types stay). Properties:
  the intents (`SEN:REL:Intent`, a list of CiTO terms, stored `cito:usesMethodIn`, shown *uses method in*), influential (Semantic Scholar), the year, the marker (`[12]`), and the
  **coordinates in the cited work** that the citation gives (pinpoint page, page range, section: the core slots `schema:pageStart`, `schema:pageEnd`, `SEN:REL:section`), which navigation uses.
- New indexed attributes: `SEN:arxivId`, `SEN:openAlexId` (DOI is `dc:identifier`, indexed).
- Source Institution: also from a Reference.
- A relation type flag for lazily stored relations (schema annotation `lazy: true`, `SEN:lazy` in the relation config, `sen::conf::kLazy`).

### Server (sen-core, generic)

- A relation attribute keeps **pending items** (not yet files) next to its resolved targets: properties, key (`doi:`, `arxiv:`, `openalex:`, else a hash of the citation) and label; compact, only
  expanded when instances are materialised.
- Plugins hand items to the server (a plugin never writes `SEN:REL:*`).
- `resolve: lazy`: the first *Open related* of a file without a stored set asks the relation's app, the server stores the answer; later opens read the set.
- Menus list resolved and pending items by label; a relation folder materialises the pending ones first (`MaterialiseItems`), then they are ordinary targets with `SEN:TO` and the inverse.
- Migration step: Source Institution relations of PDFs go to their Reference (via an enrich of the PDF): Paperboy does it with `kRelationAdd` + `kRelationRemove`, no new server command.

**State (2026-12-04): step 2 built and tested, not committed.** sento `SenMessages.h`: `cmd::kRelationsStoreItems` ('SRst'), `key::kPending` (`SEN:REL:pending`, bool on the sets of a pending item: a normal field named by the item key; the resolver leaves them out unless `key::kResolvePending`), `key::kPendingItems` (reply list),
`key::kResolvedAt` (`SEN:REL:resolvedAt`, B_TIME_TYPE), `key::kMaterialisePending`; the display text of a pending item is `sensei::key::kName`, its key `sen::key::kItemId`. sen-core: `LazyRelations.cpp`
(StoreItems, ResolveLazily, MaterialisePending), `RelationSets` pending helpers (IsEmpty keeps pending + marker), `AskNavigator` / `AskPluginToMaterialise` split out of the dynamic and materialise
paths, lazy routing to the plugin channel, GetAllRelations offers a lazy type before it is resolved only if a plugin names the type. `tests/vm/lazy-relations.sh`: 7 tests OK; dynamic-relations (13)
and relations (34) still OK. Akita: pending items in the menu (icon of `materialiseAs`, opens via `OpenItemAsEntity`), folders always ask with `kMaterialisePending` (the menu answer is not reused when
it has pending items); built in the VM (`/Develop/SEN/senryu`, originals in `/Develop/scratch/senryu-before`), not installed, no GUI test yet (needs Paperboy as the Citation app, step 4).
Renaming a relation type (`Migrations.cpp` Merge) carries the pending items (normal fields) and the marker along. GraphData skips pending sets; RemoveAllRelations/RemoveStaleSets use `TargetIds()`.

**State (2026-12-06): step 4 built and tested in the VM, committed up to the lazy resolve (sensei, sen-oni papers 40, sen-core test); the rest is uncommitted.** Paperboy: lazy Citation resolve and materialise (e2e with the real server), local resolution by DOI/arXiv id, intents and influential from Semantic Scholar (`core/PaperIntents`, matched by DOI/arXiv/title, setting `intents`), the title page as `Media:Thumbnail` (setting `thumbnail`, `--thumbnail`), the Reference of an enriched paper (`PaperWork`: found by DOI/arXiv/OpenAlex id or made in the Library, Publication relation with version stage for preprints, thumbnail shared, Source Institution related to the Reference and taken away from the file, authors related to both; setting `reference`), citations of a Reference read from its publication (found by a query, the server is not asked while it waits), enrich of a Reference (DOI, arXiv id, else Crossref `query.bibliographic` with title/year/first-author checks; nothing guessed). Untested: the removal of an old Source Institution at the file (migration), Akita GUI. Authors (decided 2026-12-06): related to the work first and to each publication too (direct PDF to people step; no transitive relations yet; books ontology 35 lets Authorship target a Reference). Open: `dc:creator` of a Reference stays family names unless overwrite, weak Crossref matches could be stored with Confidence.

### Paperboy (local first)

1. **Reference list and in-text citations from the PDF** (MuPDF): the entries of the reference list (numbered, author-year: DOI, arXiv id, authors, year, title, marker, raw citation), and the
   in-text citations matched to them by marker or author and year, with their pinpoints: "as mentioned in {Subramahmian, p46ff}" in work A gives a Citation from A to B with page 46
   (`ff`: no end page); `pp. 45-67`, `§3`, `Chapter 2` the same way. Each place that cites B is its own property set. Journal page numbers become PDF pages through the PDF's page labels,
   else the article's first page.
2. **Resolve locally**: a query on DOI, arXiv id, OpenAlex id (all volumes, not the Trash); the label from the parsed citation. No network.
3. **Store** the citations through the server (at enrich, and on the first *Open related › Citations*).
4. **OpenAlex** `referenced_works` only when the PDF gives no usable list (scanned, no reference section) and when References are enriched.
5. **Semantic Scholar** intents and *influential* at enrich (`/paper/{id}/references`), merged into the stored items by DOI: background, methodology, result become
   `cito:obtainsBackgroundFrom`, `cito:usesMethodIn`, `cito:usesConclusionsFrom`.
6. **References**: enriching a PDF finds or makes its Reference (by DOI, arXiv id, OpenAlex id), links them (Publication, version stage), moves the paper's relations to the Reference.
   Materialise makes References from pending items; enrich of a Reference: DOI lookup, else a bibliographic search (Crossref `query.bibliographic`), then the paper logic.
7. **Thumbnail**: the title page of the PDF as its `Media:Thumbnail`; the Reference shows the one of its preferred publication.

### Shoji, Akita

- A two-column Reference template (fields; lists: authors, topics, publications); the picture area shows the thumbnail.
- Opening a citation opens the cited Reference's preferred publication (version of record, accepted, preprint) at the coordinates of the citation; Shoji when there is no publication.

### Order

1. Ontology (sen-oni) and the lazy flag in the generator.
2. Server: pending items, lazy resolve, materialise, inverse, migration; tests in `sen-core/tests/vm/`.
3. Paperboy core: reference-list and pinpoint parser, tests on the Mac with fixtures of several citation styles.
4. Paperboy: local resolution, storing, navigate, References and Publication links, Semantic Scholar intents, OpenAlex fallback, enrich of References, thumbnail.
5. Shoji template; opening citations at their coordinates.
6. End-to-end test in the VM with free arXiv papers that cite each other; documentation.


**State (2026-12-06, later): step 5 built and tried in the VM, uncommitted.** Shoji: `ReferenceView` (`entity/x-vnd.sen-labs.entity.reference`, FormColumns: fields left; authors, topics, publications right; picture = thumbnail), the publications list is read-only and filled from the Publication relation (`ShojiPublications`, stage of the version as tip, double click opens the file). Paperboy: a double click on a citation (or its menu item) opens a Reference in its best publication (not a preprint before a preprint) at the cited page (`schema:pageStart` through the PDF page labels, else numbered from 1) via the document-reference-navigator, which tells Toji (`oa:hasTarget`) or BePDF; no publication means Shoji (`work::OpenCited`, `PageOfLabel`, `SenPaperboy --open [--page N]`). Tried: `--open --page 2` opened Toji at page 2 of the publication; the Reference form in Shoji shows picture, authors, topics and the publication. Not tried: the double click in Akita, a file with real page labels, a pinpoint in the Toji text-quote form. Shoji needs `bin/shoji -g` for the new template (package.sh does this). Test leftovers in the VM: Reference "Proving and Improving the Platonic..." in Library/Demo/References and `/Develop/test/open2/pub.pdf` (its publication).
**State (2026-12-06, evening): step 6 done in the VM, uncommitted.** E2E with the Transformer, BERT and GPT-3 (arXiv, free, `/Develop/test/citations/arxiv`): 4 tests, 0 failures. What the real papers showed and was fixed in Paperboy: ACL lists (given name first, names one to a line, a year at the end of a line, page ranges `1914–` / `1925.` read as years) went from 17 to 55 entries for BERT; the alpha style `[ADG+16]` (GPT-3, 143 entries) is split and its labels are found in the text (`ReferenceEntry::label`); an entry with no id is found by title, year (+-1) and first author among the local files (`FindLocalWorkByTitle`, setting `title_match`, Reference before file, ties give none; the tests that need pending items switch it off); a work named by arXiv id also matches the file whose DOI is the arXiv DOI (10.48550/arxiv.<id>) and the other way round, and a file found is replaced by its Reference. Open: in-text matching for labels with a pinpoint is minimal; `--open` was tried with a Reference with a publication, not yet through the Akita double click; the Reference "Proving and Improving the Platonic..." in Library/Demo/References lost its publication (test file removed).

**State (2026-12-06, night): topics and labels from papers.** `ClassificationMaker` (`PaperClasses.cpp`): the classification terms of a paper (OpenAlex `topics`, best 3; arXiv categories by name via `ArxivCategoryName`) become Topic entities, the keywords (OpenAlex `keywords`, else `concepts`) Label entities; a keyword that is a topic is only the topic. They are classification entities of the CURRENT context (user decision: a context is a namespace, same topic can differ per context; kClassificationFind/Add with SEN:context, name compared as letters, `/` becomes `-`); the paper file and its Reference get an Association relation to each. Setting `topics` (on), most = shared max entities. `dc:subject` = topics, then keywords (`SubjectTerms`). Core tests 620 checks; VM e2e: each arXiv paper and its Reference have 3 topics and 7-13 labels. The e2e removes the classification entities it made.

## 2. Deskbar plugin menu (step 7 of the beta 10 list, started 2026-12-06)

The Plugins menu of the SEN item in the Deskbar has a submenu per feature (Enrich, Extract, Identify, Navigate, Search, Other for none), each plugin by NAME only (`PluginMenuName` in `DeskbarView.cpp`: no "SEN"/"SENSEI" prefix, no parenthetical description, no version); a plugin with several features is in each. `stats::PluginInfo::featureList` is new. Test: `sen-core/tests/vm/MenuTest.cpp` (`menu.sh`, which did not link before: needed `SenIndices.cpp` and `Library.cpp`). Two older checks of MenuTest fail and are not from this change: the Context menu now starts with "New..." and the Library folder menu sends B_REFS_RECEIVED, which `IsServerCommand` does not list. Not yet seen in the real Deskbar (needs the package of sen_core installed). Uncommitted.
