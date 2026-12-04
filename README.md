# Opstelling JO11-4

Een eenvoudige, mobielvriendelijke webapp om per wedstrijd handmatig de opstelling
voor 4 kwarten van 15 minuten (8 vs 8) samen te stellen — geïnspireerd op de app
"Lineup: Opstelling Maken". Geen automatische generator: jij kiest zelf wie waar
staat, per kwart.

**Live:** <https://ydk72.github.io/JO11-4/>

## Functionaliteit

- Wedstrijden bewaren onder een zelfgekozen naam en datum; wissel via het
  dropdown-menu bovenaan tussen bestaande wedstrijden of maak een nieuwe aan.
  Alle wedstrijden blijven bewaard totdat je ze zelf verwijdert.
- Spelerslijst met aan-/afwezig per wedstrijd, spelers toevoegen/verwijderen.
- Eén vaste keeper (standaard Nick) die automatisch wordt ingevuld, maar per
  kwart handmatig overschreven kan worden.
- Per wedstrijd te kiezen: 4 kwarten van 15 minuten, 6 blokken van 10 minuten
  (3 per helft) of 8 blokken van 7,5 minuten (4 per helft). Wisselen kan op elk
  moment; elke nieuwe periode neemt de opstelling over van de periode die op
  dat moment liep (van 4 naar 8 wordt elk kwart dus over twee blokken gekopieerd).
