# SRF — Semantic Record Format

**The packet format of SNF. What makes a semantic substrate a network.**

---

## What it is

SRF is a JSON wire format for semantic entities. It defines how an entity — its stable identifier, its facts, and the provenance of how meaning was assigned — travels between systems without loss of meaning.

Without SRF, an SNF substrate is a powerful local tool. With SRF, any system that can read and write this format becomes a node on the same semantic network. Data moves between systems without custom integration work at every junction.

An SRF record looks like this:

```json
{
  "srf_version": "1.0",
  "srf_uri": "srf://musicbrainz_v1/mb/b10bbbfc-cf9e-42e0-be17-e2c3e1d2600d",
  "entity_id": "mb:recording:b10bbbfc",
  "nucleus": {
    "type": "musicbrainz_id",
    "value": "b10bbbfc-cf9e-42e0-be17-e2c3e1d2600d",
    "authority": "musicbrainz.org"
  },
  "facts": [
    { "dimension": "WHO",  "semantic_key": "artist", "value": "Miles Davis" },
    { "dimension": "WHAT", "semantic_key": "title",  "value": "So What" },
    { "dimension": "WHEN", "semantic_key": "year",   "value": "1959" }
  ],
  "provenance": {
    "source":             "MusicBrainz",
    "translated_by":      "MusicBrainzTranslator",
    "translator_version": "1.0.0",
    "lens":               "musicbrainz_v1",
    "translated_at":      "2026-05-03T00:00:00Z"
  }
}
```

A receiver that has never seen MusicBrainz data before can ingest this record, route against it, and federate it — because the format is self-describing and the facts map directly to SNF coordinates.

---

## Why it exists

Most attempts at semantic interoperability require shared ontology as a prerequisite. Two systems have to agree on what "author" means before they can exchange a record. That agreement rarely happens at scale because ontology is a political problem disguised as a technical one.

SRF takes a different position: **meaning is local, structure is shared.**

The lens declares which worldview produced the facts. The nucleus provides the invariant cross-lens anchor. A receiver can ingest the record through the producer's lens, re-interpret it through its own lens, or simply store the facts as-is. No ontology consensus required. Communities retain interpretive authority. Disagreement is accommodated by design.

This is why SRF is not JSON-LD. JSON-LD requires ontology consensus before it delivers value. SRF requires only agreement on six dimension labels and this packet structure.

---

## The six dimensions

Every fact in an SRF record belongs to one of six dimensions:

| Dimension | Meaning | Examples |
|-----------|---------|---------|
| **WHO** | People, organizations, agents | artist, author, director, attorney |
| **WHAT** | Content, subjects, identifiers | title, genre, ISBN, matter_type |
| **WHEN** | Dates, periods, sequences | year, publication_date, filed_at |
| **WHERE** | Places, jurisdictions, locations | country, venue, jurisdiction |
| **WHY** | Purpose, audience, intent | theme, classification, reason |
| **HOW** | Format, medium, access method | medium, format, publisher |

Not every record needs all six. A MusicBrainz recording might only have WHO, WHAT, and WHEN. A legal matter might only have WHO, WHAT, WHEN, and WHERE. Missing dimensions are fine. Unknown dimensions are a producer error — if a fact cannot be classified into one of these six, it should not be emitted as SRF.

---

## The nucleus

The nucleus is the invariant cross-lens anchor. It is what makes two SRF records from different lenses recognizable as the same underlying entity.

A MusicBrainz recording has a UUID that MusicBrainz assigned. An ISBN identifies a book regardless of which catalog holds it. A TMDB film ID is stable across any lens that describes that film. These are nucleus values — stable identifiers that survive re-translation and lens-switching.

The nucleus is separate from the entity_id. The entity_id is scoped to this record. The nucleus is the cross-system invariant.

---

## Provenance

Every SRF record carries full translation provenance:

- **source** — where the data came from
- **translated_by** — which translator produced the record
- **translator_version** — which version of that translator (semver, load-bearing for compatibility checking)
- **lens** — which interpretive lens was applied
- **translated_at** — when translation happened

The `translator_version` field is not decorative. When two SRF records are compared or federated, their translator versions are checked for compatibility. A receiver that detects a version mismatch can re-translate from the source rather than silently ingesting stale facts.

---

## Schema

The normative JSON Schema is at [`v1/schema.json`](v1/schema.json).

Validate any SRF record against it before ingesting:

```python
import json, jsonschema

with open('v1/schema.json') as f:
    schema = json.load(f)

with open('my_record.srf') as f:
    record = json.load(f)

jsonschema.validate(record, schema)  # raises ValidationError if invalid
```

---

## Specification

The full normative wire format specification is at [`v1/spec.md`](v1/spec.md).

It covers all fields, conformance requirements for producers and receivers, federation semantics, Parquet serialization, and open questions.

---

## Relationship to SNF and Reckoner

SRF is part of the [peirce-lang](https://github.com/peirce-lang) ecosystem.

- **SNF** (Semantic Normal Form) is the coordinate system. It defines the six dimensions, the hub-and-spoke routing algebra, and the substrate contract.
- **Reckoner** is the query workbench. It builds SNF substrates from source data and lets domain experts query them without SQL.
- **SRF** is the packet format. It is what lets SNF substrates exchange entities with each other and with external systems.

An SRF record is the output of a translator — a piece of code that reads a source format (MARC, TMDB API, MusicBrainz API, a CSV) and emits normalized facts in SRF form. Reckoner can ingest SRF records directly into a substrate, skipping the Model Builder wizard, because the translation work is already done.

---

## File extension

SRF records are saved as `.srf` files. They are JSON inside. A collection of SRF records for bulk transfer may be saved as `.srf.jsonl` (one record per line) or as Parquet (see spec for schema).

---

## Status

- Wire format specification: **v1.0 working draft**
- JSON Schema: **v1.0**
- Reference parser: *in progress*
- IANA URI scheme registration (`srf://`): *deferred*

---

## Part of the peirce-lang ecosystem

- [snf-peirce](https://github.com/peirce-lang/snf-peirce) — SNF query engine and substrate compiler
- [reckoner](https://github.com/peirce-lang/reckoner) — semantic query workbench
- [snf-model-builder](https://github.com/peirce-lang/snf-model-builder) — substrate ingestion wizard
