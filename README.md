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

## Wyszukiwanie programów w wersji 3.5.7

Kliknij lupę przed nazwą aplikacji w zakładce **Programy** lub **Statystyki**. Google wyszuka informacje o pliku bez ścieżki z komputera dziecka. W panelu Windows możesz też zaznaczyć aplikację w zakładce **Programy** i nacisnąć Ctrl+F. Dwuklik w nazwę nadal pokazuje godziny uruchomień.

W zainstalowanym panelu kliknij **Zobacz R3.5.7** i na stronie wydania pobierz instalator rodzica. Żeby korzystać z lupy w panelu przeglądarkowym, zaktualizuj licznik dziecka.

## Archiwum offline w panelu 3.5.6

1. Na komputerze rodzica zainstaluj panel i zaloguj się do zapisanego komputera dziecka, kiedy jest online. Poczekaj na komunikat pod limitem o zapisaniu ostatnich 30 dni.
2. W „Moich komputerach” wybierz komputer i kliknij **Archiwum offline**. Jeśli hasło nie jest zapamiętane, wpisz je przed otwarciem archiwum.
3. Wybierz dzień z listy. Zobaczysz czas korzystania z programów, zdarzenia Windows, sumy transferu i statystyki. Sprawdź godzinę ostatniego zapisu. W archiwum możesz tylko przeglądać dane.

Panel pobiera brakujące dni po zalogowaniu. Zapisuje też starsze dni otwierane ręcznie, do 90 ostatnio pobranych dni. Bieżący dzień może być niepełny. Sprawdzanie statusu Online / Offline co 10 sekund działa niezależnie od synchronizacji historii.

Kopia jest szyfrowana przez Windows i powiązana z kontem rodzica, profilem, certyfikatem i hasłem. Każdy z dostępem do tego konta Windows może skorzystać z zapamiętanego hasła. Usunięcie komputera z listy usuwa również jego lokalne archiwum. Zmiana certyfikatu lub zmiana hasła z innego urządzenia rozpoczyna nową kopię po zalogowaniu.

## Konfiguracja Internetu przy instalacji dziecka

Na koncie dziecka zamknij licznik i uruchom **Baddady-Dziecko-Setup.exe**. Po instalacji Windows poprosi o zgodę administratora. PowerShell przygotuje regułę Zapory Windows i dwa zadania na żądanie. Nowa reguła jest wyłączona. Istniejąca blokada zachowa dotychczasowy stan.

Blokada obejmuje wszystkie konta na komputerze. Konto dziecka może uruchomić te zadania również poza panelem. Po odmowie zgody licznik pozostanie zainstalowany. Aby ponowić konfigurację, zamknij licznik i uruchom pełny instalator ponownie. Sama aktualizacja CRU nie konfiguruje systemu.

Przejście z wersji sprzed 3.5.3 wymaga jednorazowej ponownej instalacji obu programów i potwierdzenia w liczniku kodu wydawcy `31 22 31 83 33 08 01 9A AE CD A5 49`.

## Weryfikacja wydania 3.5.7

Testy Windows potwierdziły instalację panelu, sumy plików, skrót w menu Start oraz uruchomienie okna R3.5.7. Microsoft Defender nie zgłosił zagrożeń podczas skanowania obu instalatorów na maszynie testowej. Wynik może się różnić na innym komputerze.

## Aktualizacje

Pliki `panel.json` i `baddaddywatch.exe` są przeznaczone dla panelu. Pliki `wersja.json` i `licznik-3.5.7.cru` obsługują aktualizacje licznika. Przy włączonych aktualizacjach projektu licznik sprawdza GitHub przy starcie i co sześć godzin. Można też wybrać „Sprawdź teraz”.
