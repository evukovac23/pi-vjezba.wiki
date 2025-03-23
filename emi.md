# Specifikacija softverskih zahtjeva za LittleHorizons


Kolegij: Programsko inženjerstvo<br>
Akademska godina: 2024/2025<br>
Autor: Emanuel Vukovac<br>
Datum: 23.3.2025<br>


# 1. Uvod
## 1.1. Svrha
Svrha dokumenta je definiranje specifikacija zahtjeva za upravljanje softverskim rješenjem koje će omogućiti digitalizaciju i automatizaciju upravljanja podacima o djeci, zaposlenicima i aktivnostima u malom, privatnom dječjem vrtiću. Dokument je namjenjen programerima, dizajnerima, testerima te krajnjim korisnicima (ravnateljici i odgojiteljicama).

## 1.2. Opseg
Domena u kojoj se primjenjuje softversko rješenje bavi se problemom vođenja dječjih vrtića. U kontekstu rada malih i srednjih vrtića, evidencija se često vodi ručno ili u nepreglednim tablicama što otežava upravljanje podacima, smanjuje efikasnost i povećava mogućnost pogrešaka.
LittleHorizons je aplikacija namijenjena lokalnoj upotrebi unutar jedne ustanove. Rješenje je potpuno novo i razvija se s ciljem potpune digitalizacije procesa vezanih uz prijavu i upis djece, formiranje skupina, praćenje prisutnosti, vođenje dokumentacije, izradu računa i komunikaciju s roditeljima. Korištenje aplikacije predviđeno je isključivo od strane djelatnika vrtića - ravnateljice i odgojiteljica.
Sustav neće obuhvaćati online prijavu roditelja, elektroničko plaćanje računa, niti višekorisnički pristup putem oblaka. Također, ne planira se povezivanje sa sustavima Ministarstva obrazovanja.


## 1.3.	Definicije, akronimi i skraćenice
Softversko rješenje – Softver izrađen prema korisničkim zahtjevima
LittleHorizons – Naziv sofverskog rješenja


## 1.4. Reference
1.	IEEE 830-1998 Standard for Software Requirements Specifications
2.	INCOSE smjernice za pisanje zahtjeva


## 1.5. Struktura dokumenta
Poglavlje 2 opisuje domenu primjene, glavne funkcije aplikacije, karakteristike krajnjih korisnika, tehnička i zakonska ograničenja. U poglavlju 3 definirani su funkcionalni zahtjevi sa identifikatorima, obrazloženjem, kriterijima provjere te prioritetima implementacije. Poglavlje 4 sadrži nefunkcionalne zahtjeve vezane uz izgled, performanse, sigurnost i druge aspekte.
U poglavlju 5 prikazane su vizualne skice i prototip korisničkog sučelja budućeg izgleda i funkcionalnosti aplikacije.

# 2. OPĆENITI OPIS
## 2.1. Perspektiva proizvoda
Softversko rješenje LittleHorizons je samostalna desktop aplikacija koja će se koristiti u dječjem vrtiću za upravljanje podacima o djeci, zaposlenicima i aktivnostima. Aplikacija ne predstavlja dio većeg sustava niti zamjenjuje postojeći integrirani sustav, već se radi o potpuno novom rješenju koje zamjenjuje dosadašnje metode vođenja evidencije koje su se oslanjale na papirnatu dokumentaciju. Aplikacija neće biti integrirana s drugim sustavima, ali će morati biti u skladu s GDPR propisima zbog prikupljanja osobnih podataka. Softversko rješenje koristi lokalnu bazu podataka za pohranu informacija o djeci, roditeljima, zaposlenicima, grupama, prisutnosti i računima. Za pohranu podataka koristi se relacijska baza podataka (npr. SQLite), a operativni sustav na kojem će se aplikacija izvoditi je Windows 10 ili noviji. Nisu predviđena sučelja s vanjskim uređajima poput pisača, skenera ili POS sustava. Izvoz podataka (npr. računa) bit će omogućen kao generiranje PDF dokumenata putem softverskog sučelja.


