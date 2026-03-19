# open-yapi-doc-skill

A dedicated skill for producing and repairing **YApi-importable API documentation**.

## 1. What This Skill Does
This skill helps generate, convert, and troubleshoot API docs so they can be imported into YApi with stable field rendering and parameter descriptions.

Typical outputs include:
1. YApi-compatible `*-swagger.json` (Swagger 2.0, compatibility-first)
2. Standard `*-openapi.json` (when cross-platform standardization is needed)
3. Postman import files as fallback

## 2. When to Use
Use this skill when any of these happens:
1. You need YApi-compatible Swagger/OpenAPI/Postman import files.
2. YApi shows errors like `parsed data is empty`.
3. Imported APIs appear, but field comments/descriptions are missing.
4. Response payload fields render empty in YApi.

## 3. How to Invoke
Use it explicitly in prompt:

```text
Use $open-yapi-doc-skill to generate a YApi-compatible Swagger file for these APIs.
```

You can also ask for troubleshooting:

```text
Use $open-yapi-doc-skill to diagnose why YApi import succeeds but response fields are empty.
```

## 4. Recommended Strategy
The default strategy is compatibility-first:
1. Prefer `Swagger 2.0` for YApi import stability.
2. Flatten critical request/response schemas.
3. Avoid `oneOf` / `allOf` / `anyOf` in YApi compatibility builds.
4. Put field-level comments in `description`.
5. Make business payload nodes (for example `result`) explicit with `properties`.

## 5. Folder Structure

```text
open-yapi-doc-skill/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    └── yapi-import-reference.md
```

## 6. Source of Truth
1. `SKILL.md`
   - Trigger conditions
   - Workflow and decision rules
   - Output requirements and validation checklist
2. `references/yapi-import-reference.md`
   - Detailed compatibility guidance
   - Failure mode playbook
   - Minimal import templates and validation commands

## 7. Validation Checklist (Before Delivery)
1. JSON is valid.
2. Root keys are present (`swagger/openapi`, `info`, `paths`).
3. Paths are not empty.
4. At least one response schema includes visible business fields.
5. Key fields include `description`.

Example commands:

```bash
jq -e . your-swagger.json >/dev/null && echo "json ok"
jq -r '.paths | keys[]' your-swagger.json
rg -n 'oneOf|allOf|anyOf' your-swagger.json
```

## 8. Common Troubleshooting
1. `parsed data is empty`
   - Check import type mismatch (Swagger/OpenAPI vs Postman).
   - Switch to Swagger 2.0 compatibility file.
   - Flatten nested/composed schemas.
2. Params imported but comments missing
   - Postman raw body usually does not carry field-level comments.
   - Use Swagger/OpenAPI and put comments into schema `description`.
3. Response fields render empty
   - Replace composed response branches with explicit flat `properties`.

## 9. Notes for Maintainers
1. Keep compatibility guidance in `references/yapi-import-reference.md`.
2. Keep `SKILL.md` concise and operational.
3. If parser behavior changes across YApi versions, update reference examples first.
