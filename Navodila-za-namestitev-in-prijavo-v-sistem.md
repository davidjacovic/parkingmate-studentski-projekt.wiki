
# 1. Spletna stran

## 1.1 Vzpostavitev spletne strani

Najprej si prenesite GitHub projekt:

```bash
git clone https://github.com/davidjacovic/parkingmate-studentski-projekt.git
cd parkingmate-studentski-projekt
```

Nato v terminalu zaženite naslednje ukaze, ki bodo zagnali spletno stran:

```bash
docker-compose build
docker-compose up 
```

Spletna stran bo nato dostopna na naslovu [http://localhost:3000/](http://localhost:3000/).

## 1.2 Prijava uporabnika in/ali administratorja

Uporabnik se lahko prijavi s svojim uporabniškim imenom in geslom.

Če še nima računa, ga lahko hitro ustvari s klikom na gumb »Registrirajte se tukaj« ali na gumb »Registracija« v zgornjem desnem kotu strani.

## 1.3 Kaj lahko uporabnik počne po uspešni prijavi?

Po uspešni prijavi se uporabniku na začetni strani prikaže interaktivni **zemljevid Ljubljane**, ki prikazuje razpoložljiva parkirišča. Na desni strani zemljevida so na voljo filtri za prikaz:

- Redna parkirna mesta  
- Parkirna mesta za invalide  
- Električna parkirna mesta  
- Parkirna mesta za avtobuse  

Na isti strani je na voljo tudi **tabelarični prikaz zasedenosti** vseh parkirišč. Klik na ime parkirišča odpre stran s podrobnostmi: opis, trenutna zasedenost, cenik, navigacija od uporabnikove lokacije do parkirišča ter grafični prikaz zasedenosti skozi čas s filtri.

Podobne podrobnosti se prikažejo tudi, če uporabnik klikne na **marker** na zemljevidu in nato na gumb »Podrobnosti«.

Dodatne možnosti na začetni strani:

- »Parkirišča v bližini« – prikazuje zemljevid s parkirišči v radiju 2 km.  
- »Analiza pokritosti« – prikazuje zemljevid z analizo pokritosti.  
- »Status zasedenosti« – prikazuje trenutno zasedenost parkirišč.

V zgornjem desnem kotu so na voljo naslednji gumbi:

- **Profil uporabnika** – ogled profila, dodajanje avatarja, spreminjanje podatkov, zgodovina plačil in statistika.  
- **Plačaj** – omogoča vnos ure, parkirišča in registrske tablice ter izvedbo plačila s prikazom preostalega časa.  
- **Mnenja** – objava recenzij parkirišč.  
- **Odjava** – odjava iz sistema.

## 1.4 Kaj lahko administrator počne po prijavi?

Administrator lahko **dodaja, briše in spreminja podatke**.

### Dovoljenja:

- **Uporabniki in mnenja** – možno je **brisanje**, ne pa tudi dodajanje ali spreminjanje.  
- **Tarife in parkirišča** – možno je **dodajanje, brisanje in spreminjanje**.  

Poleg tega ima administrator dostop do različnih **statistik**, kot so:

- Statistika uporabnikov  
- Statistika plačil  
- Statistika parkirišč

# 2. Namizna aplikacija

## 2.1 Vzpostavitev namizne aplikacije za administratorja

Administrator odpre projekt v IDE-ju (npr. IntelliJ IDEA) in zažene datoteko `main.kt`.

## 2.2 Funkcionalnosti aplikacije po zagonu

Administrator lahko **dodaja, briše in spreminja** vse podatke v podatkovni bazi.

Z gumbom »ParkingLocation« se na levi strani prikaže gumb »Scraper«, ki sproži postopek zbiranja podatkov. Po nekaj sekundah lahko administrator s klikom na »Upload All to DB« naloži zbrane podatke v bazo.
