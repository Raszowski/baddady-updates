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

## Licznik i udostępnianie w wersji 3.5.16

Główne okno dziecka pokazuje pozostały czas, czas wykorzystany dzisiaj i dzienny limit. Kliknij dwukrotnie „Co może rodzic?” w prawym górnym rogu. Z klawiatury wybierz link klawiszem Tab i naciśnij Enter. W „Uprawnieniach” znajdziesz opis funkcji oraz ustawienia historii domen i dodatkowych monitorów. „Połączenie” pokazuje adres i kod parowania. „Ustawienia” zawierają aktualizacje i odinstalowanie.

Po zalogowaniu w panelu rodzica pasek „Udostępnianie” pokazuje osobno stan historii domen i dodatkowych monitorów. Przy wyłączeniu opcji w trakcie sesji panel pokazuje też komunikat z godziną wykrycia zmiany. Panel sprawdza stan przy odświeżaniu, zwykle co 5 sekund. „Brak danych” oznacza brak aktualnego odczytu lub starszą wersję licznika. Informacja dotyczy bieżących ustawień, niezależnie od daty wybranej w panelu. Sam odczyt stanu nie pobiera historii ani obrazów.

## Wyłączenie komputera dziecka

1. Zaktualizuj oba programy do wersji 3.5.16 lub nowszej. Zaloguj się do właściwego komputera w panelu rodzica. Kliknij „Wyłącz komputer” obok daty. Sprawdź nazwę i adres komputera, a następnie potwierdź wyłączenie. W archiwum offline ta funkcja jest niedostępna.
2. Licznik pokaże dziecku ostrzeżenie i odliczy 60 sekund na zapisanie pracy. Wyłączenie możesz odwołać przyciskiem „Anuluj” w panelu rodzica lub „Anuluj wyłączenie” na komputerze dziecka. Samo zamknięcie panelu rodzica nie odwołuje polecenia.
3. Po odliczeniu licznik poprosi Windows o zamknięcie systemu. Programy z niezapisaną pracą mogą wstrzymać wyłączenie. Utrata połączenia z licznikiem nie potwierdza wyłączenia komputera.

## Zrzuty ekranu z wielu monitorów

1. Zainstaluj lub zaktualizuj oba programy. Po pierwszym uruchomieniu z kilkoma ekranami licznik zapyta o udostępnianie wszystkich monitorów, jeśli na koncie Windows nie ma jeszcze zapisanego wyboru. Po wybraniu „Tak” następne zrzuty obejmą dodatkowe monitory. Bez zgody udostępniany jest tylko ekran główny. Aktualizacja zachowuje wcześniejszy wybór. W liczniku dziecka możesz go zmienić w „Co może rodzic?” → „Uprawnienia”.
2. W panelu rodzica połącz się z komputerem, otwórz „Zrzuty ekranu” za „Stronami internetowymi” i wybierz „Zrób zrzut”. Przez 4 sekundy przed zrzutem w prawym dolnym rogu każdego udostępnianego ekranu widać żółtą ikonę monitora z napisem „Zrzut ekranu”. Powiadomienie nie wyświetla adresu IP i nie wymaga kliknięcia. Po potwierdzeniu zapisu całego zestawu przez panel na 0,5 sekundy pojawia się sama zielona kropka.
3. Każdy monitor ma osobną miniaturę z tą samą datą i godziną odbioru. Ekran 1 to główny monitor. Kolejne są numerowane od lewej do prawej, a przy tej samej pozycji od góry do dołu. Kliknij miniaturę, aby powiększyć lub usunąć obraz.

Obrazy trafiają bezpośrednio do panelu przez TLS. Licznik nie zapisuje ich na dysku. Panel szyfruje pliki dla bieżącego konta Windows w %LOCALAPPDATA%\Baddady\Zrzuty, osobno według certyfikatu komputera. Obsługiwanych jest do 8 ekranów rozszerzonego pulpitu (do 48 mln pikseli wraz z przerwami). Plik JPEG ma do 3840 × 2160 pikseli lub 2160 × 3840 w pionie, do 6 MB na ekran i 18 MB łącznie. Przy klonowaniu monitorów Windows pokazuje jeden obraz. Starsze wersje 3.5.12 obsługują tylko główny monitor bez zielonego potwierdzenia.

## Strony internetowe w panelu Windows od 3.5.11

1. W panelu rodzica kliknij **Sprawdź aktualizacje**. Zaktualizuj również licznik dziecka. Przy włączonych aktualizacjach projektu licznik pobierze podpisany pakiet automatycznie.
2. Przy pierwszym uruchomieniu nowej wersji na koncie dziecka potwierdź udostępnianie historii domen. Licznik zapamięta wybór na tym koncie. Stan widać w „Uprawnieniach” i na ikonie obok zegara. Opcja **Historia domen dla rodzica** pozwala zmienić decyzję. Ponowne włączenie rozpoczyna nowy okres udostępniania.
3. Połącz się z wybranym komputerem w sieci domowej. Otwórz **Strony internetowe** i wybierz dzień. Wpisz fragment domeny lub nazwę przeglądarki w filtrze. Panel odświeża listę automatycznie i pokazuje do 1000 najnowszych wizyt z danego dnia według zegara komputera dziecka.

