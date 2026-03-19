# YApi Import Reference

## 1. Format Strategy

### Preferred order
1. Swagger 2.0 (best compatibility for YApi parser variance)
2. OpenAPI 3.x (best standardization, lower compatibility on older YApi)
3. Postman collection (fallback for quick endpoint import)

### Selection guide
- Need stable YApi rendering now: use Swagger 2.0.
- Need broad ecosystem compliance: produce OpenAPI 3.x, and optionally a YApi-compatible Swagger 2.0 variant.
- Need quick temporary import: Postman fallback.

## 2. Schema Design Rules for YApi Compatibility

1. Keep response schemas explicit and flat in critical paths.
2. Prefer explicit `properties` under business payload nodes (for example, `result`).
3. Avoid `oneOf`/`allOf`/`anyOf` for compatibility builds.
4. Keep `$ref` chains shallow.
5. Put field comments in each field's `description`.

## 3. Postman Fallback Rules

1. Prefer flat request lists (top-level request items).
2. For older parsers, Postman v1 can be more reliable than nested v2 collections.
3. Do not expect field-level comments from raw JSON body import.
4. Ensure each request has method, URL, content type, and raw body.

## 4. Common Failures and Fixes

### A. "Parsed data is empty"
Possible causes:
1. Wrong import type selected in YApi UI.
2. Unsupported format features (nested Postman items, complex OpenAPI composition).

Fixes:
1. Re-import with matching type (Swagger/OpenAPI vs Postman).
2. Switch to Swagger 2.0 compatibility file.
3. Flatten response/request schemas.

### B. Parameters imported but comments missing
Possible causes:
1. Imported from Postman raw JSON.
2. Schema fields missing `description`.

Fixes:
1. Import via Swagger/OpenAPI.
2. Add field-level `description` in schema.

### C. Response fields appear empty in YApi
Possible causes:
1. Response uses `oneOf`/`allOf` and parser does not expand.
2. Business fields exist only in alternate branches.

Fixes:
1. Replace composed response with flat schema.
2. Define visible business fields directly in `properties`.

## 5. Pre-Import Validation Commands

```bash
jq -e . your-swagger.json >/dev/null && echo "json ok"
jq -r '.paths | keys[]' your-swagger.json
```

Optional checks:

```bash
rg -n 'oneOf|allOf|anyOf' your-swagger.json
jq -r '.paths | length' your-swagger.json
```

## 6. Minimal Swagger 2.0 Template (YApi-friendly)

```json
{
  "swagger": "2.0",
  "info": {"title": "Demo API", "version": "1.0.0"},
  "paths": {
    "/demo/ping": {
      "post": {
        "parameters": [
          {
            "name": "body",
            "in": "body",
            "required": true,
            "schema": {
              "type": "object",
              "properties": {
                "traceId": {"type": "string", "description": "Trace id"}
              }
            }
          }
        ],
        "responses": {
          "200": {
            "description": "OK",
            "schema": {
              "type": "object",
              "properties": {
                "code": {"type": "integer", "description": "Business code"},
                "msg": {"type": "string", "description": "Business message"},
                "result": {
                  "type": "object",
                  "properties": {
                    "message": {"type": "string", "description": "Payload message"}
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

## 7. Delivery Pattern

Deliver two files when needed:
1. `*-swagger.json` (YApi compatibility first)
2. `*-openapi.json` (standardized version for external integration)

Always include a short note describing which one should be imported into YApi.
