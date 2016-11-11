Nie znalazłem łatwej metody wstawiania obrazków. Na szczęście jednak jest jakaś metoda, która pozwala wyświetlać obrazki, które leżą również na githubie.

Ogólne postępowanie jest takie:
- Umieszczamy obrazek gdzieś w sieci.
- Używamy przycisku wstawiania obrazka i podajemy adres sieciowy.

W naszym przypadku umieszczenie obrazka na sieci będzie polegało na wprowadzeniu go do repozytorium SymfoniaWiki. Tutaj opis tego skomplikowanego procesu:

1. Instalujemy git, tak żeby w wierszu poleceń (cmd) móc napisać `git --version` i otrzymać coś w stylu `git version 1.7.6.msysgit.0`.

2. Zakładamy konto na githubie i uzyskujemy możliwość commitów do repozytorium SymfoniaWiki. To z opiekunem repozytorium, dane kontaktowe na głównej stronie ([[Home]]).

2. Klonujemy repozytorium SymfoniaWiki. Tworzymy sobie jakiś katalog `symfwiki`, a w nim uruchamiamy polecenie:

   git clone https://github.com/bonsoftpl/SymfoniaWiki.git .

3. W katalogu `symfwiki\images` tworzymy obrazek o nazwie `wstaw.png`. Używajmy rozszerzenia png i piszmy je małymi literami. Do tworzenia obrazków polecam narzędzie Windows *Narzędzie wycinanie* - wystarczy wcisnąć klawisz Win i wpisać "wycin".

4. Wykonujemy kolejne polecenia w wierszu poleceń, stojąc w katalogu `images`.

