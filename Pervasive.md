#Pervasive/Actian - przydatne informacje#
1. Instalację programu uruchamiamy nie za pomocą "autorun" ale z  ...\Workgroup\SetupWorkgroup_x86.exe.
2. Instalujemy jako usługa (service).
3. Symfonia od wersji 2016.5 (Symfonia 2.0) wymaga zainstalowanego Pervasive-a.
4. "License Administrator" z Pervasiva pozwala sprawdzić kiedy wygasa licencja.
1. Pervasive Transactional (dostęp przez pliki, tak korzysta Symfonia) chodzi na porcie 3351, Relational (dostęp typu SQL) 1583.

#Upgrade Pervasive'a#

Jeżeli ktoś ma wersję 9.5 lub nowszą, to nie robimy upgrade'u. I tak wszystko działa.

#Instalacja wielostanowiskowa#

- Na serwerze instalujemy Workgroup
- Na stacjach roboczych instalujemy Client
- Na serwerze trzeba aktywować (License Administratora). Każdy klient ma swój numer licencji, wydawany przez Sage bezpłatnie do Symfonii 2.0.
- Stare wersje Workgroup nie miały instalki typu klient. Wtedy na stacji roboczej instalujemy Workgroup, ale musimy go skonfigurować. Główny element konfiguracji to przełączenie w Microkernel Router parametru *Local* na nie. Konfigurujemy przez Pervasive/Actian Control Center. Na win10 naciska się win i wpisuje *center*.
