# Kaldrix Agent Worker · Beta

[Start](https://github.com/soft-yoo/kaldrix-worker) · **Polski** · [English](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.en.md) · [Wydania](https://github.com/soft-yoo/kaldrix-worker/releases)

Połącz komputer z prywatnym agentem w Kaldrix. Sprawdź, czy masz dostęp do **Narzędzia → Agenci**
i czy firma włączyła połączenia w **Ustawienia → Firma → Serwer MCP**.

[Połącz MCP](https://kaldrix.pl/pomoc/mcp-quick-start) · [Dodaj agenta krok po kroku](https://kaldrix.pl/pomoc/local-agent)

## 1. Zainstaluj Kaldrix Agent Worker

**Masz wersję starszą niż 0.1.2?** Zatrzymaj program skrótem Ctrl+C i ponownie uruchom polecenie instalacji.

**Najprościej z profilu.** Potrzebujesz płatnego planu Claude (Pro lub Max) dla Claude Code albo ChatGPT
(Plus, Pro lub Business) dla Codex CLI. W [Kaldrix → Agenci](https://app.kaldrix.pl/ai) wybierz **Połącz komputer**
przy swoim agencie i skopiuj polecenie instalacji. Wklej je do terminala i raz potwierdź **Kontynuować? [T/n]**.
Terminal prowadzi przez sześć kroków: pobiera agenta, w razie potrzeby instaluje Claude Code lub Codex oficjalnym
instalatorem producenta, prosi o logowanie, łączy MCP z wtyczką Kaldrix i otwiera zgodę w przeglądarce.
Logujesz się tylko dwa razy: do programu AI i do Kaldrix. Potem komputer łączy się sam, bez przepisywania kodu.
Na koniec zdecyduj o autostarcie.
Gdy coś się nie uda, terminal poda polecenie, które dokończy pracę od tego miejsca.

**Instalacja bez profilu.** Poniższe polecenia sprawdzą, czy masz Codex CLI lub Claude Code,
i pomogą skonfigurować MCP. Profil połączysz później poleceniem `connect` z aplikacji.
Żeby pominąć konfigurację profilu i MCP, dopisz opcję `-NoSetup` na Windowsie lub `--no-setup` na macOS i Linuksie.

Wklej **całe polecenie** dla swojego systemu. Instalator sprawdza podpis listy plików i sumę
kontrolną programu. Instaluje go na Twoim koncie, bez npm, Node.js i Bun.
Jeśli chcesz zachować dotychczasowy `PATH`, dopisz opcję `-NoPath` na Windowsie lub `--no-path` na macOS i Linuksie.

### Windows · PowerShell

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://kaldrix.pl/agent/install.ps1 | iex"
```

### macOS i Linux · Terminal

Potrzebujesz Bash, curl i OpenSSL. Polecenie instalacji działa w Bash, Zsh i fish. Kolejne polecenia `connect`, `setup` i `run` skopiowane z Kaldrix używają składni Bash: w fish najpierw wpisz `bash`.

```bash
curl -fsSL https://kaldrix.pl/agent/install.sh | sh
```

Opcje dopisz po `sh -s --`, np. `curl -fsSL https://kaldrix.pl/agent/install.sh | sh -s -- --no-setup`.
Na Windowsie użyj
`powershell -ExecutionPolicy ByPass -c "& ([scriptblock]::Create((irm https://kaldrix.pl/agent/install.ps1))) -NoSetup"`.
Krótki skrypt pobiera podpisany instalator z [Wydań](https://github.com/soft-yoo/kaldrix-worker/releases/latest).
Instalator sprawdza podpis i sumę kontrolną, zanim zapisze program.
Podczas pobierania programu (ok. 100 MB) widzisz postęp.

### Po instalacji

**Otwórz nowy terminal** i wpisz `kaldrix-agent-worker --version`. Jeśli terminal nie rozpoznaje
polecenia, użyj pełnej ścieżki z aplikacji lub polecenia ustawiającego `PATH` z instalatora.
Jeśli komputer jest już połączony, [uruchom agenta](#run).

### Co się stanie, gdy ponownie wkleję polecenie?

Od wersji 0.1.3 tym samym poleceniem możesz zainstalować lub zaktualizować program.
Instalator 0.1.2 może ponownie wyświetlić `installed` i zastąpić plik w tym samym folderze.

- **`already up to date`** oznacza, że masz już tę wersję. Instalator pomija pobieranie programu. Możesz dokończyć konfigurację.
- **`Update Kaldrix Agent Worker from … to …?`** pokazuje obie wersje. Poczekaj na zakończenie zadań i zatrzymaj program. Wpisz `y`, aby go zaktualizować, lub naciśnij Enter, żeby zachować obecną wersję.
- **`Replace the existing worker`** oznacza, że instalator nie rozpoznał pliku. Jeśli masz wątpliwości, naciśnij Enter.

Aktualizacja zachowuje profile. Uruchom program ponownie, żeby używać nowej wersji.
Jeśli dopiero łączysz komputer, wybierz **Połącz komputer → Mam już program** i wklej polecenie `connect` z profilu.

<a id="mcp"></a>

## 2. Zaloguj się i połącz z MCP Kaldrix

Wybierz **jeden** program z tabeli. Kliknij jego nazwę i zainstaluj go zgodnie z instrukcją.
Otwórz nowy terminal. Samo logowanie do aplikacji na pulpicie nie wystarczy.

| Program i instalacja | Sprawdź wersję | Zaloguj się | Sprawdź logowanie |
| --- | --- | --- | --- |
| [Codex CLI](https://developers.openai.com/codex/cli/) | `codex --version` | `codex login` | `codex login status` |
| [Claude Code](https://code.claude.com/docs/en/setup) | `claude --version` | `claude auth login` | `claude auth status` |

1. W **Narzędzia → Agenci** wybierz **Dodaj agenta** lub **+** na telefonie. Wpisz imię, wybierz program i opisz sposób pracy. Wybierz **Zapisz i połącz komputer** lub przy istniejącym profilu **Połącz komputer**.
2. Wybierz swój system i **Mam już program**. Skopiuj do terminala całe polecenie `connect`. Zawiera pełną ścieżkę, identyfikator profilu i opcję `--provider codex` lub `--provider claude`.
3. Zaloguj się do programu AI. Jeśli brakuje [wtyczki Kaldrix](https://github.com/soft-yoo/kaldrix-mcp-plugins), możesz zgodzić się na instalację w terminalu. Wtyczka dodaje instrukcje. Połączenie MCP działa także bez niej.
   - **Codex CLI** może poprosić o osobny katalog, jeśli masz globalne instrukcje w `AGENTS.md`. Zaloguj się w tym katalogu. Gdy na koncie OpenAI jest włączone logowanie kodem urządzenia, możesz dopisać `--device-auth` do polecenia. Kod logowania Codexa wpisz tylko na stronie OpenAI.
   - **Claude Code** może rozpocząć logowanie do MCP z terminala. Jeśli masz starszą wersję, uruchom w drugim terminalu `claude`, wpisz `/mcp`, wybierz wskazany serwer i wróć do pierwszego okna.
4. Jeśli brakuje połączenia MCP, potwierdź dodanie serwera. W przeglądarce wybierz **to samo konto Kaldrix i tę samą firmę**, co w aplikacji.
5. W ciągu 10 minut wpisz ośmioznakowy **kod z własnego terminala** w polu **Kod z terminala** przy profilu w [Kaldrix](https://app.kaldrix.pl/ai). Wybierz **Sprawdź kod**. Sprawdź program i system komputera. Jeśli ich nie rozpoznajesz, wybierz **Odmów**.
6. Do rozmowy wystarczą wiadomości i odpowiedzi. Jeśli chcesz dołączać dane, zaznacz odpowiednie rodzaje, np. **Kosztorysy** i opcjonalnie **Ceny**. Wybierz **Zezwól i połącz**. Zostaw terminal otwarty. Sam odbierze potwierdzenie.

**Starszy sposób łączenia.** Wybierz **Połącz ręcznie**. Od wersji 0.1.2 użyj polecenia z `--manual`. W starszej pomiń tę opcję. Dopiero gdy terminal poprosi o kod, wygeneruj go w aplikacji i wklej w terminalu. Ta metoda korzysta z uprawnień MCP bez dodatkowego wyboru zakresów urządzenia. [Brak dostępu do MCP?](#access)

<a id="run"></a>

## 3. Uruchom agenta

Na koniec konfiguracji terminal pyta o autostart. **T** uruchamia agenta w tle po każdym zalogowaniu do komputera
(Linux: usługa użytkownika systemd, macOS: LaunchAgent, Windows: Harmonogram zadań). **n** uruchamia go w tym oknie — zostaw je otwarte.
Później włączysz lub wyłączysz autostart poleceniem `kaldrix-agent-worker autostart on|off --profile …` z sekcji **Uruchom agenta**.
Bez autostartu skopiuj stamtąd polecenie `run` i zostaw okno otwarte.
Jeśli włączyłeś dostęp do kosztorysów, poczekaj na stan **Dostępny**, otwórz kosztorys i wybierz **Moi agenci → Dołącz kosztorys**.
Sprawdź nazwę i zapytaj „Które pozycje warto sprawdzić przed wysłaniem oferty?”.

Tylko Ty widzisz profil i rozmowy w Kaldrix. Dostawca AI otrzymuje Twoją wiadomość, instrukcje,
ostatnie wypowiedzi i dołączone dane. Agent może przeczytać do 50 pierwszych pozycji kosztorysu.
Ceny widzi tylko wtedy, gdy masz do nich dostęp i należysz do zespołu firmy. Agent proponuje
poprawki bez zapisywania zmian w Kaldrix.

## Zadania AI

1. Przy łączeniu komputera zaznacz **Zadania**. Otwórz ikonę agenta i wybierz **Zadania AI**.
2. Wybierz **Dodaj zadanie** lub **Wybierz z tablicy**. Otwórz zapisaną kartę, kliknij **Zleć agentowi** i wyślij pytanie, np. „Jakich wymiarów jeszcze brakuje?”.
3. Na liście **Zadania AI** wybierz **Kontynuuj**, aby wrócić do rozmowy. Tylko Ty widzisz rozmowę i etykietę **AI**. Osoba przypisana do zadania pozostaje bez zmian.
4. Aby przekazać ustalenia zespołowi, wybierz **Otwórz zadanie → Kontynuuj → Wstaw do komentarza**. Sprawdź szkic. Dopiero **Dodaj komentarz** udostępni treść osobom z dostępem do zadania.

<a id="access"></a>

## Gdy nie możesz potwierdzić dostępu

Polecenie z profilu samo wykrywa zgodę udzieloną w innej firmie i otwiera ją ponownie — wtedy wybierz firmę z profilem agenta.
Jeśli to nie pomaga albo używasz `connect`:

1. Przerwij `connect` skrótem Ctrl+C. Uruchom polecenie pod komunikatem o braku dostępu MCP. Jeśli korzystasz z przykładu poniżej, wybierz swój program i zastąp `dach` wartością po `--profile` z aplikacji.

   **Codex CLI**
   ```text
   kaldrix-agent-worker setup codex --server https://api.kaldrix.pl/core-service --profile dach --reauthorize
   ```

   **Claude Code**
   ```text
   kaldrix-agent-worker setup claude --server https://api.kaldrix.pl/core-service --profile dach --reauthorize
   ```

2. Potwierdź ponowne połączenie. W przeglądarce wybierz właściwe konto i firmę. W starszym Claude Code użyj `/mcp`.
3. Uruchom ponownie całe polecenie `connect` z aplikacji. Wpisz nowy kod z terminala w Kaldrix.

## Rozmowy i ważność dostępu

- **Kolejka** pokazuje bieżącą pracę i oczekujące polecenia. Wybierz **Otwórz rozmowę** lub **Nowa rozmowa**.
- **Więcej → Zakończ rozmowę** zatrzymuje jej polecenia i przenosi ją do **Historia → Archiwum**. **Przywróć** pozwala pisać dalej. Anulowane polecenia pozostają zatrzymane. **Więcej → Usuń rozmowę** trwale usuwa jej wiadomości po potwierdzeniu.
- W **Komputer** sprawdzisz system i datę wygaśnięcia. Wybierz **Dostęp**, aby zobaczyć zakresy. Nowe połączenia są ważne 30 dni. Jeśli dostęp wygasł lub chcesz zmienić zakres, wybierz **Odłącz komputer**, potem **Połącz komputer**. Wykonaj nowe polecenie `connect`. Polecenie `reload` odczytuje stan, nie odnawia zgody.
- Odłączenie zachowuje rozmowy. **Edytuj → Usuń agenta** usuwa profil, rozmowy i kolejkę. Przy najbliższym sprawdzeniu działający worker zakończy pracę i spróbuje wyświetlić powiadomienie systemowe. Komunikat zobaczysz też w terminalu. Konto w programie AI i jego osobne połączenie MCP pozostają bez zmian.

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

Jeśli serwer ma własną nazwę, ustaw zmienną `KALDRIX_CLAUDE_MCP_NAME` na tę nazwę w terminalu, w którym używasz workera. Sprawdzi tylko ten wpis.

### Wtyczka Kaldrix do Codexa i Claude Code (opcjonalna)

MCP łączy program z Kaldrix. Wtyczka podpowiada AI, jak pracować z projektami i kosztorysami.
Nadal samodzielnie zatwierdzasz dostęp w przeglądarce. Podczas łączenia z kaldrix.pl wersja 0.1.2
może zaproponować instalację z [GitHuba](https://github.com/soft-yoo/kaldrix-mcp-plugins).

**Jeśli kreator proponuje instalację z programu**, wtyczka jest już w paczce. Możesz ją dodać bez npm i pobierania z GitHuba. Pomaga w pracy bezpośrednio w terminalu. Przy zleceniach z aplikacji agent korzysta tylko z przekazanych danych, bez wtyczek i narzędzi.

**Aktualizacja z paczki.** Wpisz `kaldrix-agent-worker update check`, a potem `kaldrix-agent-worker update`. Uruchom pobrany instalator zgodnie ze wskazówkami. Wybierz jedno z poniższych poleceń i zastąp `dach` wartością po `--profile` z aplikacji.

```text
kaldrix-agent-worker setup codex --server https://api.kaldrix.pl/core-service --profile dach
kaldrix-agent-worker setup claude --server https://api.kaldrix.pl/core-service --profile dach
```

Jeśli w paczce jest nowsza wtyczka, porównaj wersje. Po potwierdzeniu uruchom ponownie program AI. Nie musisz odłączać komputera. Katalog z GitHuba pozostaje bez zmian.

**Instalacja z GitHuba.** Jeśli kreator zainstalował wtyczkę, pomiń polecenia. Przy osobnym katalogu Codexa skorzystaj z kreatora.
Przy ręcznej instalacji wybierz tylko swój program. Jeśli masz już katalog `kaldrix`, sprawdź jego
źródło przez `codex plugin marketplace list --json` lub `claude plugin marketplace list --json`.
Nie dodawaj go ponownie. W Claude Code możesz też zachować
[oficjalny katalog dla Claude](https://github.com/soft-yoo/kaldrix-claude-plugin).
Jeśli nie rozpoznajesz źródła, przerwij instalację.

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

Na liście odszukaj `kaldrixprod@kaldrix` i rozpocznij nową rozmowę.
[Jak zaktualizować wtyczkę](https://github.com/soft-yoo/kaldrix-mcp-plugins#jak-zaktualizować-połączenie).
Aktualizacja workera 0.1.2 i wtyczki z GitHuba to oddzielne czynności.

### Cursor CLI i MCP

Jeśli polecenie `cursor-agent --version` wskazuje obsługiwaną wersję Grok Build, zaloguj się przez `cursor-agent login`.
Użyj `kaldrix-agent-worker setup cursor --server https://api.kaldrix.pl/core-service` i wykonaj kroki z terminala.
Ta opcja pomaga dodać MCP do programu. Profil agenta do rozmów w Kaldrix wymaga Codex CLI lub Claude Code.

## Wznawianie pracy i aktualizacje

W przykładach zastąp `dach` identyfikatorem profilu z aplikacji.

| Chcę | Polecenie |
| --- | --- |
| Zobaczyć pomoc | `kaldrix-agent-worker help` |
| Powtórzyć konfigurację MCP | `kaldrix-agent-worker onboard` |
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
