# REALCITY 🏙️
### Ultra-realistische 3D citybuilder voor het web

**RealCity** is een browsergebaseerde citybuilder met als einddoel een diepgaande, geloofwaardige stadsimulatie. De ambitie is om de bouwvrijheid, verkeerssimulatie, stadsdiensten, economie en visuele kwaliteit van moderne grote citybuilders te benaderen.

> **Ontwerpkeuze: A — Ultra-realistisch.** RealCity kiest voor geloofwaardige schaal, verkeer, gebouwen, infrastructuur en simulaties. Nieuwe functies moeten niet alleen mooi ogen, maar ook logisch samenwerken.

- **Live game:** https://onafhankelijk.github.io/RealCity/
- **Repository:** https://github.com/Onafhankelijk/RealCity
- **Status:** vroege prototypefase — de roadmap hieronder beschrijft het beoogde eindproduct, niet functies die allemaal al bestaan.

---

# Inhoud

1. [Huidige versie](#huidige-versie)
2. [Ontwikkelprincipes](#ontwikkelprincipes)
3. [Roadmap: 10 grote stappen](#roadmap-10-grote-stappen)
   - [01 — Wereld en terrein](#01--wereld-en-terrein)
   - [02 — Professioneel wegennetwerk](#02--professioneel-wegennetwerk)
   - [03 — Gebouwen en zonering](#03--gebouwen-en-zonering)
   - [04 — Verkeerssimulatie](#04--verkeerssimulatie)
   - [05 — Openbaar vervoer](#05--openbaar-vervoer)
   - [06 — Stadsdiensten en nutsvoorzieningen](#06--stadsdiensten-en-nutsvoorzieningen)
   - [07 — Economie en gemeentebestuur](#07--economie-en-gemeentebestuur)
   - [08 — Bevolking en levenssimulatie](#08--bevolking-en-levenssimulatie)
   - [09 — Grafische kwaliteit en geluid](#09--grafische-kwaliteit-en-geluid)
   - [10 — Grote steden, opslag en release](#10--grote-steden-opslag-en-release)
4. [Technische architectuur](#technische-architectuur)
5. [Werkwijze en kwaliteitscontrole](#werkwijze-en-kwaliteitscontrole)
6. [Lokaal starten](#lokaal-starten)

---

# Huidige versie

RealCity is nog een prototype. De huidige basis bevat onder andere:

- Een 3D-scène met camera die kan draaien, verschuiven en zoomen.
- Een groen terrein met bomen en een zichtbaar bouwgebied.
- Een tegelgebaseerd bouwsysteem.
- Wegen, woningen, winkels, industrie en parken.
- Een rivierstrook en eenvoudige verhoogde wegdelen als brugconcept.
- Een eenvoudig budget, inwonertal, gelukspercentage en dagteller.
- Een basisverkeerssysteem met eenvoudige voertuigen.
- Een pauzeknop en een optie om een nieuwe stad te starten.

Dit is nadrukkelijk nog geen volledige stadsimulatie. Verschillende onderdelen zijn voorlopig visueel of vereenvoudigd. De volgende ontwikkelstappen moeten deze systemen betrouwbaar, uitbreidbaar en onderling verbonden maken.

# Ontwikkelprincipes

1. **Eerst correct, daarna mooi.** Simulaties en bouwregels moeten betrouwbaar werken voordat er veel visuele details bijkomen.
2. **Systemen werken samen.** Wegen beïnvloeden bereikbaarheid; bereikbaarheid beïnvloedt verkeer, werk, winkels en de waarde van locaties.
3. **Schaal moet geloofwaardig zijn.** Gebouwen, voertuigen, wegen en mensen moeten dezelfde wereldschaal gebruiken.
4. **De speler houdt controle.** Bouwgereedschappen moeten voorspelbaar zijn, met duidelijke kosten, feedback en ongedaan maken waar mogelijk.
5. **Prestaties zijn een functie.** Een grote stad moet speelbaar blijven door slimme updates, detailniveaus en efficiënte rendering.
6. **Geen nepfunctionaliteit.** Een functie is pas af wanneer ze werkt, getest is en correct in de interface wordt uitgelegd.

---

# Roadmap: 10 grote stappen

De stappen zijn bewust groot. Iedere stap bestaat uit kleinere onderdelen. We ronden een onderdeel af, testen het en verbeteren het voordat we op de volgende grote stap vertrouwen.

## 01 — Wereld en terrein

<details>
<summary>Ontwikkelstatus van stap 1</summary>

**Huidige release: 1.1 — eerste hoogtekaart**

- [x] Deterministische hoogtefunctie toegevoegd.
- [x] Centrale bouwzone vlak gehouden zodat het bestaande tegelbouwsysteem blijft bruikbaar.
- [x] Buiten de bouwzone geleidelijke glooiingen en heuvels toegevoegd.
- [x] Terrein opgebouwd uit een fijnere 3D-mesh met berekende oppervlaknormalen.
- [x] Gras-/bodemdetails en bomen volgen de hoogte van het terrein.
- [ ] Terreinbewerkingsgereedschap (omhoog, omlaag en egaliseren).
- [ ] Bouwbaarheid op hellingen controleren.
- [ ] Water en oevers laten aansluiten op hoogteverschillen.
- [ ] Chunking en prestatie-optimalisatie voor grotere werelden.

**Let op:** dit is de eerste visuele hoogtekaart. De bestaande bouwzone is bewust vlak gehouden; vrij terrein bewerken, echte terreinregels en volledige hoogte-integratie met wegen zijn nog niet gebouwd. Deze release is pas afgerond na een browsercontrole.

</details>

**Doel:** van een vlak bouwveld naar een grote, geloofwaardige wereld waarin de speler zelf een geschikte bouwlocatie kan kiezen.

### 1.1 Wereldformaat en schaal
- Ontwerp een configureerbaar speelgebied dat later kan worden uitgebreid.
- Leg één consistente schaal vast voor terrein, wegen, gebouwen en voertuigen.
- Gebruik een wereldcoördinaat-systeem zodat objecten niet afhankelijk zijn van één klein tegelveld.
- Verdeel de wereld intern in stukken (chunks) zodat alleen relevante delen actief hoeven te zijn.
- Maak onderscheid tussen de zichtbare wereldgrens en de grens van het gebied dat de speler kan bebouwen.

### 1.2 Hoogte en reliëf
- Vervang het volledig vlakke terrein door een hoogtekaart.
- Ondersteun vlaktes, glooiende heuvels, hellingen en dalen.
- Voeg gereedschappen toe om terrein omhoog, omlaag en vlak te maken.
- Toon vooraf hoe terreinwerk de grond verandert en wat het kost.
- Voorkom onmogelijke hellingen voor wegen en gebouwen.

### 1.3 Water en natuurlijke omgeving
- Maak wateroppervlakken met een duidelijke oever en zichtbare diepte-indruk.
- Laat rivieren en meren logisch aansluiten op het terrein.
- Voeg verschillende grond- en vegetatietypen toe, zoals gras, zand, rots en bosgrond.
- Plaats bomen, struiken en rotsen als losse objecten of efficiënte groepen.
- Bereid oevers, bruglocaties en overstromingsgebieden voor op latere simulaties.

### 1.4 Bouwbaarheid
- Laat de speler zien welke grond bebouwbaar is.
- Maak hellings- en waterregels zichtbaar voordat een gebouw wordt geplaatst.
- Ondersteun het verwijderen van bomen en het egaliseren van bouwgrond.
- Laat de speler terreinwerk terugdraaien zolang dat veilig kan.

**Acceptatiecriteria**
- De speler kan de camera over een grotere wereld bewegen.
- Terrein heeft zichtbare hoogteverschillen.
- Water, oevers en vegetatie zijn visueel van elkaar te onderscheiden.
- Bouwen op ongeschikte hellingen of in water wordt correct geweigerd of vraagt om passend terreinwerk.
- De wereld blijft soepel renderen wanneer een groot deel zichtbaar is.

## 02 — Professioneel wegennetwerk

**Doel:** wegen worden een flexibel netwerk in plaats van losse vierkante tegels.

### 2.1 Wegtekenen
- Maak wegen die de speler met muisbewegingen kan tekenen.
- Ondersteun rechte stukken, bochten en vloeiende gebogen trajecten.
- Laat de speler tijdens het tekenen de richting en vorm aanpassen.
- Voeg een voorbeeldweergave toe voordat de weg definitief wordt geplaatst.
- Toon aanlegkosten en eventuele terreinwerkzaamheden.

### 2.2 Wegtypen
- Smalle woonstraten, normale stadswegen en brede hoofdwegen.
- Eenrichtingswegen en tweerichtingswegen.
- Landwegen, stedelijke wegen en snelwegen.
- Op- en afritten, viaducten en tunnels.
- Verschillende wegprofielen met rijstroken, stoepen, bermen en middenbermen.

### 2.3 Kruispunten en aansluitingen
- Herken automatisch waar wegen elkaar kruisen.
- Maak T-splitsingen, vierarmige kruispunten en rotondes.
- Verbind wegsegmenten zonder zichtbare gaten of overlappende wegdelen.
- Ondersteun verkeerslichten, stopborden en voorrang.
- Maak kruispunten aanpasbaar zonder het hele wegennet opnieuw te bouwen.

### 2.4 Bruggen en tunnels
- Laat wegen water en andere obstakels kruisen.
- Ondersteun hoogteverschillen en aanloophellingen.
- Controleer of bruggen en tunnels voldoende ruimte hebben.
- Verbind brugdelen vloeiend met normale wegen.

### 2.5 Wegbeheer
- Voeg onderhoudskosten en wegkwaliteit toe.
- Maak wegwerkzaamheden en tijdelijke afsluitingen mogelijk.
- Toon verkeersintensiteit en knelpunten op een informatielaag.

**Acceptatiecriteria**
- Wegen kunnen in rechte en gebogen vormen worden aangelegd.
- Aansluitingen sluiten visueel en technisch op elkaar aan.
- Kruispunten herkennen hun aangesloten wegen.
- Verkeerssimulatie kan later de rijstroken en verbindingen uit dit wegennet gebruiken.
- De speler ziet kosten en plaatsingsproblemen voordat een weg wordt bevestigd.

## 03 — Gebouwen en zonering

**Doel:** een stad groeit op basis van zones, vraag en bereikbaarheid, met gebouwen die geloofwaardig op hun kavels passen.

### 3.1 Zonering
- Maak woon-, winkel- en industriegebieden.
- Ondersteun verschillende dichtheden, van vrijstaande woningen tot hoogbouw.
- Laat de speler zones tekenen over meerdere kavels.
- Toon welke kavels bereikbaar zijn via een geldige weg.
- Laat de vraag naar verschillende zones de ontwikkeling beïnvloeden.

### 3.2 Kavels en gebouwplaatsing
- Verdeel zones in bouwbare kavels.
- Laat gebouwen zich aanpassen aan de vorm en grootte van een kavel.
- Houd rekening met wegfront, terreinhelling en beschikbare ruimte.
- Voorkom dat gebouwen elkaar overlappen of op wegen verschijnen.
- Ondersteun hoekgebouwen en kavels met afwijkende vormen.

### 3.3 Gebouwvariatie
- Maak meerdere gebouwmodellen per zone en dichtheid.
- Varieer gevels, daken, kleuren, verdiepingen en bouwstijlen.
- Gebruik herkenbare architectuur voor verschillende regio's.
- Laat gebouwen visueel veranderen wanneer ze worden verbeterd of uitgebreid.
- Houd gebouwonderdelen modulair zodat nieuwe modellen kunnen worden toegevoegd.

### 3.4 Gebouwinformatie
- Toon naam, type, niveau, bewoners of werknemers en onderhoudskosten.
- Toon waarom een gebouw wel of niet ontwikkelt.
- Laat gebouwen leegstaan, groeien, achteruitgaan of verdwijnen wanneer omstandigheden veranderen.
- Geef de speler duidelijke redenen voor problemen, zoals slechte bereikbaarheid of hoge kosten.

**Acceptatiecriteria**
- Zones kunnen eenvoudig worden ingetekend en aangepast.
- Gebouwen verschijnen alleen op geldige kavels.
- Er is voldoende visuele variatie.
- Gebouwen reageren op bereikbaarheid en de vraag naar ruimte.
- De speler kan de belangrijkste informatie van een gebouw bekijken.

## 04 — Realistische verkeerssimulatie

**Doel:** verkeer bestaat uit voertuigen met een bestemming en route, niet uit auto's die willekeurig rondrijden.

### 4.1 Verkeersnetwerk
- Zet wegsegmenten om in een netwerk van verbindingen en rijstroken.
- Leg per rijstrook de rijrichting en toegestane bewegingen vast.
- Herken afsluitingen, kruispunten, invoegstroken en afslaande bewegingen.
- Bereken routes tussen startpunt en bestemming.
- Herbereken routes wanneer wegen worden aangepast of afgesloten.

### 4.2 Voertuigen en verkeersregels
- Geef voertuigen een route, snelheid en gewenste rijstrook.
- Laat voertuigen afstand houden en reageren op voorliggers.
- Laat ze stoppen voor rood licht, voorrang en blokkades.
- Ondersteun afslaan, invoegen en wisselen van rijstrook.
- Voorkom botsingen en onmogelijke bewegingen.

### 4.3 Verkeersvraag
- Laat inwoners naar werk, winkels, scholen en voorzieningen reizen.
- Laat bedrijven goederen ontvangen en verzenden.
- Laat verkeer ontstaan uit echte activiteiten in de stad.
- Maak onderscheid tussen lokaal verkeer en doorgaand verkeer.
- Laat de hoeveelheid verkeer meegroeien met de stad.

### 4.4 Voetgangers en fietsers
- Voeg stoepen, oversteekplaatsen en fietspaden toe.
- Laat voetgangers bestemmingen bereiken via een eigen netwerk.
- Laat fietsers gebruikmaken van toegestane routes.
- Maak veilige en onveilige oversteekplaatsen zichtbaar.

### 4.5 Analyse
- Toon verkeersdrukte per weg.
- Toon gemiddelde reistijd en wachttijd.
- Identificeer files en geblokkeerde kruispunten.
- Geef informatie over de oorzaak van verkeersproblemen.

**Acceptatiecriteria**
- Voertuigen hebben een bestemming en een berekende route.
- Verkeerslichten en voorrangsregels beïnvloeden hun gedrag.
- Files ontstaan door verkeersdrukte en netwerkproblemen.
- De speler kan zien waar en waarom opstoppingen ontstaan.
- Het systeem blijft efficiënt bij veel verkeer.

## 05 — Openbaar vervoer

**Doel:** inwoners kunnen realistische reizen maken met openbaar vervoer en de speler kan een samenhangend vervoersnetwerk plannen.

### 5.1 Haltes en lijnen
- Plaats bushaltes, tramhaltes en stations.
- Teken lijnen langs wegen of spoor.
- Stel haltes en de volgorde daarvan in.
- Toon de route en richting van iedere lijn.
- Laat de speler lijnen aanpassen, pauzeren of verwijderen.

### 5.2 Vervoerstypen
- Bussen op gewone wegen.
- Trams op tramsporen.
- Treinen op spoorlijnen.
- Metro op ondergrondse of verhoogde trajecten.
- Later eventueel veerboten en andere vervoersvormen.

### 5.3 Dienstregeling
- Stel voertuigfrequentie en capaciteit in.
- Laat voertuigen op routes rijden en bij haltes stoppen.
- Laat reizigers wachten, instappen en overstappen.
- Bereken drukte op haltes en in voertuigen.
- Toon exploitatiekosten en inkomsten.

### 5.4 Reisinformatie
- Toon waar inwoners vandaan komen en naartoe reizen.
- Toon overstappen en bereikbaarheid van wijken.
- Maak duidelijk welke wijken slecht openbaar vervoer hebben.
- Laat openbaar vervoer autoverkeer verminderen wanneer het een bruikbaar alternatief biedt.

**Acceptatiecriteria**
- De speler kan een lijn tekenen en voertuigen eraan toewijzen.
- Voertuigen volgen de lijn en stoppen bij de juiste haltes.
- Reizigers kunnen instappen en overstappen.
- Kosten, capaciteit en gebruik zijn inzichtelijk.
- Openbaar vervoer beïnvloedt aantoonbaar de bereikbaarheid en verkeersdrukte.

## 06 — Stadsdiensten en nutsvoorzieningen

**Doel:** de stad heeft werkende voorzieningen die inwoners nodig hebben en die de speler financieel en ruimtelijk moet plannen.

### 6.1 Elektriciteit
- Plaats energiecentrales en aansluitingen.
- Verbind gebouwen via een elektriciteitsnet.
- Toon welke gebieden stroom hebben.
- Bereken productie, verbruik en tekorten.
- Voeg verschillende energiebronnen toe.

### 6.2 Water en riolering
- Maak waterproductie, waterleidingen en afvalwaterafvoer.
- Verbind gebouwen met het netwerk.
- Toon capaciteit, verbruik en eventuele lekkages of storingen.
- Laat waterkwaliteit en vervuiling gevolgen hebben.

### 6.3 Afval
- Laat gebouwen afval produceren.
- Plaats afvalinzameling en verwerkingslocaties.
- Maak afvalroutes en capaciteit inzichtelijk.
- Laat onvoldoende verwerking leiden tot problemen.

### 6.4 Hulpdiensten
- Politie voor veiligheid en incidenten.
- Brandweer voor branden en bereikbaarheid.
- Gezondheidszorg voor ziekenhuizen en ambulances.
- Begraafplaatsen en uitvaartvoorzieningen waar nodig.
- Laat reistijd en capaciteit de effectiviteit bepalen.

### 6.5 Onderwijs en openbare ruimte
- Basisscholen, middelbare scholen en universiteiten.
- Bibliotheken, sportlocaties en recreatie.
- Parken en andere openbare voorzieningen.
- Laat bereikbaarheid en capaciteit bepalen hoeveel inwoners er gebruik van kunnen maken.

**Acceptatiecriteria**
- Gebouwen verbruiken en ontvangen nutsvoorzieningen.
- Tekorten worden zichtbaar en hebben begrijpelijke gevolgen.
- Hulpdiensten kunnen bestemmingen bereiken.
- Voorzieningen hebben capaciteit, bereik en onderhoudskosten.
- Informatielagen laten de dekking en problemen zien.

## 07 — Economie en gemeentebestuur

**Doel:** de speler bestuurt een gemeente met inkomsten, uitgaven, bedrijven, banen en keuzes met gevolgen op lange termijn.

### 7.1 Gemeentelijke begroting
- Belastingen op woningen, winkels en industrie.
- Inkomsten uit diensten en gemeentelijke activiteiten.
- Uitgaven aan personeel, onderhoud, energie en gebouwen.
- Periodieke begrotingsrapporten.
- Een overzicht van inkomsten, uitgaven en saldo.

### 7.2 Bedrijven en banen
- Laat winkels goederen verkopen aan inwoners.
- Laat industrie grondstoffen verwerken en producten leveren.
- Laat bedrijven werknemers nodig hebben.
- Laat bereikbaarheid en geschikte locaties de vestiging beïnvloeden.
- Maak onderscheid tussen werkgelegenheid per sector.

### 7.3 Goederen en handel
- Laat bedrijven goederen vervoeren.
- Ondersteun import en export.
- Laat vrachtverkeer gebruikmaken van wegen en eventueel spoor.
- Toon tekorten, overschotten en logistieke knelpunten.

### 7.4 Beleid
- Belastingen en subsidies.
- Budgetten voor diensten.
- Investeringen in infrastructuur.
- Beleidskeuzes met voordelen, kosten en mogelijke nadelen.
- Laat beleidswijzigingen pas na verloop van tijd effect hebben.

### 7.5 Financiële waarschuwingen
- Waarschuw bij structurele tekorten.
- Toon welke onderdelen de meeste kosten veroorzaken.
- Geef inzicht in de gevolgen van nieuwe gebouwen en diensten.
- Voorkom dat geld zomaar verandert zonder duidelijke bron.

**Acceptatiecriteria**
- De gemeentekas verandert door verklaarbare inkomsten en uitgaven.
- Bedrijven hebben werknemers en goederenstromen.
- De speler kan begroting en belastingen aanpassen.
- Beleidskeuzes hebben meetbare gevolgen.
- Financiële informatie is controleerbaar en begrijpelijk.

## 08 — Bevolking en levenssimulatie

**Doel:** inwoners zijn meer dan een getal. Ze vormen huishoudens, wonen ergens, werken, reizen en reageren op de kwaliteit van de stad.

### 8.1 Inwoners en huishoudens
- Geef inwoners een woonadres en basisgegevens.
- Maak huishoudens met verschillende groottes.
- Ondersteun leeftijdsgroepen en levensfasen.
- Laat inwoners verhuizen wanneer woningen beschikbaar of ongeschikt worden.
- Houd rekening met groei en vertrek.

### 8.2 Dagelijkse routines
- Inwoners reizen van huis naar werk of school.
- Ze bezoeken winkels, diensten en recreatie.
- Reizen vinden plaats op verschillende momenten van de dag.
- Routes kunnen veranderen door files, afsluitingen en openbaar vervoer.
- De simulatie mag voor prestaties groepen inwoners samenvatten, zolang de uitkomsten logisch blijven.

### 8.3 Werk en opleiding
- Inwoners hebben verschillende opleidingsniveaus.
- Banen vragen om passende vaardigheden.
- Onderwijs beïnvloedt de beschikbare beroepsbevolking.
- Werkloosheid en personeelstekorten beïnvloeden huishoudens en bedrijven.

### 8.4 Levenskwaliteit
- Woningkosten en beschikbaarheid.
- Geluid, luchtkwaliteit en vervuiling.
- Veiligheid en gezondheid.
- Bereikbaarheid van werk, onderwijs en voorzieningen.
- Groen, recreatie en openbare ruimte.

### 8.5 Bevolkingsontwikkeling
- Geboorte, ouder worden en overlijden op een abstract en respectvol simulatiemodel.
- Verhuizingen tussen wijken en van buiten de stad.
- Verschillende huishoudens kunnen verschillende woonwensen hebben.
- De speler kan bevolkingsopbouw en tevredenheid analyseren.

**Acceptatiecriteria**
- Inwoners en huishoudens zijn gekoppeld aan woningen.
- Werk, onderwijs en voorzieningen beïnvloeden dagelijkse reizen.
- Veranderingen in de stad beïnvloeden tevredenheid en verhuisgedrag.
- De speler kan bevolkingsgegevens per wijk bekijken.
- De simulatie gebruikt efficiënte aggregatie wanneer individuele details niet zichtbaar hoeven te zijn.

## 09 — Grafische kwaliteit en geluid

**Doel:** de stad ziet er overtuigend uit en geeft duidelijke visuele feedback, zonder dat de prestaties onbruikbaar worden.

### 9.1 Materialen en modellen
- Gebruik consistente modellen voor wegen, gebouwen, voertuigen en vegetatie.
- Voeg realistische materialen toe voor asfalt, beton, glas, baksteen, water en grond.
- Gebruik details op gebouwen zonder onnodig veel polygonen.
- Maak varianten voor verschillende bouwstijlen en regio's.
- Zorg voor correcte schaal, schaduwen en plaatsing.

### 9.2 Licht en tijd
- Maak een dag- en nachtcyclus.
- Laat zonrichting en lichtkleur veranderen.
- Voeg straatverlichting en gebouwverlichting toe.
- Zorg dat verlichting de leesbaarheid van de stad niet vermindert.
- Ondersteun instelbare tijdsnelheid.

### 9.3 Weer en seizoenen
- Regen, bewolking, mist en sneeuw als afzonderlijke weereffecten.
- Laat natte wegen en zichtbaarheid veranderen.
- Laat seizoenen invloed hebben op vegetatie en sfeer.
- Houd weersimulatie uitbreidbaar zodat latere gameplay-effecten mogelijk zijn.

### 9.4 Animatie en geluid
- Animaties voor voertuigen, voetgangers en machines.
- Omgevingsgeluid per locatie, zoals verkeer, parken en industrie.
- Geluid moet passen bij de zichtbare activiteit.
- Voeg volumeregeling en opties voor uitschakelen toe.

### 9.5 Informatielagen en interface
- Duidelijke bouwmenu's en selectievensters.
- Informatielagen voor verkeer, geluid, vervuiling, water, stroom en diensten.
- Grafieken voor bevolking, economie en verkeer.
- Tooltips met uitleg en concrete oorzaken van problemen.
- Toegankelijke bediening met muis en toetsenbord.

**Acceptatiecriteria**
- De stad heeft herkenbare materialen, verlichting en animaties.
- De speler kan dag, nacht en weersomstandigheden ervaren.
- Informatielagen zijn duidelijk en bruikbaar.
- Grafische effecten kunnen worden beperkt voor tragere computers.
- Visuele verbeteringen veroorzaken geen onnodige prestatieproblemen.

## 10 — Grote steden, opslag en release

**Doel:** RealCity wordt een stabiele, uitbreidbare game waarin spelers grote steden kunnen bouwen, opslaan en later verder spelen.

### 10.1 Grote werelden
- Laad wereldonderdelen alleen wanneer ze nodig zijn.
- Gebruik detailniveaus (LOD) voor gebouwen, bomen en voertuigen.
- Verminder updates voor objecten buiten beeld.
- Gebruik efficiënte groepen voor herhaalde modellen.
- Meet prestaties met kleine, middelgrote en grote teststeden.

### 10.2 Opslaan en laden
- Sla wegen, gebouwen, zones, terrein en instellingen op.
- Sla de gemeentelijke begroting, bevolking en simulatiestatus op.
- Gebruik een versieformaat voor opgeslagen steden.
- Controleer gegevens bij het laden en meld beschadigde bestanden begrijpelijk.
- Maak meerdere save-slots en een export-/importoptie.

### 10.3 Gebruiksgemak
- Ongedaan maken en opnieuw uitvoeren.
- Kopiëren, verplaatsen en verwijderen van objecten.
- Bouwblauwdrukken en herbruikbare ontwerpen.
- Duidelijke bevestigingen bij grote of onomkeerbare acties.
- Tutorial en uitleg voor nieuwe spelers.

### 10.4 Betrouwbaarheid en testen
- Test bouwen, slopen, opslaan en laden.
- Test wegverbindingen, routes en kruispunten.
- Test economie bij groei en krimp.
- Test simulaties met veel voertuigen en inwoners.
- Controleer foutmeldingen en herstelmogelijkheden.

### 10.5 Uitbreidbaarheid en release
- Maak systemen modulair zodat nieuwe vervoersmiddelen en gebouwen kunnen worden toegevoegd.
- Documenteer hoe nieuwe modellen en content worden toegevoegd.
- Houd instellingen en prestaties aanpasbaar.
- Publiceer versies met duidelijke wijzigingsnotities.
- Bewaar een stabiele versie wanneer experimentele functies worden getest.

**Acceptatiecriteria**
- Een stad kan worden opgeslagen, afgesloten en later correct worden geladen.
- Grote steden blijven speelbaar op de ondersteunde apparaten.
- Belangrijke systemen hebben testscenario's.
- Fouten leiden niet onnodig tot verlies van een opgeslagen stad.
- Nieuwe content kan worden toegevoegd zonder de hele game te herschrijven.

---

# Technische architectuur

De huidige prototypeversie gebruikt Three.js en vanilla JavaScript. Naarmate de game groeit, moet de code worden opgesplitst in losse systemen. Een mogelijke doelstructuur:

```text
RealCity/
├── index.html
├── README.md
├── src/
│   ├── main.js
│   ├── core/
│   │   ├── Game.js
│   │   ├── World.js
│   │   ├── Camera.js
│   │   └── Time.js
│   ├── terrain/
│   │   ├── Terrain.js
│   │   ├── Water.js
│   │   └── Vegetation.js
│   ├── roads/
│   │   ├── RoadNetwork.js
│   │   ├── RoadSegment.js
│   │   └── Intersections.js
│   ├── buildings/
│   │   ├── Zoning.js
│   │   └── BuildingSystem.js
│   ├── simulation/
│   │   ├── Traffic.js
│   │   ├── Population.js
│   │   ├── Economy.js
│   │   └── Services.js
│   ├── transport/
│   │   └── PublicTransport.js
│   ├── ui/
│   │   ├── BuildMenu.js
│   │   └── InfoPanels.js
│   └── save/
│       └── SaveSystem.js
└── assets/
    ├── models/
    ├── textures/
    └── audio/
```

Dit is een **beoogde structuur**, geen bewering dat al deze bestanden al bestaan. Nieuwe systemen worden geleidelijk uit het prototype gehaald. Zo blijft iedere stap testbaar.

### Technische keuzes

- **Three.js:** 3D-rendering, camera, materialen, belichting en modellen.
- **JavaScript / eventueel TypeScript:** spelregels en simulatie.
- **HTML en CSS:** interface en bouwmenu's.
- **Web Workers (later):** zware simulatie buiten de hoofdthread uitvoeren.
- **IndexedDB (later):** grotere opgeslagen steden lokaal bewaren.
- **GitHub Pages:** de browsergame publiceren.

Een overstap naar TypeScript of een buildproces kan nuttig worden zodra de codebasis groter wordt. Dat gebeurt gecontroleerd, niet alleen om nieuwe technologie te gebruiken.

# Werkwijze en kwaliteitscontrole

Iedere grote roadmapstap wordt opgedeeld in kleine releases.

Voor iedere release:

1. Beschrijf precies wat de speler na de wijziging kan doen.
2. Controleer welke bestaande systemen hierdoor geraakt worden.
3. Bouw één afgebakende functie.
4. Test de functie in de browser.
5. Test of bestaande functies nog werken.
6. Los fouten op voordat nieuwe functies worden toegevoegd.
7. Werk deze README bij wanneer de werkelijkheid verandert.
8. Noteer wat klaar is, wat gedeeltelijk werkt en wat nog gepland staat.

### Wanneer noemen we een stap afgerond?

Een stap is pas afgerond wanneer:
- alle acceptatiecriteria zijn getest;
- de functie in de gepubliceerde game werkt;
- bekende beperkingen zijn gedocumenteerd;
- bestaande gameplay niet onbedoeld kapot is gegaan;
- de README de echte status weergeeft.

**Belangrijk:** een commit of geslaagde GitHub Pages-build betekent alleen dat code is gepubliceerd. Het betekent niet automatisch dat de functie inhoudelijk correct werkt.

---

# Lokaal starten

Voor de huidige prototypeversie:

1. Download of clone deze repository.
2. Open een terminal in de projectmap.
3. Start een lokale webserver:

```bash
python3 -m http.server 8000
```

4. Open http://localhost:8000 in je browser.

De game gebruikt Three.js via jsDelivr. Daarom is een internetverbinding nodig om de externe Three.js-modules te laden.

---

## Visie

RealCity wordt stap voor stap opgebouwd: eerst een solide wereld en bouwsysteem, daarna infrastructuur, verkeer, diensten, economie en inwoners. Pas wanneer deze systemen goed samenwerken, richten we ons op de volledige schaal en afwerking van een moderne ultra-realistische citybuilder.

**Niet alleen een stad die er levend uitziet — een stad die daadwerkelijk leeft.**


---

## GitHub Pages — deployment

RealCity wordt automatisch gepubliceerd via GitHub Pages wanneer er een nieuwe commit naar de publicatiebranch wordt gepusht. Na een wijziging kan de deployment even op `queued` blijven staan terwijl GitHub een runner toewijst. Controleer de voortgang via **Actions → pages build and deployment**. Een nieuwe commit start een nieuwe deploymentpoging; dit garandeert niet dat een eerder vastgelopen run automatisch wordt geannuleerd.
