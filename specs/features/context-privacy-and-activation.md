<!--
SPDX-License-Identifier: MIT
SPDX-FileCopyrightText: 2026 SEN Labs e.U.
-->

# Access Levels, Private Contexts, and Contexts That Switch On by Themselves

For **SEN 1.0.0 RC 2**. Agreed on 2026-12-30, not started. Work list: [`plan/rc2.md`](../../plan/rc2.md).

## 1. Private contexts

### Rules

- A context is **private** when its access level (`dcterms:accessRights`) is `private`. It is the level that SEN already has, not a new flag. A *restricted* context counts as public here. The default context is never private.
- While the current context is private, private things are **shown**. Otherwise they are **left out**.
- Things that SEN **makes** while a private context is current are private. Things that exist keep their level, also when they are added to a private context.
- Things that SEN makes **from** a restricted or private file (authors, references, topics) take over its level. Where both rules apply, the stricter level counts.
- A public thing that is related to a restricted one may be looked up, with its own data only and nothing of the restricted one.

This is a privacy setting, not security.

### Where it applies

| Where | Behaviour | Today |
| --- | --- | --- |
| Graph | **Show › Private objects** is marked by itself in a private context, and stays a switch | switch, off |
| Flow | private things are part of the flight in a private context | never shown |
| SEN menu in the Deskbar (Library and the rest) | **shows everything**: what is browsed on purpose is not hidden | show all |
| **Associate with** in Akita | files follow the rule | show all |
| **Open related**, relation folders, pickers in Shoji | follow the rule | show all |
| Query and Find windows of Akita | follow the rule | show all |
| Lists of contexts (Deskbar, Export, movie) | **always** list every context; only what is in them is left out | |
| Folder windows of Akita, the Desktop | follow the rule; **Window › Show private files** shows them | show all |
| Exports and movies | unchanged: **public** only unless ticked, since they are passed on | public only |
| `query` in Terminal, other programs | not filtered, SEN cannot do that | |

### Implementation

- `sento/SenContexts.h`: one function that says whether private things are shown (`sen::contexts::ShowsPrivate()`, the level of the current context). Everything asks it.
- `sen_server` filters what it answers (menus, relations), so that the programs do not each have to.
- Akita (`senryu`) filters its query windows. Open windows follow when the context changes. **To check first:** that results can be filtered at this point, also for live queries.
- The Graph and Flow already take a parameter for private things; it gets its default from the function above.
- New things: one shared helper for the plugins (`sensei/common`), Shoji's **New**, the Journal and Akita's templates.

### Show private files in Akita

A check mark in the **Window** menu. It is set by itself while a private context is current, and can be changed for a window. It also works for query and Find windows. A change of a file's level shows at once.

Hiding is a matter of the view only: moving, copying or deleting a folder takes its private files along. The status line of the window says how many are hidden.

### The Access Rights column in Akita

A list of values (Public, Restricted, Private) that can be added to any window from **Attributes** and is shown by default in the contexts folders. A file without a level shows **Public**. Changing a folder asks *Set everything in "name" to "level", too?* with **Only the folder** and **Include contents**; the default is the answer that lets nothing private out. Contexts are not asked about, since their things are not inside them. Files put into a folder later do not take over its level by this.

### Never looked up online

**Restricted** and **private** things are never looked up online by themselves (today nothing checks this). A lookup that the user starts by hand (**Enrich**, **Open related**) goes ahead after a question, *This is private. Look it up online anyway?*

- The answer counts for that one request and is not remembered. The request carries it to the plugin.
- Several files at once (SENricherr, **Enrich** on a selection, the movie of Flow): one question for all of them. Without a yes they are skipped and counted as skipped. A quiet plugin never asks.
- The map of a restricted or private place in Shoji is not loaded by itself; a click asks first.

One check in a shared place (`sensei/common/BaseEnricher`, or `sen_server` before it starts a plugin), with a message that says why nothing was looked up. To cover: enrichment (Paperboy, BERT, Akari, Spaces, Robin Hunt, SEN Campus, SENricherr), lookups behind **Open related** (citations, Hashi), the spatial navigator, and the map tiles in Shoji (`PlaceMapView`).

