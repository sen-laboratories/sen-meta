# RC1 backlog

Open items for the release candidate of SEN 1.0.

## Access levels and private contexts

Moved to [RC2](rc2.md), to be done in one go.

## Harden import/export

From the review `reviews/rdf-import-hardening.md`. In its dry run, a JSON-LD file written outside SEN gave no entity and no relation on import, without a warning. The same data rewritten to SEN's vocabulary came in complete. The review finds the export clean; its findings are on the import side.

- [ ] Read tolerantly (`sento`): `http://schema.org/` as well as `https://`, `"@type": "@id"` in the context, relation nodes with any IRI, partial dates, `@set` and `@list`.
- [ ] Lose nothing silently (`sen-core`): keep every value of a list, name files after their title, warn in the Import window when nothing or only part of the data would be imported.
- [ ] Understand other vocabularies: types from `rdf:type`, plain triples as relations, nested addresses, coordinates and periodicals, attribute synonyms, foreign IRIs kept as `schema:sameAs`, enum values in any case.
