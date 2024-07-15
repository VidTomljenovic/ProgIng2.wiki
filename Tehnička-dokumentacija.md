# Specifikacija dizajna programskog proizvoda MyDoc

## Opis slučajeva korištenja
![PI_zadaća2_UC (3)](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/83300125-1645-45f4-aa4c-7c95494b82f9)<br />
Registracija korisnika - korisnik unosi svoje podatke kako bi se registrirao u sustav; <br />
Prijava korisnika - korisnik se prijavljuje na sustav unosom svojih podataka; <br />
Pregled dostupnih paketa - korisnik pregledava sve dostupne zdravstvene pakete; <br />
Ugovaranje termina konzultacija - korisnik zakazuje termin konzultacija sa zadanim doktorom; <br />
Pregled povijesti plaćanja - korisnik može pregledati svoje prošle termine koje je platio; <br />
Ispostava računa - korisnik na svoj e-mail može ispostaviti račun za plaćeni termin; <br />
Pregled profila - korisnik ima mogućnost pregledati informacije i izgled svog profila; <br />
Pregled postavki profila - korisnik ima mogućnost pregledati i postaviti različite postavke aplikacije; <br />
Prilagodba slova i kontrasta - korisnik ima mogućnost povećati veličinu slova, razmak između slova riječi te kontrast aplikacije radi pomoći pri čitanju; <br />
Video konzultacija - korisnik i doktor sudjeluju u video konzultaciji u stvarnom vremenu; <br />
Izlazak medicinskog osoblja na adresu korisnika - <br />
Odabir paketa - korisnik odabire jedan od ponuđenih paketa; <br />
Prijava doktora/ice - doktor/ica mogu se u aplikaciju prijaviti (bez prethodne potrebe za registracijom) posebnom kombinacijom korisničkog imena i lozinke; <br />
Pregled termina - doktor/ica ima mogućnost pregleda termina zatraženih od strane korisnika; <br />
Potvrda / odbijanje termina - doktor/ica ima mogućnost prihvata ili odbijanja termina zatraženih od strane korisnika; <br />
Prijava administratora - administrator/ica mogu se u aplikaciju prijaviti (bez prethodne potrebe za registracijom) posebnom kombinacijom korisničkog imena i lozinke; <br />
Upravljanje korisnicima - administrator/ica ima mogućnost uređivanja kako UI tako i pozadinskog rada profila korisnika i doktora; <br />

## Specifikacija slučaja korištenja FZ02 Prijava korisnika
### Detaljna specifikacija FZ02 Prijava korisnika
<br />

Identifikator | Naziv UC | Opis | Akteri | Izvor/Porijeklo | Prioritet
------------  | -------- | ---- | ------ | --------------- | ---------
FZ02 | Prijava korisnika | Sustav omogućava korisnicima prijavu unosom podataka koje su prethodno unijeli tijekom registracije | Korisnik Sustav | Zahtjev dolazi od strane naručitelja u dokumentu "Korisnički zahtjevi za softver za osobnu telemedicinu | 1

**Pretpostavke**:<br />
Korisnik je registriran u sustavu;<br />
Korisnik zna svoje pristupne podatke (ime i lozinku).

**Okidači**:<br />
Početna radnja koja aktivira tok događaja u FZ02 Prijava korisnika jest: "Korisnik pokreće proces prijave otvaranjem ekrana za prijavu."

**Tok**:
|   |   |
|---|---|
| 1. | Korisnik pokreće proces prijave otvaranjem ekrana za prijavu |
| 2. | Korisnik unosi svoje korisničko ime i lozinku u odgovarajuća polja |
| 3. | Sustava provjerava ispravnost unesenih podataka (polja nisu prazna) |
| 4. | Sustav uspoređuje unesene podatke s podacima u bazi |
| 4.1. | Sustav dozvoljava prijavu ukoliko su uneseni ispravni, potpuni, postojeći podaci |
| 4.2. | Sustav ne dozvoljava prijavu ukoliko su uneseni neispravni, nepotpuni ili nepostojeći podaci |
| 5 | Sustav omogućava korisniku pristup glavnom ekranu aplikacije |
| 6 | Sustav prikazuje odgovarajuću poruku o neuspjehu i vraća korisnika na ekran prijave |

Alternativni tokovi
|   |   |
|---|---|
| AT01 | Korisnik je unesao neispravne, nepotpune, nepostojeće podatke za prijavu nakon čega mu sustav prikazuje odgovarajuću poruku i vraća na ekran za prijavu |
| AT02 | Korisnik nije unesao neki od pristupnih podataka (ili ime ili lozinku) nakon čega mu sustav prikazuje odgovarajuću poruku i vraća na ekran za prijavu |

**Način provjere**:
|   |   |
|---|---|
| TC01 | Korisnik unosi ispravne i postojeće podatke za prijavu na ekranu za prijavu te ulazi u aplikaciju |
| TC02 | Korisnik unosi neispravne, nepotpune ili ne postojeće podatke za prijavu i dobiva odgovarajuću poruku o neuspjehu |

