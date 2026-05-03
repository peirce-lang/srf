# SRF Wire Format Specification

**Semantic Record Format — Normative Packet Definition**

Version 1.0 — Working Draft · May 2026

---

| | |
|---|---|
| **Status** | Working draft. URI scheme is stable. Wire format is normative as of this document. |
| **Scope** | This document specifies only the SRF wire format — the packet. URI addressing is specified separately in SRF URI Specification v1.0. |

---

## 1. Purpose

SRF (Semantic Record Format) is the packet format of SNF. It defines how a semantic entity — its nucleus, its facts, and the provenance of how meaning was assigned — travels between systems without loss of meaning.

Without SRF, SNF is a powerful local substrate. With SRF, any system that can read and write this format becomes a node on the same semantic network. Federation happens at the protocol level rather than through custom integration work at every junction.

The analogy to TCP/IP is precise, not decorative. A TCP packet carries data between nodes without either node needing to know the other's internal structure. An SRF record does the same for semantic data, with one property TCP lacks: provenance. The packet knows where it came from, which lens interpreted it, and which translator produced its facts. Meaning does not get lost in transit.

---

## 2. Design Principles

**Substrate-neutral.** Facts are expressed as dimension/semantic_key/value triples. No field names are domain-specific. A receiver does not need to know the source domain to ingest the packet.

**Provenance-complete.** Every packet carries the source, the translator, the lens, and the timestamp of translation. A receiver always knows not just what the data says but how it came to say it.

**Nucleus-anchored.** Every record is anchored by a stable cross-lens identifier. The nucleus is what allows federation — it is the invariant coordinate that survives lens-switching and re-translation.

**Lens-explicit.** The lens is not implicit. Every packet declares which lens interpreted it. Different communities can maintain different lenses over the same invariant coordinates without conflict.

**Minimal required surface.** The required fields are the minimum a receiver needs to ingest, route, and federate the record. Everything else is optional.

---

## 3. Canonical Wire Format

The canonical SRF record is JSON. Other serializations (Parquet, Turtle, JSON-LD) are permitted but must be losslessly convertible to and from this canonical form.

### 3.1 Minimal valid record

```json
{
  "srf_version":         "1.0",
  "srf_uri":             "srf://fieldguild_v1/tmdb/550",
  "entity_id":           "tmdb:film:550",
  "nucleus": {
    "type":              "tmdb_id",
    "value":             "550"
  },
  "facts": [
    { "dimension": "WHO",  "semantic_key": "director", "value": "David Fincher" },
    { "dimension": "WHAT", "semantic_key": "title",    "value": "Fight Club"    },
    { "dimension": "WHEN", "semantic_key": "year",     "value": "1999"          }
  ],
  "provenance": {
    "source":             "TMDB",
    "translated_by":      "TMDBTranslator",
    "translator_version": "1.0.0",
    "lens":               "fieldguild_v1",
    "translated_at":      "2026-05-03T00:00:00Z"
  }
}
```

### 3.2 Full record with optional fields

```json
{
  "srf_version":         "1.0",
  "srf_uri":             "srf://loc_marc21_v1/marc/15414484",
  "entity_id":           "marc:loc:15414484",
  "nucleus": {
    "type":              "isbn",
    "value":             "9780517596159"
  },
  "facts": [
    { "dimension": "WHO",   "semantic_key": "author",           "value": "Gagliardi, Tina" },
    { "dimension": "WHO",   "semantic_key": "contributor",      "value": "Girouard, Patrick",
      "qualifiers": { "role": "illustrator" } },
    { "dimension": "WHAT",  "semantic_key": "title",            "value": "The Armadillo from Amarillo" },
    { "dimension": "WHEN",  "semantic_key": "publication_date", "value": "1994" },
    { "dimension": "WHERE", "semantic_key": "publication_place","value": "New York" },
    { "dimension": "HOW",   "semantic_key": "publisher",        "value": "Crown Publishers" }
  ],
  "provenance": {
    "source":             "Library of Congress",
    "source_record_id":   "marc:loc:15414484",
    "translated_by":      "MARCTranslator",
    "translator_version": "3.0.0",
    "lens":               "loc_marc21_v1",
    "translated_at":      "2026-05-03T00:00:00Z"
  },
  "alternate_views": [
    { "lens": "hbcu_v1", "srf_uri": "srf://hbcu_v1/marc/15414484" }
  ]
}
```

