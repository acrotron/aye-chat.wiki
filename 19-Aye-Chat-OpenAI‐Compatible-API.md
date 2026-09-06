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
        "content": "Why don't skeletons fight each other? They don't have the guts."
      },
      "finish_reason": "stop"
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

The endpoint supports these chat-completion fields:

- `model`
- `messages`
- `temperature`
- `max_tokens`
- `top_p`
- `stop`
- `response_format`
- `tools`
- `tool_choice`

Supported message roles are:

- `system`
- `user`
- `assistant`
- `tool`

Message `content` must be a string, except assistant messages with `tool_calls`, where `content` may be `null` or omitted.

The backend may sanitize or fall back from a requested model to an allowed model according to Aye model policy.

### Unsupported request fields

The following options are rejected:

- `stream: true`
- `functions`
- `function_call`
- multimodal message content arrays
- unrecognized message roles

Use `tools` and `tool_choice` instead of legacy `functions` and `function_call`.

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

## Tool calling

Tool calling is supported as **pass-through with client-side execution**.

Aye Chat forwards `tools` and `tool_choice` to the upstream provider and returns any provider-generated `tool_calls` to the client. Aye Chat does **not** execute tools on the server. Your application is
responsible for running the requested function and sending the result back in a follow-up request.

This differs from tool calling inside the `aye chat` CLI, where tools may execute locally in your terminal workspace.

### Tool request

```bash
curl https://api.ayechat.ai/v1/chat/completions \
  -H "Authorization: Bearer <aye-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "x-ai/grok-4.20",
    "messages": [
      {"role": "user", "content": "What is the weather in Boston?"}
    ],
    "tools": [
      {
        "type": "function",
        "function": {
          "name": "get_weather",
          "description": "Get the current weather for a city.",
          "parameters": {
            "type": "object",
            "properties": {
              "city": {"type": "string"}
            },
            "required": ["city"]
          }
        }
      }
    ],
    "tool_choice": "auto"
  }'
```

### Tool-call response

If the model chooses to call a tool, the response contains `tool_calls` and usually has `finish_reason: "tool_calls"`:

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
        "content": null,
        "tool_calls": [
          {
            "id": "call_abc123",
            "type": "function",
            "function": {
              "name": "get_weather",
              "arguments": "{\"city\":\"Boston\"}"
            }
          }
        ]
      },
      "finish_reason": "tool_calls"
    }
  ],
  "usage": {
    "prompt_tokens": 84,
    "completion_tokens": 19,
    "total_tokens": 103
  }
}
```

`function.arguments` is a JSON-encoded string. Parse and validate it before executing your function.

### Returning tool results

After your client executes the tool, send a second request containing the conversation so far, including the assistant tool call and a `tool` message with the matching `tool_call_id`:

```bash
curl https://api.ayechat.ai/v1/chat/completions \
  -H "Authorization: Bearer <aye-token>" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: weather-turn-2" \
  -d '{
    "model": "x-ai/grok-4.20",
    "messages": [
      {"role": "user", "content": "What is the weather in Boston?"},
      {
        "role": "assistant",
        "content": null,
        "tool_calls": [
          {
            "id": "call_abc123",
            "type": "function",
            "function": {
              "name": "get_weather",
              "arguments": "{\"city\":\"Boston\"}"
            }
          }
        ]
      },
      {
        "role": "tool",
        "tool_call_id": "call_abc123",
        "content": "{\"temp_f\":54,\"conditions\":\"light rain\"}"
      }
    ],
    "tools": [
      {
        "type": "function",
        "function": {
          "name": "get_weather",
          "description": "Get the current weather for a city.",
          "parameters": {
            "type": "object",
            "properties": {
              "city": {"type": "string"}
            },
            "required": ["city"]
          }
        }
      }
    ]
  }'
