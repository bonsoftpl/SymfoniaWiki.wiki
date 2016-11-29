## Symfonia FK 2016.5.a, błąd konwersji bazy danych ##

Podczas konwersji bazy danych z FKP265 do 265a pojawił się błąd:

*Błąd 26 przy zakładaniu indeksu dataokr*

Diagnoza wskazuje, że ta baza danych przechodziła już tę konwersję. Jeżeli częściowo skonwertowaną bazę próbujemy ponownie poddać konwersji, to Symfonia nie jest w stanie założyć indeksów, które założyła za pierwszym razem. Stąd taki komunikat.

####Rozwiązanie####

Do konwersji użyć wcześniejszej kopii bezpieczeństwa, zanim baza została uszkodzona przez niedokończoną konwersję.
