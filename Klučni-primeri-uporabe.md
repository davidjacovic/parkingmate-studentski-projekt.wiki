# Ključni primeri uporabe

V nadaljevanju je predstavljenih pet najpogostejših načinov uporabe aplikacije ParkingMate, ki omogočajo uporabnikom interakcijo s platformo za iskanje in upravljanje parkirnih mest v Ljubljani. Vsak primer je strukturiran kot tutorial: vključuje cilj uporabnika, korake uporabe ter rezultat.

### Primer 1: Prijava v sistem

**Kaj želi uporabnik narediti:**  
Dostopati do funkcionalnosti sistema (npr. pregled parkirišč, plačilo, ocene).
**Koraki izvedbe:**
1. Na začetni strani klikne na »Prijava« ali »R«.
2. Pri registraciji izpolni naslednja polja:
   - Ime
   - Priimek
   - Uporabniško ime
   - E-naslov
   - Geslo
   - Telefonska številka
   - Registrska tablica vozila
   - Številka kreditne kartice *(opcijsko)*
3. Po potrditvi obrazca se uporabniški račun ustvari.
4. Pri naslednjih prijavah se vpiše z uporabniškim imenom in geslom.
5. Po uspešni prijavi je preusmerjen na uporabniški nadzorni panel.

**Rezultat:**  
Uporabnik lahko dostopa do zemljevida, pregleda zgodovino plačil, oddaja ocene in uporablja filtriranje parkirnih mest.

### Primer 2: Iskanje prostega parkirnega mesta

**Kaj želi uporabnik narediti:**  
Najti najbližje prosto parkirišče v svoji okolici.
**Koraki izvedbe:**
1. Uporabnik mora biti prijavljen v sistem.
2. Sistem pridobi uporabnikovo lokacijo in samodejno prikaže najbližje parkirno mesto.
3. Uporabnik klikne na gumb »Parkirišča v bližini«.
4. Prikaže se interaktivni zemljevid z označenimi prostimi parkirišči v radiju 2 km.
5. Uporabnik lahko klikne na posamezno parkirišče za več informacij.

**Rezultat:**  
Uporabnik vidi najbližje parkirišče ter s pomočjo gumba dostopa do zemljevida s prikazom vseh prostih parkirnih mest v krogu 2 km. 

### Primer 3: Plačilo parkirnine prek aplikacije

**Kaj želi uporabnik narediti:**  
Plačati parkirnino za izbrano parkirišče.
**Koraki izvedbe:**
1. Uporabnik klikne na gumb »Plačaj parking«.
2. Izbere parkirišče, ki ga želi plačati (ime parkirnega mesta), vnese podatke o kreditni kartici, registrsko tablico in izbere trajanje parkiranja v urah.
3. S klikom na gumb »Plačaj« potrdi in izvede plačilo.
4. Uporabnik prejme informacijo o trajanju plačila, zapis pa se shrani v zgodovino plačil.

**Rezultat:**  
Parkirnina je uspešno plačana. Uporabniku se prikaže potrditveno sporočilo, plačilo pa se zabeleži v zgodovini plačil v sistemu.
### Primer 4: Dodajanje novega parkirišča (namizna aplikacija)

**Kaj želi uporabnik narediti:**  
Upravitelj doda novo parkirišče v sistem prek administrativnega orodja.

**Koraki izvedbe:**
1. V namizni aplikaciji izbere entiteto »ParkingLocation«.
2. Privzeto se odpre obrazec za vnos podatkov.
3. Izpolni naslednja polja: ime, naslov, opis, koordinate parkirišča ter način dostopa do lokacije.
4. Klikne na gumb »Add Tariff«.
5. Izpolni podatke za tarifo: tip tarife, trajanje, tip vozila, cena, enota cene.
6. Klikne na gumb »Save«.

**Rezultat:**  
Novo parkirišče skupaj z ustrezno tarifo je shranjeno v bazo MongoDB in postane vidno na zemljevidu v spletni aplikaciji.

### Primer 5: Scrape in uvoz podatkov v bazo

**Kaj želi uporabnik narediti:**  
Uvoziti aktualne podatke o parkiriščih z javnega vira (npr. lpt.si).

**Koraki izvedbe:**
1. V namizni aplikaciji izbere zavihek »ParkingLocation«.
2. Na levi strani klikne na gumb »Scraper«.
3. Počaka nekaj sekund, da se pridobljeni podatki izpišejo v pregledni tabeli.
4. Klikne na gumb »Upload All to DB«.
5. Počaka, da se postopek zaključi (nekaj sekund).
6. Sistem prikaže potrditveno sporočilo o uspešnem shranjevanju podatkov.

**Rezultat:**  
Novi podatki o parkiriščih so uspešno shranjeni v bazo MongoDB in so takoj na voljo za prikaz v spletni aplikaciji.


