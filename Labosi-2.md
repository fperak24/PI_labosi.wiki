# Zahtjevi
Postoje različite razine kompleksnosti:
- izjava o potrebi
- dionički (korisnički) zahtjevi (što korisnik želi postići korištenjem softvera)
- sustavski (softverski) zahtjevi (što softver mora implementirati)
- zahtjevi komponente sustava
- zahtjevi komponente podsustava

Podjela prema svrsi zahtjeva:
- funkcionalni zahtjevi
- nefunkcionalni zahtjevi (mijenjanje je jako skupo, moraju biti mjerljivi, odnose se na sigurnost (sigurnost podataka itd.) i pouzdanost (koliko se često javljaju greške) sustava, koliko mora biti dostupan (24/7 itd., konkretno mora biti)

## Funkcionalni zahtjevi
Definiraju što sustav radi, kako reagira na okolinu, što omogućuje korisniku  
Ponekad se nazivaju i mogućnostima (capabilities) ili opcijama (features)

## Nefunkcionalni zahtjevi
Ograničenja koja vrijede za cijeli softver i utječu na cjelokupnu arhitekturu sustava

## Smjernice za pisanje zahtjeva
### INCOSE smjernice:
devet karakteristika koje mora imati svaki pojedinačni zahtjev:
- C1 potreba
- C2 prikladnost (može se implementirat)
- C3 nedvosmislenost
- C4 kompletnost (jesi li stvarno sve napisao potrebno da se razumije u cjelini)
- C5 singularnost (ne smiješ u jednom zahtjevu imati sadržano više zahtjeva: ne smiješ imati veznike tipa i, ili itd.)
- C6 izvedljivost (za svaki zahtjev moraš znati imaš li resurse itd)
- C7 provjerljivost (svaki zahtjev se mora moći provjeriti)
- C8 točnost (ne smije zahjevt biti nešto što nije točno)
- C9 sukladnost (mora biti definiran u skladu s ovim smjernicama
5 karakteristika koje mora posjedovati čitav skup zahtjeva:
- C10 Kompletnost (čitav skup zahtjeva je kompletan)
- C11 Konzistentnost (je li sve pisano istim stilom, ista struktura tid)
- C12 Izvedivost (imaš li dovoljno resursa za sve izvesti)
- C13 Razumljivost (common sense)
- C14 Provjerljivost (na koji način se osigurava da nakon što se implementira zahtjev može povjeriti čini li ono što treba činiti)

Još neke smjernice:
- Kad opisuješ sustavni zahtev moraš napisati rečenicu: "Sustav će omogućiti ...funkcionalnost... ...objektt... uz ...ograničenje..."; OVO JE NAJBITNIJE I MORAŠ PRATITI TU STRUKTURU
- Koristiš AKTIVNI OBLIK, ne pasive: "Sustav će omogućiti...", a ne "Sustavom će biti omogućeno..."
- Mjerne jedinice moraš definirati, ne u zahtjevu nego ono iznad
- Ne smiješ u funkcionalnim zahtjevima pisati IZRAZE BIJEGA (tipa ... ili itd.), što daje mogućnost interpretacije tih zahtjeva
- NE Otvoreni izrazi - ne smiješ ostaviti mogućnost dodavanja još nečega u zahtjev što nisi namjeravao
- NE Suvišne riječi - pišeš samo ONO NAJBITNIJE
- DA ispravna gramatika i pravopis
- NE koristiti apsolutnu negaciju (tipa sustav nikad neće pasti)
- Izbjegavati negacije općenito
- Izbjegavanje simbola "/" jer se ne zna misli li se i ili ili
- Zahtjev je jedna rečenica!
- Izbjegavaj veznike bilo kakve
- Izbjegavaj koristiti ikavke zagrade (to ide ispod u obrazloženje)
- Izbjegavaj NABRAJANJE jer to znači da se radi o više zahtjeva
- Kontekst MORA biti jasan - dok se pročita izraz zahtjeva, mora samo po sebi biti jasno što želiš implementirati, NE SMIJE zavisiti o nečemu drugome (o drugim zahtjevima itd.)
- Zamjenice NE koristiti, čak i ako se želiš referirati na nešto već napisano u zahtjevu, RADIJE koristi imenicu negoli zamjenicu
- Klasifikacija - dok pišeš zahtjeve, slijedno ih poveži, odnosno grupiraj tipa po sigurnosti, zahtjeve koji se odnose na neku CRUD operaciju itd.
- Ako se zahtjev može mjeriti, objasni što i kako će se mjeriti
- Izbjegavaj vremensku nedefiniranost tipa povremeno, ponekad, periodički itd., ako trebaš već nešto vremenski izraziti, treba biti "apsolutno"
- Prati stilske smjernice - zahtjevi moraju biti pisani istim stilom od početka do kraja
- Prati strukturu definiranu u smjernicama

***

Atributi zahtjeva - pojednostavljavaju pisanje zahtjeva, postoji neka "standardna" tablica po kojoj se pišu i koji se najčešće koriste

Zahtjevi:
- Sustav će omogućiti ručni unos podataka o studentima koji pohađaju kolegij
- Sustav će omogućiti prikaz studenata upisanih na kolegij

- Identifikator: FZ-1
  - Zahtjev: Sustav će dopustiti pristup podacima isključivo autentificiranim korisnicima putem korisničkih podataka.
  - Obrazloženje: Osiguravanje povjeriljivosti podataka o studentima
  - Način provjere: pokušaj prijave s pogrešnim podacima mora biti odbijen.,

- Identifikator: FZ-2
  - Zahtjev: Sustav će omogućiti uvoz podataka o upisanim studentima iz datoteke izvezene iz ISVU sustava
  - Obrazloženje: Na početku ak godine potrebno je unijeti u Eval Manager veći broj studenata (oko 200) s obzirom da su studenti koji su uipisali kolegij već evidentirani u sustavu ISVU, proceduru unosa podataka je moguće ubrzati uvozom podataka iz ISVU sutava
  - Način provjere: Uspješan prikaz svih uvezenih studenata u glavnoj tablici.

- Identifikator: FZ-3
  - Zahtjev: Sustav će omogućiti postavljanje bodovnog praga za svaki element potreban za ostvarivanje prava na potpis.
  - Obrazloženje: Automatizacija provjere ispunjenja nastavnih obveza.
  - Način provjere: Testiranje reagira li sustav na unos bodova ispod definiranog praga.

- Identifikator: FZ-4
  - Zahtjev: Sustav će omogućiti definiranje minimalnog broja bodova za svaku ocjenu.
  - Obrazloženje: Transparentnost i standardizacija ocjenjivanja.
  - Način provjere: Provjera spremanja ljestvice unutar postavki kolegija.

- Identifikator: FZ-5
  - Zahtjev: Sustav će izračunati status prava na potpis na temelju unesenih bodova i definiranih pragova.
  - Obrazloženje: Smanjenje mogućnosti pogreške pri ručnom izračunu.
  - Način provjere: Usporedba ručnog izračuna sa statusom koji generira sustav.




- Identifikator: FZ-6
  - Zahtjev: Sustav će podržati bazu podataka s kapacitetom za minimalno dvjesto (200) studenata po akademskoj godini.
  - Obrazloženje: Osiguravanje stabilnosti sustava za očekivani broj polaznika kolegija.
  - Način provjere: Provjera performansi i stabilnosti pri unosu 200. zapisa.

- Identifikator: FZ-7
  - Zahtjev: Sustav će omogućiti pohranu definiranog modela praćenja kao predloška za korištenje u idućim akademskim godinama.
  - Obrazloženje: Rješavanje problema "zahtjevne procedure postavljanja" koji se javlja u Excelu.
  - Način provjere: Provjera opcije "Učitaj model iz prethodne godine" pri kreiranju novog kolegija.

- Identifikator: FZ-8
  - Zahtjev: Sustav će automatski uskratiti pravo na potpis studentu koji ostvari manje od šest (6) bodova na bilo kojoj od tri (3) zadaće.
  - Obrazloženje: Automatizacija provjere specifičnog uvjeta za potpis iz Tablice 1.
  - Način provjere: Unos 5 bodova na Zadaći 1 mora rezultirati statusom "Bez potpisa".


- Identifikator: FZ-9
  - Zahtjev: Sustav će omogućiti prag od nula bodova za uvjet potpisa na oba kolokvija.
  - Obrazloženje: Usklađivanje s pravilom da kolokviji nisu uvjet za potpis, već samo za ocjenu.
  - Način provjere: Provjera dopušta li sustav potpis studentu koji ima 0 bodova na kolokvijima, a zadovoljava ostale uvjete za potpis.

- Identifikator: FZ-10
  - Prioritet: 3
  - Zahtjev: Sustav će onemogućiti predlaganje prolazne ocjene studentu koji na bilo kojem kolokviju ostvari manje od jedanaest (11) bodova.
  - Obrazloženje: Primjena pravila o minimalnih 11 bodova kao uvjeta za ocjenu (prema Tablici 1).
  - Način provjere: Unos 10 bodova na kolokviju mora blokirati generiranje prolazne ocjene.

- Identifikator: FZ-11
  - Prioritet: 3
  - Zahtjev: Sustav će omogućiti generiranje posebnog izvještaja s detaljnim bodovima po svim elementima isključivo za studente koji su ostvarili pravo na potpis.
  - Obrazloženje: Priprema podataka za nastavnike za potrebe usmenog ispita i upisa ocjena.
  - Način provjere: Provjera sadrži li generirana lista samo studente sa statusom "Potpis ostvaren".

- Identifikator: FZ-12
  - Zahtjev: Sustav će sumirati ukupno ostvarene bodove kroz svih pet (5) elemenata praćenja u jednu zbirnu vrijednost.
  - Obrazloženje: Brz uvid u ukupni uspjeh studenta (maksimalno 100 bodova).
  - Način provjere: Ručna provjera sume bodova svih 5 elemenata u odnosu na prikazani total.

