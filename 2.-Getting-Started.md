This page will walk you through the installation and initial setup of Aye Chat.

### Prerequisites

Before you begin, ensure you have the following installed:
- Python (3.9 or newer required)
- `pip` (Python's package installer)

### Step 1: Installation

To install open your terminal and run the following
command:

```bash
pip install ayechat
```

This command downloads and installs the `aye` command-line tool along with all its necessary dependencies. Once the
installation is complete, you can verify it by checking the version:

```bash
aye --version
```

### Step 2: Authentication
To use Aye Chat, you need to authenticate with the backend service.

1.  **Obtain a Personal Access Token**.
 > Sign in to [aye chat](https://ayechat.ai/) -> `Settings` -> `Developer Settings` 

2.  **`login` to the CLI**:

    ```bash
    aye auth login
    ```
3.  **Enter your personal access token.**
    >This command securely stores your token in a local configuration file (`~/.ayecfg`), so you won't have to enter it
again. Upon successful login, Aye Chat also downloads the necessary plugins for your account.



### Step 3: Start Your First Session

With installation and authentication complete, you're ready to begin.

1.  **Navigate to Your Project Directory**:

    ```bash
    cd /path/to/your/project
    ```

2.  **Start the Chat**:

    ```bash
    aye chat
    ```

Aye Chat will automatically scan your project, detect the most common source file types (e.g., `*.py`, `*.js`), and load them as context.

Upon success you will see the below welcome message:

```text
Plugins loaded: auto_detect_mask, completer, local_model, offline_llm, shell_executor, slash_completer
╭────────────────────────────── First-Time User Tutorial ──────────────────────────────╮
│ Welcome to Aye Chat! This is a quick 4-step interactive tutorial to get you started. │
╰──────────────────────────────────────────────────────────────────────────────────────╯
```
### What's Next?

You are now set up and ready to go!

- Follow the quick tutorial to learn the basic workflow of Aye Chat.
- Explore **snapshot management** to safely apply suggestions with `aye snap history` and `aye snap restore`.
- Type `help` in the chat to see a full list of interactive commands.

Refer to the "Commands" section of this documentation for a deeper dive into Aye Chat's
features.