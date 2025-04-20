# 2. Specifikacija dizajna programskog proizvoda RateYourPlate

## 2.1. Opis slučajeva korištenja
![UseCase](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/b603a7eb-bbe0-4111-a1c3-0b54fcda1ac6)

Unutar prikazanog dijagrama slučaja korištenja nalaze se svi prioritetni zahtjevi koji su planirani u početnoj verziji aplikacije. Između "Unos podataka za priajvu studenata" i "Odabiranje jednog menija" imamo vezu `<<include>>` jer se odabiranje jednog menija može provesti samo ukoliko je student prethodno prijavljen u sustav. Također između "Odabiranje jednog menija" i "Ocjenjivanje narudžbe" postoji veza `<<include>>` jer student ne može ocijeniti narudžbu ako nije odabrao i naručio meni. "Ocjenjivanje narudžbe" opisano je s tri funkcionalna zahtjeva koji definiraju ograničenja i uvjete vezane uz ocjenjivanje. Nadalje postoji veza `<<include>>` između "Ocjenjivanje narudžbe" i "Prikazivanje rezultata ocjenjivanja" iz razloga što se prikazivanje rezultata ocjenjivanja ne može izvesti ako narudžbe prethodno nisu ocjenjivane. Naposlijetku postoji veza `<<include>>` između "Unos podataka za prijavu zaposlenika" i "Unos stavki menija" jer vlasnik restorana ima pristup unosu podataka tek nakon što se prijavi u sustav.
## 2.2. Specifikacija slučaja korištenja - Unos stavki menija
### 2.2.1. Detaljna specifikacija - Unos stavki menija
### Opis slučaja korištenja – FZ-1: Unos prijave djeteta

