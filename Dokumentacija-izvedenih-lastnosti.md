# ParkingMate – Dokumentacija funkcionalnosti

## Registracija  
**Namen:**  
Omogočiti ustvarjanje osebnega računa za uporabo naprednih funkcij (plačilo, ocene, zgodovina).  

**Implementacija:**  
Obrazec pošlje `POST /api/users/`, backend shrani uporabnika in vrne JWT token.  

**Uporaba:**  
Uporabnik izpolni obrazec, po uspešni registraciji je preusmerjen na prijavo.

---

## Prijava  
**Namen:**  
Omogočiti dostop do zaščitenih funkcionalnosti s preverjanjem e-pošte in gesla.  

**Implementacija:**  
`POST /api/users/login` vrne JWT token, ki se uporablja za nadaljnje zahtevke.  

**Uporaba:**  
Uporabnik vnese podatke in je po prijavi preusmerjen na dashboard.

---

## Zemljevid parkirišč  
**Namen:**  
Vizualni prikaz parkirišč in trenutne lokacije uporabnika.  

**Implementacija:**  
React Leaflet z OpenStreetMap prikazuje markerje za vsa znana parkirišča, najbližje parkirišče je označeno zeleno.  

**Uporaba:**  
Ob odprtju strani se prikaže zemljevid z lokacijami in uporabnikovo pozicijo.

---

## Parkirišča v bližini (2 km)  
**Namen:**  
Hitro iskanje razpoložljivih parkirišč okoli uporabnika.  

**Implementacija:**  
`GET /parkingLocations/nearby/search?lat=...&lng=...` vrne parkirišča v 2 km radiju.  

**Uporaba:**  
Ob odprtju strani se prikažejo lokacije glede na trenutno pozicijo. Ročna osvežitev z gumbom 🔄.

---

## Plačilo parkirišča  
**Namen:**  
Uporabniku omogočiti spletno plačilo z izračunom trajanja in sledenjem.  

**Implementacija:**  
`POST /payments/calculate-and-pay` shrani plačilo, trajanje se prikazuje z odštevanjem.  

**Uporaba:**  
Uporabnik izbere lokacijo, tarifni razred, vnese podatke in potrdi plačilo.

---

## Aktivna plačila  
**Namen:**  
Pregled vseh trenutnih plačil z realnočasovnim odbrojevanjem.  

**Implementacija:**  
Podatki so shranjeni lokalno in sinhronizirani z backendom (Socket.IO).  

**Uporaba:**  
V ločenem razdelku so vidna vsa aktivna plačila in preostali čas.

---

## Statistika zasedenosti  
**Namen:**  
Vizualno prikazati zgodovinske podatke o zasedenosti parkirišča.  

**Implementacija:**  
Črtni graf (Recharts) prikazuje podatke pridobljene z `GET /parkingLocations/:id/logs`.  

**Uporaba:**  
Uporabnik izbere datum, graf se dinamično osveži.

---

## Filtriranje parkirišč  
**Namen:**  
Uporabniku omogočiti prikaz samo določenih vrst mest (npr. invalidska, električna).  

**Implementacija:**  
`GET /parkingLocations/parking-filter?electric=true` ipd.  

**Uporaba:**  
Označevanje filtrov samodejno osveži prikaz lokacij.

## Pregled lokacij z ocenami (Reviews)  
**Namen:**  
Uporabnikom omogočiti pregled vseh parkirnih lokacij, ki ustrezajo izbranim filtrom, ter ogledati podrobnosti in ocene posamezne lokacije.

**Implementacija:**  
Komponenta `Reviews.js` pošlje zahtevek na `GET /parkingLocations/parking-filter`, s parametri glede na filtre (`regular`, `invalid`, `electric`, `bus`). Pridobljeni podatki se prikažejo s pomočjo komponente `LocationItem`.

**Uporaba:**  
- Uporabnik vklaplja/izklaplja filtre prek checkboxov.
- Lokacije se dinamično osvežujejo glede na izbrane filtre.
- Če ni zadetkov, se prikaže obvestilo.
- Napake pri nalaganju podatkov so prikazane v rdeči barvi.

