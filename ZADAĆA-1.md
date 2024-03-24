



# Specifikacija softverskih zahtjeva za Softver za upravljanje recikliranjem i kapacitetima u gradu 










**Kolegij**: Programsko inženjerstvo
**Akademska godina**: 2023. / 2024.
**Autor**: Lucija Luk
**Datum**: 19.3.2024.





# 1. Uvod 
### 1.1.Svrha 
Priloženi dokument predstavlja specifikaciju zahtjeva za softver namijenjen upravljanju recikliranjem i kapacitetima u gradu. Ovaj dokument ima svrhu definiranja zahtjeva i specifikacija za softversko rješenje koje će riješiti identificirane probleme i poboljšati procese upravljanja otpadom i recikliranjem materijala u gradovima, posebno u Gradu Varaždinu. Ciljana skupina koja treba čitati i razumjeti ove specifikacije uključuje dizajnere koji će oblikovati korisničko sučelje, programere koji će implementirati i testirati aplikaciju te menadžere koji će koordinirati razvoj i implementaciju softvera. Ciljana skupina za koju je namijenjen ovaj softver uključuje dionike poput vlasnika reciklažnih dvorišta, radnika na istima te gradske službenike zadužene za okoliš i održivost.
Struktura ovog dokumenta je napravljena na temelju predloška definiranog u dokumentu IEEE 830-1998 Recommended Practice for Software Requirements Specifications.1

### 1.2.Opseg
Tokom rada centra za recikliranje, zaposlenici koriste sustav koji evidentira dostupnost materijala za recikliranje, njihovu rezervaciju te prate recikliranje materijala. Taj sustav radi svoj posao prilično zadovoljavajuće, iako ima podosta nedostataka. Trenutni nedostatci tog sustava je neefikasnost pri skladištenju materijala te netransparentnost tijekom procesa recikliranja. Također, nedostatak sustava za generiranje izvještaja o recikliranju otežava praćenje učinkovitosti i donošenje informiranih odluka. Ostali nedostaci uključuju nemogućnost pregleda trenutno dostupnih recikliranih materijala, nedostatak evidencije o rezervacijama, nedostatak sustava za praćenje recikliranih materijala i generiranje izvještaja o recikliranju te nedostatak centraliziranog sustava koji dovodi do poteškoća u praćenju trendova u recikliranju i statističkih podataka.

S obzirom na izazove prikazane u dokumentu, kao i na zahtjeve vlasnika reciklažnih centara, predlaže se softversko rješenje pod nazivom EnviroTrack. Ovaj softver bi riješio svaki problem koji je spomenut u dokumentu, uz dodatne nadogradnje. EnviroTrack će omogućiti lakše praćenje učinkovitosti i donošenje informiranih odluka, a radnicima će pružiti jednostavan pristup informacijama o recikliranim materijalima. Također će radi poboljšane učinkovitosti i upravljanja kapacitetom, prikazivati statističke informacije o kupljenim materijalima te stanju na skladištu. Prema zahtjevu vlasnika, implementirat će se mogućnost evidentiranja stanja u skladištu, sukladno informacijama iz Tablice 1. 

[![image](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/08d8f858-0b2c-43e6-975c-398a9b3f02a3)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/08d8f858-0b2c-43e6-975c-398a9b3f02a3)
Tablica 1. Kritična stanja zaliha u odnosu na kapacitet skladišta

Sustav će nadzirati pad/rast količine materijala, i u slučaju da količina materijala padne ispod navedenog postotka kapaciteta, sustav će to smatrati kritičnim stanjem zaliha te će tu informaciju proslijediti korisniku u obliku obavijesti. Na taj način, sustav omogućuje optimalno iskorištavanje kapaciteta skladišta, osiguravajući istovremeno operativno stanje skladišta i njegovu funkcionalnost. Također, sustav će osigurati generiranje izvještaja koji će korisnicima omogućiti jasno praćenje cijena recikliranih materijala, olakšavajući time praćenje procesa recikliranja. Nadalje, sustav će omogućiti i prikazivanje te ažuriranje cijena recikliranih materijala, kao što je prikazano u Tablici 2 koja se nalazi u privitku.

