Do operacji na aktywacjach służy menu *Aktywacja*. Niektóre opcje aktywne są tylko dla admina. A niektóre opcje przez błąd w programie staja się widoczne dopiero po otwarciu jakiegoś okna w programie, np. okna *Pracownicy*.

#Symfonia#

Wygenerowaną kartę rejestracyjną wysyła się na adres rejestracja@symfonia.pl. Na ten adres wysyła się wszystkie karty aktywacyjna w standardowej automatycznej procedurze. Również ze Startu i z ERPa.

#Start#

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

Serwer klucza sprzętowego może się nie uruchomić. Wtedy użytkownik musi mieć na pulpicie jakiś skrót do uruchomienia klucza. Klucz dostępny w oknie `services.msc`, nazwa usługi *Serwer Kluczy Sprzętowych*.
