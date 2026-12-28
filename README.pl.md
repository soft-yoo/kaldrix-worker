# Kaldrix OpenAI Worker · Beta 2.1.0

[Masz już wersję 2.0.0? Przejdź do aktualizacji.](#upgrade)

[Start](https://github.com/soft-yoo/kaldrix-worker) · **Polski** · [English](https://github.com/soft-yoo/kaldrix-worker/blob/main/README.en.md) · [Wydania](https://github.com/soft-yoo/kaldrix-worker/releases)

Połącz komputer z prywatnym agentem w Kaldrix. Sprawdź, czy masz dostęp do **Ustawienia → Integracje → Agenci**
i czy firma włączyła połączenia w **Ustawienia → Integracje → Serwer MCP**.

[Połącz MCP](https://kaldrix.pl/pomoc/mcp-quick-start) · [Dodaj agenta krok po kroku](https://kaldrix.pl/pomoc/local-agent)

## 1. Zainstaluj Kaldrix OpenAI Worker

**Masz wersję 1.x?** Poczekaj na zakończenie pracy. W poprzednim programie wyłącz autostart dla każdego profilu przez `autostart off --profile UUID`. Sesję w terminalu zatrzymaj przez **Ctrl+C**. Zmieniła się nazwa polecenia, więc ponownie uruchom instalator z Kaldrix. W nowym terminalu sprawdź `kaldrix-openai-worker --version`.

Oba tryby wymagają Codex CLI. Worker uruchamia na Twoim komputerze Codex App Server do wykonywania zadań. Dostęp do danych przez MCP zatwierdzasz osobno w Kaldrix.

**Instalacja z abonamentem.** W [Kaldrix → Agenci](https://app.kaldrix.pl/ai) wybierz **Połącz komputer**
przy swoim agencie i skopiuj polecenie instalacji. Wklej je do terminala i raz potwierdź **Kontynuować? [T/n]**.
Terminal pobiera agenta, w razie potrzeby instaluje Codex CLI oficjalnym
instalatorem producenta, prosi o logowanie i pomaga połączyć MCP. Wtyczka Kaldrix jest opcjonalna.
Zaloguj się do Codexa przez ChatGPT, a potem do Kaldrix. Osobno sprawdź dostęp komputera i wybierz **Zezwól i połącz**.
Na koniec zdecyduj o autostarcie.
Gdy coś się nie uda, terminal poda polecenie, które dokończy pracę od tego miejsca.

**Instalacja bez profilu.** Poniższe polecenia sprawdzą, czy masz Codex CLI,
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

**Otwórz nowy terminal** i wpisz `kaldrix-openai-worker --version`. Jeśli terminal nie rozpoznaje
polecenia, użyj pełnej ścieżki z aplikacji lub polecenia ustawiającego `PATH` z instalatora.
Jeśli komputer jest już połączony, [wznów pracę na tym samym profilu](#worker-restart).

### Co się stanie, gdy ponownie wkleję polecenie?

To samo polecenie służy do instalacji i aktualizacji Kaldrix OpenAI Worker.

- **`already up to date`** oznacza, że masz już tę wersję. Instalator pomija pobieranie programu. Możesz dokończyć konfigurację.
- **`Update Kaldrix OpenAI Worker from … to …?`** pokazuje obie wersje. Poczekaj na zakończenie zadań i zatrzymaj program. Wpisz `y`, aby go zaktualizować, lub naciśnij Enter, żeby zachować obecną wersję.
- **`Replace the existing worker`** oznacza, że instalator nie rozpoznał pliku. Jeśli masz wątpliwości, naciśnij Enter.

Aktualizacja zachowuje profile. [Wznów każdego agenta osobno](#worker-restart), żeby używał nowej wersji.
Jeśli dopiero łączysz komputer, wybierz **Połącz komputer → Mam już program** i wklej polecenie `connect` z profilu.

### Jak użyć własnego klucza OpenAI i wybrać model?

W profilu agenta otwórz **Rozliczenie OpenAI**. Wybór zmienia następne polecenie w terminalu. Trwająca sesja zachowuje swoje ustawienia. Wpisz `kaldrix-openai-worker --help`, żeby sprawdzić, które opcje obsługuje Twoja wersja.

- **ChatGPT.** W kreatorze zaloguj się przez ChatGPT dla tego profilu. Worker korzysta z limitów wybranego konta. Każdy profil ma osobne logowanie na tym komputerze. Sprawdzisz je poleceniem `kaldrix-openai-worker doctor --profile UUID`.
- **Własny klucz API.** OpenAI nalicza opłaty osobno za użycie API. Do uruchomienia służy `run --openai-api`. Ten tryb nie zapisuje sesji w Codex CLI.

**Pierwsze połączenie z kluczem.** Wybierz **Połącz komputer → Własny klucz API**. Zainstaluj Codex CLI na komputerze, który ma wykonywać zadania. Pomiń logowanie do ChatGPT. Wykonaj polecenia z profilu. Przy `connect` i `run` sprawdź obecność `--openai-api`. W przeglądarce zatwierdź dostęp do właściwej firmy w Kaldrix i osobno dostęp komputera.

**Komputer już połączony.** Zatrzymaj poprzednią sesję skrótem **Ctrl+C**. Jeśli agent działa w tle, wykonaj dla tego profilu polecenie `autostart off`. W sekcji **Uruchom** wybierz **Własny klucz API**. Skopiuj i wykonaj polecenie `run` z opcją `--openai-api`. Zostaw terminal otwarty. Praca w tle jest dostępna tylko przy logowaniu przez ChatGPT z domyślnym modelem.

**Gdzie wpisać klucz?** Tylko na prośbę terminala. Wklej klucz i naciśnij **Enter**. Znaki będą ukryte. Nie wpisuj klucza w poleceniu, w aplikacji ani w rozmowie. Worker nie wysyła klucza do Kaldrix. Jeśli nie ma zapisanego klucza lub systemowy magazyn haseł jest niedostępny, `run --openai-api` poprosi o klucz tylko na czas tej sesji.

**Jak zapamiętać klucz?** W sekcji **Klucz na tym komputerze** wybierz czynność i wykonaj wyświetlone polecenie w terminalu. W przykładach zastąp `UUID` identyfikatorem profilu z aplikacji.

- **Zapisz** — `kaldrix-openai-worker openai login --profile UUID`. Worker zapisze klucz w systemowym magazynie haseł dla połączonego profilu Codexa na tym urządzeniu. Kolejne uruchomienia z `--openai-api` użyją zapisanego klucza.
- **Sprawdź** — `kaldrix-openai-worker openai status --profile UUID`. Sprawdzisz, czy klucz jest zapisany, bez wyświetlania jego treści.
- **Usuń** — zatrzymaj agenta i wykonaj `kaldrix-openai-worker openai logout --profile UUID`. Usuniesz lokalną kopię. Aby unieważnić klucz, wejdź na konto OpenAI.

**Który model teraz działa?** Na liście **Agenci** znajdź agenta OpenAI i otwórz profil. Gdy komputer jest online i zgłasza tryb pracy, zobaczysz **OpenAI · ChatGPT** lub **OpenAI · API**. Jeśli wybierzesz model na tę sesję, obok trybu pojawi się jego nazwa. Gdy komputer jest offline, zobaczysz tylko **OpenAI**. Aby sprawdzić połączenie, w zakładce **Stan i naprawa** wybierz ten sam tryb.

**Jak zmienić model?** W sekcji **Uruchom → Model na tę sesję** kliknij **Wybierz w terminalu**. Możesz też wybrać model domyślny lub **Ostatni model**, jeśli aktywny agent zgłosił jego nazwę w tym trybie. Skopiuj polecenie uruchomienia. Zatrzymaj agenta, wyłącz autostart dla tego profilu i wykonaj skopiowane polecenie. Przy wyborze w terminalu Codex pokaże aktualną listę modeli dla Twojego konta. Domyślny model dla klucza API to `gpt-5.4-mini`.

W obu trybach opcja **Wybierz w terminalu** dodaje do `run` przełącznik `--choose-model`. Worker pobiera listę modeli z Codex App Server dla wybranego trybu. Jeśli znasz identyfikator modelu, zamiast tego użyj `--model ID`. Dla własnego klucza zachowaj `--openai-api`, np. `kaldrix-openai-worker run --openai-api --choose-model --profile UUID`. Wybór działa tylko w tej sesji. Przy własnym kluczu lub wyborze modelu pomiń `--auto-update`.

**Co zrobić w razie błędu?** Jeśli Codex nie obsługuje `app-server`, zaktualizuj Codex CLI i otwórz nowy terminal. Jeśli OpenAI odmawia dostępu, sprawdź klucz i dostęp do modelu. Przy komunikacie o limicie sprawdź saldo i limity projektu OpenAI. Jeśli brakuje Codexa lub wygasła zgoda MCP, uruchom [naprawę w trybie API](#access) przez `kaldrix-openai-worker repair --openai-api --profile UUID`.

<a id="mcp"></a>

## 2. Zaloguj się i połącz z MCP Kaldrix

Zainstaluj [Codex CLI](https://developers.openai.com/codex/cli/) i w nowym terminalu sprawdź `codex --version`.
Przy abonamencie zaloguj się przez ChatGPT, gdy poprosi o to kreator profilu.
Jeśli korzystasz z klucza API, pomiń logowanie do ChatGPT. Zostaw Codex CLI na komputerze także po zatwierdzeniu zgody MCP.

1. W **Ustawienia → Integracje → Agenci** wybierz **Dodaj agenta OpenAI**. W formularzu **Profil agenta OpenAI** wpisz imię i opisz sposób pracy. Wybierz **Zapisz i połącz komputer** lub przy istniejącym profilu **Połącz komputer**.
2. Wybierz swój system i **Mam już program**. Skopiuj do terminala całe polecenie `connect` z identyfikatorem profilu.
3. Jeśli brakuje [wtyczki Kaldrix](https://github.com/soft-yoo/kaldrix-mcp-plugins), możesz zgodzić się na instalację w terminalu. Wtyczka dodaje instrukcje. Połączenie MCP działa także bez niej.
   - **ChatGPT.** Aby zalogować się ponownie, uruchom `kaldrix-openai-worker setup codex --server URL --profile UUID`. Użyj adresu i identyfikatora profilu z aplikacji. Jeśli konto obsługuje logowanie kodem urządzenia, dodaj `--device-auth`. Kod wpisz tylko na stronie OpenAI.
4. Jeśli brakuje połączenia MCP, potwierdź dodanie serwera. W przeglądarce wybierz **to samo konto Kaldrix i tę samą firmę**, co w aplikacji.
5. Jeśli terminal wyświetli kod, w ciągu 10 minut wpisz ośmioznakowy **kod z własnego terminala** w polu **Kod z terminala** przy profilu w [Kaldrix](https://app.kaldrix.pl/ai). Wybierz **Sprawdź kod**. Sprawdź program i system komputera. Jeśli ich nie rozpoznajesz, wybierz **Odmów**.
6. Do rozmowy wystarczą wiadomości i odpowiedzi. W **Co agent może sprawdzać** zaznacz potrzebne dane, np. **Kosztorysy**.
   Jeśli widzisz **Co agent może zapisywać od razu**, zwykłe zmiany w wybranych obszarach agent zapisze bez pytania. Opcje **Usuwanie i nadpisywanie** i **Przywracanie z historii** wybierasz osobno.
   Wybierz **Zezwól i połącz**. Zostaw terminal otwarty. Sam odbierze potwierdzenie.

Nowe opcje zobaczysz przy łączeniu, jeśli obsługują je program na komputerze i serwer. Sama aktualizacja nie rozszerza dostępu. Aby zmienić uprawnienia, połącz komputer ponownie. Przy wcześniejszej zgodzie nadal zatwierdzasz każdą zmianę w rozmowie.

**Starszy sposób łączenia.** Wybierz **Połącz ręcznie**. Użyj polecenia z `--manual`. Dopiero gdy terminal poprosi o kod, wygeneruj go w aplikacji i wklej w terminalu. Przy takim połączeniu każda zmiana wymaga zatwierdzenia. Nie da się przyznać uprawnień do usuwania ani do przywracania z historii. [Brak dostępu do MCP?](#access)

<a id="run"></a>

## 3. Uruchom agenta

W trybie ChatGPT z domyślnym modelem kreator `onboard --profile UUID` sprawdza połączenie i pyta o autostart na obsługiwanych systemach. **T** uruchamia agenta w tle po każdym zalogowaniu do komputera
(Linux: usługa użytkownika systemd, macOS: LaunchAgent, Windows: Harmonogram zadań). **n** uruchamia go w tym oknie — zostaw je otwarte.
Po zatrzymaniu agenta wybierz w profilu **Wznów agenta → Uruchom**. W sekcji **Praca w tle** znajdziesz
polecenia **Włącz**, **Sprawdź** i **Wyłącz**. Skopiuj wybrane polecenie i wykonaj je w terminalu.
W **Pomoc i polecenia → Uruchom** możesz też wybrać **Praca w tle → Włącz** (`autostart on`) albo **Uruchom agenta w terminalu** (`run`).
Użyj tylko jednego polecenia. Po `run` zostaw okno otwarte.
Jeśli włączyłeś dostęp do kosztorysów, poczekaj na stan **Dostępny**, otwórz kosztorys i wybierz **Moi agenci → Dołącz kosztorys**.
Sprawdź nazwę i zapytaj „Które pozycje warto sprawdzić przed wysłaniem oferty?”.

**Dwie rozmowy naraz z kluczem API.** Użyj `kaldrix-openai-worker run --openai-api --parallel --profile UUID`. Podczas pracy agenta możesz wysłać pierwsze pytanie tekstowe w nowej rozmowie **Bez pamięci**. Druga rozmowa otrzyma tylko treść pytania, bez narzędzi, danych firmy, plików i historii. Obie odpowiedzi mogą generować koszty API.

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

## Jak porównać ceny z rynkiem

Sprawdź dostęp do cen i zgodę firmy oraz profilu na wyszukiwanie bez ograniczenia domen lub danych.
W zwykłej rozmowie zostaw **Szukaj w sieci** wyłączone. Bez plików i raportu zapytaj
„Porównaj naszą cenę płyty gipsowej z cenami w internecie. Podaj źródła i daty”.
Przeczytaj proponowane pytanie. Jeśli zawiera dane firmy lub klienta, wybierz **Nie zezwalaj**.
Wybierz **Zezwól na wyszukanie**, aby wysłać jedno pytanie. Jeśli wcześniej zaznaczysz
**Zezwól do końca tego polecenia**, agent może wysłać kolejne pytania bez pokazywania
Ci ich wcześniej. Limit to trzy pytania łącznie. Ta zgoda dotyczy tylko wyszukiwania.
W rozmowie sprawdź jednostki, VAT i dostawę.
Zgoda na wyszukanie nie zmienia cen. Przy własnym kluczu wyszukiwanie może kosztować dodatkowo.

**Szukaj w sieci** służy do osobnego pytania publicznego. W tym trybie agent dostaje wyłącznie
bieżącą wiadomość, bez historii, plików i danych z Kaldrix.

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
kaldrix-openai-worker run --profile dach
```

**Windows PowerShell**

```powershell
$env:KALDRIX_BLENDER_PATH = 'C:\Program Files\Blender Foundation\Blender 5.2\blender.exe'
kaldrix-openai-worker run --profile dach
```

3. Napisz „Zaprojektuj obudowę pompy ciepła o wymiarach 1 × 0,9 × 0,4 m z jednym wentylatorem. Utwórz model GLB w Blenderze”. Sprawdź nazwę, wymiary, kolory i położenie brył. Wybierz **Uruchom Blender** albo **Odrzuć**. Jeśli wcześniej zaznaczysz **Zezwól do końca tego polecenia**, agent może tworzyć kolejne modele bez ponownego pytania. Ta zgoda dotyczy tylko Blendera i wygasa wraz z poleceniem.
4. Przy załączniku GLB wybierz **Obejrzyj model**. Możesz go obrócić i pobrać. Dopiero **Dodaj do biblioteki → Zapisz** tworzy osobną kopię w **Grafika → Modele 3D**, widoczną dla osób z dostępem do grafiki firmy. Aby użyć kopii w projekcie, wybierz projekt, otwórz go i wskaż miejsce wstawienia. Usunięcie rozmowy nie usuwa tej kopii.

Do jednej odpowiedzi agent może dołączyć cztery pliki. Model GLB i jego podgląd PNG zajmują dwa miejsca.

Agent tworzy model z maksymalnie 100 prostopadłościanów, walców i elipsoid. Na eksport ma minutę. Wynik może mieć do 10 MiB. Sam opis pomysłu nie jest gotowym modelem. Jeśli nie widzisz propozycji, sprawdź wersję workera, przełącznik i ścieżkę. Zmienna z przykładu działa w tym terminalu. Program uruchamiany w tle musi mieć tę samą zmienną w swoim środowisku. Aby wyłączyć Blendera, wyłącz opcję w profilu i uruchom agenta bez tej zmiennej.

**Co zrobić, gdy eksport się nie uda?** Przeczytaj wskazówkę na karcie działania w rozmowie. Jeśli eksport przekroczył minutę lub plik jest za duży, poproś o mniej brył. Jeśli Blender się nie uruchamia, sprawdź ścieżkę i uprawnienia na połączonym komputerze. Po zmianie ścieżki uruchom agenta ponownie. Przy nowym poleceniu ponownie zatwierdź użycie Blendera.

## Zadania AI

1. Przy łączeniu komputera zaznacz **Zadania**. Otwórz ikonę agenta i wybierz **Zadania AI**.
2. Wybierz **Dodaj zadanie** lub **Wybierz z tablicy**. Otwórz zapisaną kartę, kliknij **Zleć agentowi** i wyślij pytanie, np. „Jakich wymiarów jeszcze brakuje?”.
3. Na liście **Zadania AI** wybierz **Kontynuuj**, aby wrócić do rozmowy. Tylko Ty widzisz rozmowę i etykietę **AI**. Osoba przypisana do zadania pozostaje bez zmian.
4. Aby przekazać ustalenia zespołowi, wybierz **Otwórz zadanie → Kontynuuj → Wstaw do komentarza**. Sprawdź szkic. Dopiero **Dodaj komentarz** udostępni treść osobom z dostępem do zadania.

<a id="access"></a>

## Jak sprawdzić i naprawić połączenie?

W profilu agenta sprawdź stan powiadomień, lokalnego procesu Codexa i logowania.
Przy domyślnym wyborze modelu ChatGPT jego nazwa może pojawić się dopiero po pierwszym
zadaniu korzystającym z modelu. Worker nie wysyła pytania testowego. Potwierdzone
logowanie nie gwarantuje, że masz dostęp do wybranego modelu lub wolny limit.

Gdy agent nie odpowiada, otwórz **Pomoc i polecenia → Historia → Zdarzenia agenta**.
Zobaczysz do 30 ostatnich zdarzeń od sparowania komputera. Sprawdź, czy agent odebrał pracę,
czeka na Twoją zgodę lub przywraca połączenie. Wpisy nie zawierają treści rozmów, kluczy
ani tokenów. Przy awarii sieci część wpisów może nie dotrzeć.

Jeśli Kaldrix obsługuje powiadomienia, worker sam otwiera szyfrowane połączenie WebSocket (WSS).
Otrzymuje nim wyłącznie sygnały o gotowości i pracy. Gdy połączenie się urwie, worker
sprawdza kolejkę przez HTTPS i próbuje przywrócić powiadomienia. Jeśli zamknie się lokalny
proces Codexa, worker może go wznowić przed następnym zadaniem. Nie powtarza przerwanego
zlecenia. Zanim ponowisz prośbę o zmianę, sprawdź w Kaldrix, czy została zapisana.

W zwykłej rozmowie Kaldrix może pokazać część odpowiedzi już podczas pisania.
Jeśli widzisz możliwość doprecyzowania bieżącej prośby, wpisz dodatkową wskazówkę.
Gdy agent korzysta z narzędzia, potwierdzenie może dotrzeć po zakończeniu tej czynności.
Zaczekaj na gotową odpowiedź. Podgląd może się zmienić lub zniknąć.

1. Otwórz **Pomoc i polecenia → Stan i naprawa**. Tę zakładkę znajdziesz też w sekcji **Komputer**.
2. Wybierz rozliczenie i skopiuj polecenie do terminala na połączonym komputerze. Zachowaj identyfikator profilu z aplikacji w miejscu `UUID`.
   - **ChatGPT** — `kaldrix-openai-worker doctor --profile UUID`
   - **Własny klucz API** — `kaldrix-openai-worker doctor --openai-api --profile UUID`
3. Przeczytaj wynik. Polecenie nie zmienia ustawień komputera. Wysyła do Kaldrix tylko wybrany tryb i kod wyniku. Kaldrix pokazuje czas sprawdzenia. Klucz i treść komunikatów z terminala pozostają na komputerze.
   W trybie API polecenie sprawdza, czy na komputerze można uruchomić Codex App Server, czy autostart jest wyłączony i czy można odczytać zapisany klucz. Wynik nie potwierdza ważności klucza ani dostępu do modelu. Jeśli nie zapisujesz klucza, `run --openai-api` poprosi o niego na czas sesji.
4. Jeśli widzisz starszy wynik, sprawdź komunikat w terminalu. Bez sieci lub ważnego połączenia profilu program nie przekaże wyniku. Przywróć sieć lub połącz komputer ponownie, jeśli dostęp wygasł.
5. Jeśli problem nadal występuje, uruchom w terminalu `kaldrix-openai-worker repair --profile UUID`. Dla klucza użyj `kaldrix-openai-worker repair --openai-api --profile UUID`. Worker powtórzy test i zapyta o zgodę przed instalacją Codexa, logowaniem do ChatGPT lub odnowieniem dostępu MCP. W trybie API pominie logowanie do ChatGPT. Nie zapisze klucza ani nie zmieni autostartu. W przeglądarce wybierz to samo konto i firmę co w Kaldrix.
6. Po naprawie worker sam sprawdzi połączenie i wyśle wynik do Kaldrix. Po ręcznej zmianie ustawień powtórz `doctor`. W razie potrzeby wybierz **Sprawdź ponownie** w aplikacji. Po udanej kontroli wybierz **Uruchom** i użyj tego samego rozliczenia.

Jeśli profil wymaga przejścia na OpenAI, w sekcji **Komputer** odłącz poprzedni komputer. W edycji profilu wybierz **Przejdź na OpenAI**, zapisz i ponownie połącz komputer.

**Przy pierwszym parowaniu** przerwij oczekujące `connect` przez Ctrl+C. Odnów zgodę poleceniem `setup codex` z terminala, ponów `connect` i wpisz w Kaldrix nowy kod.

**Bez profilu agenta** sprawdź MCP w Codex CLI i w razie potrzeby uruchom kreator naprawy. Przykład dla kaldrix.pl

```text
kaldrix-openai-worker mcp check --provider codex --server https://api.kaldrix.pl/core-service
kaldrix-openai-worker mcp repair --provider codex --server https://api.kaldrix.pl/core-service
```

## Rozmowy i ważność dostępu

- W profilu wybierz **Aktywność agenta → Historia**, aby wrócić do rozmowy. **Serwer MCP → Historia** pokazuje zapisane operacje, a **Dostępne działania** w profilu pokazują, co agent może zrobić.
- **Kolejka** pokazuje bieżącą pracę i oczekujące polecenia. Wybierz **Otwórz rozmowę** lub **Nowa rozmowa**.
- **Więcej → Zakończ rozmowę** zatrzymuje jej polecenia i przenosi ją do **Historia → Archiwum**. **Przywróć** pozwala pisać dalej. Anulowane polecenia pozostają zatrzymane. **Więcej → Usuń rozmowę** trwale usuwa jej wiadomości po potwierdzeniu.
- W **Komputer** sprawdzisz system i datę wygaśnięcia. Wybierz **Dostęp**, aby zobaczyć zakresy. Nowe połączenia są ważne 30 dni. Jeśli dostęp wygasł lub chcesz zmienić zakres, wybierz **Odłącz komputer**, potem **Połącz komputer**. Wykonaj nowe polecenie `connect`. Polecenie `status` odczytuje stan, nie odnawia zgody.
- Samo odłączenie zachowuje rozmowy, lokalną historię i logowanie ChatGPT. W szczegółach własnego profilu wybierz **Usuń agenta**, aby usunąć profil, rozmowy i kolejkę. Przy najbliższym sprawdzeniu działający worker zakończy pracę i spróbuje wyświetlić powiadomienie systemowe. Komunikat zobaczysz też w terminalu.

### Usunięcie agenta z komputera i Kaldrix

To polecenie trwale usuwa agenta, jego rozmowy i kolejkę. Usuwa też ustawienia oraz oznaczony katalog Codex App Server tego profilu razem z lokalną historią i logowaniem ChatGPT. Wspólny program, osobisty katalog Codexa, katalogi bez oznaczeń i inne profile pozostają na komputerze.

1. Na połączonym komputerze zatrzymaj sesję przez Ctrl+C. Przy pracy w tle użyj `kaldrix-openai-worker autostart off --profile UUID`. Zastąp `UUID` identyfikatorem profilu.
2. Jako właściciel wybierz **Profil → Stan agenta → Odinstaluj → Wygeneruj kod**. Kod jest ważny 10 minut.
3. Uruchom `kaldrix-openai-worker uninstall --profile UUID`. Jeśli `help` nie pokazuje tego polecenia, zaktualizuj program.
4. Wklej cały kod na prośbę terminala w ukryte pole. **Nie dodawaj kodu do polecenia.** Sprawdź profil i potwierdź usunięcie. Sam Enter przy pytaniu o zgodę anuluje operację.

### Historia w Codex CLI

Po przejściu z 2.0.0 wcześniejsze kopie pozostają na komputerze. Aby zapisywać nowe sesje, ponownie włącz zapis dla wybranego profilu.

Rozmowa bez pamięci wymaga workera od wersji 1.9.0. Po aktualizacji uruchom profil ponownie. W takim wątku Kaldrix zachowuje wiadomości, a worker pomija zapis sesji w Codex CLI.

Zapis sesji w Codex CLI dotyczy tylko trybu ChatGPT. Domyślnie worker nie zapisuje sesji do `codex resume`. Kopie mogą zawierać dane firmy i wcześniejsze wiadomości.
Usunięcie rozmowy w Kaldrix nie usuwa kopii na komputerze.

1. Sprawdź, czy `kaldrix-openai-worker --help` wymienia `history`, a `codex resume --help` pokazuje `--all` i `--include-non-interactive`.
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

### Opcjonalna wtyczka Kaldrix do Codexa

MCP łączy program z Kaldrix. Wtyczka podpowiada AI, jak pracować z projektami i kosztorysami.
Nadal samodzielnie zatwierdzasz dostęp w przeglądarce. Podczas łączenia z kaldrix.pl kreator
może zaproponować instalację z [GitHuba](https://github.com/soft-yoo/kaldrix-mcp-plugins).

**Jeśli kreator proponuje instalację z programu**, wtyczka jest już w paczce. Możesz ją dodać bez npm i pobierania z GitHuba. Pomaga w pracy bezpośrednio w terminalu. Przy zleceniach z aplikacji agent ma już wskazówki tej wtyczki i nie potrzebuje jej instalacji.

**Aktualizacja z paczki.** Wpisz `kaldrix-openai-worker update check`, a potem `kaldrix-openai-worker update`. Uruchom pobrany instalator zgodnie ze wskazówkami. [Sprawdź wtyczkę i uruchom kreator naprawy](#access). Jeśli Twój program nie ma `mcp repair`, użyj poniższego polecenia i zastąp `dach` wartością po `--profile` z aplikacji.

```text
kaldrix-openai-worker setup codex --server https://api.kaldrix.pl/core-service --profile dach
```

Jeśli w paczce jest nowsza wtyczka, porównaj wersje. Po potwierdzeniu uruchom ponownie program AI. Nie musisz odłączać komputera.

**Wtyczka z GitHuba.** `mcp check` korzysta z katalogu zapisanego na komputerze. Żeby sprawdzić, czy na GitHubie jest nowsza wersja, uruchom `mcp repair` i zgódź się na odświeżenie katalogu. Zobaczysz obie wersje przed potwierdzeniem aktualizacji.

**Instalacja z GitHuba.** Jeśli kreator zainstalował wtyczkę, pomiń polecenia. Przy osobnym katalogu Codexa skorzystaj z kreatora.
Jeśli masz już katalog `kaldrix`, sprawdź źródło przez `codex plugin marketplace list --json`.
Pomiń polecenie dodawania tego katalogu.
Jeśli nie rozpoznajesz źródła, przerwij instalację.

**Codex CLI**

```text
codex plugin marketplace add soft-yoo/kaldrix-mcp-plugins
codex plugin add kaldrixprod@kaldrix
codex plugin list --json
```

Na liście odszukaj `kaldrixprod@kaldrix` i rozpocznij nową rozmowę.
[Jak zaktualizować wtyczkę](https://github.com/soft-yoo/kaldrix-mcp-plugins#jak-zaktualizować-połączenie).
Aktualizacja workera i wtyczki z GitHuba to oddzielne czynności.


## Wznawianie pracy i aktualizacje

Wpisz `kaldrix-openai-worker` bez argumentów. W terminalu zobaczysz pierwsze kroki.
W Kaldrix otwórz **Agenci**, wybierz profil i skopiuj z adresu strony identyfikator
po `/ai/profiles/`. Wstaw go zamiast `UUID`.
Przy **Więcej** znajdziesz polecenie `kaldrix-openai-worker help` z pełną listą.
Jeśli Twoja wersja pokazuje `help [polecenie]`, użyj `kaldrix-openai-worker help run`
lub `kaldrix-openai-worker run --help`, aby zobaczyć przykłady. Tak samo
`kaldrix-openai-worker uninstall --help` pokazuje, co zostanie usunięte. Samo
wyświetlenie pomocy niczego nie zmienia. Jeśli pomoc wymienia `start`, możesz
użyć go zamiast `run` z tymi samymi opcjami.

W przykładach zastąp `dach` identyfikatorem profilu z aplikacji.

| Chcę | Polecenie |
| --- | --- |
| Zobaczyć pomoc | `kaldrix-openai-worker help` |
| Przywrócić dostęp MCP | [Stan i naprawa w profilu](#access) |
| Sprawdzić stan | `kaldrix-openai-worker status --profile dach` |
| Otworzyć podgląd w terminalu | `kaldrix-openai-worker dashboard --profile dach` |
| Sprawdzić zapis sesji Codexa | `kaldrix-openai-worker history status --profile dach` |
| Sprawdzić konfigurację | `kaldrix-openai-worker doctor --profile dach` |
| Naprawić połączenie | `kaldrix-openai-worker repair --profile dach` lub `kaldrix-openai-worker repair --openai-api --profile dach` |
| Wznowić pracę | `kaldrix-openai-worker run --profile dach` |
| Sprawdzić autostart | `kaldrix-openai-worker autostart status --profile dach` |
| Sprawdzić zainstalowaną wersję | `kaldrix-openai-worker --version` |
| Sprawdzić aktualizacje | `kaldrix-openai-worker update check` |
| Pobrać sprawdzony instalator | `kaldrix-openai-worker update` |
| Odłączyć komputer | `kaldrix-openai-worker disconnect --profile dach` |
| Usunąć jednego agenta z komputera i Kaldrix | `kaldrix-openai-worker uninstall --profile UUID` |

Jeśli w kokpicie widzisz pasek sterowania, klawiszem **Tab** zmienisz widok między **Stan**, **Dostęp**, **Pomoc** i **Model**.
W widoku **Stan** sprawdź końcówki identyfikatorów konta i firmy w Kaldrix, jeśli są dostępne. Klawisz **M** pokazuje polecenia wyboru modelu.
**D** sprawdza logowanie ChatGPT, MCP i stan opcjonalnej wtyczki. W aktywnej sesji API sprawdza uruchomienie Codex App Server bez odczytu klucza. **R** odświeża dane, a **Q** zamyka sam podgląd.

Jeden profil możesz połączyć z jednym komputerem. Zamknięcie terminala zatrzymuje agenta uruchomionego w tym oknie.
Aby cofnąć dostęp, wybierz **Komputer → Dostęp → Odłącz komputer** w Kaldrix, nawet jeśli komputer jest wyłączony.

<a id="upgrade"></a>

### Aktualizacja z 2.0.0

Zachowaj połączenie komputera z Kaldrix. Zastąp `UUID` identyfikatorem z polecenia w profilu agenta.

1. Wpisz `kaldrix-openai-worker update check`. Poczekaj na zakończenie zadań. Zatrzymaj każdy profil przez **Ctrl+C** lub, jeśli działa w tle, przez `kaldrix-openai-worker autostart off --profile UUID`.
2. Uruchom `kaldrix-openai-worker update`, wykonaj wyświetlone polecenie instalacji i sprawdź `kaldrix-openai-worker --version`.

**ChatGPT** — Codex App Server ma osobne logowanie dla każdego profilu. Uruchom `kaldrix-openai-worker repair --profile UUID` i zaloguj się w przeglądarce. Następnie użyj `kaldrix-openai-worker run --profile UUID` albo, z domyślnym modelem, `kaldrix-openai-worker autostart on --profile UUID`.

**Klucz API** — pomiń logowanie do ChatGPT. Uruchom `kaldrix-openai-worker run --openai-api --profile UUID` i zostaw terminal otwarty.

<a id="worker-restart"></a>

### Dlaczego po aktualizacji nie widzę wersji w profilu?

Agent zgłasza wersję podczas pracy na danym profilu. Starsze wydania mogą jej nie zgłaszać.
Sam brak numeru nie mówi, czy program jest aktualny. Polecenia `--version` i `update check` oraz instalator
z opcją `--no-setup` (`-NoSetup` na Windowsie) nie uruchamiają agenta ani nie wysyłają wersji do Kaldrix.

1. Poczekaj na zakończenie zadań. Zatrzymaj każdego agenta korzystającego z tego programu. Jeśli działa w terminalu, naciśnij **Ctrl+C**. Jeśli działa w tle, wykonaj polecenie `autostart off` z profilu.
2. Jeśli masz już aktualną wersję, pomiń instalację. Jeśli pobrałeś instalator poleceniem `update`, wykonaj wyświetlone polecenie instalacji. Nie odłączaj komputera.
3. Wznów każdego agenta osobno. Z tego samego profilu skopiuj do terminala polecenie z `run` i zostaw okno otwarte. Do pracy w tle użyj zamiast tego polecenia z `autostart on`.
4. W profilu sprawdź **Połączenie → Wersja i aktualizacje**. Gdy agent zgłosi dostępność nowszej wersji, zobaczysz **Dostępna aktualizacja** w profilu i na liście **Agenci**.

**Automatyczne aktualizacje są opcjonalne.** Domyślnie agent tylko informuje o nowej wersji. Jeśli w zainstalowanym wydaniu polecenie `kaldrix-openai-worker --help` pokazuje `--auto-update`, możesz dopisać tę opcję na końcu polecenia z `run` lub `autostart on`. Na Linuksie i macOS po instalacji agent sam wznowi pracę, gdy kolejka będzie pusta. Na Windowsie po instalacji uruchom agenta ponownie.
