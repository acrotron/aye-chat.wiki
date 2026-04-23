# Fetch GitHub Issue Plugin

The `fetch_github_issue` plugin allows Aye Chat to retrieve the full context of a GitHub issue directly from the web. By fetching the issue's title, description, state, labels, and comments, the AI assistant can understand bug reports or feature requests without requiring you to copy and paste the text into the terminal.

### Parameters
The full URL of the GitHub issue. Format: `https://github.com/<owner>/<repo>/issues/<number>`

## Usage Examples

You do not need to invoke the plugin manually. Simply mention the GitHub issue URL in your prompt, and the AI will use the plugin automatically.

**Example 1: Fixing a bug**
```bash
(ツ» fix the bug reported in https://github.com/acrotron/aye-chat/issues/42
```
*Aye Chat will fetch the issue details, add them to the prompt, and attempt to fix the problem in your local files.*

**Example 2: Explaining an issue**
```bash
(ツ» summarize what needs to be done for https://github.com/owner/repo/issues/105
```
*In both examples Aye Chat will fetch the issue details, add them to the prompt, and attempt to do what was detailed in the prompt.*

## Data Retrieved
When the plugin successfully fetches an issue, it provides the AI with a structured payload containing:
- **URL and Number**
- **Title**
- **Author**
- **State** (e.g., `open` or `closed`)
- **Body** (The main issue description)
- **Labels**
- **Comments** (Includes the author and text of each comment in the thread)

## Error Handling
The plugin gracefully handles common errors and will report them back to the chat:
- **Invalid URL**: If the provided string does not match the standard GitHub issue URL format.
- **API Errors**: If the repository is private (and inaccessible), or the issue does not exist (returns HTTP status codes like 404).
- **Network Errors**: If there are connectivity or timeout issues (defaults to a 30-second timeout).