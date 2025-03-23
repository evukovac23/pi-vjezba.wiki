<h1 align="center">Specifikacija softverskih zahtjeva za RateYourPlate </h1>
<h2 align="center"> Sustav za praćenje narudžbi u studentskom restoranu <h2>

<p align="right">
Kolegij: Programsko inženjerstvo <br>
Akademska godina: 2023/2024 <br>
Autor: Paula Pažin <br>
Datum: 20/3/2024 <br>
</p>

# 1. Uvod 
## 1.1. Svrha
Svrha SRS dokumenta je specificirati i opisati zahtjeve za praćenje narudžbi u studentskom restoranu. Dokument je rađen prema korisničkim zahtjevima vlasnika restorana. Dokument je namijenjen pretežno programerima i dizajnerima koji osmišljavaju i razvijaju softver, testerima koji provjeravaju funkcije i samo softversko rješenje, te također naručiteljima softvera.

## 1.2. Opseg
Softversko rješenje rješava problem dugih redova u studentskom restoranu te smanjuje vrijeme potrebno za čekanje narudžbe. Trenutno se upotrebljava sistem praćenja kod kojeg se prilikom plaćanja na račun ispisuje broj narudžbe koji prilikom posluživanja djelatnik naglas pročita kako bi student znao da može doći po svoju narudžbu. Novo rješenje je potpuno novo i nije nadogradnja. Kod postojećeg sustava nije moguće sa sigurnošću odrediti točke kašnjenja koje stvaraju redove čekanja. Svaki dan student može odabrati jedan od tri dostupna menija. Svaki meni sastoji se od sljedećih stavki:

|Stavke menija|
|-------------|
|Juha|
|Glavno jelo|
|Prilog|
|Desert|

Nakon odabira menija student odabire opciju za naručivanje. Svaka narudžba vezana je uz broj studentske iskaznice. Studenti se prijavljuju u sustav koristeći broj studentske iskaznice i unaprijed zadanu lozinku te se podatci potom provjeravaju u ISSP-u. Zaposlenici se također prijavljuju pomoću zadanog korisničkom imena te lozinke koje su unaprijed zadane također putem ISSP-a.  Tijekom obrade narudžbe student putem aplikacije prati status narudžbe. Mogući statusi su sljedeći: 

|Status|
|-------------|
|Narudžba zadana|
U obradi|
|Jelo pripremljeno|
|Posluženo|

Nakon što je status narudžbe označen kao „Posluženo“ student može ocijeniti jelo samo jednom. Nakon ocjenjivanja studentu se dodjeljuju poklon bodovi kojima može uzimati kupone koji se koriste za plaćanje narudžbi. Djelatnicima se prikazuje izvještaj o brzini pripreme hrane te se također vide omiljena jela studenata u određenom periodu. 

## 1.3. Definicije, akronimi, skraćenice
Softversko rješenje – Novi softver izrađen prema korisničkim zahtjevima, te zamjena za prijašnji sustav povezivanja studenata i narudžbe pomoću računa.
RYP – RateYourPlate aplikacija

## 1.4. Reference

1. ISSP srce https://issp.srce.hr/ 
2. "IEEE Guide for Software Requirements Specifications," in IEEE Std 830-1984 , vol., no., pp.1-26, 10 Feb. 1984, doi: 10.1109/IEEESTD.1984.119205. keywords: {Software engineering;System analysis and design;software;requirements;specifications},


## 1.5. Struktura dokumenta
U poglavlju 2. definiran je kontekst i odnos RYP s drugim softverima, kao i s vanjskim sustavima. Također su specificirane funkcije proizvoda, identificirane grupe/uloge korisnike budućeg softverskog rješenja, te naznačena moguća ograničenja i pretpostavke softverskog rješenja.
U poglavlju 3. definirani su funkcionalni zahtjevi za softversko rješenje, tako da razvojni tim ima dovoljno informacija kako bi počeli sa stvaranjem softvera. 
U poglavlju 4. opisani su nefunkcionalni zahtjevi kao što je izgled, upotrebljivost, performanse i izvođenje softvera, te njegovo okruženje, sigurnost i privatnost.
U poglavlju 5. skicirana su sučelja koja će krajnji korisnici koristiti i predočeno što aplikacija treba raditi.

# 2. Općeniti opis
## 2.1. Perspektiva proizvoda
RYP je neovisno i u potpunosti samostalno softversko rješenje koje je zamjena za trenutni sistem praćenja narudžbi pomoću broja na računu. Softversko rješenje ima odnos sa sustavom za upravljanje bazom podataka budući da će se softver koristiti najviše za pamćenje recenzija hrane, poklon bodova te odabiranje već postojećih menija. Sustav ima odnos sa ISSP-om kako bi se na ispravan način provjerila studentska prava te osobi podatci. Za RYP nije planirano izravno korištenje hardvera ili komunikacijske tehnologije.

