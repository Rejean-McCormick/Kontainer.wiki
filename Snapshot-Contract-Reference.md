# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Descriptor shapes are not cryptographic assurance; use the native reader and verification rules.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](File-Format) · [Home](Home)

## `contracts/header.schema.json`

SHA-256: `6b41d57e8998c33782484d3b4b0feef38bbe9ba6d6b55519bade3346b316e1ee`

- `$id`: `"urn:kristal:container:header:1"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`

Top-level properties not directly declared; inspect the referenced/composed schema.

Root uses composed, referenced or conditional constraints; the table alone is insufficient.

## `contracts/manifest.schema.json`

SHA-256: `c46d3bd57015654df75ffb570e4fbd70e46188c227c63416ca547d7ad5c2f102`

- `$id`: `"urn:kristal:container:manifest:1"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="kristal.container-manifest/1" |
| `files` | yes | type="array"; maxItems=10000; items: type="object" |
| `signature` | no | type="object"; additionalProperties=false |
