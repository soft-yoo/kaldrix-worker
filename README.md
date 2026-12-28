# Kaldrix OpenAI Worker · Beta 2.1.0

**[Polski · Instrukcja krok po kroku](README.pl.md)** · **[English · Setup guide](README.en.md)** · [Releases](https://github.com/soft-yoo/kaldrix-worker/releases)

Windows · macOS · Linux | x64 · ARM64

[Aktualizacja z 2.0.0](README.pl.md#upgrade) · [Upgrade from 2.0.0](README.en.md#upgrade)

## Polski

[Połącz MCP](https://kaldrix.pl/pomoc/mcp-quick-start) · [Dodaj agenta krok po kroku](https://kaldrix.pl/pomoc/local-agent)

Zapytaj własnego agenta „Które pozycje kosztorysu nie mają podanej ilości?”.
Odpowiedź zobaczysz w prywatnej rozmowie w Kaldrix. W profilu, w **Połączenie → Dostępne działania**,
sprawdzisz, co agent może odczytać lub zapisać od razu, a co wymaga Twojej zgody w rozmowie.
Na początek wystarczy odczyt kosztorysów.

1. Przygotuj abonament ChatGPT lub [własny klucz OpenAI](README.pl.md). Oba tryby wymagają Codex CLI. Worker uruchamia na komputerze Codex App Server do wykonywania zadań.
2. W [Kaldrix → Agenci](https://app.kaldrix.pl/ai) wybierz **Dodaj agenta OpenAI** lub otwórz swój profil. Wybierz **Połącz komputer** i skopiuj [polecenie instalacji](README.pl.md).
3. Wklej je do terminala i raz potwierdź. Zaloguj się w przeglądarce i przy zgodzie wybierz firmę z profilem agenta.
4. Sprawdź dostęp komputera i wybierz **Zezwól i połącz**. Przy abonamencie z domyślnym modelem zdecyduj o autostarcie.

W **Zadaniach AI** wrócisz do ustaleń przy konkretnej karcie. Możesz wstawić odpowiedź do szkicu komentarza i sprawdzić ją przed publikacją.

Jeśli agent nie odpowiada, sprawdź **Pomoc i polecenia → Historia → Zdarzenia agenta**.
[Sprawdź połączenie i uruchom naprawę w terminalu](README.pl.md#access).

## English

[Connect MCP](https://kaldrix.pl/help/mcp-quick-start) · [Set up an agent step by step](https://kaldrix.pl/help/local-agent)

Ask your agent “Which items in this estimate are missing quantities?”
The answer appears in your private Kaldrix chat. In the profile, open **Connection → Available actions**
to see what the agent can read or save immediately and what you need to approve in the chat.
Start with read access to estimates.

1. Use a ChatGPT plan or [your own OpenAI key](README.en.md). Both modes require Codex CLI. The worker starts Codex App Server on your computer to run tasks.
2. In [Kaldrix → Agents](https://app.kaldrix.pl/ai), select **Add OpenAI agent** or open your profile. Select **Connect computer** and copy the [installation command](README.en.md).
3. Paste it into your terminal and confirm once. Sign in in your browser and choose the company with your agent profile when asked to approve.
4. Review the computer’s access and select **Allow and connect**. With a ChatGPT plan and the default model, choose whether to enable autostart.

Under **AI tasks**, continue a conversation about a board task. You can insert a reply into a draft comment and review it before posting.

If the agent stops responding, open **Help and commands → History → Agent events**.
[Check the connection and run the repair wizard in your terminal](README.en.md#access).
