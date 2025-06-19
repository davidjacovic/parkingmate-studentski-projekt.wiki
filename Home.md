# 1. Projektne specifikacije

## 1.1 Namen projekta

Projekt ParkingMate je prototip spletne platforme in namizne aplikacije za podporo voznikom pri iskanju prostih parkirnih mest v Ljubljani. Razvit je bil v okviru študijskega programa na Fakulteti za elektrotehniko, računalništvo in informatiko. Namen projekta je omogočiti uporabnikom enostavno iskanje parkirnih mest z informacijami o razpoložljivosti, oddaljenosti, ceni, tipu parkirišča ter enoti plačila, s čimer se zmanjšuje čas iskanja in izogiba prometni gneči v urbanem okolju.

**Skupine uporabnikov:**
- **Končni uporabniki (vozniki):** uporabljajo spletno ali mobilno aplikacijo za iskanje prostih parkirnih mest, preverjanje zasedenosti, lokacije in dodatnih informacij (npr. vrste parkirišča ali cena).
- **Upravljavci sistema (npr. občinske službe ali zasebni upravljavci parkirišč):** dodajajo, urejajo ali odstranjujejo podatke o parkirnih mestih (lokacija, kapaciteta, tip parkirišča), spremljajo statistike uporabe ter upravljajo pravice uporabnikov.
- **Razvojna ekipa:** uporablja sistem za testiranje uporabniškega vmesnika, preverjanje pravilnega delovanja filtrov, vizualizacije na zemljevidu ter povezljivosti s podatkovno bazo in zunanjimi storitvami.

## 1.2 Opis rešitve

**Rešitev vključuje:**
- **Spletno platformo** razvito v React, ki omogoča iskanje prostih parkirnih mest, prikaz razdalje do parkirišča ter dostop do informacij o tarifah, tipu parkirišča in načinu plačila.
- **Namizno aplikacijo** v Kotlin Compose, ki omogoča administracijo sistema, vključno z dodajanjem, urejanjem in brisanjem parkirnih lokacij, tarif in uporabniških podatkov.
- **Zaledno storitev (backend)**, ki upravlja s podatkovno bazo (npr. PostgreSQL) ter izpostavlja REST API za dostop do podatkov in obdelavo zahtevkov aplikacij.

**Kako rešitev naslavlja potrebe uporabnikov:**
- Voznikom omogoča hiter in pregleden dostop do informacij o prostih parkirnih mestih, s čimer se zmanjša nepotrebno iskanje in kroženje po mestu.
- Upraviteljem parkirišč nudi orodja za učinkovito upravljanje tarif, analiziranje uporabniških navad ter izboljšanje izkoriščenosti parkirnih površin.
- Sistem podpira pregled nad uporabniškimi ocenami, kar prispeva k boljši kakovosti storitve in večji zadovoljstvu uporabnikov.

## 1.3 Funkcionalne zahteve

**Ključne funkcionalnosti:**
- Prikaz parkirnih mest na območju Ljubljane
- Simulacija zasedenosti parkirnih mest v realnem času
- Prikaz uporabniku najbližjega parkirnega mesta
- Analiza pokritosti območja s številom parkirnih mest znotraj določenega radija
- Interaktivna mapa s prikazom poti do izbranega parkirišča
- Prikaz vseh parkirnih mest v okolici 2 km od uporabnika
- Graf zasedenosti posameznega parkirnega mesta
- Graf registracij uporabnikov po dnevih
- Možnost plačila parkirnega mesta skozi aplikacijo
- Zgodovina plačil
- Prikaz filtriranih parkirnih mest
- Ocene in mnenja uporabnikov (reviews) za posamezna parkirišča
- Namizna aplikacija za scraping in administracijo podatkov
- Shranjevanje podatkov v MongoDB podatkovno bazo
- Prijava in registracija uporabnika

**Sistem zahteva naslednje entitete:**
- `parking_locations`, `tariffs` – za opis posameznih parkirišč, njihovih cen in območij.
- `users` – za prijavo, registracijo in upravljanje uporabniških podatkov.
- `reviews`, `payments` – za ocene parkirišč ter zgodovino plačil.
- `GeoData` – za prikaz lokacij in poti na zemljevidu.

**Sistemske zahteve:**
- Vse aplikacije so dockerizirane z uporabo `docker-compose`.
- Podatkovna baza **MongoDB** deluje znotraj Docker omrežja.
- Backend izpostavlja REST API za povezavo z uporabniškimi vmesniki.

# 2. Celostni opis sistema

Sistem je sestavljen iz treh komponent:
- **Backend (Node.js)** – API + logika
- **Frontend (React)** – Vizualizacija
- **Namizna app (Kotlin)** – Urejanje in scraping

Komunikacija poteka prek REST API znotraj Docker omrežja.

# 3. Zunanji vmesniki

| Vmesnik      | Tip         | Opis                                                                 |
|--------------|-------------|----------------------------------------------------------------------|
| REST API     | HTTP/JSON   | Zaledna storitev izpostavlja REST API za komunikacijo s spletnim in namiznim vmesnikom. API omogoča dostop do podatkov o parkiriščih, tarifah, plačilih in uporabnikih. |
| React Leaflet| JS knjižnica | Knjižnica za interaktivni prikaz zemljevidov z uporabo OpenStreetMap. Uporablja se za prikaz lokacij parkirišč, poti in filtriranih rezultatov glede na uporabnikovo lokacijo. |
| MongoDB      | NoSQL baza  | Dokumentno orientirana podatkovna baza za shranjevanje informacij o parkiriščih, uporabnikih, plačilih, ocenah in geografskih podatkih. Omogoča učinkovito iskanje in filtriranje geolokacijskih podatkov. |

# 4. Ne-funkcionalne zahteve

- Vse storitve so dockerizirane.
- Modularna koda omogoča nadaljnji razvoj.

# 5. Predpostavke in odvisnosti

- Sistem temelji na informacijah o parkiriščih, pridobljenih s spletne strani **lpt.si** (Ljubljanski potniški promet).
- Uporabniški sistem **ne ločuje vlog** – vsi uporabniki imajo enak dostop; ni posebnega administratorja.


