# Kaldrix Agent Worker · Beta

[Home](https://github.com/soft-yoo/kaldrix-worker) · [Polski](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.pl.md) · **English** · [Releases](https://github.com/soft-yoo/kaldrix-worker/releases)

Connect your computer to your private agent in Kaldrix. Check that you can open **Settings → Integrations → Agents**
and that your company has enabled connections in **Settings → Integrations → MCP server**.

[Connect MCP](https://kaldrix.pl/help/mcp-quick-start) · [Set up an agent step by step](https://kaldrix.pl/help/local-agent)

## 1. Install Kaldrix Agent Worker

**Using a version older than 0.1.2?** Press Ctrl+C to stop the worker and run the installation command again.

**Start from your profile.** You need a paid Claude plan (Pro or Max) for Claude Code, or a paid ChatGPT plan
(Plus, Pro or Business) for Codex CLI. In [Kaldrix → Agents](https://app.kaldrix.pl/ai), select **Connect computer**
for your agent and copy the installation command. Paste it into your terminal and confirm **Continue? [Y/n]** once.
The terminal guides you through six steps: it downloads the agent, installs Claude Code or Codex with the vendor’s official
installer if needed, asks you to sign in, connects MCP with the Kaldrix plugin and opens the approval in your browser.
Sign in to your AI program and Kaldrix. Review the computer’s access separately and select **Allow and connect**.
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
If your computer is already connected, [resume work with the same profile](#worker-restart).

### What happens if I paste the command again?

Starting with installer 0.1.3, the same command installs or updates the worker.
Installer 0.1.2 may print `installed` again and replace the file in the same folder.

- **`already up to date`** means you already have this version. The installer skips the worker download. You can still finish setup.
- **`Update Kaldrix Agent Worker from … to …?`** shows both versions. Wait for tasks to finish and stop the worker. Type `y` to update or press Enter to keep your current version.
- **`Replace the existing worker`** means the installer could not identify the file. If you’re unsure, press Enter.

Updates keep your profiles. [Restart each agent separately](#worker-restart) to use the new version.
If you’re connecting this computer for the first time, select **Connect computer → Already installed** and paste the `connect` command from your profile.

<a id="mcp"></a>

## 2. Sign in and connect to Kaldrix MCP

Choose **one** program from the table. Click its name and follow the installation guide.
Open a new terminal. Signing in to the desktop app alone isn’t enough.

| Program and installation | Check version | Sign in | Check sign-in |
| --- | --- | --- | --- |
| [Codex CLI](https://developers.openai.com/codex/cli/) | `codex --version` | `codex login` | `codex login status` |
| [Claude Code](https://code.claude.com/docs/en/setup) | `claude --version` | `claude auth login` | `claude auth status` |

1. In **Settings → Integrations → Agents**, select **Add an agent** or tap **+** on your phone. Name your agent, choose the program and describe how the agent should work. Select **Save and connect computer**, or **Connect computer** for an existing profile.
2. Select your system and **Already installed**. Copy the entire `connect` command into your terminal. It includes the full path, profile ID and either `--provider codex` or `--provider claude`.
3. Sign in to your AI program. If the [Kaldrix plugin](https://github.com/soft-yoo/kaldrix-mcp-plugins) is missing, you can agree to install it in the terminal. It adds instructions. You can also use MCP without it.
   - **Codex CLI** may ask for a separate folder if it finds global instructions in `AGENTS.md`. Sign in again there. If device sign-in is enabled on your OpenAI account, you can append `--device-auth` to the command. Only enter the Codex sign-in code on the OpenAI website.
   - **Claude Code** can start MCP sign-in from the terminal. With older versions, run `claude` in a second terminal, enter `/mcp`, select the server shown and return to the first terminal.
4. If the MCP connection is missing, confirm the server addition. Choose the **same Kaldrix account and company** in your browser and in the app.
5. If your terminal shows a code, open your profile within 10 minutes in [Kaldrix](https://app.kaldrix.pl/ai) and enter the eight characters from **your own terminal** in **Code from your terminal**. Select **Check code**. Check the program and operating system. If you don’t recognize them, select **Deny**.
6. For a basic chat, leave just messages and replies enabled. Under **What the agent can read**, select the data you need, for example **Estimates**.
   If you see **What the agent can save immediately**, the agent saves routine changes in the areas you select without asking. Select **Deleting and overwriting** and **Restoring from history** separately.
   Select **Allow and connect**. Keep the terminal open. It picks up your approval automatically.

The new options appear when you connect a computer if both the worker and server support them. Updating alone doesn’t extend access. Reconnect the computer to change permissions. With an earlier connection, you still approve each change in the chat.

**Older pairing method.** Select **Connect manually**. In version 0.1.2 or later, use the command with `--manual`. Omit this option in older versions. When the terminal asks, generate a code in the app and paste it into the terminal. With this connection, you approve every change. You can’t grant permission to delete or restore from history. [Missing MCP access?](#access)

<a id="run"></a>

## 3. Start your agent

At the end of setup the terminal checks the connection, shows commands for the profile and asks about autostart. **Y** runs the agent in the background each time you sign in
(Linux: a systemd user service, macOS: a LaunchAgent, Windows: Task Scheduler). **n** runs it in this window — leave it open.
After stopping the agent, select **Resume agent → Start** in its profile. Under **Run in the background**,
choose **Enable**, **Check** or **Disable**. Copy the command and run it in your terminal.
Under **Help and commands → Start**, you can also choose **Run in the background → Enable** (`autostart on`) or **Start the agent in a terminal** (`run`).
Use only one command. With `run`, leave the window open.
If you allowed estimates, wait for **Online**, open an estimate and select **My agents → Attach estimate**.
Check the name and ask “Which items should I check before sending this quote?”

Only you can see your chats and send requests to your agent. A company administrator can see basic profile details and block or unblock the agent. Your AI provider receives your message,
instructions, recent messages, the details you attach and the Kaldrix data the agent reads within your approval.
It can see prices only if you belong to the company’s team and have access to prices.

Kaldrix may automatically include relevant memory entries in your request, such as your preferences, company rules or project agreements.
Your AI provider receives those details too. To skip saved entries, select **Without memory** when starting a chat.
Your provider still receives the profile instructions, recent messages from that chat and any data you attach.

In the profile, select **Connection → Available actions**. The list reflects your company permissions, the access you granted through MCP and the computer’s permissions.
The **No prompt** filter shows what the agent can check or save immediately.
You approve deletions, overwrites, restores from history, actions marked **Data sharing**
and actions that require MCP confirmation, such as changing a service price in a price list.
Under **Changes to approve**, check what the agent will change and who may receive which data.
Select **Approve** or **Reject**. You have 10 minutes to decide. Keep your computer on during that time.

## Private files and history

Open the robot icon in the header. A green dot means at least one computer is online. If no agent is available, choose **Local Agent** or **MCP server**. A sleeping computer can pick up queued work when it wakes up if the connection and the conversation are still valid.

Drop up to four files into a chat or choose **Add files**. PNG, JPG and WebP images can be up to 1 MB each. PDF, XLSX, TXT, Markdown and CSV files can be up to 10 MB each. Send the message to let the agent read the attached files for that request. For example, ask it to compare two quotes and return an XLSX table. The AI provider may receive the contents. Chat files count towards company storage and are visible only to you in **Agent files**.

History appears on the left in expanded chat. On a phone, choose **History**. Use the chat menu to archive, restore or delete a conversation. Kaldrix deletes conversations and their files **30 days after the conversation was created**, including archived chats. Download any results you need before then. In **Agent files**, you can delete a single file once the request is complete. Unsent files expire after 24 hours.

## Optional Blender setup

1. Go to **Settings → Integrations → Agents**, edit your agent and enable **Allow Blender to run** under **Programs on your computer**. Save the profile.
2. Install Blender with offline mode and glTF export support. Stop the previous worker. Use your installation path and replace `roof` with the profile name from the `run` command in the app. Run both commands for your system in the same terminal.

**Linux**

```bash
export KALDRIX_BLENDER_PATH=/usr/bin/blender
kaldrix-agent-worker run --profile roof
```

**Windows PowerShell**

```powershell
$env:KALDRIX_BLENDER_PATH = 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe'
kaldrix-agent-worker run --profile roof
```

3. Ask the agent to create a heat pump casing with a fan as a GLB in Blender. Check the proposed name, dimensions, colors and positions. Choose **Run Blender** or **Reject**. Each export requires your approval.
4. Choose **View model** on the GLB to inspect or download it. **Add to library → Save** creates a separate copy in **Graphics → 3D models** for people with access to company graphics. To use it in a project, choose a project, open it and place the model. Deleting the chat leaves the copy in the library.

The worker supports up to 100 boxes, cylinders and ellipsoids. It allows one minute for export and up to 10 MB for the GLB. Look for an attached GLB to confirm that the model exists. If no proposal appears, check the worker version, profile setting and path. These commands set the variable in the current terminal. A background worker needs the variable in its own environment. To disable Blender, turn off the setting and restart the worker without that variable.

## AI tasks

1. When connecting your computer, select **Tasks**. Open the agent icon and choose **AI tasks**.
2. Select **Add task** or **Choose from board**. Open a saved task, choose **Ask an agent** and send a question such as “Which measurements are still missing?”
3. Under **AI tasks**, choose **Continue** to return to the conversation. Only you can see the conversation and the **AI** label. The task keeps its assignee.
4. To share findings, choose **Open task → Continue → Insert into comment**. Review the draft. Only **Add comment** shares it with people who can access the task.

<a id="access"></a>

## How to check and repair MCP

Check whether `kaldrix-agent-worker --help` lists `mcp check` and `mcp repair`.
The first command checks your AI program, sign-in, MCP on this computer and the optional plugin. It makes no changes.
The second offers the steps you need and checks again. You approve changes in the terminal.

**Working directly in the terminal.** In **MCP server → Connection**, select Codex or Claude Code
and **Check and repair MCP**. This Codex CLI example for kaldrix.pl skips the agent profile.
For Claude Code, replace `--provider codex` with `--provider claude` in both commands.

```text
kaldrix-agent-worker mcp check --provider codex --server https://api.kaldrix.pl/core-service
kaldrix-agent-worker mcp repair --provider codex --server https://api.kaldrix.pl/core-service
```

If needed, the worker offers to install Codex CLI or Claude Code, help you sign in and request approval in your browser.
On kaldrix.pl, you can also install or update the plugin. Skipping that step keeps your access unchanged.

Without a profile, the check can’t confirm access to your company. If the program connects to another
company or your approval has expired, agree to sign in again in the wizard even if the local check
passes. After the repair, start a new chat in your AI program and ask which company it connects to in Kaldrix.

**Your computer is already paired with an agent.** If `run`, `status` or `doctor` asks you to connect to MCP,
keep the computer paired if its access is still valid. Updating the worker won’t renew MCP approval.

1. In **Agents**, select **Resume agent → Repair MCP**. When the agent is online, select **Computer → MCP and plugin**.
2. Select your operating system and **Check MCP**. Run the command from the app. Keep the program, address and `--profile`
   to check the profile’s access in Kaldrix as well.
3. If you need to make changes, select **Repair wizard** and run the `mcp repair` command.
   In version 1.7.0, select **Manual** and use `setup` with `--reauthorize` to renew approval.
   In your browser, choose the account and company for the profile. Approve the permissions you need.
4. When you return to Kaldrix, the app checks this program’s approval for your company again.
   You can also select **Check again**. If access is still denied, check your company membership,
   the AI module and **MCP server → Connection**. After repair, [start the agent](#run) if it’s stopped.

**You’re connecting the computer for the first time.** If setup asks you to approve access again, choose the company with the agent profile.
If `connect` still needs MCP approval, follow the steps below.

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

- In the profile, select **Agent activity → History** to return to a chat. **MCP server → History** shows recorded operations. **Available actions** in the profile lists what the agent can do.
- **Queue** shows current work and waiting requests. Choose **Open chat** or **New chat**.
- **More → End chat** stops its requests and moves the chat to **History → Archive**. Select **Restore** to continue. Canceled requests stay canceled. **More → Delete chat** permanently removes the messages after confirmation.
- Open **Computer** to check the operating system and expiry date. Select **Access** to review permissions. New connections last 30 days. When access expires or you want to change permissions, choose **Disconnect computer**, then **Connect computer**. Run the new `connect` command. The `reload` command checks the current status without renewing access.
- Disconnecting keeps your chats. In your own profile, select **Delete agent** to remove the profile, chats and queue. At its next check the running worker stops and attempts a desktop notification. You also see a terminal message.

### Codex CLI history

Chats with memory turned off require worker 1.9.0 or later. Restart the profile after updating. Kaldrix keeps the messages in that chat and the worker skips saving a Codex CLI session.

By default, the worker doesn’t save sessions for `codex resume`. Copies can contain company data and earlier messages.
Deleting a chat in Kaldrix leaves the copy on the computer.

1. Check that `kaldrix-agent-worker --help` lists `history` and `codex resume --help` shows `--all` and `--include-non-interactive`.
2. In your active Codex profile, select **Help and commands → Codex CLI history**. Run the `history on` command and confirm in your terminal. Use `history status` to check the setting.
3. Send a new message in Kaldrix. Saving starts without restarting the agent, even in existing chats. The worker skips chats with memory turned off, routines and estimate drafts.
4. Run `history open` for this profile. Each request has a separate session. The list includes other sessions in the same Codex folder. A resumed session runs outside Kaldrix and may have different permissions.

`history off` stops further saving. Existing copies stay on the computer. Saving is off after you pair again.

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
You still approve access in your browser. When connecting to kaldrix.pl, the wizard can offer to
install the plugin from [GitHub](https://github.com/soft-yoo/kaldrix-mcp-plugins).

**If the wizard offers to install from the worker**, the plugin is included. You can install it without npm or downloading from GitHub. It helps you work directly in the terminal. For requests from the app, the agent already has this plugin’s guidance and doesn’t need it installed.

**Updating the bundled plugin.** Run `kaldrix-agent-worker update check`, then `kaldrix-agent-worker update`. Follow the instructions to run the downloaded installer. [Check the plugin and open the repair wizard](#access). If your worker doesn’t have `mcp repair`, choose one command below and replace `roof` with the value after `--profile` in the app.

```text
kaldrix-agent-worker setup codex --server https://api.kaldrix.pl/core-service --profile roof
kaldrix-agent-worker setup claude --server https://api.kaldrix.pl/core-service --profile roof
```

If the worker includes a newer plugin, review the versions. After confirming, restart your AI program. You do not need to disconnect the computer.

**GitHub plugin.** `mcp check` uses the marketplace saved on your computer. To check for a newer version on GitHub, run `mcp repair` and agree to refresh the marketplace. You’ll see both versions before approving an update.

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
The worker and the GitHub plugin are updated separately.

### Cursor CLI and MCP

If `cursor-agent --version` reports a supported Grok Build version, sign in with `cursor-agent login`.
Run `kaldrix-agent-worker setup cursor --server https://api.kaldrix.pl/core-service` and follow the terminal instructions.
This helps you add MCP to the CLI. Personal chats with a Kaldrix agent require Codex CLI or Claude Code.

## Resuming work and updating

Replace `roof` with the profile ID from the app.

| Action | Command |
| --- | --- |
| Show help | `kaldrix-agent-worker help` |
| Restore MCP access | [Repair MCP in the profile](#access) |
| Check status | `kaldrix-agent-worker status --profile roof` |
| Open the terminal dashboard | `kaldrix-agent-worker dashboard --profile roof` |
| Check whether Codex saves sessions | `kaldrix-agent-worker history status --profile roof` |
| Check setup | `kaldrix-agent-worker doctor --profile roof` |
| Resume work | `kaldrix-agent-worker run --profile roof` |
| Check autostart | `kaldrix-agent-worker autostart status --profile roof` |
| Switch programs | `kaldrix-agent-worker provider claude --profile roof` or `kaldrix-agent-worker provider codex --profile roof` |
| Check the installed version | `kaldrix-agent-worker --version` |
| Check for updates | `kaldrix-agent-worker update check` |
| Download a verified installer | `kaldrix-agent-worker update` |
| Disconnect the computer | `kaldrix-agent-worker disconnect --profile roof` |

If you see the dashboard control bar, use **Tab** to switch between **Status**, **Access** and **Help**.
**D** checks sign-in, MCP and the optional plugin. **R** refreshes the data and **Q** closes only the dashboard.
Before switching AI programs, wait for tasks to finish and connect the other program to Kaldrix MCP for the same company.

Each profile can connect to one computer. Closing the terminal stops the agent running in that window.
To revoke access, select **Computer → Access → Disconnect computer** in Kaldrix, even if your computer is offline.

<a id="worker-restart"></a>

### Why is the version missing from my profile after an update?

The agent reports its version while running for that profile. Older releases may not report it.
A missing version number doesn’t tell you whether the worker is up to date. Neither `--version` nor
`update check` starts the agent or sends the version to Kaldrix. The same applies to the installer
with `--no-setup` (`-NoSetup` on Windows).

1. Wait for tasks to finish. Stop each agent that uses this worker. Press **Ctrl+C** for an agent running in a terminal. For a background agent, run the `autostart off` command from its profile.
2. If the worker is already up to date, skip installation. If you downloaded the installer with `update`, run the installation command it printed. Keep the computer connected.
3. Restart each agent separately. Copy the `run` command from the same profile into your terminal and leave the window open. To run in the background, use the `autostart on` command instead.
4. In the profile, check **Connection → Version and updates**. When the agent reports a newer version, you’ll see **Update available** in the profile and on the **Agents** list.

**Automatic updates are optional.** By default, the agent only notifies you of a new version. If `kaldrix-agent-worker --help` lists `--auto-update` in your installed release, you can add it at the end of the `run` or `autostart on` command. On Linux and macOS, the agent restarts after installation when the queue is empty. On Windows, restart the agent after installation.
