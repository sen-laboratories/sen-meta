# RC1 backlog

Open items for the release candidate of SEN 1.0.

## Access levels: enforce them everywhere

The levels are meant to block online lookups and, for private things, to hide them from suggestions and links. Beta 12 does neither. The descriptions of the levels (`AccessRight` in `sen-oni/schema/sen-core.yaml`, shown in the Set Access window) were reworded to what beta 12 does (ontology core 49, papers 58). The tool tip of **Restricted** in the export window was reworded for the same reason (`sen_core` 123).

| Aim | Level | Beta 12 |
| --- | --- | --- |
| Left out of exports unless asked for | restricted, private | done (`sen-core/src/exchange`) |
| Hidden from the flythrough | private | done (Flow) |
| Shown in the graph only when asked for | private | done (**Show > Private objects**) |
| Never looked up online | restricted, private | **not done**: no plugin and not Shoji checks the level |
| Hidden from suggestions and links | private | **not done**: not checked by Akita, Shoji or the server |

- [ ] No online lookups for restricted and private things. Preferably one check in a shared place (`sensei/common/BaseEnricher`, or the server before it starts a plugin), with a message that says why nothing was looked up.
  To cover: enrichment (Paperboy, BERT, Akari, Spaces, Robin Hunt, SEN Campus), lookups behind **Open related** (citations, Hashi), the spatial navigator, the map tiles in Shoji (`PlaceMapView`).
- [ ] Leave private things out of suggestions and links (pickers in Shoji, **Open related**), or narrow the description.
- [ ] Then restore the fuller descriptions of the levels in the schema, and update "Current Limitations" under Access Levels in the user guide.

To decide:

- Do things made from a restricted or private file (authors, references, topics) take over its level?
- What may be looked up for a public thing that is related to a restricted one?
- Does the level of a Context pass on to its members? (Today a level is never passed on.)

## Private contexts

- [ ] A **Private** setting for contexts, integrated with the access levels: while the active context is private, the restrictions above are enforced, on the UI level only.

## Harden import/export

From the review `reviews/rdf-import-hardening.md`. In its dry run, a JSON-LD file written outside SEN gave no entity and no relation on import, without a warning. The same data rewritten to SEN's vocabulary came in complete. The review finds the export clean; its findings are on the import side.

- [ ] Read tolerantly (`sento`): `http://schema.org/` as well as `https://`, `"@type": "@id"` in the context, relation nodes with any IRI, partial dates, `@set` and `@list`.
- [ ] Lose nothing silently (`sen-core`): keep every value of a list, name files after their title, warn in the Import window when nothing or only part of the data would be imported.
- [ ] Understand other vocabularies: types from `rdf:type`, plain triples as relations, nested addresses, coordinates and periodicals, attribute synonyms, foreign IRIs kept as `schema:sameAs`, enum values in any case.