```

The model can then produce a normal assistant answer based on the tool result.

### `tool_choice`

Supported values:

- `"none"` - the model should not call tools
- `"auto"` - the model decides whether to call tools
- `"required"` - the model must call at least one tool
- `{"type":"function","function":{"name":"..."}}` - force a specific function

`tool_choice` requires a non-empty `tools` list. A forced function name must be declared in `tools`.

### Tool validation and limits

Aye Chat validates tool shape before forwarding the request:

- Maximum `128` tools per request
- Maximum serialized `tools` size of `128,000` bytes
- Tool `type` must be `"function"`
- Function names must be non-empty and unique
- `function.parameters`, when provided, must be an object
- `tool_choice` requires a non-empty `tools` list
- Forced `tool_choice.function.name` must exist in `tools`
- Assistant `tool_calls[].function.arguments` must be a string
- `tool` messages require `tool_call_id`
- `tool_call_id` must match a preceding assistant `tool_calls` entry

`tools: []` is treated as if `tools` were omitted.

A single assistant response may contain multiple tool calls. Execute each one client-side and send one `tool` message per call.

Model support for tools varies. If a selected model does not support tool calling, it may answer normally instead of returning `tool_calls`.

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

For tool loops, use a **new `Idempotency-Key` for each turn**. Reusing the same key for a later tool-result request will replay the earlier response instead of advancing the conversation.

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

Tool-calling example:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.ayechat.ai/v1",
    api_key="<aye-token>",
)

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get the current weather for a city.",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {"type": "string"}
                },
                "required": ["city"],
            },
        },
    }
]

messages = [
    {"role": "user", "content": "What is the weather in Boston?"}
]

completion = client.chat.completions.create(
    model="x-ai/grok-4.20",
    messages=messages,
    tools=tools,
    tool_choice="auto",
)

assistant_message = completion.choices[0].message

if assistant_message.tool_calls:
    messages.append(assistant_message)

    for tool_call in assistant_message.tool_calls:
        # Execute your function locally. Aye Chat does not run it.
        tool_result = run_my_tool(tool_call.function.name, tool_call.function.arguments)
        messages.append({
            "role": "tool",
            "tool_call_id": tool_call.id,
            "content": tool_result,
        })

    completion = client.chat.completions.create(
        model="x-ai/grok-4.20",
        messages=messages,
        tools=tools,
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

Tool-calling example:

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.ayechat.ai/v1",
  apiKey: "<aye-token>",
});

const tools = [
  {
    type: "function",
    function: {
      name: "get_weather",
      description: "Get the current weather for a city.",
      parameters: {
        type: "object",
        properties: {
          city: { type: "string" },
        },
        required: ["city"],
      },
    },
  },
];

const messages = [
  { role: "user", content: "What is the weather in Boston?" },
];

let completion = await client.chat.completions.create({
  model: "x-ai/grok-4.20",
  messages,
  tools,
  tool_choice: "auto",
});

const assistantMessage = completion.choices[0].message;

if (assistantMessage.tool_calls?.length) {
  messages.push(assistantMessage);

  for (const toolCall of assistantMessage.tool_calls) {
    // Execute your function locally. Aye Chat does not run it.
    const toolResult = await runMyTool(toolCall.function.name, toolCall.function.arguments);
    messages.push({
      role: "tool",
      tool_call_id: toolCall.id,
      content: toolResult,
    });
  }

  completion = await client.chat.completions.create({
    model: "x-ai/grok-4.20",
    messages,
    tools,
  });
}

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
- Tool schemas are sent to the provider and count as input tokens.
- Each turn of a tool loop is a separate chat-completion request and is billed separately.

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
| `UNSUPPORTED_OPTION` | Unsupported option such as streaming, legacy function calling, or multimodal content |
| `INVALID_REQUEST` | Malformed request, invalid tool schema, or invalid message sequence |
| `IDEMPOTENCY_IN_PROGRESS` | A request with the same `Idempotency-Key` is still running |
| `LIMIT_REACHED` | Billing or usage limit reached |
| `TIER_RESTRICTION` | Requested model is not allowed for the user's tier |
| `RATE_LIMITED` | Request was rate limited |
| `UPSTREAM_ERROR` | Provider call failed |
| `UPSTREAM_USAGE_MISSING` | Provider response did not include usable token usage |
| `BILLING_CHARGE_FAILED` | Provider succeeded but billing charge failed |