Funkcja działa bez wtyczek. Korzysta ze zwykłej historii w standardowych profilach Edge, Chrome, Brave i Firefox na bieżącym koncie Windows. Pokazuje domenę, godzinę i przeglądarkę od chwili zgody. Wpis w historii może wynikać z przekierowania lub odświeżenia. Nie potwierdza czasu spędzonego na stronie.

Przeglądarka może czasowo blokować odczyt. Wtedy panel pokaże komunikat i ponowi próbę, a część wizyt może być widoczna dopiero po zamknięciu przeglądarki. Raport nie obejmuje sesji prywatnych ani usuniętych wpisów. Licznik nie przesyła ścieżek, parametrów wyszukiwania ani tytułów stron. Baddady nie tworzy kopii historii stron. Zakładka jest dostępna tylko przy połączeniu z licznikiem.

## Automatyczny pomiar TCP od 3.5.10

Na standardowym koncie dziecka zamknij poprzedni licznik i uruchom **Baddady-Dziecko-Setup.exe**. Zatwierdź jednorazową konfigurację jako administrator Windows. Pełny pakiet dodaje widoczny licznik do Autostartu i instaluje usługę **Baddady TCP**. Przy pierwszym uruchomieniu ustaw hasło rodzica i zatwierdź aktualizacje projektu, jeśli chcesz je otrzymywać.

Przy przejściu ze starszej wersji przez podpisaną aktualizację projektu licznik jednorazowo zaproponuje instalację usługi z GitHuba i dodanie brakującego skrótu Autostartu. Potwierdź instalację na komputerze dziecka. W razie anulowania lub błędu użyj pełnego instalatora na tym samym koncie. Nie trzeba odinstalowywać licznika.

Usługa włącza statystyki przy starcie Windows. Nie wymaga ręcznego włączania po zalogowaniu ani otwartego okna PowerShell. Sama nie zapisuje historii ani nie wysyła danych. Widoczny licznik odczytuje transfer i udostępnia go w panelu rodzica. W zakładce **Internet** sprawdzisz stan pomiaru, pobieranie i wysyłanie do 30 programów. Lista obejmuje publiczne połączenia TCP obecne w dwóch kolejnych próbkach. Pomija UDP, QUIC i krótkie połączenia.

Używaj osobnego konta administratora dla rodzica. Standardowy użytkownik nie ma w liczniku wyłącznika usługi. Zakończenie procesu licznika lub wyłączenie jego autostartu w Windows może przerwać raportowanie. Usługę dla całego komputera administrator usuwa oddzielnie w Ustawieniach Windows → Aplikacje → Baddady TCP.

## Aktualizacje w panelu rodzica

Po przejściu na R3.5.9 kliknij **Sprawdź aktualizacje** w prawym górnym rogu. Przycisk jest widoczny na liście komputerów i po zalogowaniu, także przy bezpośrednim uruchomieniu pliku EXE.

Gdy pojawi się nowsze wydanie, potwierdź pobranie. Panel sprawdzi podpis wydawcy i sumę SHA-256, uruchomi nową wersję i zamknie poprzednie okno. Zapisane komputery i hasła zostaną na tym samym koncie Windows. Przy starcie i co 6 godzin program sprawdza tylko informację o wersji. Do pracy offline nie jest potrzebne połączenie z GitHubem.

**Przejście z R3.5.8 lub starszej wersji** wymaga jeszcze jednego ręcznego uruchomienia instalatora rodzica. Zamknij panel, uruchom instalator na tym samym koncie Windows i otwórz panel ze skrótu. Kolejne zgodne aktualizacje zainstalujesz bezpośrednio w panelu. Licznik dziecka aktualizuje się osobno.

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

Blokada obejmuje wszystkie konta na komputerze. Konto dziecka może uruchomić te zadania również poza panelem. Po odmowie zgody licznik pozostanie zainstalowany. Aby ponowić konfigurację, zamknij licznik i uruchom pełny instalator ponownie. Aktualizacja CRU nie konfiguruje zapory.

Przejście z wersji sprzed 3.5.3 wymaga jednorazowej ponownej instalacji obu programów i potwierdzenia w liczniku kodu wydawcy `31 22 31 83 33 08 01 9A AE CD A5 49`.

## Weryfikacja wydania 3.5.16

Na Windows sprawdzono instalację, uruchomienie panelu, przycisk wyłączenia, odliczanie w panelu oraz anulowanie na komputerze dziecka. W testach automatycznych wywołanie zamknięcia Windows zastąpiono symulacją. Sprawdzono też położenie ostrzeżenia „Zrzut ekranu”, zachowanie aktywności okna testowego i zieloną kropkę po potwierdzeniu odbioru. Test przez TLS wykorzystał trzy symulowane monitory, w tym pionowy. Microsoft Defender nie zgłosił zagrożeń podczas skanowania obu instalatorów na maszynie testowej. Wynik może się różnić na innym komputerze.

## Aktualizacje

Pliki `panel.json` i `baddaddywatch.exe` są przeznaczone dla panelu. Pliki `wersja.json` i `licznik-3.5.16.cru` obsługują aktualizacje licznika. Przy włączonych aktualizacjach projektu licznik sprawdza GitHub przy starcie i co sześć godzin. Można też wybrać „Sprawdź teraz”.
