## Aye Chat for Windows: Installer Guide

This guide provides instructions for installing Aye Chat on Windows using the official installer. This is the recommended
method for most Windows users as it requires no manual configuration.

### Why Use the Installer?

While Aye Chat can be installed via `pip`, the Windows installer provides a more streamlined experience:

- **No Python Required**: The installer is a standalone package that includes everything needed to run Aye Chat. You do not
need to have Python installed on your system.
- **Automatic PATH Configuration**: The installer automatically adds Aye Chat to your system's PATH, so you can run the `aye`
command from any terminal.
- **Convenient Shortcuts**: It provides options to create a desktop shortcut and a Windows Explorer context menu item for
easily launching Aye Chat.
- **No Admin Rights Needed**: The application is installed in the user's local directory (`%LOCALAPPDATA%`), which does not
require administrator privileges.

### Installation Steps

1.  **Download the Installer**
    -   Navigate to the (https://github.com/acrotron/aye-chat/releases/latest).
    -   Download the file named `aye-chat-X.X.X-setup.exe` (where X.X.X is the version number).

2.  **Run the Installer**
    -   Double-click the downloaded `.exe` file to start the setup wizard.

3.  **Setup Wizard**
    -   **Select Destination Location**: You can accept the default location. It installs per-user, so no admin rights are needed.
    -   **Select Additional Tasks**: You will be presented with several options:
        -   `Add the application directory to your PATH`: **Recommended**. This allows you to run `aye` from any command
prompt.
        -   `Create a desktop shortcut`: Check this if you want an icon on your desktop.
        -   `Add 'Open Aye Chat here' to folder context menu`: **Recommended**. This lets you right-click any folder and start an Aye Chat session in that directory.
    -   **Ready to Install**: Review your choices and click "Install".
    -   **Finish**: Once the installation is complete, you can click "Finish".

### How to Use Aye Chat

After installation, you can start Aye Chat in several ways:

-   **From any Terminal**:
    Open Command Prompt, PowerShell, or Windows Terminal and simply cd to your root directory and type: `aye chat`

-   **From the Context Menu**:
    Right-click on any project folder in Windows Explorer and select **"Open Aye Chat here"**.(You might have to select 'Show More Options' to see Aye Chat)

-   **From the Desktop Shortcut**:
    If you created a desktop shortcut, double-clicking it will open a terminal and start Aye Chat in your user home directory.

### Updating Aye Chat

To update to a newer version, download the latest installer from the releases page and run it. It will automatically overwrite
the previous version with the new one.

### Uninstallation

You can uninstall Aye Chat at any time through the Windows "Add or remove programs" settings.

-   Open **Settings** > **Apps** > **Apps & features**.
-   Find "Aye Chat" in the list and select "Uninstall".

**Note**: The uninstaller will remove the application files, but it will **not** delete your user data stored in
`C:\Users\<YourUser>\.aye\`. This directory contains your configuration, chat history, and file snapshots. You can safely
delete this folder manually if you want to perform a completely clean reinstall.