---

## 4. Field Reference

### 4.1 Envelope fields

| Field | Required | Description |
|-------|----------|-------------|
| `srf_version` | REQUIRED | String. Must be `"1.0"` for records conforming to this specification. |
| `srf_uri` | REQUIRED | String. The full SRF URI addressing this record. Format: `srf://lens_id/source_id/entity_id` |
| `entity_id` | REQUIRED | String. Stable scoped identifier for this entity. Format: `source_type:source_system:local_id` |
| `nucleus` | REQUIRED | Object. The invariant cross-lens anchor. See §4.2. |
| `facts` | REQUIRED | Array. One or more fact objects. See §4.3. Must contain at least one fact. |
| `provenance` | REQUIRED | Object. Translation provenance. See §4.4. |
| `alternate_views` | OPTIONAL | Array. Known alternate lens views of the same source record. See §4.5. |

### 4.2 Nucleus object

The nucleus is the stable identifier that survives lens-switching and re-translation. It is the cross-lens anchor — what makes two SRF records from different lenses recognizable as the same underlying entity.

| Field | Required | Description |
|-------|----------|-------------|
| `type` | REQUIRED | String. The nucleus identifier type. Examples: `isbn`, `tmdb_id`, `musicbrainz_id`, `doi`, `matter_number`, `docket_id`. Open vocabulary — any stable identifier type is valid. |
| `value` | REQUIRED | String. The identifier value. Always a string, even for numeric identifiers. |
| `authority` | OPTIONAL | String. The authority that assigned this identifier. Examples: `loc.gov`, `musicbrainz.org`, `themoviedb.org` |

Nucleus type vocabulary is open — any stable identifier type is valid. Well-known types should prefer established authority names where they exist (`isbn`, `doi`, `issn`). Domain-specific types should be namespaced to avoid collision (`tmdb_id`, not just `id`).

### 4.3 Fact objects

Facts are the semantic payload of the record. Each fact is a dimension/semantic_key/value triple, optionally qualified.

| Field | Required | Description |
|-------|----------|-------------|
| `dimension` | REQUIRED | String. One of: `WHO`, `WHAT`, `WHEN`, `WHERE`, `WHY`, `HOW`. Case-insensitive on receipt; canonical form is uppercase. |
| `semantic_key` | REQUIRED | String. The coordinate name within the dimension. Lowercase, underscore-separated. Examples: `author`, `title`, `year`, `director`, `publisher`. |
| `value` | REQUIRED | String. The coordinate value. Always a string. Numeric and boolean values are string-encoded. |
| `qualifiers` | OPTIONAL | Object. Key-value pairs that qualify the fact without changing its routing coordinate. Example: `{"role": "illustrator"}` on a `WHO.contributor` fact. |

A record may contain multiple facts with the same dimension and semantic_key. This represents multi-valued coordinates — an entity with two authors has two `WHO.author` facts, not one fact with a concatenated value.

A producer that cannot classify a fact into one of the six canonical dimensions MUST NOT emit it as SRF. The schema enforces this at the producer side.

### 4.4 Provenance object

Provenance records how meaning was assigned. A receiver always knows not just what the data says but where it came from and which version of which translator produced it.