Na ovaj način, sustav će ubrzati i olakšati praćenje recikliranja i evidenciju skladišta. Pružit će vlasnicima reciklažnih dvorišta povratne informacije i olakšati organizaciju istih, dok će zaposlenicima omogućiti brži i lakši način rada.

[![image](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/93d6f2a8-23a0-4c12-b9aa-c980bc9b6c67)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/93d6f2a8-23a0-4c12-b9aa-c980bc9b6c67)
Tablica 2. Cijena reciklabilnih materijala

### 1.3.Definicije, akronimi i skraćenice
* Materijal - U kontekstu recikliranja, materijalima se smatraju specifične tvari koje su sposobne proći kroz proces recikliranja radi ponovne upotrebe ili pretvorbe u nove proizvode, pod njih se uključuju, ali nisu ograničeni na, papir, plastiku, staklo i metal.
* Kritično stanje - postotak kapaciteta skladišta.
* Kapacitet skladišta - koristi se u kontekstu upravljanja zalihama i logistike te se odnosi na maksimalnu količinu materijala ili proizvoda koja može biti smještena u određenom skladišnom prostoru ili objektu.
* EnviroTrack - Skraćenica od "environment" (okoliš) i "track" (praćenje), sugerira praćenje okolišnih aspekata.

### 1.4.Reference
1.	“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
2.	Dokument opisa problemske Domene
3.	Hrvatska encyclopedia, 2024, [Online]. Available: https://enciklopedija.hr/

### 1.5.Struktura dokumenta 
U 2. poglavlju ćemo summarizirati osnovne funkcionalnosti i usluge koje EnviroTrack pruža, kao i njegova ograničenja koja će utjecati na budući razvoj. Također ćemo analizirati kontekst suradnje s korisnicima, kao i interakciju s drugim sustavima, softverskim alatima, hardverom i komunikacijskim tehnologijama.

U 3. poglavlju ćemo detaljno definirati funkcionalne zahtjeve za EnviroTrack, pružajući dovoljno informacija dizajnerima, programerima i testerima kako bi započeli proces osmišljavanja i implementacije rješenja, te kako bi razvili odgovarajuće testne slučajeve.

U 4. poglavlju ćemo opisati nefunkcionalne zahtjeve za EnviroTrack koje će dizajneri i programeri morati uzeti u obzir prilikom programiranja i dizajniranja sustava.

U 5. poglavlju ćemo prikazati korisničko sučelje EnviroTrack-a kroz grafičke skice, kako bismo vizualno prikazali način interakcije korisnika s aplikacijom.

# 2. OPĆENITI OPIS
### 2.1.Perspektiva proizvoda
EnviroTrack je samostalni softver koji je koncipiran kao zamjena za postojeći sustav za upravljanje recikliranjem i kapacitetima u gradu. Ovo rješenje bit će dostupno u obliku aplikacije koja će se instalirati na računalima zaposlenika i drugim elektroničkim uređajima. Ne predviđaju se interakcije s drugim sustavima koji nisu dio EnviroTrack-a, te nema izravne povezanosti s drugim sustavima. EnviroTrack ne zahtijeva korištenje dodatnih komunikacijskih ili hardverskih tehnologija, niti zahtijeva specifične operativne sustave.

### 2.2.Funkcije proizvoda 
Korisnici EnviroTrack od softvera očekuju sljedeće mogućnosti: 
* Mogućnost boljeg praćenja dostupnih materijala. 
* Rezerviranje dostupnih materijala.
* Praćenje recikliranja. 
* Mogućnost jednostavnog pristupa informacijama o  recikliranim materijalima, kupljenim materijalima i stanju skladišta. 
* Evidentiranje stanja u skladištu.
* Provjera kritičnog stanja. 
* Generiranje izvještaja.

### 2.3.Karakteristike korisnika
Glavni korisnici koji će koristiti EnviroTrack uključuju vlasnike reciklažnih dvorišta, osoblje koje radi na tim lokacijama te gradske službenike koji su odgovorni za područje okoliša i održivosti. S obzirom na potrebu istih informacija među radnicima i vlasnicima, planira se implementacija korisničke uloge nazvane "zaposlenik". U cilju olakšanja praćenja aktivnosti i eventualnog ispravljanja grešaka, razmatra se uvođenje sustava autorizacije. Time će vlasnicima biti omogućen uvid u vremenske oznake i identitete zaposlenika koji su unijeli ili ažurirali podatke. Takav pristup će doprinijeti rješavanju eventualnih poteškoća u procesu evidentiranja i recikliranja.

