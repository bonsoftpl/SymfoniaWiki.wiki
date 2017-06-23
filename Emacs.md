# Emacs - przydatne informacje #

**Używana notacja**

- M-x - Alt + x
- S-x - Shift + x
- C-x - Ctrl + x
- C-x 3 - najpierw C-x, potem 3

## Spis treści ##

- [Standardowy Emacs](#standardowy-emacs)
- [ediff-buffers](#ediff-buffers)
- [Obsługa schowka](#obsługa-schowka-clipboard)
- [Nasza konfiguracja](#nasza-konfiguracja)

## Instalacja ##

- Zainstalować gnuwin32 grep i diffutils do tego samego katalogu co emacs (czyli `C:\programy\emacs`, nie `GnuWin32`!). Wtedy będzie działać polecenie grep w emacsie.

## Standardowy Emacs ##

### Skróty klawiaturowe ###

- C-x C-F - otwarcie pliku
- C-x C-s - zapisanie pliku
- C-x k enter - zamknięcie pliku, w [naszej konfiguracji](#nasza-konfiguracja) `C-F4`
- C-x 3 - podział na okna pionowo
- C-x 2 - podział na okna poziomo
- C-x 1 - tryb jednego okna
- C-x o - przeskok do drugiego okienka, przy naszej konfiguracji `F6`
- C-x b C-x o - wybór otwartego pliku i umieszczenie go w oknie, przy naszej konfiguracji C-x C-b jest lepsze
- M-S-1 - wykonanie jakiegoś polecenia, np. `dir`. Gdy wynik jest długi, wyjdzie w osobnym oknie. Gdy jest krótki, ukaże się tylko na chwilę, a dostępny będzie w oknie komunikatów (`switch-to-messages-buffer`).
- C-s - wyszukiwanie
- M-S-5 - interaktywna zamiana ciągu znaków (później `y` zamiana, `n` następne bez zamiany, `!` zamiana wszystkich).
- C-g - anulowanie, czyli zamiast naciskać ESC najlepiej C-g parę razy do skutku
- `C-u C-SPC` powrót do poprzedniego miejsca edycji w ramach bieżącego pliku
- `C-x C-SPC pop-global-mark` wraca do poprzedniego miejsca edycji (w wielu plikach)

### Polecenia z M-x ###

- `auto-revert-mode` - automatyczne odświeżanie pliku, np. pliku z wyeksportowanymi danymi
- `ediff-buffers` - porównanie 2 plików. Najlepiej, żeby były oba otwarte w trybie 2-okienkowym, wtedy wystarczy 2 razy enter i porównają się właśnie te 2 pliki
- `grep` - potężne narzędzie doskonale zintegrowane z emacsem. Przeszukuje bieżący katalog (`-r` - z podkatalogami) w poszukiwaniu łańcucha znaków. Wypisuje wszystkie trafienia i pozwala szybko przejść do edycji plików z trafieniami. Wymaga zainstalowania *GnuWin32 grep* do katalogu emacsa. 
- Najpierw wpisujemy `grep` i `enter` potem wyszukiwany ciąg pauza `*`
- `switch-to-messages-buffer` - przejście do okna komunikatów. W oknie komunikatów znajdziemy czasem wyniki poleceń, które wykonywaliśmy. W naszej konfiguracji `C-c m`.

### ediff-buffers ###

Polecenie `ediff-buffers` to właśnie rzecz, dla której warto używać Emacsa. Dodaje ono nowe skróty klawiaturowe. Skróty są aktywne, gdy aktywne jest to małe okienko *Type ? for help*. Rzeczywiście informacje o tych skrótach można uzyskać naciskając `?`.

- `n`/`p` - następna/poprzednia różnica
- `q y` - zakończenie porównywania
- `a`/`b` - przeniesienie bieżącej zmiany z okna a/b do drugiego okna
- `|` - zamiana układu poziom/pion
- '##' - przejdź w tryb pomijania różnic w spacjach

Polecenie `ediff-buffers` wymaga, by emacs miał dostęp do programu `diff` z pakietu *GnuWin32*. 
Najprościej osiągnąć to wypakowując/instalując *GnuWin32 diff* do tego samego katalogu, co emacs.

## Nasza konfiguracja ##

Konfiguracja jest w pliku [init.el](https://github.com/bonsoftpl/SymfoniaWiki/blob/master/emacs/init.el). Plik ten należy wgrać do katalogu `%appdata%\.emacs.d` i zrestartować emacsa. Być może będzie pokazywał jakieś błędy, będę je musiał poprawić.

- `C-F4` - zamknięcie pliku
- `F5` - odświeżenie okna
- `F6` - przejście do drugiego okienka
- `C-c f` - pokazuje nazwę bieżącego pliku. `C-u C-c f` - kopiuje ją do schowka.
- `C-z` - undo

Kompletna lista skrótów klawiaturowych naszej konfiguracji jest w pliku `init.el` w części *key bindings*.

## Obsługa schowka (clipboard) ##

Zupełnie inaczej niż w normalnych edytorach. Strzałki z shiftem nie działają. Na początku zaznaczenia naciskamy `C-space`. Potem chodzimy kursorem w dowolny sposób - po znaku, po linii, wyszukujemy - a zaznaczenie się rozszerza. Gdy mam zaznaczone to, co chcemy skopiować, naciskamy: `M-w` - skopiuj lub `C-w` - wytnij. Wklejanie: `C-y`. Być może bez *naszej konfiguracji* te klawisze działają jakoś inaczej.