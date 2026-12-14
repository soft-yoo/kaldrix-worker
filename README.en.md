# Kaldrix Agent Worker · Beta

[Home](https://github.com/soft-yoo/kaldrix-worker) · [Polski](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.pl.md) · **English** · [Releases](https://github.com/soft-yoo/kaldrix-worker/releases)

Connect your computer to your private agent in Kaldrix. Check that you can open **Tools → Agents**
and that your company has enabled connections in **Settings → Company → MCP server**.

[Connect MCP](https://kaldrix.pl/help/mcp-quick-start) · [Set up an agent step by step](https://kaldrix.pl/help/local-agent)

## 1. Install Kaldrix Agent Worker

**Using a version older than 0.1.2?** Press Ctrl+C to stop the worker and run the installation command again.

**Start from your profile.** You need a paid Claude plan (Pro or Max) for Claude Code, or a paid ChatGPT plan
(Plus, Pro or Business) for Codex CLI. In [Kaldrix → Agents](https://app.kaldrix.pl/ai), select **Connect computer**
for your agent and copy the installation command. Paste it into your terminal and confirm **Continue? [Y/n]** once.
The terminal guides you through six steps: it downloads the agent, installs Claude Code or Codex with the vendor’s official
installer if needed, asks you to sign in, connects MCP with the Kaldrix plugin and opens the approval in your browser.
You only sign in twice: to your AI program and to Kaldrix. Then the computer connects on its own, without typing a code.
Finally, choose whether to use autostart.
If something fails, the terminal shows a command that continues from where it stopped.

**Installation without a profile.** The commands below detect Codex CLI or Claude Code and help you set up MCP.
Use the `connect` command from the app to pair your profile later. To skip profile and MCP setup, add
`-NoSetup` on Windows or `--no-setup` on macOS and Linux.

Paste the **entire command** for your system. The installer verifies the signature on the file list
and checks the program’s checksum. It installs the worker for your user account without npm, Node.js or Bun.
To keep your current `PATH`, add `-NoPath` on Windows or `--no-path` on macOS and Linux.

### Windows · PowerShell

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://kaldrix.pl/agent/install.ps1 | iex"
```

### macOS and Linux · Terminal

You need Bash, curl and OpenSSL. The install command works in Bash, Zsh and fish. The later `connect`, `setup` and `run` commands copied from Kaldrix use Bash syntax: in fish, run `bash` first.

```bash
curl -fsSL https://kaldrix.pl/agent/install.sh | sh
```

To pass options, add them after `sh -s --`, for example
`curl -fsSL https://kaldrix.pl/agent/install.sh | sh -s -- --no-setup`. On Windows use
`powershell -ExecutionPolicy ByPass -c "& ([scriptblock]::Create((irm https://kaldrix.pl/agent/install.ps1))) -NoSetup"`.
The short script downloads the signed installer from [Releases](https://github.com/soft-yoo/kaldrix-worker/releases/latest),
which checks the signature and checksum before it saves the program.
The installer shows download progress for the program (about 100 MB).

### After installation

**Open a new terminal** and run `kaldrix-agent-worker --version`. If your terminal can’t find the
command, use the full path from the app or run the command the installer printed to set `PATH`.
If your computer is already connected, [start your agent](#run).

### What happens if I paste the command again?

Starting with installer 0.1.3, the same command installs or updates the worker.
Installer 0.1.2 may print `installed` again and replace the file in the same folder.

- **`already up to date`** means you already have this version. The installer skips the worker download. You can still finish setup.
- **`Update Kaldrix Agent Worker from … to …?`** shows both versions. Wait for tasks to finish and stop the worker. Type `y` to update or press Enter to keep your current version.
- **`Replace the existing worker`** means the installer could not identify the file. If you’re unsure, press Enter.

Updates keep your profiles. Restart the worker to use the new version.
If you’re connecting this computer for the first time, select **Connect computer → Already installed** and paste the `connect` command from your profile.

<a id="mcp"></a>

## 2. Sign in and connect to Kaldrix MCP

Choose **one** program from the table. Click its name and follow the installation guide.
Open a new terminal. Signing in to the desktop app alone isn’t enough.

| Program and installation | Check version | Sign in | Check sign-in |
| --- | --- | --- | --- |
| [Codex CLI](https://developers.openai.com/codex/cli/) | `codex --version` | `codex login` | `codex login status` |
| [Claude Code](https://code.claude.com/docs/en/setup) | `claude --version` | `claude auth login` | `claude auth status` |

1. In **Tools → Agents**, select **Add an agent** or tap **+** on your phone. Name your agent, choose the program and describe how the agent should work. Select **Save and connect computer**, or **Connect computer** for an existing profile.
2. Select your system and **Already installed**. Copy the entire `connect` command into your terminal. It includes the full path, profile ID and either `--provider codex` or `--provider claude`.
3. Sign in to your AI program. If the [Kaldrix plugin](https://github.com/soft-yoo/kaldrix-mcp-plugins) is missing, you can agree to install it in the terminal. It adds instructions. You can also use MCP without it.
   - **Codex CLI** may ask for a separate folder if it finds global instructions in `AGENTS.md`. Sign in again there. If device sign-in is enabled on your OpenAI account, you can append `--device-auth` to the command. Only enter the Codex sign-in code on the OpenAI website.
   - **Claude Code** can start MCP sign-in from the terminal. With older versions, run `claude` in a second terminal, enter `/mcp`, select the server shown and return to the first terminal.
4. If the MCP connection is missing, confirm the server addition. Choose the **same Kaldrix account and company** in your browser and in the app.
5. Within 10 minutes, open your profile in [Kaldrix](https://app.kaldrix.pl/ai) and enter the eight characters from **your own terminal** in **Code from your terminal**. Select **Check code**. Check the program and operating system. If you don’t recognize them, select **Deny**.
6. For a basic chat, leave just messages and replies enabled. To attach data, select the categories you need, for example **Estimates** and optionally **Prices**. Select **Allow and connect**. Keep the terminal open. It picks up your approval automatically.

**Older pairing method.** Select **Connect manually**. In version 0.1.2 or later, use the command with `--manual`. Omit this option in older versions. When the terminal asks, generate a code in the app and paste it into the terminal. This uses your MCP permissions without an additional choice of device scopes. [Missing MCP access?](#access)

<a id="run"></a>

## 3. Start your agent

At the end of setup the terminal asks about autostart. **Y** runs the agent in the background each time you sign in
(Linux: a systemd user service, macOS: a LaunchAgent, Windows: Task Scheduler). **n** runs it in this window — leave it open.
You can turn autostart on or off later with `kaldrix-agent-worker autostart on|off --profile …` from **Start the agent**.
Without autostart, copy the `run` command from there and leave the window open.
If you allowed estimates, wait for **Online**, open an estimate and select **My agents → Attach estimate**.
Check the name and ask “Which items should I check before sending this quote?”

Only you can see your profile and chats in Kaldrix. Your AI provider receives your message,
instructions, recent messages and the details you attach. The agent can read up to the first 50
estimate rows. It can see prices only if you belong to the company’s team and have access to prices.
The agent can suggest improvements but cannot change data in Kaldrix.

## AI tasks

1. When connecting your computer, select **Tasks**. Open the agent icon and choose **AI tasks**.
2. Select **Add task** or **Choose from board**. Open a saved task, choose **Ask an agent** and send a question such as “Which measurements are still missing?”
3. Under **AI tasks**, choose **Continue** to return to the conversation. Only you can see the conversation and the **AI** label. The task keeps its assignee.
4. To share findings, choose **Open task → Continue → Insert into comment**. Review the draft. Only **Add comment** shares it with people who can access the task.

<a id="access"></a>

## If you can’t approve access

The command from your profile detects approval given for another company and opens it again — choose the company with your agent profile.
If that doesn’t help, or you use `connect`:

1. Press Ctrl+C to stop `connect`. Run the command shown below the missing MCP access message. If you use an example below, choose your program and replace `roof` with the value after `--profile` in the app.

   **Codex CLI**
   ```text
   kaldrix-agent-worker setup codex --server https://api.kaldrix.pl/core-service --profile roof --reauthorize
   ```

   **Claude Code**
   ```text
   kaldrix-agent-worker setup claude --server https://api.kaldrix.pl/core-service --profile roof --reauthorize
   ```

2. Confirm you want to reconnect. Select the correct account and company in your browser. In older versions of Claude Code, use `/mcp`.
3. Run the entire `connect` command from the app again. Enter the new terminal code in Kaldrix.

## Chats and access expiry

- **Queue** shows current work and waiting requests. Choose **Open chat** or **New chat**.
- **More → End chat** stops its requests and moves the chat to **History → Archive**. Select **Restore** to continue. Canceled requests stay canceled. **More → Delete chat** permanently removes the messages after confirmation.
- Open **Computer** to check the operating system and expiry date. Select **Access** to review permissions. New connections last 30 days. When access expires or you want to change permissions, choose **Disconnect computer**, then **Connect computer**. Run the new `connect` command. The `reload` command checks the current status without renewing access.
- Disconnecting keeps your chats. **Edit → Delete agent** removes the profile, chats and queue. At its next check the running worker stops and attempts a desktop notification. You also see a terminal message. Your AI account and its separate MCP connection stay unchanged.

## Manual MCP setup

Skip this section if your account is already connected. Add the server only once.

### [Codex CLI](https://developers.openai.com/codex/mcp/)

If Codex uses a separate folder for your agent, use the `connect` wizard. For a regular profile,
run `codex mcp list`. If Kaldrix is missing, add the server.

```text
codex mcp add kaldrix --url https://api.kaldrix.pl/mcp
```

If no sign-in window opens, run `codex mcp login kaldrix`. Approve access in your browser.
Check the connection with `codex mcp list`.

### [Claude Code](https://code.claude.com/docs/en/mcp)

Run `claude mcp get kaldrix`. If the server is missing, add it.

```text
claude mcp add --transport http --scope user kaldrix https://api.kaldrix.pl/mcp
```

Run `claude`, enter `/mcp`, select `kaldrix` and approve access in your browser.
Run `claude mcp get kaldrix` again to check.

If the server uses a custom name, set `KALDRIX_CLAUDE_MCP_NAME` to that name in the terminal you use for the worker. It will check only that entry.

### Kaldrix plugin for Codex and Claude Code (optional)

MCP connects the program to Kaldrix. The plugin gives AI guidance for projects and estimates.
You still approve access in your browser. When connecting to kaldrix.pl, worker 0.1.2 can offer to
install the plugin from [GitHub](https://github.com/soft-yoo/kaldrix-mcp-plugins).

**If the wizard offers to install from the worker**, the plugin is included. You can install it without npm or downloading from GitHub. It helps you work directly in the terminal. For requests from the app, the agent uses only the information shared with it, without plugins or tools.

**Updating the bundled plugin.** Run `kaldrix-agent-worker update check`, then `kaldrix-agent-worker update`. Follow the instructions to run the downloaded installer. Choose one command below and replace `roof` with the value after `--profile` in the app.

```text
kaldrix-agent-worker setup codex --server https://api.kaldrix.pl/core-service --profile roof
kaldrix-agent-worker setup claude --server https://api.kaldrix.pl/core-service --profile roof
```

If the worker includes a newer plugin, review the versions. After confirming, restart your AI program. You do not need to disconnect the computer. Existing GitHub marketplaces stay in place.

**Installing from GitHub.** Skip these commands if the wizard installed the plugin. For a separate Codex home, use the wizard.
For manual setup, choose only your program. If you already have a `kaldrix` marketplace, check its
source with `codex plugin marketplace list --json` or `claude plugin marketplace list --json`.
Skip the marketplace add command. Claude Code users can also keep the
[official Claude marketplace for Kaldrix](https://github.com/soft-yoo/kaldrix-claude-plugin).
If you do not recognize the source, stop the installation.

**Codex CLI**

```text
codex plugin marketplace add soft-yoo/kaldrix-mcp-plugins
codex plugin add kaldrixprod@kaldrix
codex plugin list --json
```

**Claude Code**

```text
claude plugin marketplace add soft-yoo/kaldrix-mcp-plugins
claude plugin install kaldrixprod@kaldrix
claude plugin list --json
```

Look for `kaldrixprod@kaldrix` in the list and start a new session.
[How to update the plugin](https://github.com/soft-yoo/kaldrix-mcp-plugins#how-to-update).
Worker 0.1.2 and the GitHub plugin are updated separately.

### Cursor CLI and MCP

If `cursor-agent --version` reports a supported Grok Build version, sign in with `cursor-agent login`.
Run `kaldrix-agent-worker setup cursor --server https://api.kaldrix.pl/core-service` and follow the terminal instructions.
This helps you add MCP to the CLI. Personal chats with a Kaldrix agent require Codex CLI or Claude Code.

## Resuming work and updating

Replace `roof` with the profile ID from the app.

| Action | Command |
| --- | --- |
| Show help | `kaldrix-agent-worker help` |
| Run MCP setup again | `kaldrix-agent-worker onboard` |
| Check status | `kaldrix-agent-worker status --profile roof` |
| Check setup | `kaldrix-agent-worker doctor --profile roof` |
| Resume work | `kaldrix-agent-worker run --profile roof` |
| Switch programs | `kaldrix-agent-worker provider claude --profile roof` or `kaldrix-agent-worker provider codex --profile roof` |
| Check for updates | `kaldrix-agent-worker update check` |
| Download a verified installer | `kaldrix-agent-worker update` |
| Disconnect the computer | `kaldrix-agent-worker disconnect --profile roof` |

After `update`, run the installation command it prints. Before switching programs, wait for pending
tasks to finish and connect the other program to Kaldrix MCP for the same company.

Each profile can connect to one computer. Closing the terminal stops the worker.
To revoke access, select **Computer → Disconnect computer** in Kaldrix, even if your computer is offline.