### 2.4.Ograničenja 
Softversko rješenje EnviroTrack ne radi s privatnim informacijama. Ipak, radi osiguranja pouzdanog evidentiranja, ažuriranja i općenitog korištenja, bitno je osigurati da pristup ovom softveru imaju isključivo ovlašteni zaposlenici. Budući da u korisničkom zahtjevu nije navedeno prisustvo dodatnih ograničenja, a s obzirom na to da EnviroTrack nije integriran s drugim sustavima niti se koristi u sigurnosno kritične svrhe, te da je riječ o softverskom, a ne hardverskom rješenju, ne zahtijeva dodatna ograničenja. Naručitelji nisu specificirali dodatna ograničenja u vezi s alatima, metodologijom pristupa ili tehnologijom izrade.

### 2.5.Pretpostavke i ovisnosti 
S obzirom na promjenjivu prirodu inflacije, EnviroTrack omogućuje kontinuirano ažuriranje svih svojih dijelova, pružajući istovremeno obavijesti o datumu ažuriranja. Tijekom vremena, očekuje se razvoj dodatnih zahtjeva i promjene zakonske regulative koje će zahtijevati modifikaciju definiranih zahtjeva.

### 2.6.Ostalo
U ovom trenutku, nema potrebe za detaljnim razmatranjem dodatnih aspekata.


# 3. FUNKCIONALNI ZAHTJEVI
**Identifikator** | FZ-1
-|-
**Zahtjev** | Sustav će omogućiti praćene dostupnih materijala 
**Obrazloženje** | Tijekom provjere dostupnosti materijala, sustav će bilježiti podatke o materijalima i njihovoj dostupnosti
**Način provjere** | Tijekom provjere dostupnosti materijala, na desnoj strani će biti označeno "Dostupno" ako je materijal dostupan, a ako nije, bit će označeno kao "Rezervirano" ili "Nedostupno"
**Prioriteti [1-5]** | 1
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu


**Identifikator** | FZ-2
-|-
**Zahtjev** | Sustav će omogućiti rezervaciju dostupnih materijala
**Obrazloženje** | Tijekom provjere rezervacije materijala, sustav će evidentirati informacije o materijalima i njihovoj rezervaciji
**Način provjere** | Tijekom provjere rezervacije materijala, na desnoj strani će biti označeno "Rezervirano" ako je materijal rezerviran, a ako nije, bit će označeno kao "Dostupno" ili "Nedostupno"
**Prioriteti [1-5]** | 1
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

**Identifikator** | FZ-3
-|-
**Zahtjev** | Sustav će omogućiti praćenje procesa recikliranja 
**Obrazloženje** | U svakom trenutku zaposlenici će imati mogućnost uvida u proces recikliranja, količinu materijala koji se reciklira te u kojoj fazi se taj proces nalazi
**Način provjere** | Na prozoru "Proces recikliranja" bit će prikazani trenutno aktivni procesi recikliranja
**Prioriteti [1-5]** | 1
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

**Identifikator** | FZ-4
-|-
**Zahtjev** | Sustav će pružati podatke o kupljenim materijalima 
**Obrazloženje** | Na prozoru "Kupljeni materijali" bit će prikazane pojedinosti o kupljenim artiklima, uključujući vrstu materijala, količinu, cijenu i datum kupnje
**Način provjere** | Na prozoru "Kupljeni materijali" bit će prikazane informacije o kupljenim podacima, poput materijala, količine i cijene
**Prioriteti [1-5]** | 2
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

**Identifikator** | FZ-5
-|-
**Zahtjev** | Sustav će prikazivati stanje skladišta 
**Obrazloženje** | Radnici će tijekom upisa u skladište u bilo kojem trenutku moći stisnuti na gumb i vidjeti stanje u skladištu 
**Način provjere** | Tijekom unosa u skladište, radnici će imati mogućnost u bilo kojem trenutku pritisnuti gumb kako bi vidjeli stanje u skladištu 
**Prioriteti [1-5]** | 3
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

