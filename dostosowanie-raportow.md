W systemie Symfonia obok standardowych raportów programu mogą funkcjonować *raporty własne*, czyli raporty przygotowane przez kogoś innego niż producent, firma Sage. Raporty własne zostały napisane od zera i zainstalowane w Symfonii lub stanowią przeróbki raportów oryginalnych. O ile raporty napisane od zera wystarczy zainstalować do nowej wersji i sprawdzić, czy działają, to z przeróbkami trzeba postępować w inny sposób, znacznie bardziej pracochłonny. Objaśnimy to w tym artykule.

## Warunki wstępne (prerequisites) ##

Załóżmy, że dokonujemy upgrade'u z wersji 001 do wersji 999.

- Raporty standardowe z wersji 001 (Eksport raportów) w katalogu `c:\symfonia\std\fk\fkp001`. W skrócie nazywamy ten katalog `stdold`.
- Raporty standardowe z wersji 999 (Eksport raportów) w katalogu `c:\symfonia\std\fk\fkp999`. W skrócie `stdnew`.
- Pusty katalog `old\wlasne`, do którego zapiszemy oryginalne raporty własne klienta. Często używamy do tego celu katalogu `instal\raporty_wlasne`.
- Pusty katalog `new\gotowe`, do którego będziemy zapisywać wszystkie przygotowane pliki. Po zakończeniu prac wgranie tych plików do nowej Symfonii powinno dać pożądany efekt, w postaci nowej Symfonii zawierającej wszystkie raporty własne. W praktyce można pod `instal\raporty_wlasne` utworzyć katalog `fk001` i wgrać do niego raporty własne w starych wersjach, a w katalogu `instal\raporty_wlasne` przygotowywać wersje dostosowane do nowej wersji Symfonii.
- Świadomość, że za słuszne wersje raportów uznajemy tylko raporty znajdujące się w bazie danych Symfonii. Wszelkie kopie plików na dyskach są tylko backupami i mają charakter pomocniczy. Należy zawsze zakładać, że w Symfonii jest nowsza wersja raportu.

## Sporządzenie listy raportów własnych ##

