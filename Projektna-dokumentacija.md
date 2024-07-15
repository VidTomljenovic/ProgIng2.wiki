# Specifikacija softverskih zahtjeva za MyDoc

## 1. UVOD
### 1.1. Svrha
Svrha dokumenta je da pobliže opiše i razjasni softversko rješenje osobne telemedicine te je dokument kao takav namijenjen razvojnom timu (programerima), biznis analistima, menadžeru proizvoda, a dovoljno je koncizan i jasan kako bi isti mogli koristiti naš kupci tj. naručitelji. Nabrojane strane ovaj dokument moraju moći razumjeti i interpretirati u svrhu ispravnog razvoja, održavanja i korištenja proizvoda razrađenog u sljedećim poglavljima.

### 1.2. Opseg
Problemska domena softverskog rješenja MyDoc fokusira se na područje telemedicine s naglaskom na pružanje zdravstvenih usluga studentima koji su često fizički udaljeni od svog obiteljskog liječnika zbog studija. Uviđa se potreba za pristupom zdravstvenim uslugama bez potrebe za fizičkim dolaskom u zdravstvene ustanove što bi također i smanjilo gužve u istima.<br />Rješenje će se koristiti u kontekstu pružanja zdravstvenih usluga putem digitalnih kanala gdje će se korisnicima omogućiti zakazivanje konzultacija s liječnikom, video konzultacija, naručivanja dolaska med. osoblja na mjesto pacijenta zbog pregleda ili uzimanja uzoraka krvi.<br />MyDoc će stoga omogućavati registraciju i autentifikaciju korisnika, odabir različitih paketa zdravstvenih usluga, video konzultacije s liječnicima opće prakse, naručivanje med. osoblja na mjesto stanovanja radi fizičkog pregleda, naručivanje med. osoblja na mjesto stanovanja radi uzimanja krvnih uzoraka, pregled povijesti pregleda, ispis računa.<br />MyDoc stoga neće omogućavati zamjenu za hitnu pomoć, zamjenu za pružanje specijalističkih medicinskih usluga, izdavanje lijekova ili recepata za iste.<br />Kao potpuno novo rješenje, aplikaciji će se referirati kao MyDoc v.0.0.1 te se očekuje da će poboljšati dostupnost zdravstvenih usluga, smanjiti vrijeme čekanja te na kraju povećati efikasnost zdravstvenog sustava.
  

### 1.3. Definicije, akronimi i skraćenice
DBMS – Database management system, sustav koji korisnicima omogućuje stvaranje, održavanje, upravljanje bazom podataka;<br />
OS – operacijski sustav (eng. operational system), temeljni softver koji upravlja hardverskim resursima i omogućava izvršavanje različitih aplikacija;<br />
ICT – informational communication technology, spektar tehnologija koje se koriste za obradu i prijenos informacija i omogućuju komunikaciju;<br />
API – application programming interface, skup pravila i specifikacija koje softverski programi mogu koristiti za komunikaciju jedni s drugima;<br />
GDPR – general dana protection regulation, regulativni okvir EU usmjeren na zaštitu osobnih podataka i privatnosti građana;<br />
Zdravstveni sustav - organizacije i resurse koji su posvećeni promoviranju i održavanju zdravstva, a cilj je osigurati učinkovite, kvalitetne zdravstvene usluge stanovništvu;<br />
Aplikacija - računalni program za izvršavanje specifičnih funkcija u korist krajnjem korisniku;<br />
Zahtjev - u kontekstu aplikacije se odnosi na jednu opipljivu mogućnost sustava/aplikacije, kao što je "mogućnost registracije";<br />
Paket - u kontekstu aplikacije se odnosi na mogućnost pacijenta da odabere usluge koje želi koristiti od kojih svaki skup (paket) dolazi sa svojom specifičnom cijenom i specifičnim uslugama;<br />
Registracija i prijava - svaki korisnik mora se moći registrirati (unesti svoje osobne podatke) nakon čega se s istima može prijaviti i koristiti sve mogućnosti aplikacije koje su njemu omogućene;<br />
Termin - u kontekstu aplikacije se odnosi na datum i vrijeme u kojem se održavaju ili konzultacije ili izlazak med. osoblja na teren;<br />
Konzultacije - u kontekstu aplikacije odnosi se na mogućnost korisnika da održi online konzultacije s doktorom, koje mogu biti i putem videopoziva te mogućnost doktora da odobri ili odbije zahtjev za ovim postupkom;<br />
Izlazak med. osoblja - u kontekstu aplikacije odnosi se na mogućnost korisnika da zatraži dolazak med. osposobljenog osoblja na njegovo mjesto stanovanja te mogućnost doktora da odobri ili odbije zahtjev za ovim postupkom;<br />
Hardver i softver.

