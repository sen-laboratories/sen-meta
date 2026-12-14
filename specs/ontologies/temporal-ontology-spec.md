# SEN Temporal Ontology Specification

## 1. Overview
This specification defines the temporal data model for SEN (Semantic Extensions Native). It provides a lightweight, FAIR-compliant implementation based on W3C OWL-Time, utilizing EDTF (ISO 8601-2) for fuzzy time representation.

**Core Architectural Principle (Dynamic Evaluation):** 
Temporal relations between entities (e.g., collisions, overlaps, precedents) are **NOT** stored persistently as edges in the semantic graph. Instead, properties like start, end, and duration are stored statically. Relational states (Allen's Interval Algebra) are evaluated **dynamically at runtime** (e.g., when requested via the "Open related -> Temporal" context menu in AKITA or ORI) by the underlying SEN temporal engine.

## 2. Core Concepts
* **`TemporalEntity`**: Abstract base class for any temporal concept.
* **`Instant`**: A specific point in time. Can be exact (ISO 8601) or fuzzy (EDTF).
* **`Interval`**: A period with an extent, defined either by `[Start Instant, End Instant]` OR `[Start Instant, Duration]`.

## 3. Data Formats & EDTF Integration
To support natural, fuzzy human inputs without losing standard compliance, temporal literals MUST support EDTF (Extended Date/Time Format).
* Exact: `2026-11-07T11:00:00Z`
* Uncertain year: `1994?`
* Approximate month: `1994-05~`
* Unspecified parts: `202X`

The SEN C++ engine should treat these values as strings on the storage/attribute level and parse them via an EDTF-aware date/time library during dynamic evaluation.

## 4. Dynamic Relational Engine (Allen's Interval Algebra)
When the user queries temporal relations, the C++ backend calculates the relationship between two `Interval` objects (A and B) on-the-fly. The engine must support at least the following subset of Allen's Interval Algebra:

* **`time:before`**: End of A is strictly before Start of B.
* **`time:meets`**: End of A exactly equals Start of B (no gap, no overlap).
* **`time:overlaps`**: Start of A < Start of B, AND End of A > Start of B AND End of A < End of B. (Standard collision).
* **`time:during`**: Start of A > Start of B AND End of A < End of B. (A is contained within B).
* **`time:equals`**: Start of A == Start of B AND End of A == End of B.

## 5. LinkML Schema Definition

The following LinkML YAML defines the schema for SEN. It maps cleanly to W3C OWL-Time (`time:`) and schema.org (`schema:`).

```yaml
id: https://sen-labs.org/schema/temporal
name: sen-temporal-ontology
description: Minimal, dynamic temporal ontology for SEN using EDTF and OWL-Time subset.
prefixes:
  linkml: https://w3id.org/linkml/
  time: http://www.w3.org/2006/time#
  schema: http://schema.org/
  sen: https://sen-labs.org/schema/
default_prefix: sen

types:
  edtf_string:
    uri: xsd:string
    base: str
    description: A string representing a date/time formatted according to EDTF (ISO 8601-2).

classes:
  TemporalEntity:
    description: Abstract base class for all temporal concepts.
    abstract: true
    class_uri: time:TemporalEntity

  Instant:
    is_a: TemporalEntity
    description: A specific point in time, exact or fuzzy.
    class_uri: time:Instant
    attributes:
      dateTimeValue:
        range: edtf_string
        description: The EDTF string representing the point in time.
        slot_uri: time:inXSDDateTimeStamp

  Interval:
    is_a: TemporalEntity
    description: A period of time with an extent.
    class_uri: time:Interval
    attributes:
      hasBeginning:
        range: Instant
        description: The start of the interval.
        slot_uri: time:hasBeginning
      hasEnd:
        range: Instant
        description: The end of the interval.
        slot_uri: time:hasEnd
      hasDuration:
        range: string
        description: ISO 8601 Duration string (e.g., PT2H for 2 hours).
        slot_uri: time:hasDuration

  Event:
    description: Any SEN entity (Task, Meeting, File Creation) that occurs in time.
    class_uri: schema:Event
    attributes:
      hasTime:
        range: TemporalEntity
        description: Links the entity to its temporal footprint.
        slot_uri: time:hasTime