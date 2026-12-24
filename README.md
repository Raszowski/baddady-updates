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

## Aktualizacje w panelu rodzica

Po przejściu na R3.5.9 kliknij **Sprawdź aktualizacje** w prawym górnym rogu. Przycisk jest widoczny na liście komputerów i po zalogowaniu, także przy bezpośrednim uruchomieniu pliku EXE.

Gdy pojawi się nowsze wydanie, potwierdź pobranie. Panel sprawdzi podpis wydawcy i sumę SHA-256, uruchomi nową wersję i zamknie poprzednie okno. Zapisane komputery i hasła zostaną na tym samym koncie Windows. Przy starcie i co 6 godzin program sprawdza tylko informację o wersji. Do pracy offline nie jest potrzebne połączenie z GitHubem.

**Przejście z R3.5.8 lub starszej wersji** wymaga jeszcze jednego ręcznego uruchomienia instalatora rodzica. Zamknij panel, uruchom instalator na tym samym koncie Windows i otwórz panel ze skrótu. Kolejne zgodne aktualizacje zainstalujesz bezpośrednio w panelu. Licznik dziecka aktualizuje się osobno.

## Internet według programu

Zaktualizuj panel rodzica i licznik na każdym komputerze, który chcesz sprawdzić.

1. Na komputerze dziecka otwórz licznik, kliknij **Pomiar TCP**, wpisz hasło rodzica i zatwierdź zgodę administratora Windows. Pozostaw okno pomiaru otwarte. Po ponownym uruchomieniu licznika powtórz ten krok.
2. W panelu rodzica wybierz komputer i otwórz **Internet**. Po kilku sekundach zobaczysz osobno pobieranie i wysyłanie, od największego łącznego transferu. W przeglądarce lista jest pod wykresem.
3. W panelu Windows kliknij **Pokaż zużycie**, aby zobaczyć historię całego komputera.

Lista obejmuje do 30 programów i publiczne połączenia TCP obecne w dwóch kolejnych próbkach. Pomija UDP, QUIC i krótkie połączenia. Wykres obejmuje również ruch lokalny. Po zamknięciu okna pomiaru nowe połączenia nie będą mierzone.

## Wyszukiwanie programów w wersji 3.5.7

Kliknij lupę przed nazwą aplikacji w zakładce **Programy** lub **Statystyki**. Google wyszuka informacje o pliku bez ścieżki z komputera dziecka. W panelu Windows możesz też zaznaczyć aplikację w zakładce **Programy** i nacisnąć Ctrl+F. Dwuklik w nazwę nadal pokazuje godziny uruchomień.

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

## Weryfikacja wydania 3.5.9

Testy Windows potwierdziły instalację panelu, sumy plików, skrót w menu Start oraz uruchomienie okna R3.5.9. Potwierdzono też start podpisanej aktualizacji i ponowne otwarcie lokalnej kopii. Microsoft Defender nie zgłosił zagrożeń podczas skanowania obu instalatorów na maszynie testowej. Wynik może się różnić na innym komputerze.

## Aktualizacje

Pliki `panel.json` i `baddaddywatch.exe` są przeznaczone dla panelu. Pliki `wersja.json` i `licznik-3.5.9.cru` obsługują aktualizacje licznika. Przy włączonych aktualizacjach projektu licznik sprawdza GitHub przy starcie i co sześć godzin. Można też wybrać „Sprawdź teraz”.
