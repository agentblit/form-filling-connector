# Form Filling Connector

Standalone [AgentBlit custom HTTP connector](https://docs.agentblit.com/docs/connectors/custom/http) for defining forms and streaming field updates to websites as an agent fills them.

## HTTP contract

| Endpoint | Method | Auth |
|----------|--------|------|
| `/api/1.0/tools/list` | GET | `X-API-Key` |
| `/api/1.0/tools/call` | POST | `X-API-Key` |
| `/api/1.0/forms/{formId}/data` | GET (SSE) | `X-API-Key` |
| `/api/1.0/resources/read` | GET | `X-API-Key` |
| `/api/health` | GET | None |

In the dashboard (`/`): create **forms** (UI builder or JSON), manage **API keys**, and inspect per-session submissions.

### Tools

| Tool | Purpose |
|------|---------|
| `getForms` | List all forms with field keys and types |
| `saveFormData` | Save/update one or more field values for a `session_id` (merged into that session's row) |

### SSE — `getFormData`

```
GET /api/1.0/forms/{formId}/data
GET /api/1.0/forms/{formId}/data?session_id={sessionId}
Header: X-API-Key: ffc_...
```

- Omit `session_id` — stream the **latest session** (most recently updated)
- Pass `session_id` — stream that session only (empty `data` until the first `saveFormData`)

Events:

- `form_data` — initial snapshot, then each update after `saveFormData`
- `ping` — keepalive ~every 25s

Example browser client (`EventSource` cannot set headers — pass the key as `api_key`):

```js
const es = new EventSource(
  `${BASE}/api/1.0/forms/${formId}/data?api_key=${apiKey}&session_id=${sessionId}`,
);
es.addEventListener("form_data", (e) => {
  const payload = JSON.parse(e.data);
  // payload.data = { field_key: value, ... }
  // payload.session_id = requested or latest session
});
```

Prefer `X-API-Key` (or `Authorization: Bearer`) from server-side clients.

### Create form JSON shape

```json
{
  "name": "Contact form",
  "description": "optional",
  "fields": [
    { "key": "full_name", "type": "string" },
    { "key": "age", "type": "number" },
    { "key": "subscribed", "type": "boolean" },
    {
      "key": "address",
      "type": "object",
      "fields": [
        { "key": "street", "type": "string" },
        { "key": "zip", "type": "string" }
      ]
    },
    {
      "key": "line_items",
      "type": "array",
      "fields": [
        { "key": "sku", "type": "string" },
        { "key": "qty", "type": "number" }
      ]
    }
  ]
}
```

Field types: `string`, `number`, `boolean`, `array`, `object`.

- `object` — requires nested `fields` describing the object shape
- `array` — object array; nested `fields` describe each item's shape
- Nested fields can themselves be `object` / `array`

## Local development

```bash
cp .env.example .env
# set DATABASE_URL and BETTER_AUTH_SECRET
pnpm install
pnpm dev
# app: http://localhost:3082
```

Reset the database:

```bash
pnpm db:clean
pnpm dev
```

## Environment

| Variable | Purpose |
|----------|---------|
| `DATABASE_URL` | Postgres connection |
| `PUBLIC_BASE_URL` | App base URL (Better Auth) |
| `BETTER_AUTH_SECRET` | Better Auth signing secret |

Staging DB host is typically `db-….agentblit.com`; prod may use the in-cluster hostname.

## Production deploy

Runs in every region (India, US, Singapore) at `https://form-filling-connector.<region>.agentblit.com`
(app + Postgres), from `infra/regions/base/connectors/form-filling-connector.yaml`. Secrets go in
`infra/regions/<region>/connectors/form-filling-connector-secret.yaml` (copy
`infra/regions/base/connectors/form-filling-connector-secret.example.yaml`); "Login with Agentblit" uses
that region's console, which has its own OAuth client for `form-filling-connector`.

Every region runs the `latest` image. Build once, push it, then restart each region:

```bash
cd form-filling-connector
image=registry.agentblit.com/form-filling-connector
tag=$(git rev-parse --short HEAD)
docker build --platform linux/amd64 --provenance=false -t $image:latest -t $image:$tag .
docker push $image:$tag && docker push $image:latest
for r in in us sg; do
  kubectl --kubeconfig ~/.kube/agentblit-$r.yaml -n internal rollout restart deployment/form-filling-connector
  kubectl --kubeconfig ~/.kube/agentblit-$r.yaml -n internal rollout status deployment/form-filling-connector
done
```

The commit tag is the same image, kept for rollback: tag an older one as `latest`, push it and
restart. No change in `infra` is needed.

Health: `https://form-filling-connector.in.agentblit.com/api/health` (likewise `.us.` and `.sg.`).