## 2.2. Funkcije proizvoda
Glavne funkcije softverskog rješenja: 
* Odabir jednog od tri menija
* Praćenje statusa narudžbe
* Ocjenjivanje poslužene narudžbe samo jednom u 24 sata
* Ocjenjivanje okusa, količine hrane
* Skupljanje poklon bodova
* Izvještavanje o brzine pripreme
* Praćenje najpopularnijih jela za određen period

## 2.3. Karakteristike korisnika
Softversko rješenje je namijenjeno studentima koji naručuju hranu te radnicima koji pripremaju hranu. Vlasnici će imati pristup rezultatima ocjenjivanja jela kao i izvještajima o brzini pripreme. Vlasnici će također moći mijenjati dnevne menije restorana. Studenti su tehnološki pismeni i znati će koristiti aplikaciju, a radnici će imati uvid u rezultate recenzija poslužene hrane što ne iziskuje tehnološku pismenost. Studenti su do sada čekali da djelatnik prozove njihov broj dok sad čekaju da se u aplikaciji prikaže status „Jelo pripremljeno“. Radnici prilikom završetka pripreme u aplikaciji pod narudžbom mijenjaju status. Zaposlenici neće moći koristiti aplikaciju za odabir već će postojeće studentske odabire označavati sa sukladnim statusom pripreme narudžbe. Učestalost korištenja softvera bit će velika budući da će sve skupine korisnika koristiti aplikaciju svakodnevno. Vlasnicima će biti dodijeljena najveća razina dozvola, te će imati pristup svim funkcija softvera koje će koristiti osim privatnim podatcima studenata.

## 2.4. Ograničenja
Softversko rješenje RYP podrazumijeva rad s privatnim podacima studenata stoga je potrebno osigurati da sustav koristi podatke samo za povezivanje sa sukladnom narudžbom te da isti nisu vidljivi ostalim korisnicima. Podatci se provjeravaju u suradnji sa Informacijskim sustavom studentskih prava. Sustav nema hardverskih ograničenja.

## 2.5. Pretpostavke i ovisnosti
Cijene stavki s menija su unaprijed definirane, ali su također podložne promjenama kao što je inflacija. Također treba uzeti u obzir da su studentski podatci zaštićeni u skladu s Informacijskim sustavom studentskih prava. 

## 2.6. Ostalo
Nisu identificirani dodatni funkcionalni zahtjevi.

# 3. Funkcionalni zahtjevi


