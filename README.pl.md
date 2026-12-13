# Kaldrix Agent Worker · Beta 0.1.1

[Start](https://github.com/soft-yoo/kaldrix-worker) · **Polski** · [English](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.en.md) · [Wydania](https://github.com/soft-yoo/kaldrix-worker/releases)

Połącz komputer z prywatnym agentem w Kaldrix. Sprawdź, czy masz dostęp do **Narzędzia → Agenci**
i czy firma włączyła połączenia w **Ustawienia → Firma → Serwer MCP**.

## 1. Zainstaluj Kaldrix Agent Worker

**Masz wersję 0.1.0?** Zatrzymaj program skrótem Ctrl+C i ponownie uruchom polecenie instalacji.
Wersja 0.1.1 dodaje katalog programu do `PATH` i pomaga połączyć konto przed wpisaniem kodu.

Wklej **całe polecenie** dla swojego systemu. Instalator sprawdza podpis listy plików i sumę
kontrolną programu. Instaluje go na Twoim koncie, bez npm, Node.js i Bun.
Jeśli chcesz zachować dotychczasowy `PATH`, [pobierz skrypt](https://github.com/soft-yoo/kaldrix-worker/releases/latest)
i uruchom go w folderze pobierania z opcją `-NoPath` na Windowsie lub `--no-path` na macOS i Linuksie.

### Windows · PowerShell

```powershell
& { $ErrorActionPreference = "Stop"; $file = Join-Path $env:TEMP ("kaldrix-" + [guid]::NewGuid() + ".ps1"); try { Invoke-WebRequest -UseBasicParsing -Uri "https://github.com/soft-yoo/kaldrix-worker/releases/latest/download/install.ps1" -OutFile $file; powershell.exe -NoProfile -ExecutionPolicy Bypass -File $file; if ($LASTEXITCODE -ne 0) { throw "Kaldrix Worker / PowerShell: $LASTEXITCODE" } } finally { Remove-Item -LiteralPath $file -ErrorAction SilentlyContinue } }
```

### macOS i Linux · Terminal

Potrzebujesz narzędzi Bash, curl i OpenSSL. Jeśli używasz fish, wpisz najpierw `bash`.

```bash
(file=$(mktemp) || exit 1; trap 'rm -f -- "$file"' EXIT; curl -q -fsSL --proto '=https' --proto-redir '=https' -o "$file" https://github.com/soft-yoo/kaldrix-worker/releases/latest/download/install.sh && bash "$file")
```

### Po instalacji

**Otwórz nowy terminal** i wpisz `kaldrix-agent-worker --version`. Jeśli terminal nie rozpoznaje
polecenia, użyj pełnej ścieżki z aplikacji lub polecenia ustawiającego `PATH` z instalatora.
Jeśli komputer jest już połączony, [uruchom agenta](#run).

<a id="mcp"></a>

## 2. Zaloguj się i połącz z MCP Kaldrix

Wybierz **jeden** program z tabeli. Kliknij jego nazwę i zainstaluj go zgodnie z instrukcją.
Otwórz nowy terminal. Samo logowanie do aplikacji na pulpicie nie wystarczy.

| Program i instalacja | Sprawdź wersję | Zaloguj się | Sprawdź logowanie |
| --- | --- | --- | --- |
| [Codex CLI](https://developers.openai.com/codex/cli/) | `codex --version` | `codex login` | `codex login status` |
| [Claude Code](https://code.claude.com/docs/en/setup) | `claude --version` | `claude auth login` | `claude auth status` |

1. W **Narzędzia → Agenci** wpisz imię, wybierz program i opisz sposób pracy. Wybierz **Zapisz i połącz komputer** lub przy istniejącym profilu **Połącz komputer**.
2. Wybierz swój system i **Mam już program**. Skopiuj do terminala całe polecenie `connect`. Zawiera pełną ścieżkę, identyfikator profilu i opcję `--provider codex` lub `--provider claude`.
3. Jeśli program zaproponuje logowanie lub połączenie z MCP, potwierdź. W przeglądarce zatwierdź dostęp na **tym samym koncie Kaldrix i do tej samej firmy** co w aplikacji.
   - **Codex CLI** może wykryć globalne instrukcje `AGENTS.md`. Zgódź się na osobny katalog dla tego profilu i zaloguj się tam ponownie.
   - Jeśli używasz **Claude Code**, w drugim terminalu uruchom `claude`, wpisz `/mcp` i wybierz wskazany serwer (zwykle `kaldrix`). Połącz konto, wróć do pierwszego terminala i potwierdź ponowne sprawdzenie.
4. **Dopiero gdy terminal poprosi o kod**, wybierz w Kaldrix **Wygeneruj kod jednorazowy**. Wklej go tylko w tym terminalu. Kod jest ważny 10 minut. [Nie możesz uzyskać kodu?](#access)

<a id="run"></a>

## 3. Uruchom agenta

W sekcji **Uruchom agenta** skopiuj polecenie `run` i wykonaj je w terminalu. Zostaw okno otwarte.
Gdy agent będzie **Dostępny**, otwórz kosztorys i wybierz **Moi agenci → Dołącz kosztorys**.
Sprawdź nazwę i zapytaj „Które pozycje warto sprawdzić przed wysłaniem oferty?”.

Tylko Ty widzisz profil i rozmowy w Kaldrix. Dostawca AI otrzymuje Twoją wiadomość, instrukcje,
ostatnie wypowiedzi i dołączone dane. Agent może przeczytać do 50 pierwszych pozycji kosztorysu.
Ceny widzi tylko wtedy, gdy masz do nich dostęp i należysz do zespołu firmy. Agent proponuje
poprawki bez zapisywania zmian w Kaldrix.

<a id="access"></a>

## Gdy Kaldrix odmawia wydania kodu

1. Przerwij `connect` skrótem Ctrl+C. Uruchom polecenie pod komunikatem o braku dostępu MCP. Jeśli korzystasz z przykładu poniżej, wybierz swój program i zastąp `dach` wartością po `--profile` z aplikacji.

   **Codex CLI**
   ```text
   kaldrix-agent-worker setup codex --server https://api.kaldrix.pl/core-service --profile dach --reauthorize
   ```

   **Claude Code**
   ```text
   kaldrix-agent-worker setup claude --server https://api.kaldrix.pl/core-service --profile dach --reauthorize
   ```

2. Potwierdź ponowne połączenie. W przeglądarce wybierz właściwe konto i firmę. W Claude Code użyj `/mcp`.
3. Uruchom ponownie całe polecenie `connect` z aplikacji. Gdy terminal poprosi o kod, wygeneruj nowy.

## Ręczne połączenie MCP

Jeśli konto jest już połączone, pomiń tę część. Dodaj serwer tylko raz.

### [Codex CLI](https://developers.openai.com/codex/mcp/)

Przy osobnym katalogu Codexa użyj kreatora `connect`. W zwykłym profilu sprawdź `codex mcp list`.
Jeśli brakuje Kaldrix, dodaj serwer.

```text
codex mcp add kaldrix --url https://api.kaldrix.pl/mcp
```

Jeśli nie pojawi się okno logowania, wpisz `codex mcp login kaldrix`. Potwierdź dostęp w przeglądarce.
Sprawdź połączenie przez `codex mcp list`.

### [Claude Code](https://code.claude.com/docs/en/mcp)

Sprawdź `claude mcp get kaldrix`. Jeśli brakuje serwera, dodaj go.

```text
claude mcp add --transport http --scope user kaldrix https://api.kaldrix.pl/mcp
```

Uruchom `claude`, wpisz `/mcp`, wybierz `kaldrix` i zatwierdź dostęp w przeglądarce.
Sprawdź ponownie `claude mcp get kaldrix`.

## Wznawianie pracy i aktualizacje

W przykładach zastąp `dach` identyfikatorem profilu z aplikacji.

| Chcę | Polecenie |
| --- | --- |
| Zobaczyć pomoc | `kaldrix-agent-worker help` |
| Sprawdzić stan | `kaldrix-agent-worker status --profile dach` |
| Sprawdzić konfigurację | `kaldrix-agent-worker doctor --profile dach` |
| Wznowić pracę | `kaldrix-agent-worker run --profile dach` |
| Zmienić program | `kaldrix-agent-worker provider claude --profile dach` lub `kaldrix-agent-worker provider codex --profile dach` |
| Sprawdzić aktualizacje | `kaldrix-agent-worker update check` |
| Pobrać sprawdzony instalator | `kaldrix-agent-worker update` |
| Odłączyć komputer | `kaldrix-agent-worker disconnect --profile dach` |

Po `update` wykonaj wyświetlone polecenie instalacji. Przed zmianą programu poczekaj na zakończenie
zadań i połącz drugi program z MCP tej samej firmy.

Jeden profil możesz połączyć z jednym komputerem. Zamknięcie terminala zatrzymuje program.
Aby cofnąć dostęp, wybierz **Komputer → Odłącz komputer** w Kaldrix, nawet jeśli komputer jest wyłączony.