**Identifikator** | FZ-6
-|-
**Zahtjev** | Sustav će prikazivati i računati kritično stanje skladišta  
**Obrazloženje** | Kritično stanje skladišta bit će podložno ažuriranju, a sustav će kontinuirano provjeravati i informirati zaposlenike o trenutnom stanju
**Način provjere** | Sustav će redovito provjeravati podatke o količini materijala u skladištu i usporedbu s definiranim kritičnim vrijednostima za svaki materijal 
**Prioriteti [1-5]** | 4
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

**Identifikator** | FZ-7
-|-
**Zahtjev** | Sustav će omogućiti generiranje općih izvještaja 
**Obrazloženje** | Svaka informacija unesena u sustav bit će dostupna kao izvještaj, radnici će moći generirati izvještaje za određeni prozor ili čak za sveukupne podatke
**Način provjere** | Na svakom prozoru će biti prisutan gumb naziva "Izvješće", klikom na taj gumb, bit će prikazan izvještaj specifičan za taj prozor, a zaposlenici će imati mogućnost kopiranja istog
**Prioriteti [1-5]** | 4
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

**Identifikator | FZ-8
-|-
**Zahtjev** | Sustav će omogućiti upis i ažuriranje podataka 
**Obrazloženje** | Tijekom rada, zaposlenici će moći upisivati i ažurirati podatke u bilo kojem trenutku 
**Način provjere** | Nakon svakog ažuriranja osnovnih podataka poput cijena i kapaciteta skladišta, datum na dnu prozora će se automatski promijeniti, na taj način će radnici biti obaviješteni da je sustav ažuriran i aktualan
**Prioriteti [1-5]** | 2
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

**Identifikator** | FZ-9
-|-
**Zahtjev** | Sustav će omogućiti obavještavanje o dostupnosti i prekoračenju 
**Obrazloženje** | Tijekom unosa podataka u skladište, sustav će istovremeno nadzirati kapacitet skladišta i obavijestiti radnika o prekoračenju kapaciteta, također, prilikom provjere dostupnosti i rezervacije materijala, sustav će koristiti boje za označavanje dostupnosti materijala
**Način provjere** | Tijekom unosa podataka u skladište, u slučaju prekoračenja kapaciteta, cijeli red s informacijama bit će označen narančastom bojom, dok će gumb za kapacitet skladišta lagano svijetliti crveno označavajući prekoračenje 
**Prioriteti [1-5]** | 5
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

**Identifikator** | FZ-10
-|-
**Zahtjev** | Sustav će omogućiti prijava zaposlenika u sustav 
**Obrazloženje** | Prije započinjanja rada, radnik se obvezuje prijaviti u sustav putem vlastitog imena i jedinstvenog PIN-a dodijeljenog svakom radniku
**Način provjere** | U slučaju pogrešnog unosa prilikom prijave, program će korisnika obavijestiti o netočnim podacima, nakon prijave, vlasnici će imati mogućnost pregleda svih zaposlenika i svake njihove aktivnosti
**Prioriteti [1-5]** | 5
**Izvor/Porijeklo** | Vlasnici i zaposlenici na reciklažnom dvorištu 

### 3.1.Dinamika realizacije zahtjeva (engl. Apportioning of requirements)
U početnoj verziji softvera bit će implementirani samo zahtjevi s najvišim prioritetom, što obuhvaća:

* FZ-1 - Sustav će omogućiti praćene dostupnih materijala.
* FZ-2 - Sustav će omogućiti rezervaciju dostupnih materijala.
* FZ-3 - Sustav će omogućiti praćenje procesa recikliranja.
* FZ-4 - Sustav će pružati podatke o kupljenim materijalima.
* FZ-8 - Sustav će omogućiti upis i ažuriranje podataka.
* FZ-5 - Sustav će prikazivati stanje skladišta.
* FZ-6 - Sustav će prikazivati i računati kritično stanje skladišta.
* FZ-7 - Sustav će omogućiti generiranje općih izvještaja.
* FZ-9 - Sustav će omogućiti obavještavanje o dostupnosti i prekoračenju.
* FZ-10 - Sustav će omogućiti prijava zaposlenika u sustav.

U nadolazećim verzijama softver će se usredotočiti na integraciju budućih zahtjeva koji će se pojaviti tijekom vremena.


