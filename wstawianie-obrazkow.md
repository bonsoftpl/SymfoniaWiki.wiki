Nie znalazłem łatwej metody wstawiania obrazków. Na szczęście jednak jest jakaś metoda, która pozwala wyświetlać obrazki, które leżą również na githubie.

Ogólne postępowanie jest takie:
- Umieszczamy obrazek gdzieś w sieci.
- Używamy przycisku wstawiania obrazka i podajemy adres sieciowy.

W naszym przypadku umieszczenie obrazka na sieci będzie polegało na wprowadzeniu go do repozytorium SymfoniaWiki. Tutaj opis tego skomplikowanego procesu:

1. Instalujemy git, tak żeby w wierszu poleceń (cmd) móc napisać `git --version` i otrzymać coś w stylu `git version 1.7.6.msysgit.0`.

2. Zakładamy konto na githubie i uzyskujemy możliwość commitów do repozytorium SymfoniaWiki. To z opiekunem repozytorium, dane kontaktowe na głównej stronie ([[Home]]).

2. Klonujemy repozytorium SymfoniaWiki. Tworzymy sobie jakiś katalog `symfwiki`, a w nim uruchamiamy polecenie:

       git clone https://github.com/bonsoftpl/SymfoniaWiki.git .

   Kropka na końcu oznacza, że wynik chcemy dostać w bieżącym katalogu.

3. Jeżeli repozytorium mieliśmy sklonowane wcześniej wykonujemy polecenie

    `git pull`

    Spowoduje to zaktualizowanie naszego repozytorium (naszego katalogu na dysku twardym).

3. W katalogu `symfwiki\images` tworzymy obrazek o nazwie `wstaw.png`. Używajmy rozszerzenia png i piszmy je małymi literami. Do tworzenia obrazków polecam narzędzie Windows *Narzędzie wycinanie* - wystarczy wcisnąć klawisz Win i wpisać "wycin".

4. Wykonujemy kolejne polecenia w wierszu poleceń, stojąc w katalogu `images`.

        git add wstaw.png
        git commit -m"obrazek wstaw"
        git push

    Po push trzeba podać naszą nazwę użytkownika z githuba i hasło.

5. Wynik będziemy mogli zobaczyć na stronie https://github.com/bonsoftpl/SymfoniaWiki/tree/master/images. Tam pojawi się nasz obrazek. Wystarczy teraz będąc na tej stronie nacisnąć prawy przycisk na pliku `wstaw.png`, by skopiować jego link do schowka.

6. Mając w schowku link do naszego obrazka poprzez github, wracamy do edycji artykułu w wiki. Naciskamy przycisk ![wstaw-obrazek.png](https://github.com/bonsoftpl/SymfoniaWiki/blob/master/images/wstaw-obrazek.png). W polu *Image URL* wklejamy linka, a do drugiego nie musimy nic wpisywać.

7. Nad przyciskiem ![wstaw-obrazek.png](https://github.com/bonsoftpl/SymfoniaWiki/blob/master/images/wstaw-obrazek.png) są zakładki *Write* i *Preview*. Przechodzimy na *Preview* i oglądamy nasze dzieło.

8. Na końcu zapisujemy naszą stronę wiki w normalny sposób, pamiętając, by krótko scharakteryzować rodzaj naszej edycji, np. "poprawa literówki", "formatowanie", "link do strony x", "akapit o y".

Fajną rzeczą jest możliwość sklonowania całej wiki również w postaci repozytorium github. W naszym przypadku działa polecenie:

    git clone https://github.com/bonsoftpl/SymfoniaWiki.wiki.git .

Niestety obrazki trzeba umieszczać w repozytorium `SymfoniaWiki`, a nie w `SymfoniaWiki.wiki`. Na to drugie chyba nie ma na dzisiaj sposobu. Napiszcie, jak coś się zmieni w tym zakresie. Pamiętajmy, że siłą wiki jest możliwość edycji i ulepszania przez nas wszystkich :)