### 1.4. Reference
[Korisnički zahtjevi - Softver za osobnu telemedicinu.pdf](https://github.com/foivz/pi2024-zadace-VidTomljenovic/blob/master/Korisni%C4%8Dki%20zahtjevi%20-%20Softver%20za%20osobnu%20telemedicinu.pdf)

### 1.5. Struktura dokumenta 
Dok je sadržaj koji je prethodio ovom poglavlju informativan i općenit, sadržaj koji slijedi je koncipiran na četiri veća poglavlja koja su: „Opis“, „Funkcionalni zahtjevi“, „Nefunkcionalni zahtjevi“ te „Skice proizvoda“. Svako od poglavlja sadrži određena potpoglavlja, pa tako prvo sadrži potpogavlja poput perspektive, funkcija, ograničenja proizvoda i karakteristika korisnika odnosno njegove persone. Poglavlje funkcionalnih zahtjeva odnose se na mogućnosti koje će naša aplikacija nuditi, odnosno što će se u njoj moći izvoditi razrađenih na tablični način gdje je za svaku funkciju naveden identifikator, opis, prioritet, način provjere. Predzadnje poglavlje, nefunkcionalni zahtjev sadržavat će potpoglavlja poput izgleda, upotrebljivosti, performansi aplikacije. Na kraju dokumenta nalaze se skice zaslona aplikacije.

## 2 OPĆENITI OPIS
### 2.1. Perspektiva proizvoda
Stolna aplikacija MyDoc namijenjena je pružanju zdravstvenih usluga telemedicine usmjerenih na studentsku populaciju. I iako je zamišljen i razvijen kao neovisno rješenje ono može funkcionirati unutar šireg konteksta zdravstvenog sustava.<br />a)MyDoc raspoznaje tri persone korisnika od kojih je jedna spomenuta studentska populacija, dok su druga naravno doktori i doktorice, a zadnja su administratori koji imaju mogućnosti uvida i uređivanja aplikacije na strani studenta i na strani doktora.<br />b)MyDoc koristi API-je i treće strane poput Zooma za održavanje video konzultacija.<br />Vanjski softver koji MyDocu pomažu u ostvarivanju svih svojih zahtjeva su:<br />1. DBMS - pohrana korisničkih podataka, povijesti konzultacija i sl.;<br />2. OS - MyDoc je dizajniran za rad na različitim operacijskim sustavima;<br />3. Web servisi i API-ji - koriste se za digitalna plaćanja.<br />Nadalje hardver i tehnologije koje koristi MyDoc:<br />1. Minimalni zahtjevi - računalo koje želi uspješno izvršavati MyDoc moralo bi zadovoljavati minimalne zahtjeve hardvera;<br />2. Periferni uređaji - MyDoc podržava korištenje web kamera i mikrofona za video konzultacije. 

### 2.2. Funkcije proizvoda
a)	Registracija i prijava korisnika: mogućnost korisnika da koristi aplikaciju kreće od njegove registracije nakon čega mu se otvara mogućnost prijave. Moguća je i prijava administratora koji ima drugačiji pogled na aplikaciju s više mogućnosti <br />b)	Pretplate i popusti: pacijent ima mogućnost odabira jednog od paketa pretplata gdje svaki od njih sadrži svoje usluge prema svojoj cijeni. Redoviti studenti ostvaruju popust na neke od paketa; <br />c)	Pretrage: mogućnost izlaska zdravstveno osposobljene osobe na mjesto korisnika (samo u Zagreb, Osijek, Rijeka, Split, Zadar, Varaždin), ali i mogućnost slanja pacijenta na specijalistički pregled; <br />d)	(Virtualne) konzultacije: mogućnost održavanja konzultacija s zdravstveno osposobljenom osobom koje se mogu održati i putem videopoziva.
i <br />e)	Integracija s drugim sustavima: web servisi / API-ji, DBMS.

