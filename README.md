# Baddady dla Windows

> [!WARNING]
> **Pobieranie i aktualizacje panelu rodzica 3.5.4 są czasowo wstrzymane.**
> Podczas pobierania zgłoszono alert Microsoft Defender. Trwa weryfikacja. Nie uruchamiaj wcześniej pobranych plików panelu 3.5.4, także z archiwów źródłowych. Jeśli program antywirusowy zablokował plik, pozostaw go w kwarantannie.

## Szybkie pobieranie • Windows 10 i 11 x64

| Komputer | Dostępność instalatora |
|---|---|
| Dziecka | **[Pobierz licznik dziecka (.exe)](https://github.com/Raszowski/baddady-updates/releases/latest/download/Baddady-Dziecko-Setup.exe)** |
| Rodzica | **Wstrzymano pobieranie oraz aktualizacje** |

**Wersja testowa.** Wstrzymaj instalację do zakończenia testów Windows i wyjaśnienia wcześniejszego alertu Defendera dotyczącego pliku `panel.html` z wersji 2.9.0. Pliki EXE nie mają podpisu Authenticode.

Instalator dziecka zawiera podpisany pakiet ZIP i indeks wersji. Jest też dostępny [bezpośrednio z main](https://raw.githubusercontent.com/Raszowski/baddady-updates/main/Baddady-Dziecko-Setup.exe). [Suma SHA-256](SHA256SUMS)

## Aktualizacje licznika dziecka

W [wydaniu testowym](https://github.com/Raszowski/baddady-updates/releases/latest) pozostają pliki `wersja.json` i `licznik-3.5.4.cru`. Wstrzymanie dystrybucji panelu nie zmienia działania licznika dziecka.

Przy włączonych aktualizacjach projektu licznik od wersji 3.4.2 sprawdza GitHub przy starcie i co sześć godzin. Można też wybrać „Sprawdź teraz”. Od 3.4.3 po weryfikacji paczki licznik uruchomi się ponownie bez hasła. W 3.4.2 trzeba uruchomić go ponownie ręcznie.
