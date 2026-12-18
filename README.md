# Baddady dla Windows

## Szybkie pobieranie • Windows 10 i 11 x64

| Komputer | Pełny instalator |
|---|---|
| Rodzica | **[Pobierz panel rodzica (.exe)](https://github.com/Raszowski/baddady-updates/releases/latest/download/Baddady-Rodzic-Setup.exe)** |
| Dziecka | **[Pobierz licznik dziecka (.exe)](https://github.com/Raszowski/baddady-updates/releases/latest/download/Baddady-Dziecko-Setup.exe)** |

Każdy instalator zawiera wszystkie pliki potrzebne do pierwszej instalacji. [Sumy SHA-256](SHA256SUMS) · [Najnowsze wydanie](https://github.com/Raszowski/baddady-updates/releases/latest)

> [!WARNING]
> **Panel 3.5.4 pozostaje wycofany po zgłoszeniu alertu Microsoft Defender.** Nie uruchamiaj wcześniej pobranego pliku 3.5.4. Jeśli system zablokuje plik, pozostaw go w kwarantannie i sprawdź nazwę wykrycia w Historii ochrony. Nie dodawaj wyjątków.

**Wydanie testowe dla Windows 10 i 11 x64.** Weryfikacja podpisu danych wydania i sum SHA-256 nie zastępuje skanowania. Pliki EXE nie mają podpisu Authenticode. Wcześniejszy alert dotyczący `panel.html` z wersji 2.9.0 nadal wymaga wyjaśnienia przed wdrożeniem produkcyjnym.

## Co się zmieniło w panelu 3.5.5

- Program startowy sprawdza podpis wydawcy, dokładną wersję oraz sumę SHA-256 zainstalowanego panelu. Ignoruje starsze kopie z katalogów aktualizacji.
- Panel sprawdza dostępność nowych wydań po uruchomieniu i co 6 godzin. Pobiera wyłącznie podpisaną informację o wersji. O otwarciu strony wydania, pobraniu pliku i instalacji decydujesz samodzielnie.
- Lista „Moje komputery” nadal odświeża statusy co 10 sekund. Brak odpowiedzi w ciągu 2,5 sekundy oznacza Offline. Błąd jednego komputera nie przerywa sprawdzania pozostałych.

Pełny instalator rodzica 3.5.5 wymienia także program startowy. Samo odświeżenie aplikacji przez starszy program startowy nie wymienia tego składnika. Profile pozostają na tym samym koncie Windows. Licznik 3.5.3 i nowsze są zgodne z nowym panelem.

Przejście z wersji sprzed 3.5.3 wymaga jednorazowej ponownej instalacji obu programów i potwierdzenia w liczniku kodu wydawcy `31 22 31 83 33 08 01 9A AE CD A5 49`.

## Weryfikacja wydania 3.5.5

Na testowej maszynie z Windows Server 2025 sprawdzono instalację panelu rodzica, sumy zainstalowanych plików, skrót w menu Start i uruchomienie okna R3.5.5. Microsoft Defender i ClamAV nie zgłosiły zagrożeń w sprawdzonych instalatorach. Wynik skanowania może się różnić na innym komputerze.

## Aktualizacje

Pliki `panel.json` i `baddaddywatch.exe` są przeznaczone dla panelu. Pliki `wersja.json` i `licznik-3.5.5.cru` obsługują aktualizacje licznika. Przy włączonych aktualizacjach projektu licznik sprawdza GitHub przy starcie i co sześć godzin. Można też wybrać „Sprawdź teraz”.
