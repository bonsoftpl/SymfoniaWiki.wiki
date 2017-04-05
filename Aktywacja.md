Do operacji na aktywacjach służy menu *Aktywacja*. Niektóre opcje aktywne są tylko dla admina. A niektóre opcje przez błąd w programie staja się widoczne dopiero po otwarciu jakiegoś okna w programie, np. okna *Pracownicy*.

# Symfonia #

Wygenerowaną kartę rejestracyjną wysyła się na adres rejestracja@symfonia.pl. Na ten adres wysyła się wszystkie karty aktywacyjna w standardowej automatycznej procedurze. Również ze Startu i z ERPa.

# Start #

Po zainstalowaniu nowego programu Start mamy normalny czas (chyba 30 dni) na dokonanie aktywacji. Robimy to standardowo, jak w Symfonii. Różnica jest taka, otrzymany kod aktywacji nie jest bezterminowy, a tylko przedłuża program o 365 dni. Tak więc po upływie 365 dni trzeba ponownie go aktywować.

Jeżeli przed upływem roku zaktualizowaliśmy program, to generujemy zgłoszenie aktywacyjne i jak zwykle dostaniemy przedłużenie (ciekawe, na 365 dni czy na mniej?). Wtedy jeszcze nie ma komplikacji.

Sprawa się komplikuje, jeżeli po upływie roku chcemy aktywować ponownie ten sam program. Z systemu aktywacji dostaniemy zwrot, że *program jest już aktywowany*. Automat w tym przypadku nie działa. Trzeba dokonać aktywacji ręcznie.

Ręczna procedura aktywacji:

- Kartę aktywacyjną wysyłamy na adres zmianadanych@symfonia.pl, opatrując komentarzem: *przedłużenie aktywacji na kolejny okres*.
- Czekamy 2 tygodnie, bo tyle trwa przetwarzanie ręcznego zgłoszenia.
- Otrzymujemy kod aktywacji i wklepujemy normalnie.
- Jeżeli nie mamy cierpliwości, dzwonimy na 022-4555606 i prosimy o przyśpieszenie. Zazwyczaj szybko reagują. Dzwonić trzeba również w przypadku, gdy po 2 tygodniach brak kodu.

# Klucz sprzętowy #

Aktywacja klucza sprzętowego opisane jest dość dobrze w dokumentacji do HK.

## Konfiguracja zapory (firewall) ##

Port, z którego korzysta serwer klucza sprzętowego, nie jest stały. Chyba że ustawi się parametr *Endpoint* w rejestrze. Serwer korzysta z jakiegoś portu z serii 100 do podania ostatecznego portu, który często jest z okolic 49000.

## Znane problemy ##

- Serwer klucza sprzętowego może się nie uruchomić. Wtedy użytkownik musi mieć na pulpicie jakiś skrót do uruchomienia klucza, najczęściej musi go _uruchamiać jako administrator_. Klucz dostępny w oknie `services.msc`, nazwa usługi *Serwer Kluczy Sprzętowych*.

- Zdarza się, że komunikacja z kluczem sprzętowym jest blokowana przez firewall.

## Diagnostyka ##

Jeżeli w rejestrze uruchomimy opcje logowania, to klucz sprzętowy tworzy logi. Osobno konfiguruje się to na kliencie, osobno na serwerze. Przeglądnięcie logów pozwala stwierdzić, co jest przyczyną niepowodzenia aktywacji bazy poprzez klucz sprzętowy.

## Numery licencji ##

Jeżeli program korzysta z klucza sprzętowego, to nie patrzy na numer licencji z bazy danych, tylko na numer licencji przypisany do danej instalacji programu. Czyli numer podany przy instalacji programu. Numer ten zapamiętuje się pliku `install.ini` w katalogu programu. A więc można go zmienić w razie potrzeby, poprzez edycję tego pliku.

Numer licencji programu musi się zgadzać z numerem zapisanym w kluczu sprzętowym. Tylko wtedy możemy uzyskać wymarzony komunikat *Program korzysta z klucza sprzętowego* zamiast przykrego *Upłynął limit czasu* (komunikat z menu *Aktywacja / Informacja o aktywacji*.