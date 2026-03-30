Visoka razina apstrakcije - jedan dijagram slučajeva korištenja korespondira jednoj funkcionalnosti i načinu na koji korisnik sudjeluje u interakciju s njom
Vrste sudionika: 
- aktivni ili pasivni (npr. jer on samo izvršava neku aktivnost/pomaže u izvođenju te aktivnosti koji INICIRA nastavnik; sustav nema nikakvu korist od tih aktivnosti, korist ima nastavnik, dok mu sustav samo pomaže u ostvarenju te koristi
- ljudski ili neljudski 
- primarni (on je glavni u izvršavanju interakcije) ili sekundarni




# VEZU INCLUDE NE STAVLJAJ U PROJEKT KOD PRIJAVLJIVANJA U SUSTAV!!!!!!
Tipa za svaki use case mora biti korisnik prijavljen, ali nemoj svaku aktivnost povezivati s tom prijavom jer bude nepregledno
Kod samih Use Caseova, stavljaj koji je to funkcionalni zahtjev (FZ-n) Naziv use casea...; stavljaj kardinalnost na vezu, kod generalizirane klase (roditelj) stavi da je apstraktna
Ako samo jedan korisnik/akter koristi slučaj korištenja, nemoj vezati s generaliziranom aplikacijom
# SLUČAJEVE KORIŠTENJA SAMO ZA NAJPRIORITETNIJE ZAHTJEVE
Ispod slučaja korištenja staviš neko obrazloženje zašto
Malo detaljnije opiši slučajeve korištenja - napravi posebnu tablicu gdje su opisani ti uvjeti?? ili unutar samog dijagrama dodaj "Open use case details" i nutra napiši pod descriptionom napiši to (info tab)
- kratki opis što se dešava u slučaju korištenja (onaj opis/obrazloženje prepiši iz funkcijskih zahtjeva; okidače, kakvo je stanje sustava nakon uspješnog izvršenja; iznimke kao postoje i kakvo je stanje ako se one pojave; koji su alternativni procesi itd.)
- kod iznimaka možeš napisati neke situacije kod kojih se slučaj korištenja izvede ne kako je po planu
- dodaš preconditions (preduvjeti) i postconditions (nakon što se taj slučaj korištenja izvrši, nastavnik je prijaveljen u sustav) koji se nalaze i <b>Details</b> tabu! ILI možeš čak u info tabu pod description
- možda ti je čak najbolje da staviš sve u description pa onda možeš na use caseu desni klik -> open specification i to screenshotati

Stvari tipa zasebno FZ unos, zasebno FZ ažuriranje, zasebno prikaz, zasebno fz brisanje možeš staviti u jedan slučaj korištenja
<b>Funkcionalne zahtjeve naknadno promjeni tak da imaš 6-7 prioriteta 1 koje bi kao odmah implementirao jer ćeš ze njih raditi use case dijagrame</b>
Dijagrame stanja i aktivnosti ćeš raditi samo za 2 (eventualno 3) zahtjeva i njih ćeš ujedno i implementirati u aplikaciji - 1 CRUD i 1 za mail slati itd.

