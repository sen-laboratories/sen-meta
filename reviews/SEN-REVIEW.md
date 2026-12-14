# SEN finishing review: drift report and proposal

Status 2026-10-07. Nothing in any repo has been changed yet. Decisions marked **(?)** need your yes/no.

## 1. Scope and workflow (as agreed)

- Core: `sen-core`, `sento`, `sen-oni`, `sensei`, `akita` (+ minimal `senryu` changes), `shoji` (kept aligned, handled separately).
  `senpai`, `sen-book`, `kiri`, `toji` (reference for the Web Annotation / TSID code), `haiku-agent-skills` (reference).
- `origami` out of scope. `sen-ori` (the semantic editor) is aligned but not refactored.
- Work on `main`, commit locally, push only on request. Haiku builds in the VM, sources synced from the Mac.
- C++20, `#pragma once`, Doxygen (Javadoc style: `/** ... @param ... @return ... */`), SPDX + copyright header
  `Copyright (C) 2024-2026 SEN Labs e.U.`, `SPDX-License-Identifier: MIT`. No backward compatibility until 1.0.

## 2. Findings (drift and defects)

### 2.1 Three vocabularies mixed in one file
`sento/src/cpp/include/Sen.h` holds file-system attribute names, message keys, message `what` codes and MIME types side by side with
inconsistent prefixes and case (`SEN_RELATION_NAME`, `SEN_RELATION_TYPE`, `SEN_RELATION_LABEL` all as `SEN:relationX` camelCase message keys,
`SEN:REL:Label`, `SEN:ID`, `SEN:TO:REF`, plus unprefixed `"context"`, `"type"`, `"name"`, `"refs"`, `"filter"`, `"count"`, `"withProps"`).
`Sensei.h` adds a fourth style (`_item`, `_label`, `_to`, `_itemId`, lowercase `SEN:input_types`, `SEN:type_mapping`).

### 2.2 Concrete mismatches between components

| # | Where | Problem |
|---|---|---|
| 1 | `TextNavigator/App.h` vs `sen-oni .../relation.textref.rdef` | code reads `SEN:textref:selection_*`, ontology defines `SEN:REL:textref:selection_*` |
| 2 | `markdown-extractor/Resources.rdef` | emits `SEN:REL:textref:offset`, not defined in the ontology (it has `selection_offset`) |
| 3 | `SourceInclude.rdef` vs `sourcecode-extractor/Resources.rdef` | ontology `SEN:REL:path`, plugin emits `SEN:REL:SourceInclude:search_path` and `...:global` |
| 4 | `books/Resources.rdef` | `SEN:Book:isbn`; ontology `Book:ISBN`; standard is `schema:isbn` (mapping is commented out) |
| 5 | `Book.rdef`, `BookQuote`, `Movie*`, `music` | ad-hoc `Book:*`, `BookQuote:*`, `Movie:Ref:*`, `Media:Title`: invented per type, against the "one set for all formats" rule |
| 6 | `Sen.h` `SEN_TYPE` | value `SEN:TYPE` with FIXME; ontologies and server use `META:TYPE`; plugin rdefs use `SEN:TYPE` |
| 7 | `Sen.h` | `SEN_RELATION_LABEL_ATTR` and `SEN_INVERSE_RELATION_LABEL` are the same string; `SEN_RELATIONS_GET_NEW_TARGET`, `SEN_RELATION_ITEM_ID`... defined, partly unused; stale comments ("SEN:action" etc.) |
| 8 | `Sensei.h` vs oni | `SENSEI_PLUGIN_FEATURE_ATTR "SEN:plugin"` vs the real flags `SEN:plugin:extract|enrich|identify|navigate`; the code in sen-core spells these as raw strings |
| 9 | `sen-core`, `sen-oni` | raw `"META:TYPE"` (34x), `"SEN:REL:CONFIG"`, `"SEN:plugin:*"`, `"SEN:inverse"` literals instead of constants |
| 10 | `core/relation.rdef` and others | relation config key `SEN:relation` (+ `SEN:bidir`, `SEN:inverse`) has no constant; `SEN_RELATION_DEFINITION 'SCrd'` is only used inside rdefs |
| 11 | `sen-oni/ontologies/core/entity.rdef` | `SEN:TO` and `SEN:Entity:Fictional` defined as attributes of every entity; `SEN:ID`/`SEN:TO` do not follow the `SEN:REL:*` scheme used for relation files |
| 12 | `oni.sh` | ontology attributes `SEN:onto:*` hard-coded in the script; lowercase `onto` vs the uppercase rule |
| 13 | `IceDustGenerator` | 14-char IDs (`SEN_ID_LEN 15`), IceDust epoch, machine id hashed from two fixed strings (identical on every machine), and the constructor masks its parameter not the member (no effect). Toji's `WebAnnotation::NewId` is the target (13-char Crockford TSID, epoch 2026-01-01, host hash, monotonic) |
| 14 | `Relations.md`, README | docs describe a `formula` mechanism ("similar images") that is not implemented; README refers to `sen-tracker` (archived) and `dist/semantic_server` (`History.md`) |
| 15 | `akita` | repo is scripts + dangling symlinks into `senryu`; `Tracker.h` declares `ConvertSelfRelationsToCommon` with no implementation |
| 16 | `sento` | no tests, no API docs; `LOG`/`ERROR` macros in a public header (collide with app code) |

