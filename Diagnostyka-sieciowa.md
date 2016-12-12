### Sprawdzenie portów nasłuchujących ###

To sprawdzenie wykonujemy na serwerze.

`netstat -ab`

Wymaga uprawnień administratora (uruchomić `cmd` jako administrator). Warto jeszcze przekierować do pliku, to ułatwia analizę:

`netstat -ab >porty.txt`
`start porty.txt`

Otrzymujemy takie coś:

      TCP       0.0.0.0:3351           bonsoftw7:0            NASťUCHIWANIE
     [w3dbsmgr.exe]

### Testowanie łączności na porcie ###

Ściągamy microsoftowe narzędzie `PortQry2`.

    portqry -nr -n 192.168.1.100 -e 3351

To sprawdza port 3351 protokołem TCP. Będzie widać, czy mamy łączność. Wykonujemy to ze stacji roboczej podając adres serwera.