| Identifikator | FZ-1 |
|-|-|
| Zahtjev | Sustav će omogućiti ručni unos broja studentske iskaznice. |
| Obrazloženje | Sustav će omogućiti prijavu zaposlenika u sustav upisivanjem korisničkog imena i unaprijed zadane lozinke. |
| Način provjere|Upis ispravnih korisničkih podataka treba rezultirati uspješnom autentifikacijom. U slučaju neispravnih korisničkih podataka autentifikacija treba biti neuspješna i neće biti moguć rad u sustavu. |
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-2 |
|-|-|
| Zahtjev | Sustav će omogućiti ručni unos podataka zaposlenika. |
| Obrazloženje | Sustav će omogućiti prijavu zaposlenika u sustav upisivanjem korisničkog imena i unaprijed zadane lozinke. |
| Način provjere| Upis ispravnih korisničkih podataka treba rezultirati uspješnom autentifikacijom. U slučaju neispravnih korisničkih podataka autentifikacija treba biti neuspješna i neće biti moguć rad u sustavu. |
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-3 |
|-|-|
| Zahtjev | Sustav će omogućiti unos stavki menija samo vlasnicima restorana. |
| Obrazloženje | Potrebno je omogućiti vlasnicima restorana da izmjenjuju dnevne menije. |
| Način provjere | Stavke menija koje su unesene u sustav trebaju biti pohranjene i vidljive studentima. |
| Prioriteti [1-5] | 1 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-4 |
|-|-|
| Zahtjev | Sustav će omogućiti odabiranje jednog menija prilikom jedne narudžbe. |
| Obrazloženje | Sustav će omogućiti studentima da prilikom jedne narudžbe odaberu jedan ponuđen meni. |
| Način provjere | Svako naručivanje menija mora biti vidljivo u sustavu narudžbi djelatnicima. |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-5 |
|-|-|
| Zahtjev | Sustav će omogućiti ocjenjivanje narudžbe uz uvjet da je status narudžbe označen statusom „Posluženo“. |
| Obrazloženje | Studenti će moći ocijeniti jelo nakon posluživanja kako ne bi došlo do ocjenjivanja jela koja nisu poslužena.  |
| Način provjere | Prilikom obrade narudžbe student treba vidjeti trenutni status, a tek prilikom statusa „Posluženo“ treba vidjeti mogućnost ocjenjivanja. |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-6 |
|-|-|
| Zahtjev | Sustav će omogućiti ocjenjivanje narudžbe uz uvjet da je prošlo 24 sata od posljednjeg ocjenjivanja. |
| Obrazloženje | Studenti će moći ocijeniti jelo jednom u 24 sata. |
| Način provjere | Nakon što je student jednom ocijenio narudžbu forma za ocjenjivanje neće biti dostupna sljedećih 24 sata. |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-7 |
|-|-|
| Zahtjev | Sustav će omogućiti ocjenjivanje poslužene narudžbe s dvije ocjene i komentarom uz uvjet da narudžba nije prethodno ocjenjena. |
| Obrazloženje | Potrebno je omogućiti ocjenjivanje narudžbe prema okusu i prema količini koje student može odabrati samo jednom te neobavezno polje za unos komentara koje se može ispuniti samo jednom. |
| Način provjere | Studentu trebaju biti prikazane dvije skale bodova od 1 do 5 za odgovarajuće kategorije koje se nakon odabiranja više ne mogu izmijeniti.  |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-8 |
|-|-|
| Zahtjev | Sustav će  omogućiti prikazivanje rezultata ocjenjivanja zaposlenicima restorana. |
| Obrazloženje | Djelatnici restorana imat će uvid u rezultate ocjenjivanja narudžbi. |
| Način provjere | Nakon što je student podnesao obrazac ocjenjivanja djelatnik vidi rezultat ocjenjivanja. |
| Prioriteti [1-5] | 2 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-9 |
|-|-|
| Zahtjev | Sustav će  omogućiti izradu izvještaja popisa jela koje su studenti ocijenili. |
| Obrazloženje | Zaposlenici će imati uvid u ocjenjena jela kako bi se moglo poraditi na njihovoj kvaliteti. |
| Način provjere | Izvještaj bi trebao prikazati popis jela sa prosječnom ocjenom studenata. |
| Prioriteti [1-5] | 3 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-10 |
|-|-|
| Zahtjev | Sustav će omogućiti izradu izvještaja prosjeka brzine pripreme jela. |
| Obrazloženje | Zaposlenici će imati uvid u brzinu pripreme jela kako bi se lakše utvrdilo koje stavke stvaraju gužvu. |
| Način provjere | Izvještaj bi trebao prikazati prosječno vrijeme pripreme jela od prihvata narudžbe do posluživanja narudžbe. |
| Prioriteti [1-5] | 3 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-11 |
|-|-|
| Zahtjev | Sustav će omogućiti pohranjivanje poklon bodova. |
| Obrazloženje | Studentu će se dodijeliti 5 poklon bodova za svaku ocijenjenu narudžbu što će se evidentirati u raspoloživi saldo. |
| Način provjere | Nakon predaje popunjene forme za ocjenjivanje studentu će se evidentirati 5 poklon bodova. |
| Prioriteti [1-5] | 3 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-12 |
|-|-|
| Zahtjev | SSustav će omogućiti zamjenu 50 poklon bodova za jedan kupon. |
| Obrazloženje | SStudentu će omogućiti zamjenu bodova za kupon kojim će student ostvariti sljedeći obrok besplatno. |
| Način provjere | Kad student skupi 50 poklon bodova moći će izabrati opciju kupona za narudžbu. |
| Prioriteti [1-5] | 3 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-13 |
|-|-|
| Zahtjev | Sustav će omogućiti zamjenu jednog kupona za jedan meni. |
| Obrazloženje | Student će pomoću kupona ostvariti pravo na jedan besplatan meni. |
| Način provjere | Kad student preuzme kupon sljedeća narudžba mu se ne obračunava. |
| Prioriteti [1-5] | 4 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

| Identifikator | FZ-14 |
|-|-|
| Zahtjev | Sustav će omogućiti ažuriranje raspoloživog salda poklon bodova. |
| Obrazloženje | Sustav će skinuti 50 poklon bodova sa raspoloživog salda prilikom preuzimanja kupona. |
| Način provjere | Prilikom preuzimanja kupona student treba imati 50 bodova manje u raspoloživom saldu. |
| Prioriteti [1-5] | 4 |
| Izvor/Porijeklo | Korisnički zahtjevi, vlasnici restorana |