### 2.3 Housekeeping
- `sen-core` has no LICENSE file. Files without a license header: almost all `sen-oni` rdefs/`oni.sh`, all of `senpai`, `IceDust*`, `sen_server.rdef`,
  sensei rdefs/`build.sh`/clang checker, `sen-ori` test files, `sento/install.sh`. Existing headers say "All Rights Reserved. ... MIT" (contradictory) and name no company.
- Header guards: only `#pragma once` is used in sento/sen-core; to be checked in sensei/senpai/shoji/akita/senryu SEN files.
- No tests anywhere in the SEN repos (only Akita's unbuilt Tracker harness).
- No CI in any SEN repo yet (to be modelled on Toji's workflow).

### 2.4 Direction of relations
- Stored as outbound: `SEN:TO*` attributes on the source file. Inbound is found by `ResolveInverseRelations` (query on `SEN:TO` for the source's `SEN:ID`), plus `SEN:bidir`/`SEN:inverse` which write a second, opposite relation file.
- Self relations (`SEN:self`, dynamic via plugins): sourcecode-extractor (includes) and markdown-extractor (outline). PDF has only a navigator, no extractor for outgoing links (links in a PDF, outline items = inbound "inside" structure).
- Gaps: no first-class "direction" in the relation config (inbound/outbound/both is implicit in `bidir`/`self`), `GetRelations*` replies do not say which end the requested file is, and the Tracker menu cannot group "outgoing / incoming".

## 3. Proposal

### 3.1 Naming scheme (once and for all)
Three layers, one rule each.

1. **File-system attribute names**: `<prefix>:<name>`.
   - Established property first with its common prefix: `dc:`, `dcterms:`, `schema:`, `foaf:`, `oa:` (Web Annotation), `be:` for what Haiku already defines (`be:line`).
   - Otherwise `SEN:` + lowerCamelCase for plain data (`SEN:annotations`, `SEN:readingProgression`), except identity attributes that already exist: `SEN:ID`, `SEN:TO`.
   - Relation files: `SEN:REL:<name>` for the common fields (`SEN:REL:ID`, `SEN:REL:TO`, `SEN:REL:Label` become `SEN:REL:label` ...), and per-type properties as `<standard property>` where one exists, else `SEN:REL:<type>:<prop>`.
   - Application state: one message attribute per app, `<app>:viewState`.
2. **Message field names** (BMessage keys, `what` codes keep Haiku's `'XXxx'` style): `SEN:camelCase` for all SEN protocol keys; Haiku conventions kept (`refs`, `be:*`); Web Annotation structures use the compact IRIs (`oa:hasTarget`, ...). No unprefixed `"type"`, `"name"`, `"context"`, and no `_item`-style keys; `_self`/`_path` stay as placeholder *values*.
3. **Constants**: `SEN_<AREA>_<NAME>` with the area telling the layer: `SEN_ATTR_*` (file attribute), `SEN_KEY_*` (message key), `SEN_CMD_*` (`what` code), `SEN_MIME_*`, `SEN_CONF_*` (relation/plugin config keys); `SENSEI_*` the same for plugins. A constant exists for every string used by more than one component; no raw literals of them in code. Split `Sen.h` into `Sen.h` (umbrella) + `SenAttributes.h`, `SenMessages.h`, `SenTypes.h`, `Sensei.h`. Values are `inline constexpr` (C++20) or `#define` **(?)**.

### 3.2 Relation targets as Web Annotation
Every document link is a Web Annotation target (selector message, as in Toji `WebAnnotation`), stored in one message attribute `SEN:REL:target`. Individual attributes are kept only where useful for sort/search, named by the established vocabulary:

| relation | flat attributes | selector |
|---|---|---|
| docref | `schema:pageStart` (int32), `schema:pageEnd`; `section`/`heading`/`anchor` as one `SEN:REL:fragment` string | `oa:FragmentSelector` `page=N`, EPUB CFI |
| textref | `oa:start`, `oa:end` (int32 offsets), `be:line` | `oa:TextPositionSelector`, `oa:TextQuoteSelector` |
| SourceInclude | `SEN:REL:global` (bool as int32), search path moved into the config, not per item | none |
| movie/music | `schema:startOffset` / `schema:endOffset` (seconds) | media fragment `t=` |

**(?)** Does this fit, or do you want `SEN:REL:*` for the flat copies?

### 3.3 IDs
Move `IceDustGenerator` out; put Toji's TSID implementation into a shared MIT header-only `sento` utility (`SenId.h`: `NewId`, `IdentifierIri`, `IdentifierKey`, `urn:sen:`). Toji's `WebAnnotation.cpp` should then include it as well.
`SEN_ID_LEN` becomes 14. Existing test data must be recreated.

### 3.4 Relation direction
Add `SEN:direction` to the relation config of a type (`outbound`, `inbound`, `both`) with a derived inverse label, and an explicit `SEN:direction` in every `GetRelations*` reply item so Akita can group into "Outgoing / Incoming". PDF: add an outgoing-links extractor (link annotations, outline) in a second step.

### 3.5 Single source of truth: LinkML
Feasible now as an additive step: `sen-oni/schema/*.linkml.yaml` describes entities, relation types and their slots (name, range, URI = the standard property, attribute name, public name, index yes/no); a Python generator (runs on the Mac and in CI) writes `.rdef` files, the `Sen.h` constants, the `create-sen-indices.sh` list and the docs. The generator replaces the hand-written rdefs, so the naming decisions above go into the schema first. Suggest doing it right after the naming is signed off, before the big rename, so that the rename happens only once. **(?)**

### 3.6 Tests and CI
- Pure logic, run on Linux/macOS in GitHub Actions (CMake or plain `g++`, a tiny test runner): TSID, config/ontology parsers, `MappingUtil`, LinkML generator, "constants vs ontology" consistency check.
- Haiku runtime in the CI Haiku VM (as Toji's release flow) and locally in the VM: server start, `hey` command tests, attribute/query round trips, plugin round trips, using `create-sen-indices.sh`. Shell test scripts modelled on `toji/tests/vm`, C++ tests where messages are sent.

### 3.7 Order of work
1. This report, decisions below. 2. LinkML schema + generator + constants cleanup + TSID + rename across repos (one coordinated change). 3. Relation direction. 4. Headers, LICENSE, Doxygen, `#pragma once`, tests, CI. Akita/senryu follow after the API is stable (only constants and menu grouping); shoji adjusted to the new attribute names.

## 4. Questions

1. Constants as `inline constexpr` or `#define` (3.1)?
2. Is the relation-target model in 3.2 right, especially `schema:pageStart` and `oa:start/oa:end` as flat attributes?
3. LinkML first (3.5) or rename by hand first and LinkML later?
4. Is there existing test data in the VM (relations, `SEN:ID`s) that I must keep, or may I wipe attributes on the VM test volume?
5. sento: keep `LOG`/`ERROR` macros? I'd remove them from the public header.
6. May I install the generator toolchain (Python `linkml`, in a venv) on the Mac?

---

## 5. Decisions (2026-10-07, after review)

- `META:TYPE` = semantic type (set by identify plugins); `SEN_TYPE`/`SEN:TYPE` goes away.
- `SEN:ID`, `SEN:TO` stay as they are (identity, indexed, short). New `SEN:META` (indexed) for meta relations (classification and context together), `SEN:TO` for normal ones only.
- `SENSEI_PLUGIN_FEATURE_ATTR` stays as the prefix of the feature flags; `SEN_RELATION_DEFINITION 'SCrd'` stays.
- Relation storage unchanged: `SEN:REL:<type>` message attribute, targetId -> 1..N property messages. Properties stay nested; cross references carry a W3C Web Annotation as value, translated to attributes for materialized files.
- Constants: hand-written in `sento`, split into several headers, `inline constexpr` in namespaces with `k` prefix. LinkML generates rdefs, index script, docs and per-ontology property key headers (not the core constants); `oni.sh` is replaced.
- Logging: spdlog (HaikuPorts 1.15.0). LOG/ERROR macros removed.
- No backward compatibility; test attributes on the VM may be wiped. senryu's SEN parts are ours; Akita is untouched until Tracker is rebuilt.
- Menu label "Open self..." becomes "Open contained...".

## 6. Work packages (in order)

1. LinkML schema + generator (rdef, indices, docs, ontology headers); sento split into constant headers; TSID in sento; spdlog; rename across repos.
2. `SEN:META`: separate meta relations from normal ones; finish context.
3. Web Annotation as relation property value for docref/textref; PDF navigator/extractor read the message command correctly (outgoing vs contained).
4. License headers, LICENSE for sen-core, Doxygen, `#pragma once`, tests, CI.
5. Tracker materialization (last): implement `RemoveRelation`/`RemoveAllRelations` (stubs, one with a precedence bug), add `SEN_RELATION_UPDATE`, node monitoring of relation folders: delete removes the relation, attribute edit updates its properties.

The developer guide is at `sento/docs/developer-guide.md`.

## 7. Core gaps found in the insider review (to fix before the last work package)

1. **Relation identity.** A single relation instance (one property set of a type to a target) has no id; the only identity is `HasSameData`. The inverse side is written with the *config* as properties (`todo: separate config from properties`) and is not linked to its forward relation. Update, delete and move cannot address a relation reliably. Fix: a relation id (TSID) in each property message, shared by forward and inverse, and an attribute of the materialized file.
2. **`SEN:TO` / `SEN:META` index truncation (verified in the VM).** BFS indexes only the first ~255 bytes of a string; with 13 char ids that is about 17 targets. Test: an id at offset 75 is found by `SEN:TO == '*id*'`, ids at offsets 375 and 585 are not. Inbound lookups (`ResolveInverseRelations`, reverse resolution of classification) silently miss targets. Fix: chunked attributes of at most 16 ids, queried together.
3. **Copies duplicate `SEN:ID`.** Tracker copies attributes, so a copy carries the original's id and `QueryForUniqueSenId` takes the first hit. Needs a rule for copy (new id, and what happens to its relations).
4. **Single-threaded server.** `SenServer` calls `RelationHandler::MessageReceived` inline; a plugin call waits (poll loop without an overall timeout) while the plugin team lives, so a slow plugin blocks every client and Tracker menus freeze. Needs a worker per request or per plugin call, a timeout, and a lock per source file once concurrent.
5. **Indices are manual per volume.** Without them queries return nothing, silently. The server should ensure them at start and on mount, and report in status/check.
6. **Dangling targets.** Nothing removes or flags relations whose target is gone (`RemoveAllRelations` is a stub and nobody calls it). Plan: resolve failures show up as missing-target relation files in the view, deletable like any other; `SEN_CORE_CHECK` repairs.
7. **Not atomic.** `AddRelation` writes the forward relation, `SEN:TO` and the inverse as separate writes with early returns; a failure leaves half a relation. Make the order idempotent and repairable.
8. **Reply contract.** Server replies mix `resultCode`/`result` (string) with `status` (string)/`result` (int32); define one reply shape (`SEN:status` status_t, `SEN:message`) and an API version in the info reply.
9. **Extractors and relation scope.** `GetSelfRelations` lists *all* types of a plugin's type mapping as contained relations; normal (outgoing) relations from extractors are not implemented ("support dynamic relations via plugins for all relation types"). The request flag `SEN:self` selects the scope; the type mapping needs the scope per type.
10. **Nested (n-ary) relations** need a written spec (identity, cascade on delete, membership in `SEN:TO`) in the schema.
11. **Temporary folder** by id instead of inode (see guide, section 5).

## 8. Answers and decisions on the gaps (2026-10-07)

1. Relation id only where several property sets of one type exist between the same two files (source/target are known from `SEN:REL:ID`/`SEN:REL:TO`).
2. Chunked `SEN:TO`/`SEN:META` (16 ids each). The same strategy will be needed for macOS.
3. Copies are handled by the `B_ENTRY_CREATED` watch in `SenServer` (already there). Improve: all volumes, only identity/relation attributes removed, check all hits, verify attribute-copy timing in the VM. Symlinks are resolved to their target.
4. Server must not block: worker threads and timeouts.
5. Indices: created by the HPKG post-install script (and checked by the server).
6. Dangling relation = relation file with the broken-link icon.
7. Transactional relation writes.
8. Reply: `status` (SEN code, HTTP-like), `detail` (text), `apiVersion`.
9. `GetSelfRelations` filters by `SEN:self` in the relation config.
10. Nested relations are not in `SEN:TO`; resolved dynamically with a depth limit.
Diagrams: Mermaid in the guide (GitHub renders it); an SVG pipeline can follow with the docs generation.

## 9. Deferred optimizations (not for 1.0 unless cheap)

- The whole relation config is passed along for every target of a relation in replies and requests. Send the config once per relation type (`SEN:relationConfigMap`) and only the properties per target.
- Menu building resolves each target id with a separate query (`SEN:ID == id`); batch or cache.
- Plugin results are transformed in several passes (`TransformPluginResult`); the item tree format itself stays (it keeps the order of bookmarks).
- The plugins and the Tracker parse their command line by hand (`ArgvReceived`, `--self`); use a proper C++ argument parser.

## 10. Status 2026-10-07 (evening)

Done and committed locally (not pushed): constants split and renamed, TSID, spdlog, LinkML schemas and generator, ontologies installed from generated files,
multi-volume queries/watch/indices, robust parameter parsing, VM end-to-end test (`sen-core/tests/vm/run.sh`, 11/11), CI workflows (never run on GitHub).

Decided with the user:
- Plugin feature flags are **int32** (BFS cannot index 16 bit); they are not indexed, a query needs only one indexed attribute: `META:TYPE` first, then `SEN:plugin:<feature>==1`.
- The Tracker keeps Haiku's own logging (`TrackerSenLog.h`); everything else logs with spdlog.
- `sen-oni/ontologies/test/mime` is an old ELF build of the MIME installer (the real one is built to `bin/mime`): kept for now, to be removed or documented.
- The MIME types must be installed with `sen-oni/bin/mime` because the MIME API cannot store custom attributes (`SEN:REL:CONFIG`, `SEN:ICON:FOLDER`).

Next: upgrade the sparse `senryu` checkout to a full one, rebase the local Tracker commits onto the current upstream state, and verify the Tracker changes (needs a Haiku source tree
in the VM to build); then the reply envelope, `SEN:META` + chunked `SEN:TO`, relation id and the remove/update commands; licence headers, LICENSE for sen-core, Doxygen (WP4).

## 11. Next (added 2026-10-08)

1. **Documentation, packaging, SENryu distro**: About dialog, boot splash, logo (assets from the user), HPKG packages, a first pre-release.
2. **Ontologies closer to schema.org**: entity types and property names (Book, ...), in the LinkML schemas of `sen-oni` (`schema/*.yaml`, run `./generate.sh`); the consistency tests will show what the plugins have to follow.
3. **bert (book enrichment)**: when OpenLibrary returns more than one result it takes the first; let the user choose, or rank the results.
4. **New plugin: metadata of scientific papers** with the free Unpaywall API (DOI lookup; identify/enrich). The user has specs.
5. Smaller: restore from the Trash into a relation folder, broken-link icon for dangling relations, outgoing relations from extractors (PDF), `GetSelfRelations` lists all types of a plugin, a proper C++ argument parser.
