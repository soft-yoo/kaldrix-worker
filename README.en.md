# Kaldrix OpenAI Worker · Beta 2.1.0

[Already using 2.0.0? Follow the upgrade steps.](#upgrade)

[Home](https://github.com/soft-yoo/kaldrix-worker) · [Polski](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.pl.md) · **English** · [Releases](https://github.com/soft-yoo/kaldrix-worker/releases)

Connect your computer to your private agent in Kaldrix. Check that you can open **Settings → Integrations → Agents**
and that your company has enabled connections in **Settings → Integrations → MCP server**.

[Connect MCP](https://kaldrix.pl/help/mcp-quick-start) · [Set up an agent step by step](https://kaldrix.pl/help/local-agent)

## 1. Install Kaldrix OpenAI Worker

**Using version 1.x?** Let any tasks finish. Use the previous worker to disable autostart for each profile with `autostart off --profile UUID`. Stop a terminal session with **Ctrl+C**. The command name has changed, so run the installer from Kaldrix again. In a new terminal, check `kaldrix-openai-worker --version`.

Both modes require Codex CLI. The worker starts Codex App Server on your computer to run tasks. Approve access to data via MCP separately in Kaldrix.

**Setup with a subscription.** In [Kaldrix → Agents](https://app.kaldrix.pl/ai), select **Connect computer**
for your agent and copy the installation command. Paste it into your terminal and confirm **Continue? [Y/n]** once.
The terminal downloads the agent, installs Codex CLI with the vendor’s official
installer if needed, asks you to sign in and helps you connect MCP. The Kaldrix plugin is optional.
Sign in to Codex with ChatGPT, then sign in to Kaldrix. Review the computer’s access separately and select **Allow and connect**.
Finally, choose whether to use autostart.
If something fails, the terminal shows a command that continues from where it stopped.

**Installation without a profile.** The commands below detect Codex CLI and help you set up MCP.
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

**Open a new terminal** and run `kaldrix-openai-worker --version`. If your terminal can’t find the
command, use the full path from the app or run the command the installer printed to set `PATH`.
If your computer is already connected, [resume work with the same profile](#worker-restart).

### What happens if I paste the command again?

Use the same command to install and update Kaldrix OpenAI Worker.

- **`already up to date`** means you already have this version. The installer skips the worker download. You can still finish setup.
- **`Update Kaldrix OpenAI Worker from … to …?`** shows both versions. Wait for tasks to finish and stop the worker. Type `y` to update or press Enter to keep your current version.
- **`Replace the existing worker`** means the installer could not identify the file. If you’re unsure, press Enter.

Updates keep your profiles. [Restart each agent separately](#worker-restart) to use the new version.
If you’re connecting this computer for the first time, select **Connect computer → Already installed** and paste the `connect` command from your profile.

### How do I use my OpenAI key and choose a model?

In your agent profile, open **OpenAI billing**. Your choice changes the next terminal command. It does not change a running session. Use `kaldrix-openai-worker --help` to check which options your version supports.

- **ChatGPT.** Sign in with ChatGPT for this profile in the setup wizard. The worker uses the selected account’s allowance. Each profile has its own sign-in on this computer. Check it with `kaldrix-openai-worker doctor --profile UUID`.
- **Personal API key.** OpenAI bills API usage separately. Start the worker with `run --openai-api`. This mode does not save sessions in Codex CLI.

**First connection with a key.** Select **Connect computer → Personal API key**. Install Codex CLI on the computer that will run tasks. Skip ChatGPT sign-in. Run the commands from your profile. Check that both `connect` and `run` include `--openai-api`. In your browser, approve access to the correct company in Kaldrix, then review and approve computer access separately.

**Computer already connected.** Stop your previous session with **Ctrl+C**. If your agent runs in the background, run `autostart off` for this profile. Under **Start**, select **Personal API key**. Copy and run the `run` command with `--openai-api`. Keep the terminal open. Automatic startup is available only with ChatGPT sign-in and the default model.

**Where do I enter my key?** Wait for the terminal to ask, paste the key and press **Enter**. The characters stay hidden. Never enter your key in a command, in the app or in a chat. The worker does not send your key to Kaldrix. If there is no saved key or your system credential store is unavailable, `run --openai-api` asks for a key for this session only.

**How do I save my key?** Under **Key on this computer**, select an action and run the command shown in your terminal. Replace `UUID` in the examples with the profile ID from the app.

- **Save** — `kaldrix-openai-worker openai login --profile UUID`. The worker saves the key in your system credential store for the paired Codex profile on this device. Future runs with `--openai-api` use the saved key.
- **Check** — `kaldrix-openai-worker openai status --profile UUID`. Check whether a key is saved without revealing its value.
- **Remove** — stop the agent and run `kaldrix-openai-worker openai logout --profile UUID`. This removes the local copy. To revoke the key, go to your OpenAI account.

**Which model is running?** Find your OpenAI agent in **Agents** and open its profile. When the computer is online and reports its mode, you’ll see **OpenAI · ChatGPT** or **OpenAI · API**. If you selected a model for this session, its name appears alongside the mode. An offline profile shows only **OpenAI**. To check a connection, use the same mode under **Status and repair**.

**How do I change the model?** Under **Start → Model for this session**, select **Choose in terminal**. You can also select the default or use **Last model** if the active agent reported one for this mode. Copy the start command. Stop the agent, disable automatic startup for this profile and run the copied command. If you chose to pick a model in the terminal, Codex shows the current list for your account. The API default is `gpt-5.4-mini`.

In either mode, **Choose in terminal** adds `--choose-model` to `run`. The worker gets the model list for your selected mode from Codex App Server. If you know the model ID, you can use `--model ID` instead. For your own key, keep `--openai-api`, for example `kaldrix-openai-worker run --openai-api --choose-model --profile UUID`. Your choice lasts for one session. Omit `--auto-update` when you use a personal API key or choose a model.

**What if something goes wrong?** If Codex does not recognize `app-server`, update Codex CLI and open a new terminal. If OpenAI denies access, check your key and model access. If you hit a limit, check your OpenAI project balance and limits. If Codex is missing or MCP access has expired, run the [API repair wizard](#access) with `kaldrix-openai-worker repair --openai-api --profile UUID`.

<a id="mcp"></a>

## 2. Sign in and connect to Kaldrix MCP

Install [Codex CLI](https://developers.openai.com/codex/cli/) and run `codex --version` in a new terminal.
With a ChatGPT plan, sign in with ChatGPT when the profile wizard asks.
With an API key, skip ChatGPT sign-in. Keep Codex CLI installed after you approve MCP access.

1. In **Settings → Integrations → Agents**, select **Add OpenAI agent**. In the **OpenAI agent profile** form, name your agent and describe how the agent should work. Select **Save and connect computer**, or **Connect computer** for an existing profile.
2. Select your system and **Already installed**. Copy the full `connect` command with the profile ID into your terminal.
3. If the [Kaldrix plugin](https://github.com/soft-yoo/kaldrix-mcp-plugins) is missing, you can agree to install it in the terminal. It adds instructions. You can also use MCP without it.
   - **ChatGPT.** To sign in again, run `kaldrix-openai-worker setup codex --server URL --profile UUID`. Use the server address and profile ID from the app. If your account supports device codes, add `--device-auth`. Enter the code only on the OpenAI website.
4. If the MCP connection is missing, confirm the server addition. Choose the **same Kaldrix account and company** in your browser and in the app.
5. If your terminal shows a code, open your profile within 10 minutes in [Kaldrix](https://app.kaldrix.pl/ai) and enter the eight characters from **your own terminal** in **Code from your terminal**. Select **Check code**. Check the program and operating system. If you don’t recognize them, select **Deny**.
6. For a basic chat, leave just messages and replies enabled. Under **What the agent can read**, select the data you need, for example **Estimates**.
   If you see **What the agent can save immediately**, the agent saves routine changes in the areas you select without asking. Select **Deleting and overwriting** and **Restoring from history** separately.
   Select **Allow and connect**. Keep the terminal open. It picks up your approval automatically.

The new options appear when you connect a computer if both the worker and server support them. Updating alone doesn’t extend access. Reconnect the computer to change permissions. With an earlier connection, you still approve each change in the chat.

**Older pairing method.** Select **Connect manually**. Use the command with `--manual`. When the terminal asks, generate a code in the app and paste it into the terminal. With this connection, you approve every change. You can’t grant permission to delete or restore from history. [Missing MCP access?](#access)

<a id="run"></a>

## 3. Start your agent

In ChatGPT mode with the default model, the `onboard --profile UUID` wizard checks the connection and asks about autostart on supported systems. **Y** runs the agent in the background each time you sign in
(Linux: a systemd user service, macOS: a LaunchAgent, Windows: Task Scheduler). **n** runs it in this window — leave it open.
After stopping the agent, select **Resume agent → Start** in its profile. Under **Run in the background**,
choose **Enable**, **Check** or **Disable**. Copy the command and run it in your terminal.
Under **Help and commands → Start**, you can also choose **Run in the background → Enable** (`autostart on`) or **Start the agent in a terminal** (`run`).
Use only one command. With `run`, leave the window open.
If you allowed estimates, wait for **Online**, open an estimate and select **My agents → Attach estimate**.
Check the name and ask “Which items should I check before sending this quote?”

**Two simultaneous chats with an API key.** Run `kaldrix-openai-worker run --openai-api --parallel --profile UUID`. While the agent is busy, you can send a first text question in a new chat with memory turned off. The second chat receives only the question, without tools, company data, files or history. Both responses may incur API charges.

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

## How to compare prices with the market

Check that you have access to prices and that your company and agent profile allow web searches
without domain or data restrictions. Leave **Search the web** off in a regular chat. Send a message
without files or a report, such as “Compare our plasterboard price with online prices. Include sources and dates.”
Read the proposed question. Select **Don’t allow** if it includes company or customer details.
Select **Allow search** to send one question. If you first select **Allow for the rest of this request**,
the agent can send further questions without showing them to you first, up to three in total.
This permission applies only to web searches. Check the units, tax and delivery costs in the reply.
Approving a search leaves prices unchanged. Using your own API key may incur additional charges.

Use **Search the web** for a separate public question. The agent receives only your current message,
without chat history, files or Kaldrix records.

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
kaldrix-openai-worker run --profile roof
```

**Windows PowerShell**

```powershell
$env:KALDRIX_BLENDER_PATH = 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe'
kaldrix-openai-worker run --profile roof
```

3. Ask the agent to create a heat pump casing with a fan as a GLB in Blender. Check the proposed name, dimensions, colors and positions. Choose **Run Blender** or **Reject**. If you first select **Allow for the rest of this request**, the agent can create more models in Blender without asking again. The permission ends with this request and applies only to Blender.
4. Choose **View model** on the GLB to inspect or download it. **Add to library → Save** creates a separate copy in **Graphics → 3D models** for people with access to company graphics. To use it in a project, choose a project, open it and place the model. Deleting the chat leaves the copy in the library.

The agent can attach up to four files to one reply. A GLB model and its PNG preview count as two files.

The worker supports up to 100 boxes, cylinders and ellipsoids. It allows one minute for export and up to 10 MiB for the GLB. Look for an attached GLB to confirm that the model exists. If no proposal appears, check the worker version, profile setting and path. These commands set the variable in the current terminal. A background worker needs the variable in its own environment. To disable Blender, turn off the setting and restart the worker without that variable.

**What if the export fails?** Read the tip on the action card in the chat. If the export took over a minute or the file is too large, ask for fewer parts. If Blender won’t start, check the program path and permissions on the connected computer. Restart the agent after changing the path. Approve Blender again for a new request.

## AI tasks

1. When connecting your computer, select **Tasks**. Open the agent icon and choose **AI tasks**.
2. Select **Add task** or **Choose from board**. Open a saved task, choose **Ask an agent** and send a question such as “Which measurements are still missing?”
3. Under **AI tasks**, choose **Continue** to return to the conversation. Only you can see the conversation and the **AI** label. The task keeps its assignee.
4. To share findings, choose **Open task → Continue → Insert into comment**. Review the draft. Only **Add comment** shares it with people who can access the task.

<a id="access"></a>

## How to check and repair the connection

Check notifications, the local Codex process and sign-in status in the agent profile.
When you use the default ChatGPT model, its name may appear only after the first task
that uses a model. The worker sends no test prompt. Signing in does not guarantee
access to a specific model or remaining quota.

If the agent stops responding, open **Help and commands → History → Agent events**.
You can see up to 30 recent events from the current pairing. Check whether the agent
picked up a task, is waiting for your approval or is reconnecting. Entries exclude chat
content, keys and tokens. A network outage can leave gaps in the list.

When Kaldrix supports notifications, the worker opens an encrypted WebSocket connection (WSS)
to receive only readiness and work signals. If that connection drops, the worker checks the
queue over HTTPS while it reconnects. If the local Codex process exits, the worker can restart
it before the next task. It does not replay the interrupted task. Before asking the agent
to repeat a change, check whether Kaldrix already saved it.

In a regular chat, Kaldrix may show the reply as the agent writes it.
If the chat lets you clarify the current request, you can add an instruction while the agent works.
When the agent is using a tool, confirmation may arrive after that step finishes.
Wait for the final reply. The preview can change or disappear.

1. Open **Help and commands → Status and repair**. You can also find this tab under **Computer**.
2. Select your billing option and copy the command to the terminal on the paired computer. Use the profile ID from the app in place of `UUID`.
   - **ChatGPT** — `kaldrix-openai-worker doctor --profile UUID`
   - **Personal API key** — `kaldrix-openai-worker doctor --openai-api --profile UUID`
3. Read the result. The command leaves your computer settings unchanged. It sends only the selected mode and a result code to Kaldrix. The app shows when it received the result. Your key and terminal messages stay on your computer.
   In API mode, the check verifies that Codex App Server starts, automatic startup is off and the saved key is readable. The result does not confirm the key’s validity or model access. If you have no saved key, `run --openai-api` prompts for one for this session.
4. If you see an older result, check the terminal. The worker needs network access and a valid pairing to report the result. Restore your network connection or pair the computer again if access has expired.
5. If the problem persists, run `kaldrix-openai-worker repair --profile UUID` in your terminal. For an API key, use `kaldrix-openai-worker repair --openai-api --profile UUID`. The worker repeats the check and asks before installing Codex, signing in with ChatGPT or renewing MCP access. API mode skips ChatGPT sign-in. The worker leaves your key and automatic startup settings unchanged. In your browser, select the same account and company as in Kaldrix.
6. After a repair, the worker checks the connection and sends the result to Kaldrix. If you changed settings manually, run `doctor` again. If needed, select **Check again** in the app. Once the check passes, select **Start** and use the same billing option.

If the profile requires a switch to OpenAI, disconnect the previous computer under **Computer**. Edit the profile, select **Switch to OpenAI**, save and pair the computer again.

**When pairing for the first time**, press Ctrl+C to stop a pending `connect`. Renew access with the `setup codex` command shown in your terminal, run `connect` again and enter the new code in Kaldrix.

**Without an agent profile**, check MCP in Codex CLI and run the repair wizard if needed. Example for kaldrix.pl

```text
kaldrix-openai-worker mcp check --provider codex --server https://api.kaldrix.pl/core-service
kaldrix-openai-worker mcp repair --provider codex --server https://api.kaldrix.pl/core-service
```

## Chats and access expiry

- In the profile, select **Agent activity → History** to return to a chat. **MCP server → History** shows recorded operations. **Available actions** in the profile lists what the agent can do.
- **Queue** shows current work and waiting requests. Choose **Open chat** or **New chat**.
- **More → End chat** stops its requests and moves the chat to **History → Archive**. Select **Restore** to continue. Canceled requests stay canceled. **More → Delete chat** permanently removes the messages after confirmation.
- Open **Computer** to check the operating system and expiry date. Select **Access** to review permissions. New connections last 30 days. When access expires or you want to change permissions, choose **Disconnect computer**, then **Connect computer**. Run the new `connect` command. The `status` command checks the current status without renewing access.
- Disconnecting keeps your chats, local history and ChatGPT sign-in. In your own profile, select **Delete agent** to remove the profile, chats and queue. At its next check the running worker stops and attempts a desktop notification. You also see a terminal message.

### Remove an agent from this computer and Kaldrix

This permanently deletes the agent, chats and queue. It also removes local settings and the marked Codex App Server folder for this profile, including local history and ChatGPT sign-in. The shared program, your personal Codex folder, unmarked folders and other profiles stay on the computer.

1. On the paired computer, stop the session with Ctrl+C. For a background session, use `kaldrix-openai-worker autostart off --profile UUID`. Replace `UUID` with the profile ID.
2. As the owner, choose **Profile → Agent status → Uninstall → Generate code**. The code is valid for 10 minutes.
3. Run `kaldrix-openai-worker uninstall --profile UUID`. If `help` does not list this command, update the program.
4. Paste the entire code into the hidden prompt. **Keep the code out of the command.** Check the profile and confirm removal. Pressing Enter at the confirmation prompt cancels the operation.

### Codex CLI history

When you upgrade from 2.0.0, existing copies stay on your computer. To save new sessions, turn history on again for your chosen profile.

Chats with memory turned off require worker 1.9.0 or later. Restart the profile after updating. Kaldrix keeps the messages in that chat and the worker skips saving a Codex CLI session.

Codex CLI history is available only in ChatGPT mode. By default, the worker doesn’t save sessions for `codex resume`. Copies can contain company data and earlier messages.
Deleting a chat in Kaldrix leaves the copy on the computer.

1. Check that `kaldrix-openai-worker --help` lists `history` and `codex resume --help` shows `--all` and `--include-non-interactive`.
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

### Optional Kaldrix plugin for Codex

MCP connects the program to Kaldrix. The plugin gives AI guidance for projects and estimates.
You still approve access in your browser. When connecting to kaldrix.pl, the wizard can offer to
install the plugin from [GitHub](https://github.com/soft-yoo/kaldrix-mcp-plugins).

**If the wizard offers to install from the worker**, the plugin is included. You can install it without npm or downloading from GitHub. It helps you work directly in the terminal. For requests from the app, the agent already has this plugin’s guidance and doesn’t need it installed.

**Updating the bundled plugin.** Run `kaldrix-openai-worker update check`, then `kaldrix-openai-worker update`. Follow the instructions to run the downloaded installer. [Check the plugin and open the repair wizard](#access). If your worker doesn’t have `mcp repair`, use the command below and replace `roof` with the value after `--profile` in the app.

```text
kaldrix-openai-worker setup codex --server https://api.kaldrix.pl/core-service --profile roof
```

If the worker includes a newer plugin, review the versions. After confirming, restart your AI program. You do not need to disconnect the computer.

**GitHub plugin.** `mcp check` uses the marketplace saved on your computer. To check for a newer version on GitHub, run `mcp repair` and agree to refresh the marketplace. You’ll see both versions before approving an update.

**Installing from GitHub.** Skip these commands if the wizard installed the plugin. For a separate Codex home, use the wizard.
If you already have a `kaldrix` marketplace, check its source with `codex plugin marketplace list --json`.
Skip the command that adds this marketplace.
If you do not recognize the source, stop the installation.

**Codex CLI**

```text
codex plugin marketplace add soft-yoo/kaldrix-mcp-plugins
codex plugin add kaldrixprod@kaldrix
codex plugin list --json
```

Look for `kaldrixprod@kaldrix` in the list and start a new session.
[How to update the plugin](https://github.com/soft-yoo/kaldrix-mcp-plugins#how-to-update).
The worker and the GitHub plugin are updated separately.


## Resuming work and updating

Run `kaldrix-openai-worker` without arguments for a quick start in the terminal.
In Kaldrix, open **Agents** and select your profile. Replace `UUID` with the ID
after `/ai/profiles/` in the page address.
Under **More**, run `kaldrix-openai-worker help` for the full list.
If your version lists `help [command]`, use `kaldrix-openai-worker help run`
or `kaldrix-openai-worker run --help` to see examples.
Likewise, `kaldrix-openai-worker uninstall --help` explains what would be removed.
Viewing help makes no changes. If help lists `start`, you can use it in place
of `run` with the same options.

Replace `roof` with the profile ID from the app.

| Action | Command |
| --- | --- |
| Show help | `kaldrix-openai-worker help` |
| Restore MCP access | [Status and repair in the profile](#access) |
| Check status | `kaldrix-openai-worker status --profile roof` |
| Open the terminal dashboard | `kaldrix-openai-worker dashboard --profile roof` |
| Check whether Codex saves sessions | `kaldrix-openai-worker history status --profile roof` |
| Check setup | `kaldrix-openai-worker doctor --profile roof` |
| Repair a connection | `kaldrix-openai-worker repair --profile roof` or `kaldrix-openai-worker repair --openai-api --profile roof` |
| Resume work | `kaldrix-openai-worker run --profile roof` |
| Check autostart | `kaldrix-openai-worker autostart status --profile roof` |
| Check the installed version | `kaldrix-openai-worker --version` |
| Check for updates | `kaldrix-openai-worker update check` |
| Download a verified installer | `kaldrix-openai-worker update` |
| Disconnect the computer | `kaldrix-openai-worker disconnect --profile roof` |
| Remove one agent from this computer and Kaldrix | `kaldrix-openai-worker uninstall --profile UUID` |

If you see the dashboard control bar, use **Tab** to switch between **Status**, **Access**, **Help** and **Model**.
Check the last characters of your Kaldrix account and company IDs under **Status** when available. Press **M** to see how to choose a model.
**D** checks ChatGPT sign-in, MCP and the optional plugin. During an active API session it checks that Codex App Server starts without reading your key. **R** refreshes the data and **Q** closes only the dashboard.

Each profile can connect to one computer. Closing the terminal stops the agent running in that window.
To revoke access, select **Computer → Access → Disconnect computer** in Kaldrix, even if your computer is offline.

<a id="upgrade"></a>

### Upgrade from 2.0.0

Keep the computer paired with Kaldrix. Replace `UUID` with the ID from the command in your agent profile.

1. Run `kaldrix-openai-worker update check`. Let tasks finish. Stop each profile with **Ctrl+C** or, for a background agent, `kaldrix-openai-worker autostart off --profile UUID`.
2. Run `kaldrix-openai-worker update`, follow the installation command it prints and check `kaldrix-openai-worker --version`.

**ChatGPT** — Codex App Server uses a separate sign-in for each profile. Run `kaldrix-openai-worker repair --profile UUID` and sign in through your browser. Then use `kaldrix-openai-worker run --profile UUID` or, with the default model, `kaldrix-openai-worker autostart on --profile UUID`.

**API key** — skip ChatGPT sign-in. Run `kaldrix-openai-worker run --openai-api --profile UUID` and leave your terminal open.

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

**Automatic updates are optional.** By default, the agent only notifies you of a new version. If `kaldrix-openai-worker --help` lists `--auto-update` in your installed release, you can add it at the end of the `run` or `autostart on` command. On Linux and macOS, the agent restarts after installation when the queue is empty. On Windows, restart the agent after installation.
