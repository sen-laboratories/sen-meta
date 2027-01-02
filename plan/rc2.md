<!--
SPDX-License-Identifier: MIT
SPDX-FileCopyrightText: 2026 SEN Labs e.U.
-->

# RC2 backlog

Open items for the second release candidate of SEN 1.0. Privacy is done in one go. Design: [access levels, private contexts and contexts that switch on by themselves](../specs/features/context-privacy-and-activation.md).

## Access levels and private contexts

The levels are meant to block online lookups and, for private things, to hide them from suggestions and links. Beta 12 does neither (moved here from [RC1](rc1.md)). The descriptions of the levels (`AccessRight` in `sen-oni/schema/sen-core.yaml`, shown in the Set Access window) were reworded to what beta 12 does (ontology core 49, papers 58), as was the tool tip of **Restricted** in the export window (`sen_core` 123).

| Aim | Level | Now (tested in the VM, not released) |
| --- | --- | --- |
| Left out of exports unless asked for | restricted, private | done |
| Hidden from the flythrough | private | done; shown while a private context is current |
| Shown in the graph only when asked for | private | done (**Show > Private objects**) |
| Looked up online only by hand, after a question | restricted, private | done: server, plugins, SENricherr, the map in Shoji |
| Hidden from suggestions and links | private | done: server and Akita |

Hiding:

- [x] Check that Akita can filter the entries of folder and query windows, live queries too (`senryu`): yes, all of them admit a file through `BPoseView::PoseVisible`; a file that is held back stays watched, as Akita does with files it cannot show yet.
- [x] One function for "are private things shown" (`sento`, `SenContexts.h`).
- [x] Filter in the server: relations, **Open related**, relation folders, classification lists. A request can ask for everything (`SEN:withPrivate`). The Deskbar hides nothing: what is browsed on purpose is shown.
- [x] Akita: an **Access Rights** column with the three levels, for any file; a folder's level goes to its contents after a question (`senryu`; `sen_access --level … --recursive` does the work, `sen-core`).
- [x] Pickers in Shoji: it has none for entities, nothing to do.
- [x] Graph and Flow take their default from the current context (`sen-core`).
- [x] Akita: **Window > Show private files**, **Associate with**; open windows follow a change of context.
- [x] Things made in a private context are private (the server stamps every new file), and things made from a restricted or private file take over its level (`sen::privacy`).

Lookups:

- [x] No automatic online lookups for restricted and private things (server, `LookupGate.h`, Shoji); local plugins declare `SEN:plugin:localOnly`.
- [x] Lookups by hand: ask first; one question for several files.

Then:

- [x] Descriptions of the levels in the schema (ontology core 52, papers 61), and Access Levels in the user and developer guide.

## Contexts bound to a place or a time

- [x] Ontology: the attributes of a Context, the relation **active during** (`sen-oni`, core 53 and temporal 21).
- [x] The Context form in Shoji; **Settings…** in the Context menu (`sen-core`); Akita opens a context in Shoji.
- [x] Switching by time (`sen-core`).
- [x] Switching by place with Basho.

Built and tested in the VM; on Kiri since 2027-01-02.

## Testing

- [x] Test in the VM as listed in the design: done for access levels and for contexts bound to a place or a time.
- [ ] Still to try for place and time: without Basho installed, without the permission for SEN, a repeating event (the rules have unit tests), **Settings…** from the Deskbar menu itself (the command behind it works), Akita in single-window mode, and whether the computed temporal relations read well at a context.
- [x] The packages require `haiku >= r1~beta6_hrev60751`: nightlies of about 19 to 24 December 2026 cannot remove an attribute from a folder ([Haiku issues](../../sento/docs/haiku-issues.md), 18).
