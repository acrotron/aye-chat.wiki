The Azure DevOps (ADO) plugin allows Aye Chat to natively understand and fetch context from Azure DevOps work items. When you drop an ADO link into your chat, this plugin intercepts it, fetches the work item's details (including description, state, assignee, and comments), and injects it into the AI's context window.

## Configuration

To use the ADO plugin, you must configure a Personal Access Token (PAT). The PAT must have at least the **Work Items (Read)** scope.

You can configure the plugin using either environment variables or the Aye Chat config file (`~/.ayecfg`).

### Authentication (Required)
- **Environment Variable:** `AYE_ADO_TOKEN`
- **Config File Key:** `ado_token`

*Example `~/.ayecfg`:*
```ini
ado_token = your_personal_access_token_here
```

### SSL Verification (Optional)
Controls whether TLS certificate verification is enforced. Useful if you are behind a corporate proxy with self-signed certificates. Defaults to `on`.
- **Environment Variable:** `AYE_SSLVERIFY`
- **Config File Key:** `sslverify`
- **Valid Values:** `on`, `off`, `false`, `0`, `no`

## Supported URLs

The plugin automatically normalizes various ADO URLs into a canonical format before fetching. You can paste any of the following URL types into your prompt:

*   **Direct Edit URLs:** `https://dev.azure.com/{org}/{project}/_workitems/edit/{id}`
*   **Board URLs:** `https://dev.azure.com/{org}/{project}/_boards/board/...?workitem={id}`
*   **Backlog URLs:** `https://dev.azure.com/{org}/{project}/_backlogs/backlog/...?workitem={id}`
*   **Sprint URLs:** `https://dev.azure.com/{org}/{project}/_sprints/backlog/...?workitem={id}`
*   **Legacy Visual Studio URLs:** `https://{org}.visualstudio.com/{project}/_workitems/edit/{id}`

## Data Extracted

When a valid URL is processed, the plugin fetches the following structured data to provide rich context to the LLM:

*   **Basic Info:** Work Item ID, Title, Description, URL
*   **Status & Type:** State (e.g., Active, Closed), Work Item Type (e.g., Bug, User Story)
*   **People:** Assignee
*   **Organization:** Priority, Area Path, Iteration Path, Tags
*   **History:** Comments (including author, text, and timestamp)

## Technical Details / Resilience

*   **Connection Reuse:** The plugin uses a single HTTP session to fetch both the work item data and its comments, improving speed and reliability.
*   **Windows Compatibility:** Forces HTTP/1.1 to avoid common connection reset issues (`WinError 10054`) on Windows environments.
*   **Automatic Retries:** Built-in exponential backoff (up to 5 attempts) for transient network issues or connection drops.
*   **Graceful Degradation:** If fetching the core work item succeeds but the comments API fails, the plugin will still return the work item data rather than failing entirely.