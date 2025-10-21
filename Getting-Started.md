# Getting Started

This page will walk you through the installation and initial setup of Aye Chat.

### Prerequisites

Before you begin, ensure you have the following installed:
- Python (3.9 or newer recommended)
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

#### To use Aye Chat, you need to authenticate with the backend service.

1.  **Obtain a Personal Access Token**:
    Navigate to (https://ayechat.ai) in your web browser, sign in, and generate a new personal access token.

2.  **Run the `login` command**:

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

Aye Chat will automatically scan your project, detect the most common source file
types (e.g., `*.py`, `*.js`), and load them as context.

Upon success you will see the below welcome message:

```text
Session context: *.py,*.js,*.html
Aye Chat – type `help` for available commands, `exit` or Ctrl‑D to quit
(ツ»
```

Now you can ask the AI to write new code, refactor existing functions, or answer questions about your project.

### What's Next?

You are now set up and ready to go!

- Try a **one-shot command** for quick tasks: `aye generate "write a git commit message for the latest changes"`
- Explore **snapshot management** to safely apply suggestions with `aye snap history` and `aye snap restore`.
- Type `help` in the chat to see a full list of interactive commands.

Refer to the "Core Commands" section of this documentation for a deeper dive into Aye Chat's
features.