| **Naziv**                             | **Opis**                                                                 |
|--------------------------------------|--------------------------------------------------------------------------|
| **Naziv**                             | Unos prijave djeteta                                                     |
| **Kratki opis**                       | Ravnateljica unosi prijavu djeteta s jedinstvenom šifrom, imenom, prezimenom i brojem bodova. |
| **Sudionici**                         | Ravnateljica                                                             |
| **Okidači**                           | Ravnateljica otvara formu za unos prijave                                |
| **Preduvjet**                         | Ravnateljica mora biti prijavljena u sustav                              |
| **Stanje sustava nakon uspješnog izvršenja** | Prijava je uspješno spremljena u bazu podataka                            |
| **Iznimke**                           | - Nedostaje neki od obaveznih podataka<br>- Negativan ili prevelik broj bodova<br>- Unesena šifra već postoji (duplikat) |
| **Stanje sustava nakon pojave iznimke** | Prijava nije pohranjena, sustav prikazuje poruku o grešci               |
| **Standardni proces**                | 1. Ravnateljica otvara formu za unos prijave<br>2. Sustav prikazuje formu<br>3. Ravnateljica unosi šifru, ime, prezime i bodove<br>4. Sustav validira podatke<br>5. Podaci se šalju repozitoriju<br>6. Repozitorij sprema podatke u bazu i šalje potvrdu<br>7. Sustav prikazuje poruku o uspješnom unosu |
| **Alternativni procesi**             | A<br> 1. Ako validacija ne prođe:<br> (1-4) Kao i standardni proces <br> (5') Sustav prikazuje poruku o grešci i unos se ne sprema |

### 2.2.2. Skice ekrana uključenih - Unos stavki menija
![SkicaUnos1](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/89823bca-98d4-4a4e-83b4-08fd9394f617)
![SkicaUnos](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/c2151f0e-07e6-4ab7-b4ae-45ecec17060b)

### 2.2.3. Dijagram slijeda - Unos stavki menija
![DSUnos](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/fe957f21-c8fc-4023-893c-f652d7d02be4)

Interakciju započinje vlasnik pristupajući formi za unos podataka. Nakon što sustav prikazuje formu za odabir datuma vlasnik odabire datum te se potom prikazuje forma za unos podataka o dnevnom meniju. Vlasnik unosi podatke o menijima te odabire gumb Unesi. Forma obavještava unositelj da su podatci uneseni i spremni za preuzimanje. Unositelj potom provjerava ispravnost preuzetih podataka. Ukoliko su podatci neispravni unositelj pomoću varijable IspravanUnos formi vraća bool vrijednost false. Forma potom prikazuje poruku o neispravnom unosu. Ukoliko je unos ispravan, unositelj stvara DnevniMeni gdje se nalaze svi uneseni podatci o dnevnom meniju. Unositelj potom unosi podatke u bazu dnevnih menija. Sustav  vraća vrijednost true za varijablu IspravanUnos što formi daje do znanja da su podatci ispravni i uneseni. Forma prikazuje poruku o uspješnosti unosa.

### 2.2.4. Dijagram aktivnosti - Unos stavki menija
![DAUnos](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/215d5286-f924-4797-9d23-e7e175108eb4)

Sudionici su vlasnik i sam sustav, RateYourPlate. Incijalnu interakciju započinje vlasnik otvarajući formu za odabir željenog datuma. Vlasnik odabire željeni datum nakon čega unosi podatke za dnevni meni. Sustav preuzima unesene podatke te slijedi aktivnost provjere ispravnosti podataka. Aktivnost započinje kad sustav dohvati prvi uneseni podatak te slijedi provjera ispravnosti unesenog podatka. Ukoliko je podatak neispravan unos se označava kao neispravan te se aktivnost završava. Ako je podatak ispravno unesen isti se označava kao ispravan. Provjerava se je li unesen podatak zadnji, ukoliko je cjelokupan unos se označava kao ispravan i aktivnost se završava. Ako postoje podatci koji nisu provjereni dohvaća se sljedeći podatak i proces provjere se ponavlja.

### 2.2.5. Dijagram klasa - Unos stavki menija
![DKUnos](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/c6375dbc-cf5f-42e5-87be-31c46e48db71)

Dijagram klasa prikazuje osam definiranih klasa podataka. Između klase Osoba i Vlasnik imamo generalizaciju jer je klasa Osoba poopćenje onoga što se u stvarnosti pojavljuje u više oblika. Između klase Vlasnik i formaUnosa, meni imamo usmjerene asocijacije jer klasa Vlasnik zna za klasu formaUnosa, meni i može pristupiti njenim vidljivim atributima i operacijama, dok obrnuto ne vrijedi. Klasa formaUnosa metodom btnUnesi dohvaća objekte klase unositelj pa između njih crtamo vezu osnovne agregacije. Instanca klase meni uvijek nastaje unutar postojeće instance klase unositelj pa tu prikazujemo vezu kompozicije. Klasu meni definirali smo kao `<<interface>>` jer postoje tri klase prviMeni, drugimeni i treciMeni koje specificiraju implementaciju te poslužiteljske klase meni. Svaki od tri menija sadrži metodu unosa podataka, a sam objekt zna koje podatke svrstati u konkretan tip.

## 2.3. Specifikacija slučaja korištenja - Prikaz rezultata ocjenjivanja narudžbi
### 2.3.1. Detaljna specifikacija - Prikaz rezultata ocjenjivanja narudžbi
Kratki opis | Zaposlenicima u restoranu omogućen je prikaz evaluacije dnevnih menija.<br/>
Sudionici | Vlasnik, zaposlenici<br/>
Okidači | Vlasnik ili zaposlenik pristupa prikazu evaluacije dnevnih menija<br/>
Stanje sustava nakon uspješnoj izvršenja | Prikazani su rezultati ocjenjivanja menija<br/>
Iznimke | Nema niti jednog ocjenjenog menija<br/>
Standardni proces | (1) Vlasnik ili zaposlenik pristupa prikazu evaluacije dnevnih menija <br/> (2) Sustav provjerava postoje li ocijenjeni meniji <br/>
(3) Sustav prikazuje rezultate ocjenjivanja menija <br/>
Alternativni procesi | (1-2) kao i standarsni proces <br/>
(3) Sustav javlja da niti jedan meni nije ocjenjen <br/>
### 2.3.2. Skice ekrana uključenih - Prikaz rezultata ocjenjivanja narudžbi
![SkicaRecenzija1](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/33b5fbc4-9630-49f1-8609-f5e97794f2d4)
![SkicaRecenzija2](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/4db24846-f0a0-400c-91e9-42b6ace4df49)

### 2.3.3. Dijagram slijeda - Prikaz rezultata ocjenjivanja narudžbi
![DSRecenzija](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/189d259d-cda6-452e-b5a2-dbb94bc5d625)

Interakciju započinje zaposlenik pristupom prikazu recenzija narudžbi. Sustav pokreće dohvaćanje podataka o recenzijama u repozitorij recenzija. Repozitorij zatim uspostavlja vezu s bazom podataka te dohvaća potrebne recenzije. Baza vraća podatke o recenzijama. Repozitorij potom provjerava postoje li vrijednosti u dohvaćenim podatcima. Ukoliko varijabla PostojanjeRecenzija vraća vrijednost false sustav prikazuje poruku o nepostojanju recenzija. Ako varijabla Postojanje recenzija sadrži vrijednost true sustav prikazuje dohvaćene recenzije zaposleniku.

### 2.3.4. Dijagram aktivnosti - Prikaz rezultata ocjenjivanja narudžbi
![DARecenzija](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/48461657-d1bd-4075-8ff7-3f22b4ddcad7)

Zaposlenik započinje interakciju sa sustavom RateYourPlate te je iz tog razloga početni čvor na njegovoj strani dijagrama. Odabire prikaz recenzija na što sustav dohvaća zatražene recenzije. Započinje aktivnost provjere postojanja recenzija. Ukoliko sustav ustanovi da ne postoje unesene vrijednosti prikazuje se poruka o nepostojanju recenzija. S druge strane, ako sustav pročita neke podatke prikazuju se postojeće recenzije.

### 2.3.5. Dijagram klasa - Prikaz rezultata ocjenjivanja narudžbi
![DKRecenzije](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/adc1c18d-3985-40a6-84c8-d749ecd361b4)

Dijagram prikazuje četiri klase podataka. Klasa podataka osoba sadrži podatke vezane uz vlasnika i zaposlenika. Veze između klasa osoba i vlasnik te osoba i zaposlenik su veze generalizacije jer klasa osoba poopćuje ono što se u stvarnosti pojavljuje više puta. Obe klase također sadrže istu metodu DohvatiRecenzije jer i zaposlenici i vlasnici mogu dohvaćati recenzije. Između recenzija i zaposlenika te vlasnika imamo veze usmjerne agregacije gdje zaposlenik i vlasnik koriste i znaju za klasu recenzije, ali obratno ne vrijedi.

## 2.4. Kompletan dijagram klasa
![CD0Svepng](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/98801ae8-4ba5-466c-b957-07dc924bcced)

U kompletnom dijagramu klasa imamo jedanaest klasa podataka. Apstraktna klasa osoba povezana je s klasama zaposlenik i vlasnik generalizacijom jer klasa osoba generalizira ono što se u stvarnosti pojavljuje u više oblika. Između klasa vlasnik i formaUnosa te vlasnik i `<<interface>>` meni postoje veze usmjerene asocijacije jer vlasnik zna za klase formaUnosa i meni te im može pristupiti, dok obrnuto ne vrijedi. Klasa formaUnosa metodom btnUnesi dohvaća objekt klase unositelj, pa između ovih dviju klasa crtamo vezu osnovne agregacije. Klasu meni definirali smo kao `<<interface>>` jer postoje tri klase prviMeni, drugimeni i treciMeni koje specificiraju implementaciju te poslužiteljske klase meni. Svaki od tri menija sadrži metodu unosa podataka, a sam objekt zna koje podatke svrstati u konkretan tip. Instanca klase meni uvijek nastaje unutar već postojeće instance klase unositelj pa ćemo tu vezu prikazati kao kompoziciju. Između klasa zaposlenik i recenzija te vlasnik i recenzija imamo veze usmjerene asocijacije gdje se pretpostavlja da klase zaposlenik i vlasnik koriste klasu recenzije, a obratno ne vrijedi.

## 2.5. Kompletan model podataka (ERA dijagram)
![ERsve](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/703d1cc5-a0a2-463a-88ca-63278a5031be)

U kompletnom modelu podataka imamo 6 entiteta od kojih je 5 jakih i samo jedan slabi entitet. Veza između entiteta vlasnik i forma unosa je jedan naprema više jer jedan vlasnik može stvoriti više ispunjenih formi unosa. Također između entiteta forma unosa i meni postoji veza jedan naprema više jer se jednom formom stvara više menija (točnije tri menija). Između entiteta meni i recenzije realizirana je veza jedan naprema više jer jedan meni može biti recenziran više puta. Zajednički podatci osoblja svrstani su u entitet osoblje koji je vezom jedan naprema više povezan s entitetom recenzije. To upućuje da jedna instanca osoblja može pristupiti većem broju recenzija. Također, osoblje je povezano s entitetima zaposlenik i vlasnik vezom jedan naprema više jer osoblje sadrži više instanci zaposlenika i vlasnika.