**Korisnička priča**:
|   |   |
|---|---|
| Kao | Registrirani korisnik |
| Želim | Se prijaviti u aplikaciju MyDoc |
| Kako bih | Mogao ugovarati i održavati online konzultacije s doktorom/icom |

### Skice ekrana uključenih u FZ02 Prijava korisnika
![MyDoc-Prijava](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/f47b543f-472c-4cf0-9d1c-d887b6cdd112)

### Dijagram slijeda FZ02 Prijava korisnika
![PI_zadaća2_UC1_Dijagram tijeka NOVO (2)](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/4a13ab9b-eb33-4b1d-9f35-c659da04ed7c)

### Dijagram aktivnosti FZ02 Prijava korisnika
![PI_zadaća2_UC1_Dijagram aktivnosti NOVO (1)](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/d81ccd0d-f19f-4946-9dd4-503cc1a7006b)

### Dijagram klasa FZ02 Prijava korisnika
![PI_Zadaća2_UC1_Dijagram klasa NOVO (1)](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/e33c56d9-47cc-4cb7-bc13-b91b518a1ff4)

## Specifikacija slučaja korištenja FZ03 Pregled dostupnih paketa zdravstvenih usluga s cijenama
### Detaljna specifikacija FZ03 Pregled dostupnih paketa zdravstvenih usluga s cijenama
Identifikator | Naziv UC | Opis | Akteri | Izvor/Porijeklo | Prioritet
------------  | -------- | ---- | ------ | --------------- | ---------
FZ03 | Pregled dostupnih paketa zdravstvenih usluga s cijenama | Sustav omogućava korisnicima pregled svih dostupnih paketa zdravstvenih usluga zajedno s njihovim cijenama i opisima | Korisnik Sustav | Zahtjev dolazi od strane naručitelja u dokumentu "Korisnički zahtjevi za softver za osobnu telemedicinu | 1

**Pretpostavke**:<br />
Korisnik je registriran u sustavu;<br />
Korisnik je prijavljen u sustavu;<br />
Sustav ima ažurne podatke o dostupnim paketima.

**Okidači**:<br />
Početna radnja koja aktivira tok događaja u "FZ03 Pregled dostupnih paketa zdravstvenih usluga s cijenama" jest: "Korisnik odabire opciju za pregled dostupnih paketa ili pri prvoj prijavi." 

**Tok**:
|   |   |
|---|---|
| 1. | Korisnik odabire opciju za pregled dostupnih paketa ili pri prvoj prijavi |
| 2. | Sustav prikazuje listu svih dostupnih paketa zajedno s cijenama i opisima |
| 3. | Korisnik može odabrati jedan od željenih paketa (gdje se onda dostupne usluge, cijene ravnaju prema tome) |

Alternativni tokovi
|   |   |
|---|---|
| AT01 | Ako trenutno nema dostupnih paketa, sustav korisniku prikazuje odgovarajuću poruku |

**Način provjere**:
|   |   |
|---|---|
| TC01 | Korisniku se uspješno prikazuje lista paketa s ispravnim cijenama i opisima |
| TC02 | Korisniku se uspješno prikazuje odgovarajuća poruka ukoliko nema dostupnih paketa |

**Korisnička priča**:
|   |   |
|---|---|
| Kao | prijavljeni korisnik |
| Želim | vidjeti popis svih zdravstvenih paketa s cijenama i opisima |
| Kako bih | mogao izabrati željeni i koristiti sve njegove usluge |

### Skice ekrana uključenih u FZ03 Pregled dostupnih paketa zdravstvenih usluga s cijenama
![Odabit paketa](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/da2c473f-fccf-468f-91c5-754f04087bf9)

### Dijagram slijeda FZ03 Pregled dostupnih paketa zdravstvenih usluga s cijenama
![PI_zadaća2_UC2_Dijagram tijeka NOVO (3)](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/0b34e92c-9d1d-4f0d-8692-1379b6233e41)

### Dijagram aktivnosti FZ03 Pregled dostupnih paketa zdravstvenih usluga s cijenama
![PI_zadaća2_UC2_Dijagram aktivnosti NOVO](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/04815d74-41ba-4d66-b9f7-c531a8dcddb9)

### Dijagram klasa FZ03 Pregled dostupnih paketa zdravstvenih usluga s cijenama
![PI_Zadaća2_UC2_Dijagram klasa NOVO](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/edde11b1-38d7-43e9-8d94-c68deb63c912)

## Kompletan dijagram klasa
![PI_Zadaća2_Kompletan dijagram klasa (2)](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/beec0f33-bed3-4aca-b083-03e11a0ac65a)

## Kompletan model podataka (ERA dijagram)
![PI_zadaća2_Kompletan ERA dijagram (5)](https://github.com/user-attachments/assets/ca01713e-4a19-4a19-ab8f-21aa552243f3)