### 2.3. Karakteristike korisnika
a)	Student/ica (pacijent/ica): iako je aplikacija dostupna svima, ovo su njezini primarni fokusirani korisnici upravo jer većina njih stanuje i studira daleko od svojih doktora obiteljske medicine. Iako im računalna pismenost može varirati pretpostavka je da je ona na visokoj razini;<br />
b)	Zdravstveno osposobljena osoba: druga ciljana skupina su doktori/ce koje će pacijentima nuditi svoje usluge. Pretpostavka je da će oni imati visoku razinu računalne pismenosti obzirom na to da se već koriste sustav zdravstvene skrbi;<br />
i
c)	Administrator: odgovorni za upravljanje aplikacijom, imat će najvišu razinu dozvola i bit će odgovorni za održavanje aplikacije, upravljanje korisničkim računima, rješavanje teh. problema. Imaju najvišu razinu pismenosti.  <br />

### 2.4. Ograničenja
a)	Zakon: MyDoc mora biti usklađen s općom uredbom o zaštiti podataka (GDPR-om), zakonom o tajnosti i povjerljivosti informacija i odnosa liječnik – pacijent te s ostalim relevantnim zakonima;
b)	Hardver: MyDoc je naravno stolna aplikacija, no naš(i) klijent(i) bi se s vremenom, ovisno o obimu posla i zadovoljstvu, mogli odlučiti za proširenje i na ostale platforme. Također za klijente koji ne posjeduju prijenosno računalo (s ugrađenom web kamerom) već stolno računalo, ograničenje se nalazi u potrebi za posjedovanjem eksterne kamere ukoliko se odluče održati video konzultacije;
c)	Sigurnost i pouzdanost: kada su u pitanju osobni podaci, zakoni i odredbe poput NDA i GDPR-a sigurnost je od iznimne važnosti stoga je potrebno da sustav, odnosno DBMS budu robusni;
d)	Strano tržište: ukoliko se proizvod odluči proširiti na strana tržišta bit će potrebno upoznati se s njihovim drugačijim zakonima, korisnicima, tržištem.

### 2.5. Pretpostavke i ovisnosti
Na funkcioniranje MyDoca mogu utjecati čimbenici koji su podložni promjenama u budućnosti, a za sada su pretpostavke, poput:<br />
a)	Promjene zakona: rad MyDoca mora ostati u zakonskim okvirima bez obzira na njegovu promjenu ili donošenje novih zakona;<br />
b)	Promjene tržišta: ukoliko se pojavi proizvod na tržištu koji imitira ili bolje je i više rasprostranjen od našeg proizvoda bit će potrebno reagirati;<br />
c)	Nove tehnologije i promjene postojećih: kako bi naš proizvod ostao na vrhu potrebno je pratiti novosti u ICT svijetu te uz održavanje raditi i na poboljšanjima i implementaciji/korištenju novih tehnologija.<br />

### 2.6. Ostalo
MyDoc bi trebao osigurati prilagodljivost i skalabilnost obzirom na brz i velik rast ICT i zdravstvene industrije, pristupačan što se može povećati uvođenjem edukacije (informativni sadržaj na web stranici poput videa i dokumentacije) ili održavanja predavanja (zamišljeno kao posjeta i izrada radionice u ustanovi s medicinski osposobljenim osobama). Kao i svaki dobro proizvod / usluga, rad ne prestajem isporukom, već se radi na održavanju i osiguravanju kvalitete.

