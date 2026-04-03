# Aye Chat API Usage Guide

This document describes how to call the **Aye Chat** HTTP API in a **client-agnostic** way (curl, AWS Lambda, backend services, React/Angular, etc.).

Key topics:

- Authentication (Bearer token)
- The **async** pattern (`POST /invoke_cli` returns a **pre-signed URL** where the result will appear later)
- **Streaming** progress updates (retrieved by polling the same pre-signed URL)
- Response parsing conventions

---

## Base URL

Default base URL:

- `https://api.ayechat.ai`

All endpoints below are relative to this base URL.

---

## Authentication

Authenticated endpoints use an HTTP Bearer token:

```http
Authorization: Bearer <YOUR_TOKEN>
```

Security note (web apps):

- Do **not** embed long-lived personal tokens directly in browser code.
- Prefer calling the API from your own backend (or a serverless function) and mint short-lived session tokens if needed.

---

## Content type

Requests that send JSON should use:

```http
Content-Type: application/json
```

---

## Overview: async + pre-signed response URL

The main invocation endpoint is **asynchronous**:

1. `POST /invoke_cli` (authenticated)
2. API responds quickly with a JSON object containing a **`response_url`**
3. Your client polls `GET response_url` until the final JSON is available

Why this design:

- The initial request returns fast.
- The model execution can take time.
- The final result is delivered via object storage (commonly S3) using a **pre-signed URL**.

---

## Endpoint: `POST /invoke_cli`

Initiate an assistant run.

### Request body (JSON)

Fields:

- `chat_id` (number)
  - Use `-1` to start a new conversation.
  - Use a previous `chat_id` to continue.
- `message` (string)
  - The user prompt.
- `source_files` (object)
  - A map of `{"relative/path.ext": "file content"}`.
- `model` (string, optional)
  - OpenRouter model identifier.
- `system_prompt` (string, optional)
  - Override system instructions.
- `max_output_tokens` (number, optional)
  - Maximum output tokens.
- `dry_run` (boolean, optional)
  - If `true`, server may validate/accept without running the full job.
- `telemetry` (object, optional)
  - Optional metadata payload.
- `streaming` (boolean, optional)
  - If `true`, polling the `response_url` may yield partial streaming updates.

Example:

```json
{
  "chat_id": -1,
  "message": "Summarize this project and suggest next steps.",
  "source_files": {
    "src/main.py": "print('hello')\n"
  },
  "model": "openai/gpt-5.1-codex",
  "max_output_tokens": 32000,
  "streaming": true
}
```

### Response (JSON)

On success, the response includes:

- `response_url` (string)
  - A pre-signed URL that you can `GET` to retrieve the result later.

It may also include:

- `chat_id` (number)
- `chat_title` (string)

Example shape:

```json
{
  "chat_id": 12345,
  "chat_title": "My repo",
  "response_url": "https://<object-storage>/...<presigned>..."
}
```

---

## Polling `response_url`

### What `response_url` is

- `response_url` typically points to object storage (for example, S3) and is **time-limited**.
- The `GET` request is usually **not authenticated with your API token**; authorization is embedded in the pre-signed URL.

### Typical polling outcomes

When you `GET response_url`:

- `404` or `403`: the object is not available yet (keep polling)
- `200`: JSON payload is available

Because this is object storage, `403` can also happen if the pre-signed URL has expired. If you suspect expiration, re-invoke to obtain a fresh `response_url`.

### Recommended polling strategy

- Poll every ~1–2 seconds initially.
- If you are receiving streaming partials (see below), you can poll faster (e.g. ~250ms) for responsiveness.
- Use a global timeout appropriate for your platform (e.g. 10–15 minutes).
- Retry transient network errors with backoff.

---

## Streaming updates (via polling)

If you requested `"streaming": true`, then polling the `response_url` may return intermediate JSON payloads with:

- `streaming: true`
- `partial_content: "..."`

