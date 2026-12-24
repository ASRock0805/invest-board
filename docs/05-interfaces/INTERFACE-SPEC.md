# Interface Specification

| ID | Contract | Artifact |
| --- | --- | --- |
| IFC-001 | Market snapshot JSON | `schemas/invest-data.schema.json` (JSON Schema 2020-12) |
| IFC-002 | Portfolio import JSON | `schemas/portfolio-import.schema.json` (JSON Schema 2020-12) |
| IFC-003 | Market snapshot binary | `05-interfaces/invest.proto` (proto3, package `invest.v1`) |
| IFC-004 | Static read-only endpoints | `openapi.yaml` (OpenAPI 3.1.0) |
| IFC-005 | External quote URL templates | `x-external-quote-templates` in `openapi.yaml` |

## Alignment

JSON field names mirror the Protobuf contract after adapter normalization
(`as_of` in the payload, `asOf` in TypeScript). The JSON Schema enumerates
exactly the fields the Python pipeline emits; the contract test validates a
real generated snapshot against it.

## Evolution and Compatibility Rules

- Protobuf: additive fields only within `invest.v1`; never reuse field
  numbers; breaking changes require a new package version (`invest.v2`) and
  `buf breaking` review.
- JSON Schema: new optional properties are minor; removing or retyping a
  property is major and requires a schema `$id` version bump.
- OpenAPI: paths are static files; adding a file is minor, removing one is
  major. No write operations exist or may be documented as existing.
- Portfolio import: `schemaVersion` is an integer constant; importers reject
  unknown versions instead of guessing.