### Level ordering, stamping, and moves

- **Strict ordering** (`sento/SenAccess.h`): `public (0) < restricted (1) < private (2)`. A missing `dcterms:accessRights` attribute means `public` (setting `public` removes the attribute). Any unrecognized stored value is treated fail-closed as `private`.
- **Most-restrictive-wins:** Whenever multiple sources apply (a file created while a private context is current, inside a `restricted` or `private` folder, or derived from a `restricted` or `private` source), the resolved level is `max(a, b)`.
- **Explicit stamping on creation (no volume-wide `node_watcher` stamping):** SEN's creation paths (`sensei/common/EntityFile.h`, Shoji, the Journal, Akita templates) write `dcterms:accessRights` directly onto the new file whenever the resolved level is stricter than `public`. That keeps the level across later moves and avoids parent-folder walks on read, without touching unrelated OS, build, or cache files across the volume.
- **No silent downgrade:**
  - Moving a `private` or `restricted` file into a `public` folder keeps its stricter level. Lowering a file's level always requires an explicit user action (**Set Access to…** / `sen_access`, or editing the column in Akita).
  - Lowering a context's or folder's level never silently downgrades existing items (changing a folder's level in Akita already asks explicitly whether to apply it recursively).
- **BFS index caveat:** `dcterms:accessRights` is intentionally **not** BFS-indexed for queries such as `dcterms:accessRights != "private"`. A BFS index only holds files that carry the attribute, so every `public` file (which has no attribute) would be missed. Filtering reads the attribute directly from each candidate (`RelationPrivacy.cpp`, `GraphData.cpp`, `FlowView.cpp`, Akita).

### Local vs. online plugins and write-back safeguards

- **Local vs. online plugins:** Purely local plugins (`pdf-extractor`, `markdown-extractor`, `habibi`, `mime-extractor`, `sourcecode-extractor`, `calendar-extractor`, `temporal-navigator`) need no network gate and keep working on `restricted` and `private` files. Plugins declare whether they are purely local with a resource flag alongside `SEN:plugin:extract` / `SEN:plugin:enrich` / `SEN:plugin:navigate` (e.g. `SEN:plugin:localOnly` or `SEN:plugin:network`).
- **Fail-closed default:** Any plugin without an explicit local-only declaration is treated as online and goes through the lookup gate above.
- **No silent downgrade on write-back:** Neither plugins (writing attributes via `sensei::AttrWriter` or `BNode`) nor `sen_server` (storing extractor or resolver replies and relations) may lower an existing file's or relation's `dcterms:accessRights`.
- **Creation-time race mitigation:** If an automatic lookup or enrichment runs on a freshly created file before stamping has finished, the pre-dispatch check evaluates `max(file_level, parent_folder_level, current_context_level)` as a live fallback so nothing leaks externally during the creation window.

### Edge-leak prevention and future suggestions

- **Edge filtering** (already in `sen-core/src/relations/RelationPrivacy.cpp`): While private things are hidden (`!sen::contexts::ShowsPrivate()`), both the private target node and any edge pointing to it—as well as any relation whose own `dcterms:accessRights` is `private`—are stripped, preventing `public → private` edge leaks. A relation type whose targets are all private is not offered in **Open related**. Contexts themselves stay listed regardless of level.
- **Future suggestions and autocomplete** (e.g. `senpai`): Outside a private context, `private` items must never appear as cross-context suggestions or candidates for `public` or `restricted` items.

### To know

- An author or a reference that is first made in a private context, or from a private file, is private, and stays so when a public paper refers to it later. **Set Access to…** changes it.
- What is made in a private context is private, so it is enriched only by hand, after the question.

### Not planned

A level that depends on the context (a file private in one context, public in another) was considered and dropped: it is not worth the added complexity. A thing has one level everywhere.

## 2. Contexts bound to a place or a time

### Data

| What | How |
| --- | --- |
| Place | the existing relation **Located Near** (`dcterms:spatial`) from the context to a Place |
| Time | `schema:startDate`, `schema:endDate` on the context (with `SEN:startDateEdtf`, `SEN:endDateEdtf`, as events have them) |
| Event | a relation from the context to an Event, labelled **active during** (the other way **activates**); the context then has the times of the event, also a repeating one |
| Options | `SEN:activateNearby`, `SEN:activateOnTime` (boolean), both off |

**Active during** is a new, stored type in the Temporal group. None of the temporal relations can be reused: **Between**, **Meets**, **Overlaps**, **During** and **Equals** are worked out from the times when they are opened, and the server never stores them nor lets anyone add one by hand. The new type gets its own IRI (`sen:activeDuring`, not `time:intervalDuring`), so that an import does not take one for the other.

A context with a start date is also offered those computed relations (**Before**, **Meets** and so on). Check that this reads well.

### The Context form in Shoji

- Name, description, access level.
- **Place:** choose or make a Place, and **Activate when nearby**.
- **Time:** from and to with the date control (the time of day is optional), or an Event, and **Activate on time**.
- A line that says when or where it will switch on next, or why it cannot (no Basho, no permission, a place without coordinates).

It opens in two ways:

- **Settings…** in the *Context* submenu of the SEN menu, between two separators: after **New…**, **Import…**, **Export…** and before the list of contexts. It opens the current context.
- **Opening a context in Akita** shows it in Shoji. The context is a folder, so Akita has to hand this folder to Shoji, and Shoji must accept one. **Open folder** in the form (and Akita's **Open with**) leads to the folder itself.

### Switching (in `sen_server`)

- The server looks at the contexts with an option set: one timer for the next start or end, and a subscription at Basho (city level) only while a context asks for a place.
- It talks to Basho with its messages and links no library, so Basho stays optional.
- **Time:** from start to end; a day without a time of day is the whole day, local time. A server that starts inside the time counts as the start.
- **Place:** the position is within the accuracy of the fix, at least 25 km, of the place. The place needs coordinates; city names are not compared (*Wien* and *Vienna*).

Rules:

1. It switches **once**, on arrival or at the start, not again while that goes on.
2. A switch by hand wins.
3. A **locked** context is never switched away from; a notification says which context would be active.
4. When the time ends or the place is left, it goes **back to the previous context**, unless the user switched by hand meanwhile.
5. A **private** context **asks first** (*Switch* / *Not now*), showing only its name, so that private things do not appear just because the user arrived somewhere. Going back from it needs no question.
6. Every switch shows a notification.
7. When several contexts apply: a time wins over a place, then the one that started last, then the nearest.

What has been switched, and from which context, is kept in the settings, so that it survives a restart.

The rules of the Journal already look at the context and the place; they need no change.

### Limit

Basho locates by IP address, accurate to **5–50 km**, and a VPN moves it. *Nearby* means the same city or region: it cannot tell the office from home in one town. Basho confirms a move with two lookups, so a switch comes a while after arrival. Wi-Fi or GPS positioning in Basho would make this finer. The manual position of Basho serves for testing.

## Tests

- A private and a public context with one private and one public item each: check every row of the table above.
- **Show private files** on a large folder: how long it takes to open.
- A restricted and a private file with every kind of lookup: nothing leaves the computer by itself, nor after **no**; after **yes** only that request goes out.
- Make a thing with each way of making one in a private context, and look at its level.
- Start, end and repetition with times a few minutes ahead; a restart inside the time.
- Place with Basho's manual position: arrive, leave, locked context, switch by hand, private context.
- Without Basho installed, and without permission.
- Purely local plugins (`pdf-extractor`, `markdown-extractor`) still run on `restricted` and `private` files without a prompt, while online plugins (and any plugin without a local-only declaration) are gated.
- Moving a `private` file into a `public` folder, or running an enrichment or write-back on it, does not silently downgrade `dcterms:accessRights`.
- A `public` file linked to a `private` target shows neither the target nor the edge (and omits the relation type in **Open related** if it has no other public targets) outside a private context.