## 3.1. Dinamika realizacije zahtjeva
U inicijalnoj verziji softvera biti će realizirani samo zahtjevi najvišeg prioriteta. To uključuje:
* FZ-1 – Sustav će omogućiti ručni unos broja studentske iskaznice.
* FZ-2 – Sustav će omogućiti ručni unos podataka zaposlenika.
* FZ-3 – Sustav će omogućiti unos stavki menija samo vlasnicima restorana.
* FZ-4 – Sustav će omogućiti odabiranje jednog menija prilikom jedne narudžbe.
* FZ-5 – Sustav će omogućiti ocjenjivanje narudžbe uz uvjet da je status narudžbe označen statusom „Posluženo“.
* FZ-6 – Sustav će omogućiti ocjenjivanje narudžbe uz uvjet da je prošlo 24 sata od posljednjeg ocjenjivanja.
* FZ-7 – Sustav će omogućiti ocjenjivanje poslužene narudžbe s dvije ocjene i komentarom uz uvjet da narudžba nije prethodno ocjenjena.
* FZ-8 – Sustav će  omogućiti prikazivanje rezultata ocjenjivanja zaposlenicima restorana.

***
U budućim verzijama planirana je realizacija zahtjeva: 
* FZ-9 – Sustav će  omogućiti izradu izvještaja popisa jela koje su studenti ocijenili.
* FZ-10 – Sustav će omogućiti izradu izvještaja prosjeka brzine pripreme jela.
* FZ-11 – Sustav će omogućiti pohranjivanje poklon bodova.
* FZ-12 – Sustav će omogućiti zamjenu 50 poklon bodova za jedan kupon.
* FZ-13 – Sustav će omogućiti zamjenu jednog kupona za jedan meni.
* FZ-14 – Sustav će omogućiti ažuriranje raspoloživog salda poklon bodova.

# 4. Nefunkcionalni zahtjevi 
## 4.1. Izgled softvera
* NFZ-1 – Sustav će pratiti paletu ljubičastih, rozih i plavih boja.
* NFZ-2 – Sustav će koristiti moderan i korporativan stil grafičkog sučelja.
* NFZ-3 – Sustav će koristiti ikone elemenata jela, zaposlenika, studenata i računa.

## 4.2. Upotrebljivost softvera
* NFZ-3 – Sustav će omogućiti AutoFill prilikom unosa podataka koji se ponavljaju.
* NFZ-4 – Sustav će upozoriti korisnika prilikom unosa pogrešnog tipa podatka.
* NFZ-5 – Sustav će prekinuti dodjelu poklon bodova kad korisnik preda praznu formu za ocjenjivanje.

## 4.3. Performanse softvera
* NFZ-5 – Sustav će cijene menija izračunati s preciznošću od 2 decimalna mjesta.
* NFZ-6 – Sustav će biti dostupan svaki dan u godini.
* NFZ-7 – Sustav će omogućiti promjenu kapaciteta pohrane.

## 4.4. Izvođenje softvera i okruženje
* NFZ-8 – Sustav će se izvoditi na računalima s Windows 10, Windows 7, Mac ili Linux operacijskim sustavom i mobilnim telefonima. 
* NFZ-9 – Sustav će pristupati studentskim podatcima pomoću ISSP sustava radi provjere studentskih prava.

## 4.5. Sigurnost i privantost
* NFZ-9 – Sustav će omogućiti zaštitu podataka koji se unose prilikom prijave korisnika.
* NFZ-10 – Sustav će provjeravati studentske podatke pomoću Informacijskog sustava studentskih prava.
* NFZ-11 – Izračun cijene jednog menija bit će u skladu s poreznim zakonima.

## 4.6. Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

# 5. Skice zaslona

![Untitled Project](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/e461a1bc-3aad-449f-9ec5-c15e749447c4)

![studenti](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/dc7f9192-1a65-4eb6-bad8-0e589f74434a)

![Radnik](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/29ceb80c-230b-4367-95f6-28f3fa211ca2)

![Izbor menija](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/58a2b146-b69d-4beb-9731-33fe67faa24f)

![Status](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/5fcc66b2-12c8-4a5f-8f68-2f1049aca4dc)

![Ocjenjivanje](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/c00393de-45ce-4752-af3d-30483b8f2736)

![Izvjestaji](https://github.com/foivz/pi2024-zadace-ppazin/assets/162181687/a6bc9fbf-6a49-4645-876b-75682f1e96fe)
