# Kaldrix Worker · Instrukcja instalacji

[Start](https://github.com/soft-yoo/kaldrix-worker) · **Polski** · [English](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.en.md) · [Wydania](https://github.com/soft-yoo/kaldrix-worker/releases)

Kaldrix Agent Worker odbiera Twoje pytania na tym komputerze. Wybrany program AI
przygotowuje odpowiedzi, które widzisz w prywatnej rozmowie w Kaldrix.

## 1. Przygotuj komputer

- Sprawdź, czy w Kaldrix masz dostęp do **Narzędzia → Agenci** i zgodę na korzystanie z MCP w swojej firmie.
- Zainstaluj **jeden** program w wersji do terminala. Wybierz [Codex CLI](https://developers.openai.com/codex/cli/) albo [Claude Code](https://code.claude.com/docs/en/setup). Uruchom odpowiednio `codex` lub `claude` i zaloguj się.
- **W tym samym programie włącz MCP Kaldrix** i potwierdź w przeglądarce dostęp do właściwej firmy. Pomoże Ci [wtyczka Kaldrix](https://github.com/soft-yoo/kaldrix-mcp-plugins). Jeśli masz już aktywne połączenie, użyj go ponownie.

Worker sprawdza połączenie przed rozpoczęciem pracy. Instalator nie instaluje programu AI ani nie przyznaje mu dostępu.

## 2. Zainstaluj workera

> **Najpierw sprawdź [wydania na GitHubie](https://github.com/soft-yoo/kaldrix-worker/releases).** Jeśli lista jest pusta, poczekaj na pierwsze podpisane wydanie. Poniższe polecenia zadziałają po jego publikacji.

Wybierz system i skopiuj cały blok do terminala. Instalator pobierze gotowy program
dla x64 lub ARM64. Sprawdzi podpis listy plików i sumę kontrolną programu, a potem
zapisze go w Twoim katalogu. Do instalacji workera nie potrzebujesz npm, Node.js ani Bun.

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

### macOS i Linux · Terminal

Potrzebujesz narzędzi Bash, curl i OpenSSL.

```bash
(
  file=$(mktemp) || exit 1
  trap 'rm -f -- "$file"' EXIT
  curl -q -fsSL --proto '=https' --proto-redir '=https' -o "$file" \
    https://github.com/soft-yoo/kaldrix-worker/releases/latest/download/install.sh &&
  bash "$file"
)
```

Możesz też pobrać z wydania plik `install.ps1` dla Windows lub `install.sh` dla macOS i Linuksa.
W folderze z plikiem uruchom `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\install.ps1`
albo `bash install.sh`. W systemie Windows obowiązują zasady Twojej organizacji.

## 3. Połącz komputer z agentem

1. Wykonaj polecenie ustawiające `PATH`, które wyświetlił instalator. Możesz też używać pełnej ścieżki do programu.
2. W Kaldrix otwórz **Narzędzia → Agenci**. Wybierz imię, sposób pracy i program, w którym działa MCP. Wybierz **Zapisz i połącz komputer**.
3. Skopiuj z aplikacji polecenie `connect` do terminala. Sprawdź adres Kaldrix. Wygeneruj kod i wpisz go dopiero wtedy, gdy program o niego poprosi. Kod jest ważny przez 10 minut. Zachowaj go dla siebie.
4. Uruchom polecenie `run` z aplikacji i zostaw terminal otwarty. Każdy profil możesz połączyć z jednym komputerem.
5. Otwórz kosztorys. W jego nagłówku wybierz ikonę **Moi agenci**. Zaznacz **Dołącz kosztorys** i sprawdź nazwę. Agent otrzyma do 50 pierwszych pozycji, a ceny zobaczy tylko wtedy, gdy masz do nich dostęp.
6. Wpisz „Które pozycje warto sprawdzić przed wysłaniem oferty?” i wybierz **Wyślij**.

Tylko Ty sterujesz swoim agentem. Wiadomość, instrukcje, ostatnie odpowiedzi i wybrane dane
trafią do dostawcy AI. Agent proponuje poprawki. Nie zmienia danych w Kaldrix.

## 4. Sprawdź połączenie i aktualizacje

W przykładach zastąp `dach` identyfikatorem profilu z aplikacji.

| Chcę | Polecenie |
| --- | --- |
| Zobaczyć pomoc | `kaldrix-agent-worker help` |
| Sprawdzić stan | `kaldrix-agent-worker status --profile dach` |
| Sprawdzić konfigurację | `kaldrix-agent-worker doctor --profile dach` |
| Wznowić pracę | `kaldrix-agent-worker run --profile dach` |
| Zmienić program | `kaldrix-agent-worker provider claude --profile dach` lub `kaldrix-agent-worker provider codex --profile dach` |
| Sprawdzić dostępność aktualizacji | `kaldrix-agent-worker update check` |
| Pobrać sprawdzony instalator | `kaldrix-agent-worker update` |
| Odłączyć komputer | `kaldrix-agent-worker disconnect --profile dach` |

Przed zmianą programu poczekaj na zakończenie zadań. Zaloguj się w nowym programie i włącz
w nim MCP Kaldrix dla tej samej firmy. Jeśli Codex ma globalne instrukcje, użyj osobnego
katalogu `CODEX_HOME` i skonfiguruj w nim logowanie oraz MCP.

Zamknięcie terminala zatrzymuje odbieranie pytań. Aby cofnąć dostęp, wybierz
**Odłącz komputer** w Kaldrix. Możesz to zrobić także wtedy, gdy komputer jest wyłączony.
