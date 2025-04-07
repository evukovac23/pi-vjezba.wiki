# Dijagram slijeda i dijagram aktivnosni

## Dijagram slijeda

- UML dijagram ponasanja
- za modeliranje međudjelovanja različitih sudionika u sustavu s naglaskom na redoslijed razmjena poruka
- OSNOVNA SVRHA - kronoloski prikazati interakciju izmedu sudionika (razmjena poruka stvarnim redoslijedom)
USE CASE login - sto radi korisnik (unosi podatke, pritisce prijavu, sustav provjerava podatke i vraca poruke)
- to se treba prikazati USE CASEOM

### Razine apstrakcije

- koja poruka ide prva, koja poslje nje, kak idu po redu itd


### Razina analize
- prostor problema i modeliranje interakcije iz perspektive vanjskog sudionika
- kako ce izgledati nasa aplikacija
- logika aplikacije je na nizim slojevima u aplikacijij, dok se radi dijagram sljeda se razmislja o izgledu aplikacja, koje klase se sastoje, i hijerarhija aplikacije

### Razina dizajna
- koje klase imamo i kak je komunikacija izmedu njih
- u pridodnoj vezi s dijagramom klasa
- za use case se treba znati koja klasa se koristi (Prijava -> imati klasu nastavnika, za SQL upit, za formu)

### Životna crta
- lifeline
- system je klasa, životna crta je isprekidana, dugi kvadrat je aktivacija
- aktivacija - period u kojem instanca izvržava neku akciju



### Poruke
- izmjenjuju se izmedu instanci
- pune horizontalne strelice


### Fragmenti
-alt i loop
- alt za grananja (if else uvjeti) 