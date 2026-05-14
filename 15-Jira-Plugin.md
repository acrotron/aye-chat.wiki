# Jira Plugin

The **Fetch Jira** plugin for Aye Chat allows you to seamlessly integrate Jira issues directly into your AI coding sessions. By simply pasting a Jira issue URL the plugin fetches the issue's details (title, description, status, assignee, and comments) and injects them into the chat context.

## Features
- **URL Auto-Detection**: Automatically detects Jira URLs in your prompts and fetches the issue data.
- **Rich Context**: Injects issue descriptions, acceptance criteria, statuses, and recent comments directly into the LLM context.
- **Zero-Friction**: Works seamlessly alongside your codebase RAG context.

Typical use cases:

`https://company.atlassian.net/browse/XXX-30 summarize this ticket and propose implementation steps`

`https://company.atlassian.net/browse/PROJ-25 triage blockers`

## Configuration

To use the Fetch Jira plugin, you need to configure your Jira workspace URL and authentication credentials. Add the following to your `~/.ayecfg` file or set them as environment variables:

### Via `~/.ayecfg`
```
jira_email = your-email@company.com
jira_token = your-atlassian-api-token
```

### Via Environment Variables
```bash
export AYE_JIRA_EMAIL="your-email@company.com"
export AYE_JIRA_TOKEN="your-atlassian-api-token"
```

*Note: You can generate an Atlassian API token from your [Atlassian Account Settings](https://id.atlassian.com/manage-profile/security/api-tokens).*

## Usage

### Auto-Detection (URL)
Simply paste a Jira URL into your chat prompt. The plugin will intercept the URL, fetch the issue, and append the data to your prompt behind the scenes.

```text
(ツ» fix the bug described in https://your-domain.atlassian.net/browse/PROJ-123
```
### Extracted Data
The plugin retrieves the following fields from a Jira ticket to feed into the AI context:
- **Key & URL**
- **Summary & Description**
- **Status**
- **Assignee & Reporter**
- **Priority**
- **Labels**
- **Comments** (Author, body, and creation date)

## Troubleshooting
- **HTTP 401/403 Unauthorized**: Ensure your API token is valid and that your email matches the one associated with the token.
- **HTTP 404 Not Found**: Verify that the issue key is correct and that you have permission to view the project.


## Privacy & security
- The plugin never prints or logs your JIRA token or `Authorization` header.
- Requests go directly from your machine to your JIRA instance — Aye Chat does not proxy them.
- Respect your organization's policy for API tokens; prefer environment variables over storing tokens in `~/.ayecfg`.