Dwie alternatywne metody. Pamiętamy o tym, że w FK są raporty [globalne i lokalne](https://github.com/bonsoftpl/SymfoniaWiki/wiki/instalacja-raportow#lokalne-czy-globalne).

### Dwarfem ###

Puszczamy dwarfa, który wygeneruje listę wszystkich raportów. Jeżeli to Symfonia, a nie ERP, to raporty własne powinny być na końcu listy.

### Eksportem ###

Robimy eksport wszystkich raportów klienta do katalogu `old/rap-all`, a następnie porównujemy cały katalog z katalogiem `stdold`. W przypadku wystąpienia konfliktów nazw - dwa raporty pod tą samą nazwą pliku - uważamy i sprawdzamy na różne sposoby, czy wszystko dobrze zlokalizowaliśmy.

Tym czy innym sposobem otrzymujemy listę wszystkich raportów. Dobrze wrzucić taką listę do Excela, albo lepiej na Google Drive, i potem opatrywać komentarzami i odhaczać.

## Postępowanie z pojedynczym plikiem ##

Plik raportu zapisaliśmy na dysku - albo spod edytora raportów Symfonii, albo przez eksport raportów. Teraz nad nim pracujemy.

1. Sprawdzamy nagłówek pliku i porównujemy z nazwą raportu w Symfonii. W przypadku raportów naszych odpowiednio utrzymywanych nie ma potrzeby tego sprawdzenia. Ale przy pracy ze starociami i raportami nieznanego pochodzenia - konieczność. Jeżeli nagłówek pliku jest nieprawidłowy - poprawiamy go.

2. Oglądamy raport i zastanawiamy się, czy jest pisany od zera, czy stanowi przeróbkę.

    - **Pisane od zera** można od razu przegrać do katalogu `new\gotowe`. Ewentualnie w przypadku raportów sprzedawanych seryjnie warto sprawdzić, czy nie posiadamy nowszej wersji raportu i wtedy wgrać nowszą wersję. Raporty seryjne zazwyczaj mamy w katalogu `kom` (komercyjne) w naszych źródłach. Inne często używane zestawy seryjne to przelewy (np. `przelMB1.sci` + wiele innych) lub import wyciągów bankowych (`impwb.sc` + wiele innych).

    - Przerabiane traktujemy dalszą częścią procedury.

1. Określamy źródłową nazwę pliku raportu i wersję programu Symfonia, z którego pochodzi. Najczęściej wyjaśniają to komentarze w początkowej części pliku, np. `//wersja 091 nota.sci`.

1. W dalszej części założymy, że pracujemy nad plikiem `nota.scu`, który stanowi przeróbkę pliku `nota.sci` z wersji `FK001`.

1. Dokonujemy porównania pliku `old\nota.scu` z plikiem `std001\nota.sci`. Sprawdzamy czy znaczniki `//BS` są umieszczone przy wszystkich zmianach, być może dodajemy je gdzieś. Przy okazji upewniamy się, że raport rzeczywiście oparty jest na takim a takim pierwowzorze, z takiej a takiej wersji. Jeżeli widzimy dużo różnic nieopisanych przez `//BS`, to być może źle określiliśmy źródło przeróbki. Znacznik `//BS` (BS jak Bonsoft) powinien być umieszczony przy wszystkich modyfikacjach raportu źródłowego.

1. Robimy diff `std001/nota.sci` z `std999/nota.sci`, czyli porównujemy raporty oryginalne pomiędzy wersjami. Najlepiej, gdyby okazało się, że Sage nie wprowadził zmian w tym raporcie. Wtedy jesteśmy gotowi, bo wystarczy skopiować nasz plik do `new\gotowe`. Jeżeli Sage wprowadził zmiany, to my również musimy wprowadzić te zmiany w naszym zmodyfikowanym raporcie. Poświęcone temu są kolejne punkty procedury.

1. Przygotowujemy wstępny plik z raportem dla nowej wersji i umieszczamy go w `new\gotowe\nota.scu`. Analiza poprzednich diffów kieruje nas ku jednej z dwóch alternatywnych dróg. Albo w pliku tym umieszczamy stary plik `nota.scu`, albo raport oryginalny `nota.sci` z nowej Symfonii.

    Opiszemy tutaj drugi scenariusz, zakładamy więc, że w pliku `new\gotowe\nota.scu` mamy plik `std999\nota.sci`. Jest to więc plik działający na nowej wersji, ale nie zawierający naszych poprawek. Musimy je do niego dodać.

1. Wprowadzamy zmiany w nagłówku raportu i w liniach początkowych - zgodnie z plikiem `old\nota.scu`. Aktualizujemy numer wersji, gdyż teraz naszym pierwowzorem jest wersja `999`.

2. Robimy diffa `old\nota.scu` z `new\gotowe\nota.scu`. Widzimy wszystkie modyfikacje raportu oryginalnego pomieszane z modyfikacjami, które wykonał Sage. Wyławiamy nasze zmiany (dzięki znacznikowi `//BS`) i przenosimy je do nowego pliku. Oczywiście nie zawsze zmiany przenosi się wprost, czasem wymagane są skomplikowane przeróbki kodu zmierzające do tego, by nasze stare zmiany połączyć ze zmianami w Sage. A czasami z niektórych zmian rezygujemy. Może są niepotrzebne na nowej wersji, a może już są niepotrzebne klientowi.

1. Po wprowadzeniu wszystkich koniecznych zmian //BS mamy plik, który powinien działać na nowej wersji Symfonii. **Musimy go wypróbować**. Zobaczyć, czy daje takie same efekty jak ten sam raport na starej wersji programu. Plików `sci` nie jesteśmy w stanie przetestować oddzielnie, robimy to więc wraz z raportem głównym, np. *Nota odsetkowa Klient* - po przetworzeniu wszystkich plików składających się na dany raport.

    W skomplikowanych sytuacjach można na koniec porównać pliki `old\nota.scu` z `new\gotowe\nota.scu`. Powinniśmy zobaczyć te same zmiany, które widać w diffie `std001\nota.sci` i `std999\nota.sci`.