| Field | Required | Description |
|-------|----------|-------------|
| `source` | REQUIRED | String. Human-readable name of the originating source system. Examples: `"Library of Congress"`, `"TMDB"`, `"MusicBrainz"` |
| `translated_by` | REQUIRED | String. Machine identifier of the translator. Examples: `"MARCTranslator"`, `"TMDBTranslator"` |
| `translator_version` | REQUIRED | String. Semantic version of the translator. **Load-bearing for federation compatibility checking.** Must be semver: `MAJOR.MINOR.PATCH` |
| `lens` | REQUIRED | String. The lens_id applied during translation. Must match the lens_id in the `srf_uri`. |
| `translated_at` | REQUIRED | String. ISO 8601 timestamp of translation. Example: `"2026-05-03T00:00:00Z"` |
| `source_record_id` | OPTIONAL | String. The identifier of the source record in the originating system. |
| `source_url` | OPTIONAL | String. A URL to the source record if web-accessible. |

The `translator_version` field is load-bearing. When a Reckoner bench operation compares two saved sets, it checks that both agree on `translator_version`. When an SRF record arrives at a federated node, the receiver uses `translator_version` to determine whether re-translation is needed. Omitting it breaks compatibility checking.

### 4.5 Alternate views (optional)

When known, a record may declare other lens-variant views of the same source record. This enables lens discovery without a central registry.

| Field | Required | Description |
|-------|----------|-------------|
| `lens` | REQUIRED | String. The lens_id of the alternate view. |
| `srf_uri` | REQUIRED | String. The SRF URI of the alternate view. |
| `label` | OPTIONAL | String. Human-readable label for this lens. Example: `"HBCU Consortium Subject Headings v1"` |

---

## 5. Entity ID Format

The `entity_id` is the stable scoped identifier for this entity within the SRF record. It is distinct from the nucleus: the nucleus is the cross-lens invariant anchor; the `entity_id` is the scoped identity of this particular record.

Canonical format:

```
entity_id = source_type ":" source_system ":" local_id
```

Examples:

```
marc:loc:15414484           — MARC record 15414484 from Library of Congress
tmdb:film:550               — TMDB film record 550
musicbrainz:recording:uuid  — MusicBrainz recording
docket:pacer:1:17-cv-02703  — PACER docket record
```

The `entity_id` MUST be stable for the life of the source record. If the source system reassigns identifiers, the `entity_id` must reflect the new stable identifier and provenance must record the change.

---

## 6. Conformance

### 6.1 A conforming SRF producer MUST:

- Emit all REQUIRED fields.
- Set `srf_version` to `"1.0"`.
- Express dimension values in uppercase (`WHO`, `WHAT`, `WHEN`, `WHERE`, `WHY`, `HOW`).
- Express all fact values as strings.
- Include `translator_version` in provenance in semver format.
- Ensure the `lens` in provenance matches the `lens_id` in the `srf_uri`.
- Ensure the nucleus value is stable for the life of the source record.
- Validate output against the JSON Schema at `v1/schema.json` before emitting.

### 6.2 A conforming SRF receiver MUST:

- Accept and store all REQUIRED fields.
- Accept records with unknown optional fields without error (forward compatibility).
- Index facts with known dimensions in the hub-and-spoke posting lists.
- Treat dimension values as case-insensitive on receipt.
- Use `translator_version` for compatibility checking before bench operations.

### 6.3 A conforming SRF receiver MUST NOT:

- Modify fact values during ingestion.
- Drop provenance fields.
- Invent `semantic_key` values not present in the source record.
- Route against facts whose dimension is not one of the six canonical values.

---

## 7. Federation Semantics

Two SRF records from different systems refer to the same underlying entity if and only if their nuclei match on both `type` and `value`. Lens, source, and `entity_id` may all differ.

A federated node receiving an SRF record checks `translator_version` against its own lens definition. If the versions are compatible, the record is ingested as-is. If incompatible, the node may re-translate from the source or reject the record with an explicit incompatibility error.

Alternate views declared in the record allow a receiver to discover other lens-variant views of the same source record without querying a central registry. This supports decentralized federation.

Lenses are independently governed. The HBCU consortium's subject headings and the Library of Congress subject headings coexist as independently governed lenses over the same bibliographic record. Neither overwrites the other. Both are addressable. Disagreement between lenses is accommodated by design, not resolved by a universal schema.

---

## 8. Parquet Serialization (Informative)

