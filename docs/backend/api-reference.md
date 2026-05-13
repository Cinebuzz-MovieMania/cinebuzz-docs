# API reference

The authoritative API reference is the live OpenAPI document served by the backend itself.

| Format | URL (local) | URL (prod) |
|--------|-------------|------------|
| JSON | <http://localhost:8010/cinebuzz/v3/api-docs> | `http://<EC2_HOST>/cinebuzz/v3/api-docs` |
| Swagger UI | <http://localhost:8010/cinebuzz/swagger-ui/index.html> | `http://<EC2_HOST>/cinebuzz/swagger-ui/index.html` |

## Controller map

For a quick overview of which controller owns which path family, see [`cinebuzz-backend/docs/api.md`](https://github.com/Cinebuzz-MovieMania/cinebuzz-backend/blob/main/docs/api.md).

## Response envelope

Every endpoint returns:

```json
{
  "success": true,
  "message": "…",
  "data": { … }
}
```

Errors use the same shape with `success=false` and an appropriate HTTP status — see `GlobalExceptionHandler`.
