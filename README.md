# Kaldrix Agent Worker · Beta 0.1.1

**[Polski · Instrukcja krok po kroku](README.pl.md)** · **[English · Setup guide](README.en.md)** · [Releases](https://github.com/soft-yoo/kaldrix-worker/releases)

Windows · macOS · Linux | x64 · ARM64

## Polski

Zapytaj własnego agenta „Które pozycje kosztorysu nie mają podanej ilości?”.
Odpowiedź zobaczysz w prywatnej rozmowie w Kaldrix. Agent może zaproponować poprawki.
Nie zmienia danych w Kaldrix.

1. [Zainstaluj Kaldrix Agent Worker](README.pl.md). Jeśli masz wersję 0.1.0, ponownie uruchom polecenie instalacji.
2. Przygotuj [Codex CLI lub Claude Code w terminalu](README.pl.md#mcp). Samo logowanie do aplikacji na pulpicie nie wystarczy.
3. W **Narzędzia → Agenci** utwórz profil i uruchom polecenie `connect` z aplikacji. Zatwierdź dostęp MCP do tej samej firmy na swoim koncie Kaldrix.
4. Wygeneruj kod, gdy poprosi o niego terminal. Wpisz go tylko tam. Uruchom polecenie `run` i zostaw terminal otwarty.

## English

Ask your agent “Which items in this estimate are missing quantities?”
The answer appears in your private Kaldrix chat. The agent can suggest improvements.
It cannot change data in Kaldrix.

1. [Install Kaldrix Agent Worker](README.en.md). If you have version 0.1.0, run the installation command again.
2. Set up [Codex CLI or Claude Code in your terminal](README.en.md#mcp). Signing in to the desktop app alone isn’t enough.
3. In **Tools → Agents**, create a profile and run the `connect` command from the app. Approve MCP access for the same company on your Kaldrix account.
4. Generate a code when the terminal asks for it. Enter it only there. Run the `run` command and leave the terminal open.
