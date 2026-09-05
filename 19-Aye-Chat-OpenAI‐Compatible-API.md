Aye Chat provides OpenAI-compatible endpoints for chat completions and model discovery.

These endpoints are designed to work with OpenAI-style clients by changing the base URL and using an Aye Chat bearer token.

## Base URL

For the public custom domain, use:

```text
https://api.ayechat.ai
```

Production or other environments may use a different domain.

With the custom domain, the OpenAI-compatible paths are:

```text
/v1/chat/completions
/v1/models
/v1/models/{model}
```

## Authentication

Use an existing Aye token as a bearer token in a request's header:

```http
Authorization: Bearer <aye-token>
```

These endpoints do **not** use OpenAI API keys.


## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/v1/chat/completions` | Create a chat completion |
| `GET` | `/v1/models` | List models visible to the authenticated user |
| `GET` | `/v1/models/{model}` | Get one model by ID |

Model IDs may contain slashes, for example:

```text
x-ai/grok-4.20
```

The single-model route supports that shape:

```text
/v1/models/x-ai/grok-4.20
```

## Chat completions

### Request

```bash
curl https://api.ayechat.ai/v1/chat/completions \
  -H "Authorization: Bearer <aye-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "x-ai/grok-4.20",
    "messages": [
      {"role": "user", "content": "Tell me a joke."}
    ],
    "max_tokens": 128
  }'
```

### Successful response

```json
{
  "id": "openai_...",
  "object": "chat.completion",
  "created": 1700000000,
  "model": "x-ai/grok-4.20",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "..."
      },
      "finish_reason": "Why don't skeletons fight each other?\n\nThey don't have the guts. \ud83d\ude02"
    }
  ],
  "usage": {
    "prompt_tokens": 12,
    "completion_tokens": 8,
    "total_tokens": 20
  }
}
```

The response is intentionally shaped like OpenAI's chat completion response.

### Supported request fields

The endpoint supports the normal basic chat-completion fields:

- `model`
- `messages`
- `temperature`
- `max_tokens`
- `top_p`
- `stop`
- `response_format`

The backend may sanitize or fall back from a requested model to an allowed model according to Aye model policy.

### Unsupported request fields

The following options are rejected:

- `stream: true`
- `tools`
- tool calling / function calling features

Example stream rejection:

```bash
curl https://api.ayechat.ai/v1/chat/completions \
  -H "Authorization: Bearer <aye-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "x-ai/grok-4.20",
    "messages": [{"role":"user","content":"hi"}],
    "stream": true
  }'
```

Expected response:

```json
{
  "error": {
    "message": "...",
    "type": "invalid_request_error",
    "code": "UNSUPPORTED_OPTION"
  }
}
```

## Idempotency

Chat completions support an OpenAI-style `Idempotency-Key` header.

Use this when retrying a request after a network failure or timeout:

```bash
curl https://api.ayechat.ai/v1/chat/completions \
  -H "Authorization: Bearer <aye-token>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: test-openai-idem-001" \
  -d '{
    "model": "x-ai/grok-4.20",
    "messages": [
      {"role": "user", "content": "Reply with one short sentence."}
    ],
    "max_tokens": 64
  }'
```

Behavior:

- The first request invokes the provider and charges usage.
- A repeated request with the same key returns the stored response.
- The repeated request does not create a second billing ledger charge.
- If the original request is still running, the repeated request returns `IDEMPOTENCY_IN_PROGRESS`.

## Models

### List models

```bash
curl https://api.ayechat.ai/v1/models \
  -H "Authorization: Bearer <aye-token>"
```

Successful response:

```json
{
  "object": "list",
  "data": [
    {
      "id": "x-ai/grok-4.20",
      "object": "model",
      "created": 1700000000,
      "owned_by": "x-ai"
    }
  ]
}
```

The returned list is filtered by the authenticated user's tier and model policy.

### Get one model

```bash
curl -sS https://api.ayechat.ai/v1/models/x-ai/grok-4.20 \
  -H "Authorization: Bearer <aye-token>"
```

Successful response:

```json
{
  "id": "x-ai/grok-4.20",
  "object": "model",
  "created": 1700000000,
  "owned_by": "x-ai"
}
```

If the model is not visible to the authenticated user, the endpoint may return:

```json
{
  "error": {
    "message": "...",
    "type": "invalid_request_error",
    "code": "NOT_FOUND"
  }
}
```

## OpenAI SDK usage

Most OpenAI-compatible clients can use Aye Chat by setting the base URL and API key.

Use the Aye token as the API key value.

### Python

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.ayechat.ai/v1",
    api_key="<aye-token>",
)

completion = client.chat.completions.create(
    model="x-ai/grok-4.20",
    messages=[
        {"role": "user", "content": "Tell me a joke."}
    ],
    max_tokens=64,
)

print(completion.choices[0].message.content)
```

### JavaScript / TypeScript

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.ayechat.ai/v1",
  apiKey: "<aye-token>",
});

const completion = await client.chat.completions.create({
  model: "x-ai/grok-4.20",
  messages: [
    { role: "user", content: "Tell me a joke." },
  ],
  max_tokens: 64,
});

console.log(completion.choices[0].message.content);
```

## Billing and usage

Chat completion requests are billed through Aye billing after the upstream provider returns token usage.

Important details:

- The user's Aye token is used to identify the Aye user.
- The user's Aye token is **not** forwarded to OpenRouter.
- Aye backend credentials authenticate the upstream provider call.
- Usage is charged with client value `openai_compat`.
- Completed invocations are recorded for audit and idempotency replay.

The `/v1/models` endpoint does not invoke the LLM provider and does not charge usage.

## Error shape

Lambda-generated errors use an OpenAI-compatible shape:

```json
{
  "error": {
    "message": "...",
    "type": "invalid_request_error",
    "code": "..."
  }
}
```

Common error codes include:

| Code | Meaning |
|---|---|
| `UNAUTHORIZED` | Missing or invalid Aye bearer token |
| `NOT_FOUND` | Endpoint disabled or model not visible |
| `UNSUPPORTED_OPTION` | Unsupported option such as streaming or tools |
| `IDEMPOTENCY_IN_PROGRESS` | A request with the same `Idempotency-Key` is still running |
| `LIMIT_REACHED` | Billing or usage limit reached |
| `TIER_RESTRICTION` | Requested model is not allowed for the user's tier |
| `RATE_LIMITED` | Request was rate limited |
| `UPSTREAM_ERROR` | Provider call failed |
| `UPSTREAM_USAGE_MISSING` | Provider response did not include usable token usage |
| `BILLING_CHARGE_FAILED` | Provider succeeded but billing charge failed |
