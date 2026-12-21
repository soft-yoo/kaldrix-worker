# Kaldrix Agent Worker · Beta

[Start](https://github.com/soft-yoo/kaldrix-worker) · **Polski** · [English](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.en.md) · [Wydania](https://github.com/soft-yoo/kaldrix-worker/releases)

Połącz komputer z prywatnym agentem w Kaldrix. Sprawdź, czy masz dostęp do **Ustawienia → Integracje → Agenci**
i czy firma włączyła połączenia w **Ustawienia → Integracje → Serwer MCP**.

[Połącz MCP](https://kaldrix.pl/pomoc/mcp-quick-start) · [Dodaj agenta krok po kroku](https://kaldrix.pl/pomoc/local-agent)

## 1. Zainstaluj Kaldrix Agent Worker

**Masz wersję starszą niż 0.1.2?** Zatrzymaj program skrótem Ctrl+C i ponownie uruchom polecenie instalacji.

**Najprościej z profilu.** Potrzebujesz płatnego planu Claude (Pro lub Max) dla Claude Code albo ChatGPT
(Plus, Pro lub Business) dla Codex CLI. W [Kaldrix → Agenci](https://app.kaldrix.pl/ai) wybierz **Połącz komputer**
przy swoim agencie i skopiuj polecenie instalacji. Wklej je do terminala i raz potwierdź **Kontynuować? [T/n]**.
Terminal prowadzi przez sześć kroków: pobiera agenta, w razie potrzeby instaluje Claude Code lub Codex oficjalnym
instalatorem producenta, prosi o logowanie, łączy MCP z wtyczką Kaldrix i otwiera zgodę w przeglądarce.
Zaloguj się do programu AI i do Kaldrix. Osobno sprawdź dostęp komputera i wybierz **Zezwól i połącz**.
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
Jeśli komputer jest już połączony, [wznów pracę na tym samym profilu](#worker-restart).

### Co się stanie, gdy ponownie wkleję polecenie?

Od wersji 0.1.3 tym samym poleceniem możesz zainstalować lub zaktualizować program.
Instalator 0.1.2 może ponownie wyświetlić `installed` i zastąpić plik w tym samym folderze.

- **`already up to date`** oznacza, że masz już tę wersję. Instalator pomija pobieranie programu. Możesz dokończyć konfigurację.
- **`Update Kaldrix Agent Worker from … to …?`** pokazuje obie wersje. Poczekaj na zakończenie zadań i zatrzymaj program. Wpisz `y`, aby go zaktualizować, lub naciśnij Enter, żeby zachować obecną wersję.
- **`Replace the existing worker`** oznacza, że instalator nie rozpoznał pliku. Jeśli masz wątpliwości, naciśnij Enter.

Aktualizacja zachowuje profile. [Wznów każdego agenta osobno](#worker-restart), żeby używał nowej wersji.
Jeśli dopiero łączysz komputer, wybierz **Połącz komputer → Mam już program** i wklej polecenie `connect` z profilu.

<a id="mcp"></a>

## 2. Zaloguj się i połącz z MCP Kaldrix

Wybierz **jeden** program z tabeli. Kliknij jego nazwę i zainstaluj go zgodnie z instrukcją.
Otwórz nowy terminal. Samo logowanie do aplikacji na pulpicie nie wystarczy.

| Program i instalacja | Sprawdź wersję | Zaloguj się | Sprawdź logowanie |
| --- | --- | --- | --- |
| [Codex CLI](https://developers.openai.com/codex/cli/) | `codex --version` | `codex login` | `codex login status` |
| [Claude Code](https://code.claude.com/docs/en/setup) | `claude --version` | `claude auth login` | `claude auth status` |

1. W **Ustawienia → Integracje → Agenci** wybierz **Dodaj agenta** lub **+** na telefonie. Wpisz imię, wybierz program i opisz sposób pracy. Wybierz **Zapisz i połącz komputer** lub przy istniejącym profilu **Połącz komputer**.
2. Wybierz swój system i **Mam już program**. Skopiuj do terminala całe polecenie `connect`. Zawiera pełną ścieżkę, identyfikator profilu i opcję `--provider codex` lub `--provider claude`.
3. Zaloguj się do programu AI. Jeśli brakuje [wtyczki Kaldrix](https://github.com/soft-yoo/kaldrix-mcp-plugins), możesz zgodzić się na instalację w terminalu. Wtyczka dodaje instrukcje. Połączenie MCP działa także bez niej.
   - **Codex CLI** może poprosić o osobny katalog, jeśli masz globalne instrukcje w `AGENTS.md`. Zaloguj się w tym katalogu. Gdy na koncie OpenAI jest włączone logowanie kodem urządzenia, możesz dopisać `--device-auth` do polecenia. Kod logowania Codexa wpisz tylko na stronie OpenAI.
   - **Claude Code** może rozpocząć logowanie do MCP z terminala. Jeśli masz starszą wersję, uruchom w drugim terminalu `claude`, wpisz `/mcp`, wybierz wskazany serwer i wróć do pierwszego okna.
4. Jeśli brakuje połączenia MCP, potwierdź dodanie serwera. W przeglądarce wybierz **to samo konto Kaldrix i tę samą firmę**, co w aplikacji.
5. Jeśli terminal wyświetli kod, w ciągu 10 minut wpisz ośmioznakowy **kod z własnego terminala** w polu **Kod z terminala** przy profilu w [Kaldrix](https://app.kaldrix.pl/ai). Wybierz **Sprawdź kod**. Sprawdź program i system komputera. Jeśli ich nie rozpoznajesz, wybierz **Odmów**.
6. Do rozmowy wystarczą wiadomości i odpowiedzi. W **Co agent może sprawdzać** zaznacz potrzebne dane, np. **Kosztorysy**.
   Jeśli widzisz **Co agent może zapisywać od razu**, zwykłe zmiany w wybranych obszarach agent zapisze bez pytania. Opcje **Usuwanie i nadpisywanie** i **Przywracanie z historii** wybierasz osobno.
   Wybierz **Zezwól i połącz**. Zostaw terminal otwarty. Sam odbierze potwierdzenie.

Nowe opcje zobaczysz przy łączeniu, jeśli obsługują je program na komputerze i serwer. Sama aktualizacja nie rozszerza dostępu. Aby zmienić uprawnienia, połącz komputer ponownie. Przy wcześniejszej zgodzie nadal zatwierdzasz każdą zmianę w rozmowie.

**Starszy sposób łączenia.** Wybierz **Połącz ręcznie**. Od wersji 0.1.2 użyj polecenia z `--manual`. W starszej pomiń tę opcję. Dopiero gdy terminal poprosi o kod, wygeneruj go w aplikacji i wklej w terminalu. Przy takim połączeniu każda zmiana wymaga zatwierdzenia. Nie da się przyznać uprawnień do usuwania ani do przywracania z historii. [Brak dostępu do MCP?](#access)

<a id="run"></a>

## 3. Uruchom agenta

Na koniec konfiguracji terminal sprawdza połączenie, pokazuje polecenia dla profilu i pyta o autostart. **T** uruchamia agenta w tle po każdym zalogowaniu do komputera
(Linux: usługa użytkownika systemd, macOS: LaunchAgent, Windows: Harmonogram zadań). **n** uruchamia go w tym oknie — zostaw je otwarte.
Po zatrzymaniu agenta wybierz w profilu **Wznów agenta → Uruchom**. W sekcji **Praca w tle** znajdziesz
polecenia **Włącz**, **Sprawdź** i **Wyłącz**. Skopiuj wybrane polecenie i wykonaj je w terminalu.
W **Pomoc i polecenia → Uruchom** możesz też wybrać **Praca w tle → Włącz** (`autostart on`) albo **Uruchom agenta w terminalu** (`run`).
Użyj tylko jednego polecenia. Po `run` zostaw okno otwarte.
Jeśli włączyłeś dostęp do kosztorysów, poczekaj na stan **Dostępny**, otwórz kosztorys i wybierz **Moi agenci → Dołącz kosztorys**.
Sprawdź nazwę i zapytaj „Które pozycje warto sprawdzić przed wysłaniem oferty?”.

Tylko Ty widzisz rozmowy i wysyłasz polecenia do swojego agenta. Administrator firmy widzi podstawowe dane profilu i może go zablokować lub odblokować. Dostawca AI otrzymuje Twoją wiadomość, instrukcje,
ostatnie wypowiedzi, dołączone dane i dane, które agent odczyta z Kaldrix w zakresie Twojej zgody.
Ceny widzi tylko wtedy, gdy masz do nich dostęp i należysz do zespołu firmy.

Kaldrix może automatycznie dołączyć do pytania pasujące wpisy z pamięci, np. Twoje preferencje, zasady firmy lub ustalenia z budowy.
Dostawca AI otrzyma wtedy także te informacje. Aby pominąć zapisane wpisy, przy tworzeniu rozmowy wybierz **Bez pamięci**.
Dostawca nadal otrzyma instrukcje profilu, ostatnie wypowiedzi z tej rozmowy i dane, które dołączysz.

W profilu wybierz **Połączenie → Dostępne działania**. Lista uwzględnia Twoje uprawnienia w firmie, zgodę na dostęp przez MCP i dostęp komputera.
Filtr **Bez pytania** pokazuje, co agent może sprawdzić lub zapisać od razu.
W rozmowie zatwierdzasz usuwanie i nadpisywanie, przywracanie z historii, działania oznaczone **Udostępnianie**
oraz te, które wymagają potwierdzenia w MCP, np. zmianę ceny usługi w cenniku.
W sekcji **Zmiany do zatwierdzenia** sprawdź, co agent zmieni oraz kto może otrzymać dane i jakie.
Wybierz **Zatwierdź** albo **Odrzuć**. Masz 10 minut na decyzję. W tym czasie zostaw komputer włączony.

## Prywatne pliki i historia

Ikona robota w nagłówku otwiera rozmowę. Zielona kropka oznacza, że co najmniej jeden komputer jest dostępny. Gdy nie ma połączenia, wybierz **Local Agent** lub **Serwer MCP**. Uśpiony komputer podejmie oczekujące polecenie po wznowieniu pracy, o ile połączenie i rozmowa nadal są ważne.

Upuść do czterech plików w rozmowie lub wybierz **Dodaj pliki**. Obrazy PNG, JPG i WebP mogą mieć do 1 MB, a PDF, XLSX, TXT, Markdown i CSV do 10 MB. Wyślij wiadomość, aby agent mógł odczytać załączniki tego polecenia. Na przykład poproś o porównanie dwóch ofert i tabelę XLSX. Wybrany dostawca AI może otrzymać zawartość plików. Pliki w rozmowach zajmują miejsce w limicie firmy. Tylko Ty widzisz je w **Plikach agenta**.

W powiększonym czacie po lewej znajdziesz historię. Na telefonie wybierz **Historia**. W menu rozmowy możesz ją zakończyć, przywrócić lub usunąć. Kaldrix automatycznie usuwa każdą rozmowę i jej pliki **30 dni od utworzenia rozmowy**, również w archiwum. Zapisz potrzebne wyniki wcześniej. W **Plikach agenta** możesz usunąć pojedynczy plik po zakończeniu polecenia. Niewysłane pliki wygasają po 24 godzinach.

## Opcjonalny Blender

1. Wybierz **Ustawienia → Integracje → Agenci**, otwórz swój profil, wybierz edycję i w sekcji **Programy na komputerze** włącz **Zezwól na uruchamianie Blendera**. Zapisz profil.
2. Zainstaluj Blendera z obsługą trybu offline i eksportem glTF. Zatrzymaj poprzednią instancję agenta. Wybierz przykład dla swojego systemu. Wpisz ścieżkę do zainstalowanego programu i nazwę profilu z polecenia `run` w aplikacji zamiast `dach`. Uruchom oba polecenia w tym samym oknie.

**Linux**

```bash
export KALDRIX_BLENDER_PATH=/usr/bin/blender
kaldrix-agent-worker run --profile dach
```

**Windows PowerShell**

```powershell
$env:KALDRIX_BLENDER_PATH = 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe'
kaldrix-agent-worker run --profile dach
```

3. Napisz „Zaprojektuj obudowę pompy ciepła o wymiarach 1 × 0,9 × 0,4 m z jednym wentylatorem. Utwórz model GLB w Blenderze”. Sprawdź nazwę, wymiary, kolory i położenie brył. Wybierz **Uruchom Blender** albo **Odrzuć**. Każdy model wymaga nowej zgody.
4. Przy załączniku GLB wybierz **Obejrzyj model**. Możesz go obrócić i pobrać. Dopiero **Dodaj do biblioteki → Zapisz** tworzy osobną kopię w **Grafika → Modele 3D**, widoczną dla osób z dostępem do grafiki firmy. Aby użyć kopii w projekcie, wybierz projekt, otwórz go i wskaż miejsce wstawienia. Usunięcie rozmowy nie usuwa tej kopii.

Agent tworzy model z maksymalnie 100 prostopadłościanów, walców i elipsoid. Na eksport ma minutę. Wynik może mieć do 10 MB. Sam opis pomysłu nie jest gotowym modelem. Jeśli nie widzisz propozycji, sprawdź wersję workera, przełącznik i ścieżkę. Zmienna z przykładu działa w tym terminalu. Program uruchamiany w tle musi mieć tę samą zmienną w swoim środowisku. Aby wyłączyć Blendera, wyłącz opcję w profilu i uruchom agenta bez tej zmiennej.

## Zadania AI

1. Przy łączeniu komputera zaznacz **Zadania**. Otwórz ikonę agenta i wybierz **Zadania AI**.
2. Wybierz **Dodaj zadanie** lub **Wybierz z tablicy**. Otwórz zapisaną kartę, kliknij **Zleć agentowi** i wyślij pytanie, np. „Jakich wymiarów jeszcze brakuje?”.
3. Na liście **Zadania AI** wybierz **Kontynuuj**, aby wrócić do rozmowy. Tylko Ty widzisz rozmowę i etykietę **AI**. Osoba przypisana do zadania pozostaje bez zmian.
4. Aby przekazać ustalenia zespołowi, wybierz **Otwórz zadanie → Kontynuuj → Wstaw do komentarza**. Sprawdź szkic. Dopiero **Dodaj komentarz** udostępni treść osobom z dostępem do zadania.

<a id="access"></a>

## Jak sprawdzić i naprawić MCP

Sprawdź, czy `kaldrix-agent-worker --help` pokazuje `mcp check` i `mcp repair`.
Pierwsze polecenie sprawdza program, logowanie, MCP na komputerze i opcjonalną wtyczkę. Niczego nie zmienia.
Drugie proponuje potrzebne kroki i ponawia sprawdzenie. Każdą zmianę zatwierdzasz w terminalu.

**Pracujesz bezpośrednio w terminalu.** W **Serwer MCP → Połączenie** wybierz Codex lub Claude Code
i **Sprawdź i napraw MCP**. Przykład dla Codex CLI na kaldrix.pl pomija profil agenta.
Dla Claude Code w obu poleceniach zastąp `--provider codex` przez `--provider claude`.

```text
kaldrix-agent-worker mcp check --provider codex --server https://api.kaldrix.pl/core-service
kaldrix-agent-worker mcp repair --provider codex --server https://api.kaldrix.pl/core-service
```

W razie potrzeby program zaproponuje instalację Codex CLI lub Claude Code, logowanie i zgodę w przeglądarce.
Na kaldrix.pl możesz też zainstalować lub zaktualizować wtyczkę. Możesz pominąć ten krok bez utraty dostępu.

Bez profilu sprawdzenie nie potwierdzi dostępu do firmy. Jeśli program łączy się z inną firmą lub zgoda
wygasła, potwierdź ponowne logowanie w kreatorze, nawet gdy na komputerze wszystko działa. Po naprawie
otwórz nową rozmowę w programie AI i zapytaj, z którą firmą w Kaldrix ma połączenie.

**Komputer jest już połączony z agentem.** Jeśli `run`, `status` lub `doctor` prosi o połączenie z MCP,
zachowaj ważne połączenie komputera. Aktualizacja programu nie odnawia zgody MCP.

1. W **Agenci** wybierz **Wznów agenta → Napraw MCP**. Gdy agent działa, wybierz **Komputer → MCP i wtyczka**.
2. Wybierz system i **Sprawdź MCP**. Wykonaj polecenie z aplikacji. Zachowaj program, adres i `--profile`.
   Dzięki temu program sprawdzi także dostęp profilu w Kaldrix.
3. Gdy potrzebna jest zmiana, wybierz **Kreator naprawy** i wykonaj polecenie z `mcp repair`.
   W wersji 1.7.0 wybierz **Ręcznie** i użyj `setup` z `--reauthorize`, aby odnowić zgodę.
   W przeglądarce wybierz konto i firmę z profilu. Zatwierdź potrzebne uprawnienia.
4. Gdy wrócisz do Kaldrix, aplikacja ponownie sprawdzi zgodę dla tego programu w Twojej firmie.
   Możesz też wybrać **Sprawdź ponownie**. Jeśli nadal brakuje dostępu, sprawdź członkostwo w firmie,
   moduł AI i **Serwer MCP → Połączenie**. Po naprawie [uruchom zatrzymanego agenta](#run).

**Dopiero łączysz komputer.** Jeśli kreator ponownie otworzy okno zgody, wybierz firmę z profilem agenta.
Gdy `connect` nadal czeka na zgodę, wykonaj poniższe kroki.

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

- W profilu wybierz **Aktywność agenta → Historia**, aby wrócić do rozmowy. **Serwer MCP → Historia** pokazuje zapisane operacje, a **Dostępne działania** w profilu pokazują, co agent może zrobić.
- **Kolejka** pokazuje bieżącą pracę i oczekujące polecenia. Wybierz **Otwórz rozmowę** lub **Nowa rozmowa**.
- **Więcej → Zakończ rozmowę** zatrzymuje jej polecenia i przenosi ją do **Historia → Archiwum**. **Przywróć** pozwala pisać dalej. Anulowane polecenia pozostają zatrzymane. **Więcej → Usuń rozmowę** trwale usuwa jej wiadomości po potwierdzeniu.
- W **Komputer** sprawdzisz system i datę wygaśnięcia. Wybierz **Dostęp**, aby zobaczyć zakresy. Nowe połączenia są ważne 30 dni. Jeśli dostęp wygasł lub chcesz zmienić zakres, wybierz **Odłącz komputer**, potem **Połącz komputer**. Wykonaj nowe polecenie `connect`. Polecenie `reload` odczytuje stan, nie odnawia zgody.
- Odłączenie zachowuje rozmowy. W szczegółach własnego profilu wybierz **Usuń agenta**, aby usunąć profil, rozmowy i kolejkę. Przy najbliższym sprawdzeniu działający worker zakończy pracę i spróbuje wyświetlić powiadomienie systemowe. Komunikat zobaczysz też w terminalu.

### Historia w Codex CLI

Rozmowa bez pamięci wymaga workera od wersji 1.9.0. Po aktualizacji uruchom profil ponownie. W takim wątku Kaldrix zachowuje wiadomości, a worker pomija zapis sesji w Codex CLI.

Domyślnie worker nie zapisuje sesji do `codex resume`. Kopie mogą zawierać dane firmy i wcześniejsze wiadomości.
Usunięcie rozmowy w Kaldrix nie usuwa kopii na komputerze.

1. Sprawdź, czy `kaldrix-agent-worker --help` wymienia `history`, a `codex resume --help` pokazuje `--all` i `--include-non-interactive`.
2. W aktywnym profilu Codexa wybierz **Pomoc i polecenia → Historia w Codex CLI**. Wykonaj polecenie z `history on` i potwierdź w terminalu. Ustawienie sprawdzisz przez `history status`.
3. Wyślij nową wiadomość w Kaldrix. Zapis działa też w istniejących rozmowach, bez restartu. Pomija rozmowy bez pamięci, rutyny i szkice wycen.
4. Wykonaj `history open` dla tego profilu. Każde polecenie ma osobną sesję. Lista obejmuje też inne sesje z tego samego katalogu Codexa. Wznowienie w Codexie działa poza Kaldrix i może mieć inne uprawnienia.

`history off` zatrzymuje dalszy zapis. Wcześniejsze kopie pozostają na komputerze. Po nowym parowaniu zapis jest wyłączony.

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
Nadal samodzielnie zatwierdzasz dostęp w przeglądarce. Podczas łączenia z kaldrix.pl kreator
może zaproponować instalację z [GitHuba](https://github.com/soft-yoo/kaldrix-mcp-plugins).

**Jeśli kreator proponuje instalację z programu**, wtyczka jest już w paczce. Możesz ją dodać bez npm i pobierania z GitHuba. Pomaga w pracy bezpośrednio w terminalu. Przy zleceniach z aplikacji agent ma już wskazówki tej wtyczki i nie potrzebuje jej instalacji.

**Aktualizacja z paczki.** Wpisz `kaldrix-agent-worker update check`, a potem `kaldrix-agent-worker update`. Uruchom pobrany instalator zgodnie ze wskazówkami. [Sprawdź wtyczkę i uruchom kreator naprawy](#access). Jeśli Twój program nie ma `mcp repair`, użyj jednego z poniższych poleceń i zastąp `dach` wartością po `--profile` z aplikacji.

```text
kaldrix-agent-worker setup codex --server https://api.kaldrix.pl/core-service --profile dach
kaldrix-agent-worker setup claude --server https://api.kaldrix.pl/core-service --profile dach
```

Jeśli w paczce jest nowsza wtyczka, porównaj wersje. Po potwierdzeniu uruchom ponownie program AI. Nie musisz odłączać komputera.

**Wtyczka z GitHuba.** `mcp check` korzysta z katalogu zapisanego na komputerze. Żeby sprawdzić, czy na GitHubie jest nowsza wersja, uruchom `mcp repair` i zgódź się na odświeżenie katalogu. Zobaczysz obie wersje przed potwierdzeniem aktualizacji.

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
Aktualizacja workera i wtyczki z GitHuba to oddzielne czynności.

### Cursor CLI i MCP

Jeśli polecenie `cursor-agent --version` wskazuje obsługiwaną wersję Grok Build, zaloguj się przez `cursor-agent login`.
Użyj `kaldrix-agent-worker setup cursor --server https://api.kaldrix.pl/core-service` i wykonaj kroki z terminala.
Ta opcja pomaga dodać MCP do programu. Profil agenta do rozmów w Kaldrix wymaga Codex CLI lub Claude Code.

## Wznawianie pracy i aktualizacje

W przykładach zastąp `dach` identyfikatorem profilu z aplikacji.

| Chcę | Polecenie |
| --- | --- |
| Zobaczyć pomoc | `kaldrix-agent-worker help` |
| Przywrócić dostęp MCP | [Napraw MCP w profilu](#access) |
| Sprawdzić stan | `kaldrix-agent-worker status --profile dach` |
| Otworzyć podgląd w terminalu | `kaldrix-agent-worker dashboard --profile dach` |
| Sprawdzić zapis sesji Codexa | `kaldrix-agent-worker history status --profile dach` |
| Sprawdzić konfigurację | `kaldrix-agent-worker doctor --profile dach` |
| Wznowić pracę | `kaldrix-agent-worker run --profile dach` |
| Sprawdzić autostart | `kaldrix-agent-worker autostart status --profile dach` |
| Zmienić program | `kaldrix-agent-worker provider claude --profile dach` lub `kaldrix-agent-worker provider codex --profile dach` |
| Sprawdzić zainstalowaną wersję | `kaldrix-agent-worker --version` |
| Sprawdzić aktualizacje | `kaldrix-agent-worker update check` |
| Pobrać sprawdzony instalator | `kaldrix-agent-worker update` |
| Odłączyć komputer | `kaldrix-agent-worker disconnect --profile dach` |

Jeśli w kokpicie widzisz pasek sterowania, klawiszem **Tab** zmienisz widok między **Stan**, **Dostęp** i **Pomoc**.
**D** sprawdza logowanie, MCP i stan opcjonalnej wtyczki. **R** odświeża dane, a **Q** zamyka sam podgląd.
Przed zmianą programu AI poczekaj na zakończenie zadań i połącz drugi program z MCP tej samej firmy.

Jeden profil możesz połączyć z jednym komputerem. Zamknięcie terminala zatrzymuje agenta uruchomionego w tym oknie.
Aby cofnąć dostęp, wybierz **Komputer → Dostęp → Odłącz komputer** w Kaldrix, nawet jeśli komputer jest wyłączony.

<a id="worker-restart"></a>

### Dlaczego po aktualizacji nie widzę wersji w profilu?

Agent zgłasza wersję podczas pracy na danym profilu. Starsze wydania mogą jej nie zgłaszać.
Sam brak numeru nie mówi, czy program jest aktualny. Polecenia `--version` i `update check` oraz instalator
z opcją `--no-setup` (`-NoSetup` na Windowsie) nie uruchamiają agenta ani nie wysyłają wersji do Kaldrix.

1. Poczekaj na zakończenie zadań. Zatrzymaj każdego agenta korzystającego z tego programu. Jeśli działa w terminalu, naciśnij **Ctrl+C**. Jeśli działa w tle, wykonaj polecenie `autostart off` z profilu.
2. Jeśli masz już aktualną wersję, pomiń instalację. Jeśli pobrałeś instalator poleceniem `update`, wykonaj wyświetlone polecenie instalacji. Nie odłączaj komputera.
3. Wznów każdego agenta osobno. Z tego samego profilu skopiuj do terminala polecenie z `run` i zostaw okno otwarte. Do pracy w tle użyj zamiast tego polecenia z `autostart on`.
4. W profilu sprawdź **Połączenie → Wersja i aktualizacje**. Gdy agent zgłosi dostępność nowszej wersji, zobaczysz **Dostępna aktualizacja** w profilu i na liście **Agenci**.

**Automatyczne aktualizacje są opcjonalne.** Domyślnie agent tylko informuje o nowej wersji. Jeśli w zainstalowanym wydaniu polecenie `kaldrix-agent-worker --help` pokazuje `--auto-update`, możesz dopisać tę opcję na końcu polecenia z `run` lub `autostart on`. Na Linuksie i macOS po instalacji agent sam wznowi pracę, gdy kolejka będzie pusta. Na Windowsie po instalacji uruchom agenta ponownie.
