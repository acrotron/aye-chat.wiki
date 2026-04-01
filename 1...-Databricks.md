**Aye Chat can use Databricks as an external Large Language Model (LLM) backend through the `local_model` plugin. This allows you to route prompts to a model serving endpoint you manage in your Databricks workspace.**

The integration works by treating the Databricks endpoint as an OpenAI-compatible chat completions API.  [Click here](https://blog.ayechat.ai/blog/2026-03-02-databricks-integration-deep-dive/) to read an in-depth explaination about how Databricks is integrated into Aye Chat.

### Get Started

To enable the Databricks integration, you must configure the following environment variables: 
```bash
export AYE_DBX_API_URL="https://<workspace-host>/serving-endpoints/<endpoint>/invocations"
export AYE_DBX_API_KEY="dapi..."
export AYE_DBX_MODEL="your-model-name" # Optional, but recommended
```

Then, run `aye chat` normally. Aye Chat will automatically detect the environmental variables at runtime.


### Environment Variables

#### Required

*   **`AYE_DBX_API_URL`**
    *   **Description**: The full URL for POSTing chat completion requests to your Databricks model serving endpoint.
    *   **Example**: `https://<workspace-host>/serving-endpoints/<endpoint>/invocations`

*   **`AYE_DBX_API_KEY`**
    *   **Description**: The bearer token used for authorizing requests to the endpoint. This is typically a Databricks Personal Access Token (PAT).

#### Optional

*   **`AYE_DBX_MODEL`**
    *   **Description**: The name of the model to be specified in the API payload. While the plugin defaults to `gpt-3.5-turbo`, this value is simply passed along in the `model` field of the JSON request. Your Databricks endpoint configuration determines which actual model is used for inference.
    *   **Default**: `gpt-3.5-turbo`

### How It Works

The Databricks integration is part of a fallback chain within the `local_model` plugin.

1.  **Invocation**: When you enter a prompt, the `local_model_invoke` command is triggered within the plugin.
2.  **Fallback Logic**: The plugin first checks for a generic OpenAI-compatible endpoint (`AYE_LLM_API_URL`). If that is not configured, it proceeds to check for the Databricks environment variables.
3.  **API Request**: If the Databricks variables are set, the plugin constructs an OpenAI-compatible JSON payload and sends it to your `AYE_DBX_API_URL`.
4.  **Response Handling**: The plugin expects a JSON response and parses the model's generated text from `response["choices"][0]["message"]["content"][0]["text"]`. It then processes this as a standard Aye Chat response, applying file changes if specified.

### Chat History Lifecycle

The plugin maintains a separate chat history in `.aye/chat_history.json` when using an external model.

*   **`new_chat`**: When you start a new session (e.g., via the `new` command), the plugin deletes `.aye/chat_history.json` to ensure a fresh start.
*   **`local_model_invoke`**: For every subsequent prompt, the plugin loads the history from disk, appends the new interaction, and saves it back, maintaining conversation context.

### Troubleshooting

If the integration isn't working, check the following:

*   **Environment Variables**: Are `AYE_DBX_API_URL` and `AYE_DBX_API_KEY` exported correctly in your shell?
*   **Endpoint Compatibility**: Does your endpoint accept OpenAI-style `messages` payloads and a `max_tokens` parameter?
*   **Response Shape**: Does the endpoint response contain a parsable JSON object at the path `result['choices'][0]['message']['content'][0]['text']`?
*   **Enable Logging**: Turn on verbose logging in Aye Chat with `verbose on` and `debug on` to see detailed request and response information.