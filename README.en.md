# Kaldrix Agent Worker · Beta 0.1.1

[Home](https://github.com/soft-yoo/kaldrix-worker) · [Polski](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.pl.md) · **English** · [Releases](https://github.com/soft-yoo/kaldrix-worker/releases)

Connect your computer to your private agent in Kaldrix. Check that you can open **Tools → Agents**
and that your company has enabled connections in **Settings → Company → MCP server**.

## 1. Install Kaldrix Agent Worker

**Using version 0.1.0?** Press Ctrl+C to stop the worker and run the installation command again.
Version 0.1.1 adds the program folder to `PATH` and helps you connect your account before you enter a code.

Paste the **entire command** for your system. The installer verifies the signature on the file list
and checks the program’s checksum. It installs the worker for your user account without npm, Node.js or Bun.
To keep your current `PATH`, [download the script](https://github.com/soft-yoo/kaldrix-worker/releases/latest)
and run it from the download folder with `-NoPath` on Windows or `--no-path` on macOS and Linux.

### Windows · PowerShell

```powershell
& { $ErrorActionPreference = "Stop"; $file = Join-Path $env:TEMP ("kaldrix-" + [guid]::NewGuid() + ".ps1"); try { Invoke-WebRequest -UseBasicParsing -Uri "https://github.com/soft-yoo/kaldrix-worker/releases/latest/download/install.ps1" -OutFile $file; powershell.exe -NoProfile -ExecutionPolicy Bypass -File $file; if ($LASTEXITCODE -ne 0) { throw "Kaldrix Worker / PowerShell: $LASTEXITCODE" } } finally { Remove-Item -LiteralPath $file -ErrorAction SilentlyContinue } }
```

### macOS and Linux · Terminal

You need Bash, curl and OpenSSL. If you use fish, enter `bash` first.

```bash
(file=$(mktemp) || exit 1; trap 'rm -f -- "$file"' EXIT; curl -q -fsSL --proto '=https' --proto-redir '=https' -o "$file" https://github.com/soft-yoo/kaldrix-worker/releases/latest/download/install.sh && bash "$file")
```

### After installation

**Open a new terminal** and run `kaldrix-agent-worker --version`. If your terminal can’t find the
command, use the full path from the app or run the command the installer printed to set `PATH`.
If your computer is already connected, [start your agent](#run).

<a id="mcp"></a>

## 2. Sign in and connect to Kaldrix MCP

Choose **one** program from the table. Click its name and follow the installation guide.
Open a new terminal. Signing in to the desktop app alone isn’t enough.

| Program and installation | Check version | Sign in | Check sign-in |
| --- | --- | --- | --- |
| [Codex CLI](https://developers.openai.com/codex/cli/) | `codex --version` | `codex login` | `codex login status` |
| [Claude Code](https://code.claude.com/docs/en/setup) | `claude --version` | `claude auth login` | `claude auth status` |

1. In **Tools → Agents**, name your agent, choose the program and describe how the agent should work. Select **Save and connect computer**, or **Connect computer** for an existing profile.
2. Select your system and **Already installed**. Copy the entire `connect` command into your terminal. It includes the full path, profile ID and either `--provider codex` or `--provider claude`.
3. If the worker offers to sign you in or connect to MCP, confirm. In your browser, approve access for the **same Kaldrix account and company** as in the app.
   - **Codex CLI** may find global instructions in `AGENTS.md`. Allow it to create a separate folder for this profile and sign in again there.
   - If you use **Claude Code**, open a second terminal and run `claude`. Enter `/mcp` and select the server shown by the worker (usually `kaldrix`). Connect your account, return to the first terminal and confirm the connection check.
4. **Only when the terminal asks for a code**, select **Generate a one-time code** in Kaldrix. Paste it only in that terminal. It expires in 10 minutes. [Can’t get a code?](#access)

<a id="run"></a>

## 3. Start your agent

Under **Start the agent**, copy the `run` command and run it in your terminal. Leave the window open.
When your agent shows as **Online**, open an estimate and select **My agents → Attach estimate**.
Check the name and ask “Which items should I check before sending this quote?”

Only you can see your profile and chats in Kaldrix. Your AI provider receives your message,
instructions, recent messages and the details you attach. The agent can read up to the first 50
estimate rows. It can see prices only if you belong to the company’s team and have access to prices.
The agent can suggest improvements but cannot change data in Kaldrix.

<a id="access"></a>

## If Kaldrix won’t issue a code

1. Press Ctrl+C to stop `connect`. Run the command shown below the missing MCP access message. If you use an example below, choose your program and replace `roof` with the value after `--profile` in the app.

   **Codex CLI**
   ```text
   kaldrix-agent-worker setup codex --server https://api.kaldrix.pl/core-service --profile roof --reauthorize
   ```

   **Claude Code**
   ```text
   kaldrix-agent-worker setup claude --server https://api.kaldrix.pl/core-service --profile roof --reauthorize
   ```

2. Confirm you want to reconnect. Select the correct account and company in your browser. In Claude Code, use `/mcp`.
3. Run the entire `connect` command from the app again. Generate a new code when the terminal asks for one.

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

## Resuming work and updating

Replace `roof` with the profile ID from the app.

| Action | Command |
| --- | --- |
| Show help | `kaldrix-agent-worker help` |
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