## 3. FUNKCIONALNI ZAHTJEVI
|   |   |
|---|---|
| __Identifikator:__ | FZ01 |
| __Zahtjev:__ | Sustav će korisniku omogućiti registraciju unosom svojih osobnih podataka |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi se korisniku omogućilo korištenje aplikacije i svih njenih mogućnosti i kako bi postojala razlika između korisnika te kako bi svaki postojao kao posebna jedinka, baš kao i u zdravstvenom sustavu, na temelju osobnih podataka prema kojima će ih raspoznavati i doktori. |
| __Način provjere:__ | TC01: korisnik unosi ispravne podatke na ekranu registracije nakon čega dobiva odgovarajuću poruku o uspješnosti; <br /> TC02: korisnik unosi netočne, nepotpune ili već postojeće podatke na ekranu za registraciju nakon čega dobiva odgovarajuću poruku o neuspjehu; |
| __Prioritet[1-5]:__ | 1 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ02 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti prijavu unosom podataka prethodno unesenih na registraciji |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi se korisniku omogućilo korištenje aplikacije i svih njenih mogućnosti i kako bi postojala razlika između korisnika te kako bi svaki postojao kao posebna jedinka, baš kao i u zdravstvenom sustavu, na temelju osobnih podataka prema kojima će ih raspoznavati i doktori. |
| __Način provjere:__ | TC01: korisnik unosi ispravne podatke za prijavu na ekranu za prijavu te ulazi u aplikaciju; <br /> TC02: korisnik unosi neispravne, nepotpune ili nepostojeće podatke za prijavu te dobiva odgovarajuću poruku o neuspjehu;|
| __Prioritet[1-5]:__ | 1 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ03 |
| __Zahtjev:__ | Sustav će doktoricama i doktorima omogućiti prijavu unosom posebne kombinacije imena i lozinke. |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi se doktorima/icama omogućio pristup aplikaciji na njihov poseban pogled i kako bi se omogućilo korištenje svih njezinih mogućnosti. |
| __Način provjere:__ | TC01: medicinska osoba unosi posebnu kombinaciju imena i lozinke te ulazi u aplikaciju na doktorski pogled. <br /> TC02: medicinska osoba unosi neispravne, nepotpune ili nepostojeće podatke za prijavu te dobiva odgovarajuću poruku o neuspjehu; |
| __Prioritet[1-5]:__ | 1 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ04 |
| __Zahtjev:__ | Sustav će administratorima omogućiti prijavu unosom posebne kombinacije imena i lozinke. |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi se administratorima omogućio pristup aplikaciji na njihov poseban pogled i kako bi se omogućilo upravljanje dijelovima aplikacije. |
| __Način provjere:__ | TC01: administrator unosi ispravne podatke na ekranu registracije nakon čega dobiva odgovarajuću poruku o uspješnosti; <br /> TC02: administrator unosi neispravne, nepotpune ili nepostojeće podatke za prijavu te dobiva odgovarajuću poruku o neuspjehu; |
| __Prioritet[1-5]:__ | 1 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ05 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti pregled svih dostupnih paketa zdravstvenih usluga s cijenama. |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi korisnicima omogućio uvid u sve dostupne usluge koje mogu upražnjavati putem aplikacije, koje su njihove cijene i uvjeti korištenja. |
| __Način provjere:__ | TC01: nakon uspješne prve prijave korisniku se nudi mogućnost odabira paketa s navedenim opisima i cijenama (neke snižene su za redovne studente); ne može nastaviti u aplikaciju ukoliko ne odabere paket. <br /> TC02: nakon uspješne prijave doktora ili administratora ne nudi se mogućnost odabira paketa.|
| __Prioritet[1-5]:__ | 2 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ06 |
| __Zahtjev:__ | Sustav će korisnicima na temelju odabranog paketa usluga nuditi zdravstvene usluge prema zadanoj cijeni gdje će popust imati redovni studenti. |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi korisnici mogli uspostaviti konzultacije i ostale usluge, ako su im one dostupne, kroz aplikaciju te kako bi na temelju odabranih usluga mogli biti terećeni. |
| __Način provjere:__ | TC01: pod sekcijom profila korisnika vidljiv je odabrani paket; <br /> TC02: pod sekcijom profila korisnika moguće je promijeniti paket; <br /> TC03: na temelju paketa određene usluge su o(ne)mogućene |
| __Prioritet[1-5]:__ | 2 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ07 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti ugovaranje termina konzultacija sa zadanim doktorom/icom. |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi korisnici sa svojim doktorima mogli uspostaviti konzultacije te uspješno razriješiti zdravstveno pitanje. |
| __Način provjere:__ | TC01: korisnik na ekranu konzultacija ugovara termin konzultacija s odabranom med. osobom gdje se prije toga nudi mogućnost želi li da konzultacije budu online (videopoziv) ili zakazivanje fizičkog dolaska nakon čega dobiva poruku o uspješnosti. <br /> TC02: korisnik nema mogućnost zakazivanja konzultacija ako je iskoristio sve termine unutar odabranog paketa. <br /> TC03: po kraju konzultacija korisnik od doktora može zaprimiti komentar ili uputnicu za specijalistu.|
| __Prioritet[1-5]:__ | 1 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ08 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti ugovaranje i održavanje video konzultacija sa zadanim doktorom/icom u stvarnom vremenu. |
| __Obrazloženje:__ | Zahtjev mora postojati jer nekada online konzultacije nisu dostatne, odnosno video sastanak nudi bolji uvid u stanje pacijenta. |
| __Način provjere:__ | TC01: korisnik na ekranu konzultacija može odabrati video sastanak kao način održavanja konzultacija <br /> TC02: ako korisnik odabere video konzultacije kao način održavanja konzultacija, na strani doktora također dolazi poseban zahtjev. <br /> TC03: pacijent i doktor putem aplikacije moraju moći održati videopoziv|
| __Prioritet[1-5]:__ | 1 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ09 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti ugovaranje izlaska med. osoblja na mjesto stanovanja, ako je ta mogućnost dostupna u studentovom paketu usluga ili dostupna u mjestu stanovanja. |
| __Obrazloženje:__ | Zahtjev mora postojati zbog nemogućnosti procjene zdravstvenog stanja pacijenta putem poruka ili video sastanka (koji ne mogu biti zamjena za fizički pregled) te zbog potrebe za vađenjem uzoraka krvi radi boljeg uvida u zdravstveno stanje. |
| __Način provjere:__ | TC01: korisnik na posebnom ekranu za naručivanje izlaska medicinskog osoblja na njegovu adresu stanovanja zakazuje jednu od dvije ponuđene mogućnosti (izlazak osoblja zbog vađenja krvi, izlazak osoblja zbog pregleda) <br /> TC02: korisnik ne može odabrati izlazak medicinskog osoblja na mjesto stanovanja zbog vađenja krvi ako to nije unutar njegovog paketa usluga <br /> TC03: korisnik ne može odabrati izlazak medicinskog osoblja na mjesto stanovanja zbog fizičkog pregleda ako njegov grad ne pripada na dopušteni popis. |
| __Prioritet[1-5]:__ | 1 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ10 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti pregled povijesti plaćanja. |
| __Obrazloženje:__ | Zahtjev mora postojati iz jednostavnog razloga što korisnik želi i mora moći pregledati se svoje obavljene termine odnosno plaćene usluge. |
| __Način provjere:__ | TC01: korisnik na početnom ekranu može pristupiti pregledu povijesti plaćanja odnosno obavljenih konzultacija. |
| __Prioritet[1-5]:__ | 3 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ11 |
| __Zahtjev:__ | Sustav će korisnicima na pregledu povijesti plaćanja omogućiti ispostavu računa. |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi korisnik mogao imati i fizički zapis obavljenih konzultacija odnosno plaćenih usluga, neovisno o dostupnosti aplikaciji. |
| __Način provjere:__ | TC01: korisnik na početnom ekranu ima mogućnost posjete povijesti plaćanja tj. obavljenih konzultacija / usluga. <br /> TC02: korisnik na ekranu povijesti može ispostaviti račun sebi na mail za odabrani vremenski period.|
| __Prioritet[1-5]:__ | 4 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ12 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti uvid u njihov profil gdje su dostupne ostale mogućnosti |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi korisnik mogao vidjeti trenutno aktivan paket usluga, svoje osobne podatke te iste mogao mijenjati. |
| __Način provjere:__ | TC01: korisnik na početnom ekranu može pristupiti pregledu svog profila na kojemu zatim vidi razne mogućnosti od kojih je najbitniji prikaz trenutno aktivnog paketa i mogućnost njegove izmjene <br /> TC02: korisnik ima uvid u osobne podatke te ih može promijeniti.|
| __Prioritet[1-5]:__ | 3 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ13 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti uvid u postavke profila gdje su dostupne mogućnosti. |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi korisnicima omogućio uvid u postavke aplikacije kao što su jezik i tema te kako bi iste mogao mijenjati. |
| __Način provjere:__ | TC01: korisnik na početnom ekranu može pristupiti pregledu trenutnih postavki profila na kojemu zatim vidi razne mogućnosti <br /> TC02: korisnik unutar svojih postavki može promijeniti opće stvari poput teme ili jezika aplikacije.|
| __Prioritet[1-5]:__ | 3 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ14 |
| __Zahtjev:__ | Sustav će doktorima/icama omogućiti potvrdu ili odbijanje termina za konzultacije predložene od strane studenta |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi korisnici znali jesu li njihove konzultacije zaista zakazane. |
| __Način provjere:__ | TC01: doktor/ica ima mogućnost pregleda termina predloženih od strane studenta/ice <br /> TC02: doktor/ica pod pregledom termina ima mogućnost odbijanja ili prihvaćanja termina predloženog od strane studenta/ice |
| __Prioritet[1-5]:__ | 1 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |
|---|---|
| __Identifikator:__ | FZ15 |
| __Zahtjev:__ | Sustav će korisnicima omogućiti prilagodbu veličine slova, veličine razmaka između slova te kontrasta u vidu poboljšanja čitljivosti za osobe s poteškoćama. |
| __Obrazloženje:__ | Zahtjev mora postojati kako bi korisnicima s poteškoćama u čitanju bilo moguće korisiti aplikaciju. |
| __Način provjere:__ | TC01: korisnici će moći povećati veličinu slova zbog lakšeg čitanja. <br /> TC02: korisnici će moći povećati razmak između slova/riječi zbog lakšeg čitanja <br /> TC03: korisnici će moći izmijeniti kontrast boja aplikacije zbog lakšeg čitanja.|
| __Prioritet[1-5]:__ | 2 |
| __Izvor/Porijeklo:__ | Zahtjev dolazi od strane naručitelja u dokumentu „Korisnički zahtjevi za softver za osobnu telemedicinu“. |