## 2.2. Funkcije proizvoda
Funkcije koje softversko rješenje treba sadržavati su sljedeće:

* Upravljanje podacima o djeci 
* Upravljanje podacima o zaposlenicima
* Generiranje računa
* Planiranje aktivnosti za djecu
* Evidencija dolazaka djece
* Ograničenje pristupa samo ovlaštenim osobama.



## 2.3. Karakteristike korisnika
Ravnateljica ima najvišu razinu ovlasti u sustavu. Ima iskustva u vođenju vrtića, tehnički je pismena i svakodnevno koristi računalo u poslovanju. Koristit će većinu funkcionalnosti aplikacije na dnevnoj bazi.
Odgojiteljice imaju ograničen pristup sustavu, fokusiran na pedagoški i svakodnevni rad sa skupinama djece, posjeduju osnovne do srednje razine informatičke pismenosti i koristit će aplikaciju svakodnevno.



## 2.4. Ograničenja
Softversko rješenje koristi osobne i osjetljive podatke djece, roditelja i zaposlenika, što podrazumijeva obveznu usklađenost s Općom uredbom o zaštiti podataka (GDPR). Sustav mora osigurati da pristup podacima imaju isključivo ovlašteni korisnici putem mehanizama autentifikacije.
Aplikacija je zamišljena kao lokalna desktop aplikacija, što znači da ne koristi mrežnu infrastrukturu niti je predviđena za rad u oblaku. To ograničava mogućnost pristupa sustavu s udaljenih lokacija i nameće potrebu za lokalnim sigurnosnim kopijama podataka.
Aplikacija se koristi na lokalnim desktop računalima te zahtijeva osnovne hardverske resurse (minimalno 4 GB RAM-a i dvojezgreni procesor). 
Budući da aplikacija obrađuje informacije vezane uz zdravlje i posebne potrebe djece, sustav mora omogućiti sigurno pohranjivanje i pristup takvim informacijama, uz visoku razinu privatnosti i zaštite.

## 2.5. Pretpostavke i ovisnosti
Pretpostavlja se da su korisnici tehnički opremljeni za korištenje desktop aplikacije.
Pretpostavlja se da će korisnici imati pristup računalima koja ispunjavaju minimalne tehničke zahtjeve te osnovnu razinu informatičke pismenosti potrebnu za korištenje aplikacije. Moguća promjena operacijskog sustava tih računala (npr. Linux ili macOS), aplikaciju bi bilo potrebno dodatno prilagoditi, što može utjecati na funkcionalnost i zahtijevati izmjene u kodu.
Aplikacija nije povezana s vanjskim sustavima, no moguće buduće regulatorne promjene (npr. izmjene u GDPR-u ili zakonima o predškolskom odgoju) mogu zahtijevati izmjene u obradi podataka ili načinu evidencije.
Također se pretpostavlja da struktura skupina, kriteriji upisa i cjenici usluga ostaju nepromijenjeni tijekom prve verzije implementacije. Promjene u pravilnicima vrtića mogle bi zahtijevati prilagodbu logike aplikacije.


## 2.6. Ostalo
Nisu identificirani dodatni zahtjevi.

# 3. FUNKCIONALNI ZAHTJEVI


