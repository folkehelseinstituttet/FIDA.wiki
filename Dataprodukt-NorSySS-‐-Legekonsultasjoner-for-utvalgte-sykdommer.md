
NorSySS dataproduktet inneholder aggregerte legekonsultasjoner for utvalgte sykdommer. Kontaktperson Richard White.

# Beskrivelse
NorSySS er et overvåkningssystem for smittsomme sykdommer som baserer seg på konsultasjonsdata fra Helfo. Disse forteller hvor mange konsultasjoner som fant sted i en gitt periode, og hvilken ICPC2 utfallskode disse konsultasjonene fikk. 

- Data stammer fra fastlege- og legevaktkonsultasjoner
- Kommunetilhørighet er pasients bostedskommune, som registrert i folkeregistreret.
    - Dette er dårlig for studenter og andre som ikke har meldt flytting og som ikke bor i kommunen
    - (Et alternativ som har vært brukt tidligere er å hente kommune fra Brønnøysundregisteret basert på organisasjonsnummeret til det legekontoret der konsultasjonen fant sted. Dette gir feil i statistikken for selskaper som dekker flere kommuner (enten ved at selskapet har flere legekontorer eller der hvor innbyggere bruker legekontorer i nabokommuner )) 
- Hverken spesialisthelsetjenesten (bl.a sykehus) eller sykehjem er med i statistikkene

# Datagrunnlag

## Variabler

**Dimensjoner:**
- Kommune (men ikke bydeler)
- Uke
- Aldersgruppe

**Responsvariabler:**
- Totalt antall konsultasjoner
- Antall konsultasjoner per responskode/sykdom (foreløpig kun influensa, kikhoste, streptokokkhals, lungebetennelse, gastroenteritt og covid19)

## Oppdatering
Daglig.

For brukere med tilgang til å lage egne visualiseringer: 
Fordi rapporteringen til Helfo fra enkelte leger kan være mange uker forsinket, må man være forsiktig med å se på antall konsultasjoner: Andel er et mye mer robust mål. 

Det er andeler som blir vist i dashboardene som er laget (her er et [eksempel-dashboard](https://fida-kol.fhi.no/dhis-web-dashboard/#/kdo19xiNgEL) som krever pålogging og som ikke alle har tilgang til) . 
Man må 7-8 uker tilbake i tid for å få pålitelige tall på antall konsultasjoner mens andelen er ofte riktig lenge før antall konsultasjoner er meldt inn.

## Kommunehistorikk
Kommunehistorikk vil alltid oppgis etter dagens kommuneinndeling. Dette gjøres ved at antallet konsultasjoner historisk blir ganget med befolkningsandelen i kommunen som ble overført til en ny kommune. Ved sammenslåing vil dette være 100%, men ved oppsplitting, er det befolkningsbrøken som styrer de historiske tallene.