This page provides solutions to common problems you might encounter while using Aye Chat. If your issue is not listed
here, consider adding it to our [GitHub](https://github.com/acrotron/aye-chat/issues).

---

## Troubleshooting

### Windows 'aye' is not recognized Issue
**Symptom:**
You receive a `'aye' is not recognized as an internal or external command` error when trying to use 'aye chat' or 'aye auth login'.

**Cause:**
When Python is installed on Windows, its `Scripts` directory (where `pip`-installed CLI tools land) is not always added to `PATH`. This is a known Python-on-Windows limitation and affects many tools beyond just Aye Chat.

**Solution:**
**Use the Windows Installer (Recommended):** The easiest fix is to avoid the problem entirely is by using the official installer, which handles PATH setup automatically.   

- Download [aye-chat-setup.exe](https://github.com/acrotron/aye-chat/releases/latest/download/aye-chat-setup.exe)
- Run the installer
- When prompted, keep **"Add the application directory to your PATH"** checked
- Open a new terminal and type `aye chat`

See more at [Windows Installer](https://github.com/acrotron/aye-chat/wiki/03-Windows-Installer).

### Authentication and Authorization Errors

**Symptom:**
You receive a `403 Forbidden` error, or a message stating "Unauthorized: the stored token is invalid or missing."

**Cause:**
Your personal access token is either missing, incorrect, expired, or being overridden by an invalid environment
variable.

**Solution:**

1.  **Re-authenticate:** The simplest fix is to log in again. This will prompt you for a new token and also re-download
any necessary plugins.
    ```bash
    aye auth logout
    aye auth login
    ```

2.  **Check Environment Variables:** The `AYE_TOKEN` environment variable takes precedence over the stored token file
(`~/.ayecfg`). Ensure it is not set to an invalid value.
    ```bash
    echo $AYE_TOKEN
    ```
    If it's set, either `unset AYE_TOKEN` or update it with a valid token.

### Context is Too Large or API Calls are Slow

**Symptom:**
Chat responses are very slow, time out, or the AI's suggestions seem incomplete or confused. This often happens in large repositories.

**Cause:**
The context sent to the AI — which includes the content of all matched source files — is too large. Each AI model
has a maximum prompt size. When the project is large, Aye Chat uses RAG (vector search) to select
relevant files, but the combined payload may still exceed limits for large files.

**Solution:**

Reduce the number and size of files sent as context. Here are the most effective methods:

1.  **Use `.ayeignore`:** This is the best way to exclude irrelevant files and directories. Create a file named `.ayeignore` in your project's root directory and add patterns for files you want to exclude, just like a `.gitignore` file.

    ```gitignore
    # .ayeignore

    # Exclude large dependency directories
    node_modules/
    vendor/

    # Exclude build artifacts and logs
    dist/
    build/
    *.log

    # Exclude large data or asset files
    assets/large_models/
    ```
2.  **Specify a Subdirectory:** Start your chat session from a more focused subdirectory of your project.

3.  **Switch to a higher-capacity model:** Each model has its own context size limit. If you are using a smaller model, switching to one with a higher (e.g., Gemini or Claude) will allow more files to be included. Use `model` inside the chat to switch.

### Starting a New Chat Session

**Symptom:**
The AI seems stuck on a previous topic or confused by the ongoing conversation history.

**Cause:**
Aye Chat persists context for the current chat. This context can sometimes become irrelevant.

**Solution:**

Use the `new` command inside the interactive chat. This will reset the conversation history and start a fresh session with the AI. If you are using a local or offline LLM endpoint, `new` also clears the local `.aye/chat_history.json` file.

```text
(ツ» new
✅ New chat session started.
(ツ»
```

### Incorrect Files are Included in the Context

**Symptom:**
The AI doesn't seem to be aware of a specific file, or it's analyzing the wrong set of files. The `Session context:` line at the start of the chat shows an unexpected file mask.

**Cause:**
1. The automatic file mask detection may not have picked up the correct file types.
2. The file you want is being excluded by a pattern in `.gitignore`, `.ayeignore`, or because it is in a hidden
  directory (e.g., `.config/`).
3. The RAG index may be stale — if a file was added recently, the background index may not yet have processed it.

**Solution:**

1.  **Use `@filename` or `with` for immediate inclusion:** The fastest fix is to reference the file directly in
    your prompt, bypassing RAG entirely.
    ```text
    (ツ» @src/config.py explain this file
    (ツ» with src/config.py: set DEBUG to False
    ```
    Both forms support wildcards (`@src/*.py`, `with src/*.py:`).

2.  **Manually set the file mask:** Explicitly tell Aye Chat which files to look for using the `--include` / `-i`
    flag.
    ```bash
    aye chat --include "*.py,*.html,*.css"
    ```
3.  **Check ignore files:** Review your project's `.gitignore` and `.ayeignore` files to ensure they are not
    accidentally excluding the files you need.

4.  **Wait for RAG index to rebuild:** If the file was added recently, the background indexer may not have
    processed it yet. You can use `@filename` as an immediate workaround while the index catches up. The index
    rebuilds automatically in the background each session.


### Plugin Features Not Working (e.g., Completion, Auto-Detect)

**Symptom:**
Features like tab-completion or automatic file mask detection are not working.

**Cause:**
Plugins are downloaded during the `aye auth login` process (`download_plugins.py`). This may have failed due to a
network issue.

**Solution:**

1.  **Re-download plugins** by logging out and back in:
    ```bash
    aye auth logout
    aye auth login
    ```
    This wipes the existing plugin directory (`~/.aye/plugins/`) and downloads all plugins fresh.

2.  **Check your internet connection** if the problem persists. The error message will indicate:
    ```
    Could not download plugins - Network error. Please check your internet connection.
    ```

### Connection Errors

**Symptom:**
You see `TimeoutError` or `httpx.RequestError` messages.

**Cause:**
There is a network issue preventing the CLI from reaching the Aye Chat API.

**Solution:**

1.  **Check your internet connection.**

2.  **Enable debug mode** to get detailed information about what is being sent and received. Run `debug on` inside the chat. Debug output will show the full
    request URL, response status, and payload.
    ```text
    (ツ» debug on
    ```
    Or:
    ```bash
    AYE_DEBUG=on aye chat
    ```

3.  **Firewall or corporate proxy:** Ensure you are not behind a firewall or proxy blocking access to the API. If your organization uses a custom TLS certificate, you may need to disable TLS certificate verification:
    ```bash
    # Set in ~/.ayecfg
    sslverify=off
    ```
    Or via environment variable:
    ```bash
    AYE_SSLVERIFY=off aye chat
    ```
    > ⚠️ Only disable TLS verification on trusted networks.

4.  **Custom API URL:** If you have set a custom API URL via the `AYE_CHAT_API_URL` environment variable, ensure it is correct and reachable. When set, Aye Chat will print `Using custom AYE_CHAT_API_URL: <url>`
    at startup.
    ```bash
    echo $AYE_CHAT_API_URL
    ```

5.  **Polling timeout:** Aye Chat polls for LLM responses for up to **15 minutes** (900 seconds). If the API is under heavy load or your prompt is very large, a `TimeoutError` may occur before the response arrives. Try a smaller prompt or use the `with` command to limit the context to specific files.
---

 ## Getting Help

If you’re experiencing issues with Aye Chat that are not covered in the troubleshooting guide, here are the best ways to get support:

### Report Issues on GitHub

The best way to report bugs or request new features is by creating an issue on our [GitHub](https://github.com/acrotron/aye-chat/issues).
> Before creating a new issue, please search the existing issues to see if your problem has already been reported.

### Visit Us on Discord  

For general inquiries please visit our official [discord](https://discord.gg/UNCcPt2Fb6).