| Identifikator       | FZ-1 |
|-|-|
| Zahtjev             | Sustav će omogućiti unos prijava djece za upis s jedinstvenom šifrom, imenom i prezimenom djeteta te ostvarenim brojem bodova. |
| Obrazloženje        | Olakšava evidenciju te izbjegava potrebu za papirnatim dokumentima i Excel tablicama. |
| Način provjere      | Popis prijavljene djece treba biti vidljiv u sustavu. |
| Prioritet [1-5]     | 2 |
| Izvor/Porijeklo     | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-2 |
|-|-|
| Zahtjev | Sustav će omogućiti rangiranje prijave djece prema ostvarenim bodovima. |
| Obrazloženje | Rangiranje olakšava odlučivanje koje dijete će upisati vrtić ovisno o ograničenim kapacitetima. |
| Način provjere | Lista prijava prikazuje djecu sortiranu po broju bodova. |
| Prioritet [1-5] | 1 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-3 |
|-|-|
| Zahtjev | Sustav će omogućiti upis djece u skupine prema definiranim dobnim kategorijama i broju slobodnih mjesta. |
| Obrazloženje | Potrebno je rasporediti djecu u skupine ovisno o pravilima i kapacitetima. |
| Način provjere | Dijete se može upisati samo u skupinu odgovarajuće dobne grupe ovisno slobodnim mjestima. |
| Prioritet [1-5] | 1 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-4 |
|-|-|
| Zahtjev | Sustav će omogućiti prebacivanje djece ispod bodovnog praga na listu čekanja. |
| Obrazloženje | Potrebna je evidencija djece koja trenutno ne mogu upisati vrtić. |
| Način provjere | Djeca koja nisu upisana trebaju biti zapisana u listi čekanja. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-5 |
|-|-|
| Zahtjev | Sustav će omogućiti kreiranje i ažuriranje dječjih skupina uz definiranje maksimalnog broja djece u svakoj skupini. |
| Obrazloženje | S obzirom da se kapaciteti mogu mijenjati (radi proširenja, smanjenja ili promjene lokacije vrtića) skupine se trebaju ograničiti ovisno o trenutnim kapacitetima. |
| Način provjere | Nakon unosa ili izmjene skupina se prikazuje s definiranim kapacitetom. |
| Prioritet [1-5] | 3 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-6 |
|-|-|
| Zahtjev | Sustav će omogućiti pregled popisa upisane djece u skupinama uz filtriranje prema prezimenu, dobnoj skupini, broju bodova i status upisa. |
| Obrazloženje | Sustav treba omogućiti ravnateljici pronalazak informacija o djeci na temelju zadanih filtera. |
| Način provjere | Rezultati filtriranja odgovaraju unesenim kriterijima (npr. šifra, skupina, ime, prezime, broj bodova). |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-7 |
|-|-|
| Zahtjev | Sustav će omogućiti pregled, uređivanje i brisanje osnovnih podataka o zaposlenicima, uključujući dodjelu radnih uloga. |
| Obrazloženje | Ravnateljica mora imati mogućnost upravljanja podacima o zaposlenicima radi evidencije osoblja i raspodjele njihovih obveza unutar vrtića. |
| Način provjere | Nakon unosa ili izmjene podataka o zaposleniku, informacije su vidljive u sustavu, a promjene su pohranjene i prikazuju dodijeljenu ulogu. |
| Prioritet [1-5] | 3 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-8 |
|-|-|
| Zahtjev | Sustav će omogućiti kreiranje, uređivanje, pregled i brisanje rasporeda rada za svakog zaposlenika. |
| Obrazloženje | Sustav treba omogućiti planiranje, evidenciju i uređivanje smjena odgojiteljica. |
| Način provjere | U sustavu će se prikazati sve bitne informacije o rasporedu zaposlenika. |
| Prioritet [1-5] | 4 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-9 |
|-|-|
| Zahtjev | Sustav će omogućiti automatsko generiranje mjesečnih računa na temelju vrste skupine (jaslična, mlađa, srednja, starija), prisutnosti djeteta i statusa djeteta s teškoćama u razvoju. |
| Obrazloženje | Računi se moraju izdavati točno i bez potrebe za ručnom obradom za svako pojedino dijete. |
| Način provjere | Generirani računi prikazuju ispravne iznose i sve bitne podatke. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-10 |
|-|-|
| Zahtjev | Sustav će omogućiti automatsko smanjenje iznosa računa za 1 EUR po danu u slučaju da je dijete bilo odsutno tijekom redovitih dana boravka (osim praznika). |
| Obrazloženje | Važno je izdati račun s točnim iznosom ovisno o odsutnosti djeteta. |
| Način provjere | Umanjenje po danu se uračunava u iznos računa u skladu s evidencijom dolazaka. |
| Prioritet [1-5] | 3 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-11 |
|-|-|
| Zahtjev | Sustav će omogućiti odgojiteljicama unos i pregled bilješki o razvoju svakog djeteta u skupini. |
| Obrazloženje | Dokumentiranje napretka djeteta važno je za vraćanje povratnih informacija roditeljima. |
| Način provjere | Unos bilješke za neko dijete pravilno se prikazuje u sustavu. |
| Prioritet [1-5] | 4 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-12 |
|-|-|
| Zahtjev | Sustav će omogućiti odgojiteljicama unos mjesečnog plana aktivnosti za skupinu uključujući aktivnosti poput učenja boja, izrade kostima, pečenja kolača i odlazaka u knjižnicu te označavanje stavki kao realiziranih. |
| Obrazloženje | Planiranje i praćenje aktivnosti osigurava bolju organizaciju rada. |
| Način provjere | Aktivnosti su vidljive unutar plana i moguće ih je označiti kao realizirane. |
| Prioritet [1-5] | 4 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-13 |
|-|-|
| Zahtjev | Sustav će omogućiti dnevnu evidenciju dolazaka djece po skupinama. |
| Obrazloženje | Važno je evidentirati dolaske djece kako bi se generirao točan iznos računa. |
| Način provjere | Dolasci se unose za svaki dan i prikazuju za svako dijete. |
| Prioritet [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-14 |
|-|-|
| Zahtjev | Sustav će omogućiti ograničenje pristupa podacima samo ovlaštenim osobama. |
| Obrazloženje | Zbog zaštite osobnih podataka, sustav mora ograničiti pristup osjetljivim informacijama. |
| Način provjere | Neovlašteni korisnici nemaju pristup određenim funkcijama. |
| Prioritet [1-5] | 1 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |


| Identifikator | FZ-15 |
|-|-|
| Zahtjev | Sustav će omogućiti odgojiteljicama slanje obavijesti roditeljima putem e-maila o aktivnostima u skupini, uključujući planirane aktivnosti (npr. izleti, roditeljski sastanci) i promjene u rasporedu.|
| Obrazloženje | Potrebno je omogućiti odgojiteljicama efikasno komuniciranje s roditeljima.|
| Način provjere | Provjeriti da li se obavijesti mogu slati i primati putem e-maila.|
| Prioritet [1-5] | 3 |
| Izvor/Porijeklo | Korisnički zahtjevi za Softver za dječji vrtić |



## 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera bit će realizirani zahtjevi najvišeg i visokog prioriteta (prioritet 1 i 2). To uključuje:
* FZ-1 – Sustav će omogućiti unos prijava djece za upis s jedinstvenom šifrom, imenom i prezimenom djeteta te ostvarenim brojem bodova.
* FZ-2 – Sustav će omogućiti rangiranje prijave djece prema ostvarenim bodovima.
* FZ-3 – Sustav će omogućiti upis djece u skupine prema definiranim dobnim kategorijama i broju slobodnih mjesta.
* FZ-4 – Sustav će omogućiti prebacivanje djece ispod bodovnog praga na listu čekanja.
* FZ-6 – Sustav će omogućiti pregled popisa upisane djece u skupinama uz filtriranje prema prezimenu, dobnoj skupini, broju bodova i status upisa.
* FZ-9 – Sustav će omogućiti automatsko generiranje mjesečnih računa na temelju vrste skupine, prisutnosti djeteta i statusa djeteta s teškoćama u razvoju.
* FZ-13 – Sustav će omogućiti dnevnu evidenciju dolazaka djece po skupinama.
* FZ-14 – Sustav će omogućiti ograničenje pristupa podacima samo ovlaštenim osobama.


***


U budućim verzijama planirana je realizacija preostalih zahtjeva:
* FZ-5 – Sustav će omogućiti kreiranje i ažuriranje dječjih skupina uz definiranje maksimalnog broja djece u svakoj skupini.
* FZ-7 – Sustav će omogućiti pregled, uređivanje i brisanje osnovnih podataka o zaposlenicima, uključujući dodjelu radnih uloga.
* FZ-8 – Sustav će omogućiti kreiranje, uređivanje, pregled i brisanje rasporeda rada za svakog zaposlenika.
* FZ-10 – Sustav će omogućiti automatsko smanjenje iznosa računa za 1 EUR po danu u slučaju da je dijete bilo odsutno tijekom redovitih dana boravka (osim praznika).
* FZ-11 – Sustav će omogućiti odgojiteljicama unos i pregled bilješki o razvoju svakog djeteta u skupini.
* FZ-12 – Sustav će omogućiti odgojiteljicama unos mjesečnog plana aktivnosti za skupinu uključujući aktivnosti poput učenja boja, izrade kostima, pečenja kolača i odlazaka u knjižnicu te označavanje stavki kao realiziranih.
* FZ-15 – Sustav će omogućiti odgojiteljicama slanje obavijesti roditeljima putem e-maila o aktivnostima u skupini, uključujući planirane aktivnosti (npr. izleti, roditeljski sastanci) i promjene u rasporedu.

***


# 4. NEFUNKCIONALNI ZAHTJEVI
## 4.1. Izgled softvera
* NFZ-1 – Sustav će koristiti grafičko sučelje s intuitivnim navigacijskim elementima i opisima funkcija jednostavnim jezikom.

* NFZ-2 – Sustav će koristiti topao, jednostavan i pregledan vizualni stil s naglaskom na pastelne boje, čitljive fontove i konzistentne elemente sučelja.


## 4.2. Upotrebljivost softvera
* NFZ-3 – Sustav će omogućiti jednostavno korištenje s minimalnom krivuljom učenja, tako da korisnik može samostalno koristiti aplikaciju bez potrebe za dodatnom edukacijom.

* NFZ-4 – Sustav će biti lokaliziran na hrvatski jezik i koristiti pojmove prilagođene kontekstu dječjeg vrtića.

* NFZ-5 – Sustav će omogućiti unos podataka i navigaciju kroz aplikaciju s najviše 3 klika za pristup bilo kojoj funkcionalnosti.


## 4.3. Performanse softvera
* NFZ-6 – Sustav će izvršavati standardne operacije (unos, dohvat, filtriranje, generiranje računa) s prosječnim vremenom odziva u rasponu od 1 do 3 sekunde u 95% slučajeva.

* NFZ-7 – Sustav će pohraniti do 200 zapisa djece i zaposlenika uz odziv sustava manji od 3 sekunde za standardne operacije (unos, dohvat, filtriranje)..

* NFZ-8 – Sustav će osigurati točnost obračuna podataka bez gubitka informacija prilikom više uzastopnih izmjena.


## 4.4. Izvođenje softvera i okruženje

* NFZ-9 – Sustav će raditi na lokalnim računalima s operativnim sustavom Windows 10 ili novijim.

* NFZ-10 – Sustav neće zahtijevati mrežnu povezanost niti rad s drugim informacijskim sustavima.

* NFZ-11 – Sustav će funkcionirati u standardnim uredskim uvjetima bez posebnih zahtjeva za hardverom.


## 4.5. Sigurnost i privatnost
* NFZ-12 – Sustav će omogućiti pristup samo ovlaštenim korisnicima putem korisničkog imena i lozinke.

* NFZ-13 – Sustav će poštivati sve odredbe Opće uredbe o zaštiti podataka (GDPR) pri pohrani i obradi osobnih podataka.

* NFZ-14 – Sustav će čuvati sve podatke lokalno, bez slanja ili sinkronizacije s vanjskim servisima.


## 4.6. Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.


***


# 5. SKICE ZASLONA



![Snimka zaslona 2025-03-23 223930](https://github.com/user-attachments/assets/ba09aa5b-127a-456d-a1dd-f7fbc7053a76)
![Snimka zaslona 2025-03-23 224518](https://github.com/user-attachments/assets/8124d3db-bdba-4c20-aebf-0faf861bb2fe)
![Snimka zaslona 2025-03-23 223942](https://github.com/user-attachments/assets/8054e2d8-bc84-4eef-bfa2-a9ecbf0dce9b)