# 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1.Izgled softvera
NFZ-1 – Sustav će za interakciju korisnika s sustavom, koristi će se grafičko sučelje.
NFZ-2 – Sustav će primjenjivati službeni korporativni dizajn u oblikovanju grafičkog sučelja.

### 4.2.Upotrebljivost softvera
NFZ-3 – Sustav će imati za cilj minimizirati moguće pogreške koje se mogu dogoditi prilikom unosa podataka evidencije od strane osoblja.
NFZ-4 – Sustav će upozoravati osoblje o prekoračenju kapaciteta skladišta i dostupnosti te rezervaciji materijala putem promjene boje polja s tim informacijama te osvjetljavanjem gumba koji omogućuje pregled trenutnog stanja u skladištu (posebno za unos u skladište).

### 4.3.Performanse softvera
NFZ-5 – Sustav će omogućiti zaposlenicima kontinuirani pristup tijekom cijele godine, svakog sata i svakog dana.
NFZ-6 – Sustav će osigurati simulirano korištenje od strane više korisnika.

### 4.4.Izvođenje softvera i okruženja 
NFZ-7 – Sustav će biti kompatibilan s svim operativnim sustavima Windows i macOS (Preporučuje se Windows 11).

### 4.5.Sigurnost i privatnost
NFZ-8 – Sustav će omogućiti svim radnicima pristup svim relevantnim informacijama.
NFZ-9 – Sustav će omogućiti vlasnicima reciklažnih dvorišta pregled vremena i osoblja koje je ažuriralo ili unijelo podatke u sustav.

### 4.6.Ostalo
Nisu definirani nikakvi dodatni nefunkcionalni zahtjevi


# 5. SKICA ZASLONA
### 5.1.Skica zaslona za Prijavu radnika u sustav 
[![Prijavu radnika u sustav](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/7b1f3b93-4c78-44c6-8d12-359589577e54)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/7b1f3b93-4c78-44c6-8d12-359589577e54)

### 5.2.Skica zaslona za Upis u skladište 
[![Upis u skladište](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/9cea385a-339d-45e1-ba1a-d13bd33069e5)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/9cea385a-339d-45e1-ba1a-d13bd33069e5)

### 5.3.Skica zaslona za Provjeru i ažuriranje cijena reciklabilnih materijala
[![Provjeru i ažuriranje cijena reciklabilnih materijala](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/f93298f5-23f3-4b1d-ac15-40bf82ac5744)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/f93298f5-23f3-4b1d-ac15-40bf82ac5744)

### 5.4.Skica zaslona za Provjera i ažuriranje kritičnog stanja zaliha u odnosu na kapacitet skladišta
[![Provjera i ažuriranje kritičnog stanja zaliha u odnosu na kapacitet skladišta](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/4271d39e-182c-490b-8578-a89f72cb950a)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/4271d39e-182c-490b-8578-a89f72cb950a)

### 5.5.Skica zaslona za Provjera dostupnosti i rezervacija 
[![Provjera dostupnosti i rezervacija](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/094c2191-8e4f-4d7a-b0b2-4cf98cd87db6)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/094c2191-8e4f-4d7a-b0b2-4cf98cd87db6)

### 5.6.Skica zaslona za Ispis izvještaja  
[![Ispis izvještaja](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/bb402fbc-1d55-46d6-9906-6b00712392fa)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/bb402fbc-1d55-46d6-9906-6b00712392fa)

### 5.7.Skica zaslona za Proces recikliranja
[![Proces recikliranja](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/11beed58-ee11-485d-b610-77768f83c5fd)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/11beed58-ee11-485d-b610-77768f83c5fd)

### 5.8.Skica zaslona za Kupljeni materijali
[![Kupljeni materijali](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/97e7127e-59c6-40b8-b364-043223c13502)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/97e7127e-59c6-40b8-b364-043223c13502)

### 5.9.Skica zaslona za Glavno sučelje
[![Glavno sučelje](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/5ba6eeb5-1152-49a6-aedf-ef7120895ad3)](https://github.com/foivz/pi2024-zadace-lluk22-1/assets/164690628/5ba6eeb5-1152-49a6-aedf-ef7120895ad3)


