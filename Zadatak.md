# Specifikacija softverskih zahtjeva za sustav upravljanja gradskim prijevozom putnika
Kolegij: Programsko inženjerstvo

Akademska godina: 2023/24

Autor: Luka Kukec

Datum: 20.4.2024

## Uvod

### Svrha
Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za sustav upravljanja gradskim prijevozom putnika. Služi kao formalni opis funkcionalnih i nefunkcionalnih zahtjeva sustava te kao podloga za njegovu izradu i testiranje. Specifikacija zahtjeva je izrađena na temelju inicijalnih korisničkih zahtjeva dostavljenih od strane nastavnika na kolegiju

Ciljana skupina:

* Menadžeri: upravitelji i vlasnici projekta koji će upravljati izradom rješenja.
* Dizajneri i programeri: inženjeri i programeri koji trebaju osmisliti i implementirati te testirati softversko rješenje.
* Putnici: stanovnici koji će koristiti gradski prijevoz.

### Opseg
Problemska dilema je da se trenutno poslovanje gradskog prijevoza vodi "na papiru". Zbog toga je trenutni gradski prijevoz neefikasan, netočan i često se javljaju zaostaci ,a stanovnici ne znaju trenutno stanje autobusa.
Programsko rješenje će se upotrebljavati od dvije strane:
1. Od strane zaposlenika u gradskom prijevozu:
* Upravljanje voznim parkom - dodavanje, uređivanje i brisanje informacija o vozilima
* Upravljanje stanicama - Dodavanje, uređivanje i brisanje informacija o stanicama 
* Upravljanje linijama i voznim redom - definiranje linija, dodavanje stanica na liniju, redoslijed stanica, definiranje vremena polaska i dolaska autobusa
* Praćenje lokacije autobusa - zadnja stanica na kojoj je autobus stao
* Prodaja karata - radi ubrzanja ukrcavanja na autobus

2. Od strane putnika:
* Dobivanje informacija o linijama
* Dobivanje informacija o voznom redu
* Kupnja karata
* Znanje gdje se autobus nalazi

Softversko rješenje (naziv) : VaraždinBus
Verzija: 1.0

Tip: Potpuno novo rješenje

Funkcionalnost:

* Upravljanje voznim parkom
* Upravljanje stanicama
* Upravljanje linijama
* Upravljanje voznim redom
* Praćenje lokacije autobusa
* Prodaja karata
* Prikaz informacija na kioscima
* Mobilna aplikacija za putnike

Dobrobiti i unaprjeđenja:

* Poboljšana kvaliteta usluge
* Povećana transparentnost
* Učinkovitije upravljanje resursima
* Poboljšana sigurnost
* Ubrzani proces ukrcavanja
* Lakši pristup informacijama za putnike

Što VaraždinBus neće raditi:

* Upravljanje financijama
* Planiranje ruta za putnike

### Definicije, akronimi i skraćenice

Pojmovi:

* VaraždinBus: Softversko rješenje za upravljanje gradskim prijevozom putnika u Varaždinu.
* Kiosk: Interaktivni terminal s ekranom na dodir koji se koristi za kupovinu karata i prikaz informacija o voznom parku, stanicama, linijama i voznom redu.
* Vozni park: Skup svih autobusa koje koristi gradski prijevoz.
* Stanica: Mjesto na autobusnoj ruti gdje se autobus zaustavlja da bi ukrcao i iskrcao putnike.
* Linija: Putanja kojom autobus vozi.
* Vozni red: Raspored polaska i dolaska autobusa na svakoj stanici.
* Putnik: Osoba koja koristi usluge gradskog prijevoza.

//Akronimi i skraćenice:


### Reference
Web stranica Gradskog prijevoza Varaždin: https://varazdin.hr/gradski-buseki/
Zakon o prijevozu putnika: https://www.zakon.hr/z/245/Zakon-o-prijevozu-u-cestovnom-prometu

### Struktura dokumenta

* Poglavlje 2: Opis sustava VaraždinBus

U ovom poglavlju ćemo opisati sustav VaraždinBus u kontekstu njegove upotrebe, interakcije s korisnicima, te integracije s drugim sustavima, softverom, hardverom i komunikacijskim tehnologijama. Također ćemo dati sažet pregled osnovnih funkcija sustava, karakteristika korisnika i ograničenja koja mogu utjecati na njegov razvoj.

* Poglavlje 3: Funkcionalni zahtjevi

U ovom poglavlju ćemo detaljno definirati funkcionalne zahtjeve za sustav VaraždinBus.

* Poglavlje 4: Nefunkcionalni zahtjevi

U ovom poglavlju ćemo definirati nefunkcionalne zahtjeve za sustav VaraždinBus.

* Poglavlje 5: Grafičko korisničko sučelje 

U ovom poglavlju ćemo vizualizirati način interakcije korisnika s VaraždinBus sustavom pomoću skica korisničkog sučelja.

## Općeniti opis
### Perspektiva proizvoda
### Funkcije proizvoda
### Karakteristike korisnika
### Ograničenja
### Pretpostavke i ovisnosti
### Ostalo
## Funckionalni zahtjevi
### Dinamika realizacije zahtjeva
## Nefunkcionalni zahtjevi
### Izgled softvera
### Upotrebljivost softvera
### Performanse softvera
### Izvođenje softvera i okruženje
### Sigurnost i privatnost
### Ostalo
## Skice zaslona