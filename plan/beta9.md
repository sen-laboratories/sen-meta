# Beta 9: plan (drafted 2026-11-22, from the check before the release of beta 8)

What did not go into beta 8, and what is known about each item. Not a promise: the order is open.

## 1. Settings: no incomplete configuration is kept (`isDirty` + `required`)

**Problem.** A server that needs an API key (overpass.ch, NextGIS) can be switched on without one. It is skipped later, and the user finds out when a lookup fails. The settings window closes without a word
while a required value is still being typed.

**Design** (the pieces already there: the schema attributes in `sento/.../SenSettingsForm.h`, the update messages that a table sends to the controls that listen to it, `ShojiMessageView`):

- `required` on a field of the schema (bool, `form::kAttrRequired`), and the same as a part of an update message (`form::kUpdateRequired`), so that it can depend on the row: the key of a server is required while the
  server is on and `needs_key` is set. A field that is required and empty (or refused by the validation) is a *problem*.
- `isDirty` of the view (`ShojiMessageView::IsDirty()`): true while the user is *in the middle of something that cannot just be dropped*: a row was added, a field was changed and not accepted yet.
  Set by the controls (a change that is not complete), cleared when the value is applied or reverted.
- The window asks only when both hold: `QuitRequested()` of the message window asks the view for `BlockingProblems()` (the required fields that are empty or invalid, while the view is dirty); with none it closes as now;
  with some it shows one alert: *Keep editing* (default) / *Close anyway* (the incomplete row is dropped, nothing invalid is stored). Escape and the close box take the same way.
- The same check runs for the owner (`Apply()` in the plugin, `refused`) so that a program that writes the file cannot store an incomplete server either: fail fast, in one place.
- Test: a Shoji test with a message that has a required field (as `SettingsSessionTest` does for the spatial navigator).

Size: medium (the model flag in sento, the check in the message view and window, one use in the spatial navigator). Beta 8 has the `Get key...` button (a *link button*: an update part with `url`).

## 2. Paperboy: relations to what a paper points to

**What there is** (beta 8):
- **identify / enrich**: DOI, OpenAlex, Unpaywall, arXiv, Semantic Scholar, DBLP; writes the attributes of the paper; makes **people of the authors** (`PaperAuthors.cpp`: ORCID, Wikidata) as `entity/person` files. Since 2026-11-24 the institutions of the authors are **Institution entities** (`PaperInstitutions.cpp`: ROR id from OpenAlex and ORCID, the person gets an `Affiliation` with the ORCID dates, role and department); the paper-to-institution link (`InstitutionalProduction`) is still open.
- **extract is off** (`SEN:plugin:extract 0`): the citations are an *outgoing* relation, and the server asks extractors only for contained (self) relations and takes the first answer for a file type. `SenPaperboy --extract` works from the shell.
- **Ontology** (`sen-papers.yaml`): the type `document/scientific-paper` and one relation, `Citation` (generic reference, `cites` / `cited by`, navigator: reference-navigator, `source_types`/`target_types` documents, books, people). Nothing for subjects or organisations.
- **Authorship** (`sen-books.yaml`, `authorship-navigator`) is for books. Papers have the authors as a list attribute (`dc:creator`) and as the people made by enrich, no relation between them.

**What to do** (the workflow of the geospatial and temporal relations: *dynamic* relations that a navigator works out when a menu or a relation folder is opened, the targets are *entities* (`materialise_as`), the entities are made on demand and *Add to library* keeps them):

| Relation | Targets | Source in the plugin | Entity type |
|---|---|---|---|
| References (`cites`) | the works the paper cites | OpenAlex `referenced_works` (batch by id), local files told by DOI | `document/scientific-paper` (a stub with the DOI until the file is added) |
| Cited by | works that cite this one | OpenAlex `cited_by_api_url` (paged) | the same |
| Authors | the authors with their position | OpenAlex `authorships` (ORCID, affiliation) | `entity/person` (find or create by ORCID, as `PaperAuthors` does) |
| Affiliations | the institutions of the authors | OpenAlex `institutions` (ROR, country) | `entity/institution` (made by Paperboy for the authors, 2026-11-24; the dynamic relation from the paper is still to do) |
| Subjects | the topics and keywords | OpenAlex `topics` / `concepts` (Wikidata ids) | a classification type for topics (new, or `Topic` of the core ontology) |

Steps: (1) the relations in `sen-papers.yaml` (`Reference`, `CitedBy`, `Author`, `Affiliation`, `Subject`) with `materialise_as`, labels and inverse labels; (2) Paperboy gets the feature *navigate* and the `kResolve` / `kMaterialise`
commands (as the calendar extractor: one resolver per relation, results cached for the session; OpenAlex is polite-pool rate limited); (3) the server asks navigators for dynamic *outgoing* relations of a file (this is also what unblocks `extract`: the
citations are then no extraction at all); (4) the menu and the relation folder need nothing new (beta 8: an item that stands for an entity opens as that entity).

Open questions: stubs for cited works that are not on the computer (a file with only the DOI and title? or only an entry of the menu until it is added); how many cited works a menu shows (the first 50, a folder shows all).

## 3. Google Calendar and other calendar sources (a feature `sync`)

See `specs/google-calendar-import.md` and the review of 2026-11-20: a *transport* that keeps a calendar `.ics` file of the Library up to date and lets the calendar extractor do the rest.
Phase 1: the secret iCal address of Google (no OAuth, no verification of the app), conditional GET. Phase 2: the API with OAuth (`syncToken`, own RSVP, colours), converted to ICS. The server gets the
feature `sync` (manual, at start, periodic) with progress as a notification. Two bugs of the spec to remember: the end of an all-day event is exclusive, and the time zone of `dateTime` must be applied.

## 4. Smaller things that came up

- Localisation: Shoji is ready (`locales/en.catkeys`), the catalogs of Akita and Shoji need a first translation (German).
- `ReadFormRows` of the template view reads the cells of a grid; a grid keeps stale cells after a replacement. It is read once, before the first replacement: keep it that way, or replace it by the rows that the upgrade keeps.
- The inspector of Shoji (developer tool) is not translated.
- Akita: the pixel icon is gone; Robin and the oni are tiered (pixel under 19 px), Akita is one drawing.