- **Primaire en secundaire positie** per speler, per wedstrijd aan te passen.
  Elke nieuwe wedstrijd begint met de **standaardlijst** (knop "Bewaar als
  standaard" legt de posities van de huidige wedstrijd vast; "Terug naar
  standaard" zet een wedstrijd terug). Aanpassingen in een wedstrijd laten de
  standaardlijst en andere wedstrijden ongemoeid. Zonder keuze is een speler
  overal inzetbaar. In de
  dropdowns staat ★ bij de primaire en ☆ bij de secundaire positie, en een
  speler buiten zijn posities wordt gemarkeerd en gemeld.
- **Haalbaarheid vooraf** (onder de spelerstabel): laat per linie zien hoeveel
  geschikte spelers er zijn en meldt wanneer eerlijke speeltijd met de gekozen
  posities niet haalbaar is.
- **Sluitende lijst**: controleert of de primaire posities ongeveer naar het
  aantal plekken verdeeld zijn (bij 11 veldspelers en 1-2-3-2: 3 verdedigers,
  5 middenvelders, 3 aanvallers) en of er per linie evenveel spelers secundair
  binnenkomen als er secundair weggaan, met tips wat je moet aanpassen.
- **Genereer hele wedstrijd**: deelt alle kwarten/blokken in één keer in met de
  aanwezige spelers en de gekozen indeling. De vaste keeper blijft in de goal.
  Eerlijke speeltijd gaat voor (maximaal 1 kwart/blok verschil; wie in eerdere
  wedstrijden al het meest speelde, zit als eerste), daarna primaire en
  secundaire posities; buiten zijn posities komt een speler alleen als het niet
  anders kan en dat wordt gemeld.
- **Genereer dit kwart**: vult alleen het geselecteerde kwart/blok in, op basis
  van wat er in de eerdere kwarten/blokken staat — bedoeld voor elk rustmoment.
  De melding toont wie eruit en erin gaat en wie van positie wisselt.
- **Iedereen minstens één keer secundair**: de generator laat elke speler met een
  primaire én secundaire positie minstens 15 minuten op die secundaire positie
  spelen (bij 8 blokken twee blokken), verspreid over de wedstrijd. Eerlijke
  speeltijd blijft voorgaan; lukt het voor iemand niet, dan staat dat in de
  melding. Bij "Genereer hele wedstrijd" lukt dit met een sluitende lijst vrijwel
  altijd; per kwart genereren kijkt niet vooruit en kan er daardoor een missen.
- Van positie wisselen gebeurt bij de generator alleen op 15, 30 en 45 minuten
  (de rustmomenten). Bij 8 blokken blijven de posities daartussen staan en
  neemt een invaller de plek over van wie eruit gaat.
- Alles blijft daarna handmatig aan te passen, of opnieuw te genereren voor een
  andere variant.
- 5 formaties (standaard 1-2-3-2), per kwart/blok apart te kiezen.
- Klik-en-kies opstelling per kwart, met een "bank"-lijst van niet-opgestelde
  aanwezige spelers. Bankspelers kun je kleurcoderen (V/M/A) voor de linie
  waarvoor ze klaarstaan het volgende kwart.
- "Kopieer vorig kwart" en "Maak dit kwart leeg" als snelknoppen.
- Overzicht: gespeelde minuten per speler (huidige wedstrijd, en totalen over
  alle wedstrijden samen), en gespeelde posities per speler (totalen over
  alle wedstrijden samen).
- Alles in het Nederlands.

## Gegevens bewaren en tussen toestellen delen

De app is gekoppeld aan een gratis Firebase-project (Cloud Firestore, zonder
inlog). Elke wijziging wordt automatisch bewaard en verschijnt op elk toestel
dat dezelfde link opent (de `?team=...`-code in de URL bepaalt welke gegevens
je ziet) — er is geen aparte "opslaan"-knop nodig. Rechtsboven in de app zie je
de status: "✅ Gesynchroniseerd" betekent dat het werkt.

Werkt de synchronisatie een keer niet (geen internet, Firebase plat), dan valt
de app automatisch terug op lokale opslag in de browser — er gaat nooit iets
verloren, alleen de synchronisatie tussen toestellen ontbreekt dan tijdelijk.

<details>
<summary>Eigen Firebase-project koppelen (bijv. voor een ander team)</summary>

Dit is een eenmalige, handmatige stap die je zelf moet doen (ik kan geen
account voor je aanmaken):

1. Ga naar [console.firebase.google.com](https://console.firebase.google.com/)
   en log in met een Google-account. Klik op **"Project toevoegen"** en volg de
   stappen (Google Analytics mag je uitzetten, dat is niet nodig).
2. Klik in het nieuwe project links op **"Firestore Database"** →
   **"Database maken"**. Kies een locatie in de buurt (bijv. `eur3 (Europa)`) en
   start in **testmodus** (dat betekent: iedereen met de juiste link kan lezen
   en schrijven — dat is precies wat we willen, aangezien er geen login is).
   > Let op: testmodus verloopt na 30 dagen. Ga daarna naar het tabblad
   > **"Regels"** van de database en vervang de regels door:
   > ```
   > rules_version = '2';
   > service cloud.firestore {
   >   match /databases/{database}/documents {
   >     match /teams/{teamId} {
   >       allow read, write: if true;
   >     }
   >   }
   > }
   > ```
   > (Dit houdt de app zonder inlog werkend — de beveiliging zit in de geheime
   > link, niet in een wachtwoord. Deel de link dus alleen met mensen die
   > toegang mogen hebben.)
3. Klik links boven op het tandwiel → **"Projectinstellingen"**. Scroll naar
   **"Jouw apps"** en klik op het `</>`-icoon (Web-app toevoegen). Geef een naam
   (bijv. "opstelling") en klik op **"App registreren"**. Je krijgt nu een
   code-blokje met een object `firebaseConfig = { apiKey: ..., authDomain: ..., ... }`.
4. Open [app.js](app.js) in dit project en zoek bovenaan naar
   `const FIREBASE_CONFIG = null;`. Vervang `null` door het `firebaseConfig`-object
   dat je net hebt gekregen, bijvoorbeeld:
   ```js
   const FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "jouw-project.firebaseapp.com",
     projectId: "jouw-project",
     storageBucket: "jouw-project.appspot.com",
     messagingSenderId: "...",
     appId: "..."
   };
   ```
5. Sla op en herlaad de app. Rechtsboven verandert de status van "Lokaal" naar
   "✅ Gesynchroniseerd" zodra het lukt. De link in de adresbalk bevat nu een
   `?team=...`-code — deel die link (via de knop **"🔗 Deel-link"**) met jezelf
   op je andere toestellen, of met een mede-trainer, om dezelfde gegevens te
   zien en te bewerken.

</details>

## Lokaal bekijken

Deze app heeft geen build-stap nodig. Start bijvoorbeeld een simpele server:

```bash
python -m http.server 5545
```

en open <http://localhost:5545>.

## Op GitHub Pages zetten

1. Maak een (privé of publieke) GitHub-repository aan en push deze map ernaartoe.
2. Ga naar **Settings → Pages** van de repository, kies bij "Source" de branch
   `main` en map `/ (root)` (of `/opstelling-jo11-4` als de app niet in de
   hoofdmap van de repository staat), en sla op.
3. Na een minuut is de app bereikbaar op `https://<gebruikersnaam>.github.io/<repository>/`.
   Deel die link (met het automatisch toegevoegde `?team=...` erachter) met
   jezelf en eventuele mede-trainers.
