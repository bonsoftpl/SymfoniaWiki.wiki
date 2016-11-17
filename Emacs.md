#Emacs - przydatne informacje#

**Używana notacja**

- M-x - Alt + x
- S-x - Shift + x
- C-x - Ctrl + x

##Standardowy Emacs##

###Skróty klawiaturowe###
- C-x C-F - otwarcie pliku
- C-x C-s - zapisanie pliku
- C-x k enter - zamknięcie pliku, w naszej konfiguracji 
- C-x 3 - podział na okna pionowo
- C-x 2 - podział na okna poziomo
- C-x 1 - tryb jednego okna
- C-x o - przeskok do drugiego okienka, przy naszej konfiguracji `F6`
- C-x b C-x o - wybór otwartego pliku i umieszczenie go w oknie, przy naszej konfiguracji C-x C-b jest lepsze
- M-S-1 - wykonanie jakiegoś polecenia, np. `dir`. Gdy wynik jest długi, wyjdzie w osobnym oknie. Gdy jest krótki, ukaże się tylko na chwilę, a dostępny będzie w oknie komunikatów (`switch-to-messages-buffer`).

###Polecenia z M-x###

- `auto-revert-mode` - automatyczne odświeżanie pliku, np. pliku z wyeksportowanymi danymi
- `ediff-buffers` - porównanie 2 plików. Najlepiej, żeby były oba otwarte w trybie 2-okienkowym, wtedy wystarczy 2 razy enter i porównają się właśnie te 2 pliki
- `switch-to-messages-buffer` - przejście do okna komunikatów. W oknie komunikatów znajdziemy czasem wyniki poleceń, które wykonywaliśmy. W naszej konfiguracji `C-c m`.

##Nasza konfiguracja##

- `C-c f` - pokazuje nazwę bieżącego pliku. `C-u C-c f` - kopiuje ją do schowka.