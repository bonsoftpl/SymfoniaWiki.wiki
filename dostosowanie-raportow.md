W systemie Symfonia obok standardowych raportów programu mogą funkcjonować *raporty własne*, czyli raporty przygotowane przez kogoś innego niż producent, firma Sage. Raporty własne zostały napisane od zera i zainstalowane w Symfonii lub stanowią przeróbki raportów oryginalnych. O ile raporty napisane od zera wystarczy zainstalować do nowej wersji i sprawdzić, czy działają, to z przeróbkami trzeba postępować w inny sposób, znacznie bardziej pracochłonny. Objaśnimy to w tym artykule.

## Warunki wstępne (prerequisites) ##

Załóżmy, że dokonujemy upgrade'u z wersji 001 do wersji 999.

- Raporty standardowe z wersji 001 (Eksport raportów) w katalogu `c:\symfonia\std\fk\fkp001`. W skrócie nazywamy ten katalog `stdold`.
- Raporty standardowe z wersji 999 (Eksport raportów) w katalogu `c:\symfonia\std\fk\fkp999`. W skrócie `stdnew`.

## Sporządzenie listy raportów własnych ##

Dwie alternatywne metody. Pamiętamy o tym, że w FK są raporty [globalne i lokalne](https://github.com/bonsoftpl/SymfoniaWiki/wiki/instalacja-raportow#lokalne-czy-globalne).

### Dwarfem ###

Puszczamy dwarfa, który wygeneruje listę wszystkich raportów. Jeżeli to Symfonia, a nie ERP, to raporty własne powinny być na końcu listy.

### Eksportem ###

Robimy eksport wszystkich raportów klienta do katalogu `old/rap-all`, a następnie porównujemy cały katalog z katalogiem `stdold`. W przypadku wystąpienia konfliktów nazw - dwa raporty pod tą samą nazwą pliku - uważamy i sprawdzamy na różne sposoby, czy wszystko dobrze zlokalizowaliśmy.

Tym czy innym sposobem otrzymujemy listę wszystkich raportów. Dobrze wrzucić taką listę do Excela, albo lepiej na Google Drive, i potem opatrywać komentarzami i odhaczać.

## Postępowanie z pojedynczym plikiem ##