For bulk transfer and analytical workloads, SRF records may be serialized as Parquet. Facts are stored as a repeated group rather than a nested array.

```
message SRFRecord {
  required string srf_version;
  required string srf_uri;
  required string entity_id;

  required group nucleus {
    required string type;
    required string value;
    optional string authority;
  }

  repeated group facts {
    required string dimension;
    required string semantic_key;
    required string value;
    optional string qualifiers_json;   // qualifiers object serialized as JSON string
  }

  required group provenance {
    required string source;
    required string translated_by;
    required string translator_version;
    required string lens;
    required string translated_at;
    optional string source_record_id;
    optional string source_url;
  }
}
```

A Parquet SRF file MUST be losslessly convertible to and from the canonical JSON form. Parquet files should include `srf_version` and `lens` as file-level metadata.

---

## 9. Relationship to Existing Specifications

The SNF README contains a sketch of SRF that is consistent with this specification. This document makes that sketch normative. Where the README sketch and this document differ in detail, this document takes precedence.

The SRF URI Specification v1.0 defines the URI scheme (`srf://lens_id/source_id/entity_id`) and URI resolution. This document defines only the wire format — what an SRF record contains. The two specifications are complementary and non-overlapping.

---

## 10. Lens Governance

Lenses are authored and maintained by communities. This is not a technical detail — it is the architectural stance that makes SRF different from every prior attempt at semantic interoperability.

The Library of Congress subject headings encode a particular cultural perspective that has been treated as neutral for over a century. Indigenous communities, Black studies scholars, queer archivists, and many others have legitimate and well-documented critiques of mainstream cataloging vocabulary. They have developed their own vocabularies, their own subject headings, their own ways of organizing knowledge about their own materials. Those vocabularies are not wrong. They are different interpretive frames held by communities with legitimate authority over their own knowledge.

SRF's lens architecture is a structural response to this reality. A community authors a lens. That lens captures their vocabulary — their semantic keys, their subject headings, their dimensional placements. An SRF record produced under that lens carries their interpretive frame in the packet. A receiver can query through that lens in the community's own vocabulary. No petition to a standards body. No waiting for LC to add a subject heading. No adoption of someone else's vocabulary as a prerequisite for participation.

**The following are normative statements about lens governance:**

- Lenses are authored by communities, for communities, under their own governance.
- Peirce-lang provides the packet format, the schema, and the tooling. It does not author lenses, endorse lenses, or arbitrate between lenses.
- No lens is more authoritative than another by virtue of who published it. The LC lens and an HBCU consortium lens over the same bibliographic record are equally valid interpretive frames. Neither overwrites the other. Both are addressable.
- Any community may author a lens and publish it. No central authority approves lens content.
- A lens registry, when it exists, is a phone book — not a standards body. It lists published lenses so they can be discovered. It does not rank them, approve them, or declare any lens canonical.
- Communities retain interpretive authority over their own knowledge. The architecture exists to make that authority portable and interoperable, not to centralize or replace it.

This is why the lens travels with the packet. A receiver always knows whose interpretive frame produced these facts. They can accept it, query through it, re-interpret through their own lens, or hold multiple lenses simultaneously over the same entity. What they cannot do — and what the architecture will not do for them — is pretend that one interpretive frame is neutral and universal.

That pretense is what the Semantic Web made. SRF explicitly refuses it.

---

## 11. Open Questions (Deferred)

**Record versioning.** When a source record changes and is re-translated, how the new SRF record relates to the old one is unspecified. The URI v1.0 spec includes a `?v=` parameter; the semantics of version succession are deferred.

**Signature and integrity.** This specification does not define a mechanism for signing SRF records or verifying their integrity in transit. This is deferred to a future security annex.

**Expedition / bundle format.** A Fieldguild+ expedition is a named, ordered collection of SRF records with curatorial metadata attached. The bundle format depends on this specification and will be specified separately.

---

*SRF Wire Format Specification v1.0 — Part of the [peirce-lang](https://github.com/peirce-lang) ecosystem*
