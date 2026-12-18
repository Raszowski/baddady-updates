# Baddady — aktualizacje panelu i licznika Windows

[Wydania testowe](https://github.com/Raszowski/baddady-updates/releases) zawierają podpisany indeks `wersja.json` i pakiet `licznik-X.Y.Z.cru` dla licznika dziecka. Pliki pobiera i sprawdza aplikacja. Nie służą do pierwszej instalacji.

Od wersji 3.4.2 przy włączonych aktualizacjach projektu licznik sprawdza GitHub przy starcie i co sześć godzin. Można też wybrać „Sprawdź teraz”. Od 3.4.3 po weryfikacji paczki licznik uruchomi się ponownie bez hasła. W 3.4.2 trzeba uruchomić go ponownie ręcznie.

Od 3.5.3 panel wyświetla status Online lub Offline dla zapisanych komputerów co 10 sekund.

**Nowy klucz wydawcy od 3.5.3** — `31 22 31 83 33 08 01 9A AE CD A5 49`. Przejście ze starszej wersji wymaga jednorazowej ponownej instalacji obu programów i potwierdzenia nowego kodu w ustawieniach licznika. Pełny instalator dziecka jest dostępny u wydawcy.

Wydania w trakcie weryfikacji na Windows. Przed instalacją należy wyjaśnić wcześniejsze zgłoszenie Defendera dotyczące panel.html w wersji 2.9.0.

Od 3.5.0 panel rodzica ma [instalator](https://github.com/Raszowski/baddady-updates/releases/latest/download/Baddady-Rodzic-Setup.exe). Po instalacji używaj skrótu w menu Start lub na pulpicie. Panel sprawdza podpisany panel.json przy starcie i co 6 godzin, następnie pobiera i weryfikuje baddaddywatch.exe. W czasie pracy sam wybierasz moment ponownego uruchomienia panelu.
