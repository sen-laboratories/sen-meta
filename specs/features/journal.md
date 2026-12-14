# SEN journalling

Using a **`NotesEnrichment`** plugin specified below, building directly on a `schema:Note` model, Shoji textfield bootstrap, `CONFIG` settings replicants, and Obsidian-compatible template variables.

### 1. Ontology & Attribute Model (`sen-journal`)

Journal entries are plain Markdown files (`text/markdown`) typed semantically as `JournalEntry` (`schema:Note`), decoupling the **journal day** (`journal_date`) from when the file was created on disk (`crtime` / `dcterms:created`).

## LinkML Schema

```yaml
id: https://sen-labs.org/schemas/journal
name: sen-journal
title: SEN Journal Entry Ontology
imports:
  - linkml:types
prefixes:
  schema: http://schema.org/
  dcterms: http://purl.org/dc/terms/
  prov: http://www.w3.org/ns/prov#
  sen: https://sen-labs.org/ontology/

enums:
  JournalEntryKind:
    permissible_values:
      log:
      reflection:
      plan:

classes:
  JournalEntry:
    is_a: Entity
    class_uri: schema:Note
    description: "A date-anchored Markdown note for past reflection, present logging, or future planning."
    attributes:
      title:
        slot_uri: dcterms:title
        range: string
      journal_date:
        slot_uri: dcterms:date
        range: date
        required: true
        description: "Target calendar date (past, present, or future); stored as B_TIME_TYPE epoch."
      journal_day:
        range: string
        description: "Canonical YYYY-MM-DD date string for deterministic day grouping and filenames."
      entry_kind:
        range: JournalEntryKind
        description: "Framing mode (log, reflection, plan) for retrospective vs. planning entries."
      template_used:
        slot_uri: prov:used
        range: string
        description: "Identifier or path of the Markdown template used to scaffold the entry."
      keywords:
        slot_uri: schema:keywords
        range: string
        description: "Comma-separated tags edited in Shoji/frontmatter and expanded to classification relations on save."
      in_context:
        range: Context
        multivalued: true
        description: "Active SEN Context(s) linked to the note."
```

#### Attribute & Typing Rules

- **Technical vs. Semantic Type:** Keep technical format as `text/markdown` so editors and Markdown tools work naturally, while setting `META:TYPE` / `SEN:TYPE` to `entity/x-vnd.sen-labs.entity.journal-entry`.
- **Past & Future Dates:** `SEN:JOURNAL_DATE` (`B_TIME_TYPE`) and `SEN:JOURNAL_DAY` (`YYYY-MM-DD`) hold the user-chosen target date (today, past, or future) without altering filesystem creation time (`crtime`).
- **Keywords → Classification Relations:** `SCHEMA:keywords` is stored as a comma-separated string list so it is effortless to edit in a Shoji textfield or YAML frontmatter, and expanded into individual classification relations on save (pruning removed tags so relations stay in sync).

### 2. Template Placeholders (Obsidian-Friendly)

To make templates familiar if you import or adapt notes from Obsidian—while supporting SEN-specific metadata—support standard Obsidian-style date/title tokens alongside SEN context tokens:

| **Placeholder** | **Example Output** | **Notes** |
| --- | --- | --- |
| `{{date}}` / `{{date:YYYY-MM-DD}}` | `2026-12-11` | Target `journal_date` (supports optional format token) |
| `{{time}}` / `{{time:HH:mm}}` | `16:14` | Creation/trigger time |
| `{{title}}` | `2026-12-11` or custom title | Note title (defaults to `journal_day` or kind + date) |
| `{{kind}}` | `log` / `reflection` / `plan` | Entry kind (`log`, `reflection`, `plan`) |
| `{{weekday}}` / `{{dayofweek}}` | `Friday` | Day name for `journal_date` |
| `{{context}}` | `SEN` | Active Context name at creation |
| `{{context_id}}` | `ctx-...` | Active Context `SEN:ID` |
| `{{template}}` | `daily-reflection.md` | Template name/ref recorded in `prov:used` |

*(If you also want a pure Obsidian-style `{{date:dddd}}` or `{{date:YYYY-[W]WW}}` modifier, a lightweight date formatter on `journal_date` handles both `{{weekday}}` and `{{date:...}}` cleanly.)*

### 3. YAML Frontmatter & `NotesEnrichment` Pipeline

#### Frontmatter Extraction (On Create / Save / Enrich)

When a Markdown note begins with a `---` YAML frontmatter block:

1. Parse key/value pairs from the frontmatter block without mutating the rest of the Markdown body.
2. Map recognized keys onto BFS attributes and/or note fields:
   - `date` / `journal_date` → updates `SEN:JOURNAL_DATE` (`B_TIME_TYPE`) and `SEN:JOURNAL_DAY` if explicitly set in frontmatter.
   - `kind` / `type` / `entry_kind` → sets `SEN:ENTRY_KIND` (`log`, `reflection`, `plan`).
   - `tags` / `keywords` → normalizes list or CSV into `SCHEMA:keywords` and syncs individual classification relations.
   - `title` → updates `dcterms:title` if present.
   - Extra custom keys (like mood/energy if a user puts them in a template) remain in the Markdown frontmatter without forcing rigid ontology bloat.
3. **Precedence rule:** When creating a new note, CLI/dialog/action parameters (target date, active Context, chosen template) seed the initial attributes and frontmatter; on subsequent saves/enrichment, explicit frontmatter or attribute edits reconcile cleanly without overwriting user prose.

#### `NotesEnrichment` Responsibilities

- **Create:** Resolve target date & `entry_kind`, pick template, expand placeholders, materialize the Markdown file, set `META:TYPE` / `SEN:TYPE` and `prov:used`, and link the note to the **active Context**.
- **Save / Enrich:** Parse YAML frontmatter (if present), sync `SCHEMA:keywords` → individual classification relations (add new, remove stale), and resolve/link any recognized entity references or links.
- **Editor Compatibility:** Works immediately with **Shoji** and a plain textfield template, and carries forward unchanged when **ORI** is used later.

### 4. Plugin Registration & `CONFIG` Settings Replicant

Because SEN's plugin settings discovery already queries plugins via `SEN:TYPE == "application/x.vnd-sen-labs.plugin"`, groups by feature nodes, and sends `CONFIG` to render a settings replicant with OK/Cancel commit/rollback on a backing `BMessage`:

- **Plugin Semantic Type:** `SEN:TYPE = "application/x.vnd-sen-labs.plugin"`
- **Advertised Features:** e.g., `journal`, `template`, `enrich` (allowing the plugin to appear under its relevant feature nodes in the settings tree)
- **`CONFIG` Backing `BMessage` Keys:**
  - `filename_pattern` (`B_STRING_TYPE`, default `"{{date}} ({{kind}}).md"` or `"{{date}}.md"`)
  - `default_template` (`B_STRING_TYPE`, path/name of default template)
  - `kind_templates` (`B_MESSAGE_TYPE`, optional per-kind mapping for `log`, `reflection`, `plan`)
  - `link_active_context` (`B_BOOL_TYPE`, default `true`)
  - `extract_frontmatter` (`B_BOOL_TYPE`, default `true`)
  - `sync_keywords_relations` (`B_BOOL_TYPE`, default `true`)
  - `lowercase_tags` (`B_BOOL_TYPE`, default `true`)

When the user clicks **OK**, the backing `BMessage` is committed to the plugin's settings store; on **Cancel**, the uncommitted changes in the backing message are dropped.
# Addendum: Message-Driven Template Discovery & Import (`NotesEnricher`)

## 1. Architectural Overview

Template discovery is decoupled from UI shells as a standalone capability of the **`NotesEnricher`** plugin (`META:TYPE == "application/x-vnd.sen-labs.plugin"`, `SEN:plugin:enrich == 1`, `SEN:plugin:hasSettings == true`). Any client—such as the `NotesEnricher` `CONFIG` settings replicant today or the semantic editor **ORI** in the future—can trigger discovery and template import by dispatching an **`enrich` message** (`BMessage`) to `NotesEnricher` with optional action, source, and template parameters.

## 2. Default Lookup Sources

`NotesEnricher` ships with a curated list of free, keyless Markdown template sources as default lookup endpoints (overridable in settings):

