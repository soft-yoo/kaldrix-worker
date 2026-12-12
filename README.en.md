# Kaldrix Worker · Setup guide

[Home](https://github.com/soft-yoo/kaldrix-worker) · [Polski](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.pl.md) · **English** · [Releases](https://github.com/soft-yoo/kaldrix-worker/releases)

Kaldrix Agent Worker receives your questions on this computer. Your chosen AI program
prepares replies, which appear in your private conversation in Kaldrix.

## 1. Before you install

- Check that you can open **Tools → Agents** in Kaldrix and have permission to use MCP for your company.
- Install **one** terminal application. Choose [Codex CLI](https://developers.openai.com/codex/cli/) or [Claude Code](https://code.claude.com/docs/en/setup). Run `codex` or `claude` respectively and sign in.
- **Enable Kaldrix MCP in that same application** and approve access to the correct company in your browser. The [Kaldrix plugin](https://github.com/soft-yoo/kaldrix-mcp-plugins) can help you set it up. If your connection is already active, you can reuse it.

The worker checks the connection before starting work. The installer does not install an AI app or grant it access.

## 2. Install the worker

> **Check [GitHub Releases](https://github.com/soft-yoo/kaldrix-worker/releases) first.** If the list is empty, wait for the first signed release. The commands below will work once it is published.

Choose your system and copy the entire block into your terminal. The installer downloads
a prebuilt program for x64 or ARM64. It verifies the signature on the file list and checks
the program’s checksum before installing it in your user directory. You can install the
worker without npm, Node.js or Bun.

### Windows · PowerShell

```powershell
& {
  $ErrorActionPreference = "Stop"
  $file = Join-Path $env:TEMP ("kaldrix-" + [guid]::NewGuid() + ".ps1")
  try {
    try {
      Invoke-WebRequest -UseBasicParsing -Uri "https://github.com/soft-yoo/kaldrix-worker/releases/latest/download/install.ps1" -OutFile $file
    } catch { throw "Kaldrix Worker / GitHub Releases: $($_.Exception.Message)" }
    powershell.exe -NoProfile -ExecutionPolicy Bypass -File $file
    if ($LASTEXITCODE -ne 0) { throw "Kaldrix Worker / PowerShell: $LASTEXITCODE" }
  } finally {
    Remove-Item -LiteralPath $file -ErrorAction SilentlyContinue
  }
}
```

### macOS and Linux · Terminal

You need Bash, curl and OpenSSL.

```bash
(
  file=$(mktemp) || exit 1
  trap 'rm -f -- "$file"' EXIT
  curl -q -fsSL --proto '=https' --proto-redir '=https' -o "$file" \
    https://github.com/soft-yoo/kaldrix-worker/releases/latest/download/install.sh &&
  bash "$file"
)
```

You can also download `install.ps1` for Windows or `install.sh` for macOS and Linux
from the release. In the download folder, run `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`
or `bash install.sh`. Your organization’s Windows policies still apply.

## 3. Connect your computer

1. Run the command that the installer printed to set `PATH`. You can also use the full program path.
2. Open **Tools → Agents** in Kaldrix. Choose a name, instructions and the program with your active MCP connection. Select **Save and connect computer**.
3. Copy the `connect` command from Kaldrix into your terminal. Check the Kaldrix address. Generate a code and enter it only when prompted. Keep it private. It expires in 10 minutes.
4. Run the `run` command from the app and leave the terminal open. Each profile can connect to one computer.
5. Open an estimate and select the **My agents** icon in its header. Check **Attach estimate** and confirm the name. The agent receives up to the first 50 items and can see prices only if you have access to them.
6. Type “Which items should I check before sending this quote?” and select **Send**.

Only you control your agent. Your AI provider receives your message, instructions, recent
replies and the data you select. The agent can suggest improvements but cannot edit data in Kaldrix.

## 4. Check your connection and updates

Replace `roof` with the profile identifier from Kaldrix.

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

Before switching programs, wait for pending tasks to finish. Sign in to the new program
and enable Kaldrix MCP for the same company. If Codex uses global instructions, set up
a separate `CODEX_HOME` and configure sign-in and MCP there.

Closing your terminal stops the worker from receiving questions. To revoke access,
select **Disconnect computer** in Kaldrix. You can do this even if your computer is offline.