### 3.1. Dinamika realizacije zahtjeva (eng. Apportioning of requirements)
Inicijalna verzija aplikacije MyDoc sadržavat će sve funkcionalnosti osim F05 jer je riječ o integraciji sa sustavima ili aplikacijama ostalih organizacija ili poduzeća za što treba mnogo resursa uz neophodno povjerenje i poslovnu suradnju.

## 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1. Izgled softvera
Stil aplikacije mora biti između korporativnog/formalnog i zaigranog/jednostavnog, želimo pokazati i zadržati ozbiljnost, a s druge strane ne učiniti aplikaciju zamornom, monotonom i preozbiljnom stoga će prevladavati paleta boja s tonovima bijele, sive i tirkizne, a tipografija će biti jednostavna, no i ne monotona (primjerice font Life savers (prikladnog naziva)).

### 4.2. Upotrebljivost softvera
Aplikacija mora biti intuitivna i za rad i za učenje kako doktorima tako i studentima, a to će se postići jednostavnim dizajnom i navigacijom mogućnošću posjeta ekrana koje su korisnici prošli, mijenjanja unesenih podataka. Naglasak na prilagodbi za osobe s poteškoćama, mogućnost povećanja teksta, kontrasta i razmaka dok će se u kasnijim verzijama omogućiti i odabir jezika sučelja.

## 5. SKICE ZASLONA
[Figma projekt](https://www.figma.com/file/sdj7IkXsD4USwAUY9xI1pn/MyDoc-Wireframes-aplikacije?type=design&mode=design&t=wAOywRkvAsSK1hTo-1)<br />
<br />
![image](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/acb736b7-caf9-4385-89db-4181db207f65)
![image](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/9d964b35-77fe-4835-a2f2-944116b1cfb4)
![image](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/d9d903b7-6945-4122-ac54-41ccd21bd8a0)
![image](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/d49e8079-c30f-46cd-9d6b-36fccd7298cc)
![image](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/47f43875-125f-4d0e-b8f8-de751792c60d)
![image](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/8679790d-bf83-4cfc-912e-3d6b3bb32ab4)
![image](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/e45f8df0-6474-4112-935f-2c20b4d94c4a)
![image](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/fe1b52e8-2ec9-49f9-b710-bce43daac6cb)
![Odabit paketa](https://github.com/foivz/pi2024-zadace-VidTomljenovic/assets/80068983/829431a6-6dc4-4c11-b7eb-3a62f8bf0dfc)