- [https://glyphmark.md/templates](https://glyphmark.md/templates) — Clean, local-first plain Markdown templates (*Personal Journal*, *Meeting Notes*, *Study Notes*, *Weekly Report*).
- [https://pensio.app/journal-templates](https://pensio.app/journal-templates) — Free Markdown templates for daily planning (*Productivity*), *Evening Reflection*, *Morning Pages*, *Gratitude*, and *Weekly Reviews*.
- [https://github.com/souravas/obsidian-daily-note-templates](https://github.com/souravas/obsidian-daily-note-templates) — Structured periodic journal templates (*Daily*, *Weekly*, *Monthly*, *Quarterly*, *Yearly*) with goal and reflection blocks.
- [https://github.com/chandlertee/obsidian-starter](https://github.com/chandlertee/obsidian-starter) — Lightweight starter templates for periodic notes easily adapted to SEN frontmatter.

## 3. `CONFIG` Settings & Backing `BMessage`

Within the `NotesEnricher` settings replicant (`CONFIG`), discovery defaults are stored in the backing `BMessage` and committed or discarded on **OK / Cancel**:

| **Field Name** | **Type Code** | **Default / Description** |
| --- | --- | --- |
| `discover_sources` | `B_STRING_TYPE` (repeated) | Default lookup URLs listed in Section 2; user-extensible with custom URLs or local/network manifests. |
| `template_dir` | `B_STRING_TYPE` | Target directory for imported templates (e.g., `~/config/settings/SEN/journal/templates`). |
| `auto_normalize_frontmatter` | `B_BOOL_TYPE` | `true` — Injects missing YAML frontmatter keys aligned with `sen-journal.yaml` on import. |
| `map_external_placeholders` | `B_BOOL_TYPE` | `true` — Rewrites compatible external date/title tokens to SEN placeholders (`{{date:YYYY-MM-DD}}`, `{{title}}`, `{{kind}}`). |

## 4. IPC Contract: `enrich` Message Interface

Clients (`CONFIG` view, **ORI**, or `sen_server`) invoke discovery and import by sending a `BMessage` to `NotesEnricher` with `sen:action = "discover"` (or `"discover_import"` when importing a selected template):

### 4.1 Request `BMessage` Fields

- **`sen:action`** (`B_STRING_TYPE`, required):
  - `"discover"` — Fetches and parses available template entries from the configured (or overridden) lookup sources and returns a catalog message without writing files.
  - `"discover_import"` — Fetches, normalizes, and installs one or more selected templates into `template_dir`.
- **`source_url`** (`B_STRING_TYPE`, optional): Specific source URL to query or import from; if omitted, `NotesEnricher` iterates over `discover_sources`.
- **`template_url`** (`B_STRING_TYPE`, optional): Direct URL or relative path of a specific template to inspect or import.
- **`template_name`** (`B_STRING_TYPE`, optional): Target filename override in `template_dir` (e.g., `reflection-evening.md`).
- **`entry_kind`** (`B_STRING_TYPE`, optional): Target `EntryKind` (`log`, `reflection`, `plan`) to assign if the upstream template lacks a `kind` key.
- **`overwrite`** (`B_BOOL_TYPE`, optional, default `false`): Whether to overwrite an existing template file of the same name or append a non-destructive suffix.

### 4.2 Reply `BMessage` Fields

- **`status`** (`B_INT32_TYPE`): `B_OK` on success, or standard Haiku error code (`B_NAME_NOT_FOUND`, `B_IO_ERROR`, etc.).
- **`item`** (`B_MESSAGE_TYPE`, repeated on `"discover"`): Each sub-message describes one discovered template:
  - `title` (`B_STRING_TYPE`)
  - `description` (`B_STRING_TYPE`)
  - `entry_kind` (`B_STRING_TYPE` — inferred `log` | `reflection` | `plan`)
  - `source_url` (`B_STRING_TYPE` — recorded as `prov:used` on import)
  - `template_url` (`B_STRING_TYPE`)
- **`imported_ref`** (`B_REF_TYPE`, repeated on `"discover_import"`): `entry_ref` of each materialized template file in `template_dir`.

## 5. Normalization Pipeline on Import (`discover_import`)

When importing an external Markdown template, `NotesEnricher` performs a deterministic normalization pass before writing to `template_dir`:

1. **YAML Frontmatter Alignment (`sen-journal.yaml`):**
   - Preserves existing frontmatter keys and ensures presence of `title`, `date` (`{{date:YYYY-MM-DD}}`), `kind` (`log` | `reflection` | `plan`), `tags` (comma-separated list), and `description`.
   - Sets **`prov:used`** to the originating `template_url` (or `source_url`) to preserve provenance without adding a redundant `template:` filename key.
2. **Placeholder Mapping:**
   - Normalizes standard Obsidian/daily-note tokens (`{{date}}`, `{{date:...}}`, `{{title}}`, `{{time}}`) to SEN's placeholder conventions while keeping the Markdown body intact.
   - Any unsupported script blocks (e.g., complex Templater expressions) are left untouched and flagged in the reply `BMessage` (`has_unmapped_tokens = true`) so UI clients (`CONFIG` or **ORI**) can surface a non-blocking notice.
3. **Filesystem Typing:**
   - Writes the file with technical MIME `text/markdown` so it remains directly editable in **Shoji**, **ORI**, or any plain text editor.