<!--
SPDX-License-Identifier: MIT
SPDX-FileCopyrightText: 2027 SEN Labs e.U.
-->

# Aliases as live replicas: mirrored attributes

Planned for **RC3** of SEN 1.0. Builds on aliases as RC2 has them: an alias is a file of its own with the semantic type of its target and the relation **Alias of** to it, with an optional since and until.

## Goal

An alias is a one to one proxy of its original under another name. Its file name and description are its own, everything else that describes the thing is that of the original, and stays so when the original changes.

Until this is built, an alias shows empty fields; what needs a value of it (a place that a context is bound to, the time of an event) resolves the alias.

## Decided

### The relation declares it

Which attributes a relation mirrors is part of its definition in the ontology (LinkML), next to its actions. No relation instance carries a flag, and nothing is added to the attribute info of a type: an alias and its original have the same type, so a type could not tell them apart.

```yaml
AliasOf:
  annotations:
    mirrors:
      value:
        from: target          # the source of the relation takes the values of the target
        except: [dc:title, dc:description]
```

The word is **mirrored** ("virtual" suggests something that may be overridden).

### The server keeps real copies

BFS cannot make an attribute virtual: queries, the columns of Akita, Find, Mail, People and every program that does not know SEN read the file. So `sen_server` writes the values of the original into the alias and writes them again when they change. Nothing else has to resolve anything, and an alias can be queried like any file.

- The server already watches attribute changes on all volumes. It ignores its own writes (a value that is equal is not written).
- At start it compares all aliases with their originals, since changes made while it was not running are not reported.
- `SEN:mirrored` on the alias lists the names that the server wrote, so that an attribute that the original loses is removed, and only such ones.
- `Media:Thumbnail:CreationTime` is written before `Media:Thumbnail` (Akita shows a thumbnail only if it is newer than the file).

### What stays the alias's own

Always, whatever the definition says:

- the file name, and the attributes that the definition excepts (the name shown as title, the description)
- `SEN:ID`, its relations (`SEN:TO`, `SEN:META`, `SEN:REL:*`) and with them its contexts
- `BEOS:TYPE` and `META:TYPE`
- its provenance (`pav:*`, `prov:*`) and the view state of the file manager
- its access level: never lower than that of the original, and raised when the original's is raised

Only attributes are mirrored, never the content of a file.

### A mirrored value is changed at the original

Haiku cannot refuse a write: the node monitor reports it afterwards. So:

- Shoji shows the mirrored fields of an alias read only, with a link **Edit the original**.
- A mirrored value that another program (or a column of Akita) changes is set back to the original's value, with a notification that names the file and the original.

### One original at a time

A mirrored attribute of an object has one supplier. With aliases this holds already: an alias stands for one thing at a time (the history names the earlier ones), and there is no alias of an alias. Two aliases of one original are fine. Should another mirroring relation type come, the server refuses a relation that would give an object a second supplier for an attribute.

### Changing what an alias stands for

- A move or a correction (**Alias of**): the values of the new target replace those of the old one.
- A move that is dated in the future takes effect then: the server needs a timer for it.

### Convert to alias

An item that has values of its own would lose them. The dialog lists what differs from the chosen original and asks first.

### Unlink alias

**Unlink alias** takes the link to the original away, not the file. The mirrored values stay as ordinary values, and `SEN:mirrored` is removed. The same happens when the original is deleted for good (moving it to the Trash keeps its relations, so the alias keeps following).

## Open

- **Export:** an alias without the mirrored values (they are derived), or complete, so that it can be read without its original?
- **Duplicates:** Find, Mail and the like list the original and its aliases. Accepted for now.
- **Pictures:** a large picture attribute is stored once per alias.
