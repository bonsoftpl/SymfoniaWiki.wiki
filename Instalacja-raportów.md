#INSTALACJA DODATKOWYCH RAPORTÓW DO PROGRAMU SYMFONIA#

1. Sprawdzić, w którym katalogu zainstalowany jest program FK. W tym celu trzeba kliknąć prawym przyciskiem myszy na ikonkę FK na pulpicie, a następnie odczytać pole Element docelowy. Przyjmijmy, że jest to katalog `C:\SYMFONIA`.

3. Sprawdzić poprzez np. Mój komputer czy jest już założony katalog `C:\SYMFONIA\RAPORTY\FK` . Jeżeli nie ma katalogu `Raporty` lub katalogu `FK`, to należy takie foldery utworzyć. Dla innych programów funkcjonują podobne skróty, przeważnie dwuliterowe, choć dla Handlu funkcjonują równolegle `HM` i `HMP` i nigdy nie wiem, którego użyć. Kadry i płace: `KP`.

4. Zapisać wszystkie pliki raportów (pliki z rozszerzeniami `SC`, `SCW` itp.) do katalogu `C:\SYMFONIA\RAPORTY\FK`.

5. Uruchomić program FK logując się jako administrator.

6. Powinno pojawić się okienko z pytaniem "Czy wczytać teraz te raporty?". Należy odpowiedzieć twierdząco.

7. Po pojawieniu się okienka "Podaj pełną ścieżkę..." należy nacisnąć OK.

8. Może pojawić się pytanie "Czy założyć pliki na tym katalogu?". Tak.

9. Pojawi się wydruk informujący o dodaniu nowych raportów. Raporty są gotowe do użycia w odpowiednich okienkach programu.

10. Większość dostarczanych raportów umieszczanych jest w bazie aktualnego roku. W nowozakładanych latach raporty będą dostępne automatycznie, jednak należy upewnić się, że raporty zostały zaimportowane do roku bieżącego, a nie do któregoś z lat ubiegłych. Trzeba więc sprawdzić, do którego roku loguje się administrator.

## Lokalne czy globalne ##

Symfonia rozróżnia 2 typy raportów.

- **Lokalne**: tylko dla danej firmy, więc umieszczane w bazie danych firmy. W FK lokalne raporty są tylko dla danego roku, każdy rok ma osobną bazę raportów (02LOKAL.DAT).

- **Globalne**: dotyczą wszystkich firm dla danej instalacji Symfonii. Baza raportów znajduje się w katalogu programu.

### ERP ###

W Symfonii ERP wszystkie raporty są lokalne.

### Symfonia ###

- FK: lokalne `02LOKAL.DAT` w katalogu roku, globalne `02SYSTEM.DAT`
- HM: tylko globalne, AMHM51PR.DAT
- KD: tylko globalne, 41BASPRG.DAT




Koniec instrukcji.
Jarosław Czekalski, 26.09.2008.
www.BONSOFT.pl

