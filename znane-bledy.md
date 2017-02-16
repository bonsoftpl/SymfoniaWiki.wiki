- [[FKP265a: Błąd 26 przy zakładaniu indeksu dataokr|blad-26-indeks-dataokr]]


- Nazwy katalogów max. 8 znaków.
- Błąd AmBtr.exe, wyszukać plik symfonia.ini w katalogu Symfonii i zmienić na AmHM=1.


- Błąd nr 30 : Plik nie jest bazą danych. Występuje podczas konwersji baz danych do nowszych wersji w HMP ( dotyczy starszych wersji ). Należy z katalogu głównego programu wykasować około 9 plików zaczynających się na literę "w".

- Handel 2017: *Wartość indeksu: 0 przekracza dopuszczalny rozmiar, plik: Wydanie z magazynu, linia: 302* przy wydruku WZ. Dzieje się tak, jeżeli drukujemy WZ po raz pierwszy i plik ini zawiera niepoprawne ustawienia wydruku. Wystarczy raz wykonać wydruk z zaznaczonym haczykiem *Pokazuj ustawienia raportu*.

- [[ERP FK 2017: Źle numeruje kontrahentów incydentalnych|blad-fk-erp-numery-incyd]]

- Symfonia FK 2017.a: Plik 01aux_f.dat, błąd nr 22, zbyt mały bufor danych. Indeksator naprawia ten błąd. Można podrzucić do jakiejś innej bazy danych (np. demo), przeindeksować i skopiować potem naprawiony plik. W ten sposób unikniemy przeindeksowywania jakiejś dużej bazy. Generalnie nie jestem zwolennikiem indeksowania plików, które nie wykazują błędów.