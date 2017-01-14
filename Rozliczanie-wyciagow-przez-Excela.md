# Rozliczanie wyciągów przez Excela

Opisany tu jest sposób wykorzystania kilku raportów do FK i Handlu, które razem ułatwiają proces rozliczania wpłat od spedytorów.

## Uzyskanie numeru faktury na podstawie listu przewozowego

W programie Handel w oknie _Sprzedaż_ klikamy na liście prawym przyciskiem i wybieramy _Wyszukiwanie BS DK_. Działa tu również skrót klawiaturowy _Alt 1_. _Pomoc_ do tego raportu jest w menu okna dialogowego. Wybieramy zakres czasowy do przeszukiwania dokumentów, _wg fragmentu_ i wprowadzamy fragment numeru listu przewozowego. Im dłuższy zakres czasowy, tym dłużej trwa przeszukiwanie.

Po zakończeniu wyszukiwania pokaże się okno z listą dokumentów, które pasowały do wprowadzonego fragmentu. Podświetlamy dokument, który chcemy rozliczyć i naciskamy _Alt 2_ (lub prawy przycisk, _Skopiuj numer do schowka_). Mając numer faktury w schowku będzie nam łatwiej przygotowywać arkusz Excela, na podstawie którego powstanie PK.

## Import PK do FK

Wczytywanie dokumentów z Excela do FK możliwe jest dzięki raportowi _Import PK z Excela_. Uruchamia się go przez _Raporty / Własne_. Do tego raportu dołączona jest obszerna dokumentacja. W skrócie należy przygotować plik podobny do tego [przykładowego arkusza](https://github.com/bonsoftpl/SymfoniaWiki/blob/master/raporty/spedytor.xls?raw=true) i wskazać go w raporcie.