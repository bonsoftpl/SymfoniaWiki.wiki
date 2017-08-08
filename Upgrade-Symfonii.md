Opisana procedura dla programu FK, ale na pozostałych jest podobnie. Dla Kadr i Płac niektóre fragmenty są bardziej rozbudowane.

### Warunki wstępne ###

- numer seryjny klienta, dla wszystkich firm
- dwarf ( FK ma swoją wersję, HM swoją itd. )
- instalka najnowsza na dany dzień
- instalki pośrednie przy upgradzie ze starej wersji ( HM, FK itd. )
- FK: raporty korygujące ( znajdują się w instalce programu, katalog raporty_bs, są tam 4 raporty )
- KD: raporty korygujące do danej wersji - `V:\pub\pendrive\raporty.kd`
- KD: https://wiki.bonsoft.pl/Upgrade-kdp#Kroki_przed_um.C3.B3wieniem_wizyty
- być może aktualna wersja raportów do generowania przelewów ( ma być aktualna wersja, wgrywamy i konfigurujemy )
- sprawdzenie w bazie klientów (na razie lokalnie u Jarka), czy są jakieś uwagi odnośnie środowiska klienta
- instalka integracji (rzadko)
- Symfonia 2.0 - czy wśród komputerów pod Symfonię nie ma XP albo 2003 ( wcześniej ustalić np. tel. )
- czy będziemy mieć uprawnienia administrator? konieczne do instalacji Symfonii na stacjach roboczych ( wcześniej ustalić np. tel. )

### Przebieg instalacji ###

#### Kroki przed konwersją #### 
( W przypadku Symfonii ERP należy przeczytać : https://github.com/bonsoftpl/SymfoniaWiki/wiki/Upgrate-ERP-KD )

1. Kopia bezpieczeństwa z poziomu aplikacji. To ważne z jeszcze jednego powodu: upewni nas, że pliki nie są zablokowane.
1. Kopia katalogu programu i katalogów danych (wszystkie firmy)
1. Sprawdzamy, jakie raporty niestandardowe - osobno lokalne (wybrać bieżący rok!), osobno globalne. Sugerowane zapisanie wszystkich tych plików w katalogu raportów własnych. Zakładamy, że pliki w katalogu raportów własnych mogą nie być aktualne, dlatego warto je zapisać tuż przed instalacją.
1. Poszukać pliku z informacjami o konfiguracji specyficznej dla klienta
1. Jeżeli wymagana jest wersja pośrednia, to instalujemy takie wersje gdzieś z boku:
1. 2008 2009.1 2010 2010.1 111 120a 130a 131c 131e 140d 150c 160a 270e
1. Alternatywnie robimy konwersję na laptopie, ale trzeba pamiętać, że kopia bezpieczeństwa z programu Symfonia nie zawsze zawiera komplet plików. Trzeba więc mieć pełną kopię katalogu.
1. Czyścimy katalog instalacyjny FK:
    - usuwamy katalog `demo_fk`
    - usuwamy katalog `Dokumentacja`, chyba że są tam jakieś pliki do raportów własnych - te należy oszczędzić
    - usuwamy katalogi `raporty/cnv`, `raporty/template`, `raporty/fk/arch` oraz ewentualne pliki w katalogu raporty. Ostatecznie zostanie nam katalog raporty, a w nim `fk`
    - usuwamy katalog `SBI`
    - katalog `Szablon` zostawiamy, mogą w nim być niestandardowe szablony
    - usuwamy katalog `zakladka`
    - usuwamy pliki z katalogu instalacyjnego, oprócz:
      `bonsoft.ini`
      (ewentualnie) `install.ini`
      inne, jeżeli zobaczmy coś niestandardowego
1. KD: https://wiki.bonsoft.pl/Upgrade-kdp#Kroki_przed_konwersj.C4.85
1. Instalacja na pierwszym stanowisku

#### Kroki po konwersji ####

1. Konwersja baz danych, nie zawadzi jeszcze zrobić backupu z aplikacji tuż przez konwersją
1. Instalacja na pozostałych stanowiskach
1. Instalacja integracji na komputerach z niej korzystających - z integracji korzysta się bardzo rzadko i tak naprawdę zamiast integracji można zainstalować po prostu stanowisko FK. Integracja to dostęp do bazy FK z innego programu, np. Faktura, Analizy Finansowe.
1. Test importu specjalnego ( import dokumentów z innych programów np. z handlu )
1. Wgranie raportów korygujących, czyli np. `bilank.scw` do FKP150c.
1. Czy nie ma jakichś innych kroków instalacyjnych w katalogu instalacyjnym? Suplementy? Pliki do wgrania? Mamy już do każdej wersji dokumentację - [dodatkowe kroki instalacyjne](https://wiki.bonsoft.pl/Symfonia-dod-kroki-inst).
1. Test deklaracji, np. VAT-7, sprawdzenie czy było coś dostosowane na starej wersji i musi tak samo działać na nowej
1. Test edeklaracji - czy wchodzą do programu e-Deklaracje ( instalka od Sage-a ).
1. Sprawdzić, czy jest JPK send działa ( instalka od Sage-a ).
1. Dostosowanie raportów niestandardowych do nowej wersji programu. Pliki sprzed procesu dostosowania do nowej wersji zapisujemy w podkatalogu raportów własnych, oznaczonego numerem poprzedniej wersji. Aktualne pliki będziemy mieli w katalogu raportów własnych.
    * Raporty komercyjne, seryjne, aktualizujemy. Mamy je na serwerze w katalogu `V:\pub\R\kom`.
1. Test raportów własnych.
1. Wykonanie kopii bezpieczeństwa, może być z aplikacji. Chodzi o to, żeby mieć przynajmniej jeden egzemplarz kopii z aktualnej wersji programu, na wypadek problemów z systemem zabezpieczeń (błąd 801).
1. Przypomnienie, że jest _Pomoc / Aktualności_
1. Zgłoszenie aktywacyjne rejestracja@symfonia.pl
1. Zapis aktualnego stanu aktywacji w [pliku z aktywacjami](https://docs.google.com/spreadsheets/d/1p7QNt6HwVAkfPPJL9oqaW2HB49PNeJYXtsSz84Nlsfg/edit?usp=sharing)