Example streaming payload:

```json
{
  "streaming": true,
  "partial_content": "Here is what I found so far..."
}
```

Behavior:

- Treat `partial_content` as the latest progressive text.
- Continue polling.
- The `partial_content` usually grows over time.

Important: streaming here is **not** SSE/WebSocket. It is **polling** a URL for updated objects.

---

## Final result payload (via polling)

Eventually, `GET response_url` returns the final JSON payload.

The final object commonly includes:

- `assistant_response` (string)
  - Important: this is often a **JSON-encoded string**, not a nested JSON object.
- `chat_id` (number, optional)

Example shape:

```json
{
  "chat_id": 12345,
  "assistant_response": "{\"answer_summary\":\"...\",\"source_files\":[{\"file_name\":\"README.md\",\"file_content\":\"...\"}]}"
}
```

### Double-parse requirement

To obtain the actual assistant output:

1. Parse the HTTP response body as JSON (outer object).
2. Extract `assistant_response` (a string).
3. Parse that string as JSON (inner object).

If the inner parse fails, treat `assistant_response` as plain text.

### Inner assistant response schema

The decoded inner JSON object typically contains:

- `answer_summary` (string)
- `source_files` (array)
  - Each item:
    - `file_name` (string)
    - `file_content` (string)

This structure is designed so an automated client can both:

- display a human-readable response (`answer_summary`)
- apply file updates (`source_files`)

---

## Example: curl + bash polling

### 1) Invoke

```bash
BASE_URL="https://api.ayechat.ai"
TOKEN="..."

cat > payload.json <<'JSON'
{
  "chat_id": -1,
  "message": "Summarize what this file does.",
  "source_files": {
    "src/main.py": "print('hello')\n"
  },
  "streaming": true
}
JSON

response_url=$(curl -sS "$BASE_URL/invoke_cli" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @payload.json \
  | python -c 'import sys,json; print(json.load(sys.stdin)["response_url"])')

echo "response_url=$response_url"
```

### 2) Poll until final

```bash
last=""
while true; do
  status=$(curl -sS -o resp.json -w "%{http_code}" "$response_url" || true)

  if [ "$status" = "403" ] || [ "$status" = "404" ]; then
    sleep 1
    continue
  fi

  if [ "$status" != "200" ]; then
    echo "Unexpected status: $status" >&2
    cat resp.json >&2 || true
    exit 1
  fi

  streaming=$(python -c 'import json; d=json.load(open("resp.json")); print(str(d.get("streaming", False)).lower())')

  if [ "$streaming" = "true" ]; then
    partial=$(python -c 'import json; d=json.load(open("resp.json")); print(d.get("partial_content",""))')
    if [ "$partial" != "$last" ]; then
      last="$partial"
      echo "$partial"
    fi
    sleep 0.25
    continue
  fi

  # Final: parse assistant_response string as JSON.
  python - <<'PY'
import json
outer = json.load(open('resp.json','r',encoding='utf-8'))
inner_raw = outer.get('assistant_response','')
try:
    inner = json.loads(inner_raw)
    print(inner.get('answer_summary',''))
except Exception:
    print(inner_raw)
PY

  break
done
```

---

## Example: browser (React/Angular) notes

Direct browser-to-API calls may be limited by:

- **CORS** on the API domain, and
- **CORS** on the object storage domain hosting `response_url`.

If the browser cannot `GET response_url` due to CORS, the common solution is:

- call the API from your backend (or serverless function), and
- have your backend perform the polling and return updates to the browser.

---

## Error handling guidance

Recommended client behavior:

- `401` / `403` from API endpoints: authentication/authorization issue
- `429`: rate limit (retry with backoff)
- `5xx`: server error (retry with backoff)
- Polling `response_url`:
  - `404`/`403` usually means not ready yet (or URL expired)

When errors include a JSON body with an `error` field, display/log it; otherwise log the response text.
