# Baddady dla Windows

## Szybkie pobieranie

| Komputer | Pełny instalator dla Windows 10 i 11 x64 |
|---|---|
| Dziecka | **[Pobierz licznik dziecka (.exe)](https://github.com/Raszowski/baddady-updates/releases/latest/download/Baddady-Dziecko-Setup.exe)** |
| Rodzica | **[Pobierz panel rodzica (.exe)](https://github.com/Raszowski/baddady-updates/releases/latest/download/Baddady-Rodzic-Setup.exe)** |

**Wersja testowa.** Wstrzymaj instalację do zakończenia testów Windows i wyjaśnienia wcześniejszego alertu Defendera dotyczącego pliku `panel.html` z wersji 2.9.0. Pliki EXE nie mają podpisu Authenticode.

Każdy instalator zawiera komplet plików dla danego komputera. Licznik dziecka zawiera podpisany pakiet ZIP i indeks wersji. Nie trzeba ich pobierać osobno. Na komputerze dziecka kreator pozwala wybrać, czy licznik ma się włączać przy logowaniu. Panel rodzica otwiera się ze skrótu w menu Start lub na pulpicie.

Linki powyżej prowadzą do najnowszego wydania. Oba instalatory są również dostępne bezpośrednio w gałęzi `main` razem z [sumami SHA-256](SHA256SUMS).

- [Dziecko — plik z main](https://raw.githubusercontent.com/Raszowski/baddady-updates/main/Baddady-Dziecko-Setup.exe)
- [Rodzic — plik z main](https://raw.githubusercontent.com/Raszowski/baddady-updates/main/Baddady-Rodzic-Setup.exe)

## Poprawka w panelu 3.5.4

Panel pokazuje **Offline**, gdy nie może potwierdzić dostępności licznika w ciągu 2,5 sekundy. Przerwane połączenie z jednym komputerem nie wstrzymuje sprawdzania pozostałych. Lista odświeża się co 10 sekund.

Zainstalowany panel 3.5.3 sprawdza aktualizacje przy starcie ze skrótu w menu Start lub na pulpicie. Po aktualizacji na pasku tytułu widać **R3.5.4**. Profile pozostają zapisane. Licznik 3.5.3 nadal działa z poprawionym panelem.

## Przejście ze starszej wersji

Przy przejściu z wersji sprzed 3.5.3 trzeba jednorazowo zainstalować ponownie oba programy na tych samych kontach Windows i potwierdzić w ustawieniach licznika nowy kod wydawcy `31 22 31 83 33 08 01 9A AE CD A5 49`.

Od 3.5.3 panel sprawdza co 10 sekund, czy licznik jest dostępny w sieci domowej. Status Offline może oznaczać, że licznik jest wyłączony lub zmienił się adres IP komputera.

## Aktualizacje

[Wydania testowe](https://github.com/Raszowski/baddady-updates/releases) zawierają też pliki do automatycznych aktualizacji. Pliki `wersja.json` i `licznik-X.Y.Z.cru` są przeznaczone dla licznika. Pliki `panel.json` i `baddaddywatch.exe` są przeznaczone dla panelu.

Przy włączonych aktualizacjach projektu licznik od wersji 3.4.2 sprawdza GitHub przy starcie i co sześć godzin. Można też wybrać „Sprawdź teraz”. Od 3.4.3 po weryfikacji paczki licznik uruchomi się ponownie bez hasła. W 3.4.2 trzeba uruchomić go ponownie ręcznie.

Od 3.5.0 zainstalowany panel sprawdza podpisany indeks przy starcie i co sześć godzin. Po pobraniu weryfikuje plik programu. W czasie pracy sam wybierasz moment ponownego uruchomienia panelu.
