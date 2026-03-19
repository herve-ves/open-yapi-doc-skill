---
name: open-yapi-doc-skill
description: Create, convert, and troubleshoot API import documents for YApi. Use when users need YApi-compatible Swagger/OpenAPI/Postman files, ask why YApi shows "parsed data is empty", report missing field descriptions, or need a compatibility-focused import strategy.
---

# YApi API Doc Import

## Overview
Generate or repair API documentation files so YApi can import them reliably and display parameter/response fields with descriptions.

## Workflow
1. Identify the target outcome.
2. If the goal is reliable YApi import, produce `Swagger 2.0` as the primary artifact.
3. Flatten schemas for YApi compatibility when parser behavior is unknown.
4. Keep field comments in `description` at schema field level.
5. Validate JSON and key structural nodes before handing off.

## Decision Rules
1. Prefer `Swagger 2.0` for YApi-first delivery.
2. Prefer `OpenAPI 3.x` only when cross-platform standards are explicitly required.
3. Use Postman only as a fallback for quick endpoint import.
4. For YApi compatibility builds, avoid `oneOf`/`allOf`/`anyOf` in critical request/response paths.
5. Flatten `result` (or equivalent payload node) with explicit `properties` to avoid empty response rendering.

## Output Requirements
1. Primary file naming: `*-swagger.json`.
2. Ensure each path has at least one HTTP method and a parseable request/response schema.
3. Ensure response body fields that users care about are explicitly declared in `properties`.
4. Include concise import instructions for YApi UI type selection.

## Validation Checklist
1. Run `jq -e . <file>`.
2. Verify root keys (`swagger`/`openapi`, `info`, `paths`) exist.
3. Verify paths are not empty.
4. Spot-check at least one response schema includes visible business fields.
5. Confirm field-level `description` exists for key request/response properties.

## References
Use `references/yapi-import-reference.md` for:
1. format choice matrix,
2. parser compatibility pitfalls,
3. troubleshooting playbook,
4. minimal importable templates.
