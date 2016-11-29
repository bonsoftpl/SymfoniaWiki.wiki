W Symfonii zwykłej (nie ERP) dane umieszczone są w katalogach. Jedna firma to jeden katalog, tzw. katalog firmy. Z wnętrza programu nie zawsze da się stwierdzić, w jakiej firmie się znajdujemy. Jest natomiast sposób na wyświetlenie wszystkich katalogów firmy podpiętych do danej stacji roboczej.

Lista firm znajduje się w pliku `AMXX.INI` w katalogu `%appdata%\Sage\Config`. Wystarczy więc zrobić *Start / Uruchom / %appdata%* i dalej pójść tą ścieżką, by wyświetlić pliki konfiguracyjne wszystkich Symfonii. Dla FK będzie to plik `AMFK.INI`.

W pliku `AMXX.INI` należy odnaleźć sekcje *Lista firm* oraz *Katalogi firm*. Te sekcje razem w połączeniu dają nam potrzebne informacje. Przykład:

    [Lista firm]
    firma1=Demo 2017
    firma2=Demo_FK
    [Katalogi firm]
    firma1=c:\symfonia\danefirm\fk\demo270\
    firma2=R:\fk\demo_fk\

Bardzo stare wersji Symfonii nie korzystały z katalogu %appdata%, tylko z katalogu `Windows`. Wtedy najczęściej można było znaleźć pliki poprzez *Start / Uruchom / amfk.ini*.

     Zmiana skrótu nazwy firmy w HM. Do tej zmiany służy specjalny raport (Raporty - System - Pomocnicze - Zmiana skrótu firmy). Wystarczy go wykonać i wpisać nową nazwę skrótu.