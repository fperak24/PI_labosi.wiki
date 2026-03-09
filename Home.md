Zadaća:
ne moraš slike imati dok delaš aplikaciju

# 1. Uvod
Kod uvoda moraš napisati točno kome je specifikacija zahtjeva napisana - osobe koje razvijaju softver: developeri, dizajneri i arhitekti softvera, te kome je softver namijenjen, odnosno koji su krajnji korisnici (ovdje nastavnici
## 1.1. Svrha
SRS dokument je detaljan prikaz, odnosno specifikacija softverskih zahtjeva buduće aplikacije. On je primarno namijenjen developerima koji će na temelju njega izrađivati samo softversko rješenje, stoga i mora detaljno obraditi sve aspekte softverskih zahtjeva kako bi se otklonile potencijalne nedoumice u razvojnome procesu.

## 1.2. Opseg
* nije za izvanredne i erasmus studente jer pruža samo jedan model praćenja, nije zamjena za ISVU
* problemska domena i kontekst primjene: praćenje rada studenata u visokoobrazovnim ustanovama
* naziv: e-model praćenja 1.0.0
* rješenje je, za sad, novo, uzevši u obzir činjenicu da se podaci o ispunjenosti kriterija modela praćenja studenata bilježe, kako u moodleu, tako i u raznim drugim programima i alatima poput excela
* softver će primarno služiti bilježenju podataka vezanim uz studetovo ispunjenje kriterija propisanim modelom praćenja
* on će također morati i pružiti svojim korisnicima, odnosno nastavnicima mogućnost definiranja kriterija modela praćenja te njihovu izmjenu
* unošenje podataka u softver će biti moguće ručno, ali i u vidu uvoza podataka izvezenih iz ISVU-a
* primjena softvera će korisnicima omogućiti lakše evidentiranje podataka o ispunjenosti uvjeta propisanim u modelu praćenja te ukloniti potrebu za istovremenim korištenjem više aplikacija i alata, neki od kojih su i vanjski

## 1.3. Definicije, akronimi i skraćenice
* ISVU (Informacijski sustav visokih učilišta) je mrežni sustav za podršku nastavi i upravljanje podacima o studentima, nastavnicima i kolegijima u Hrvatskoj, a sastoji se od modula za studente, nastavnike i referade
* Model praćenja je strukturirani dokument koji opisuje način praćenaj i ocjenjivanja studenata, odnosno kontinuirano nadziranje aktivnosti, performansi ili pristupa u određenom kontekstu i obuhvaća definirane elemente, kao što su kolokviji, zadaci i prisutnost, te bodovne skale za ocjenivanje studenata

## 1.4. Reference
## 1.5. Struktura dokumenta

# 2. Općeniti opis
## 2.1. Perspektiva proizvoda
## 2.2. Funkcije proizvoda
## 2.3. Karakteristike korisnika
## 2.4. Ograničenja
sigurnostna ograničenja tipa podaci o studentima bi morali biti sigurno pohranjeni, zaštita od neovlaštenog pristupa, usklađeno s GDPR-om
ako nema više ograničenja tipa vezano uz
## 2.5. Pretpostavke i ovisnost
ovisnost o verziji ISVU za izvoz podataka o studentima - ne smije se tipa crashati ili prestati raditi ISVU dok se importaju podaci, ako tipa makneju to se nebude moglo poslije importati u aplikaciju
## 2.5. Ostalo

# 3. Funkcionalni zahtjevi
## 3.1. Dinamika realizacije zahtjeva

# 4. Nefunkcionalni zahtjevi
## 4.1. Izgled softvera
## 4.2. Upotrebljivost softvera
## 4.3. Performanse softvera
## 4.4. Izvođenje softvera i orkuženje
## 4.5. Sigurnost i privatnost
## 4.6. Ostalo

# 5. Skice zaslona