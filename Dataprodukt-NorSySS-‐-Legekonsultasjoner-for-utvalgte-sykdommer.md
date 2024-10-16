
NorSySS dataproduktet inneholder aggregerte legekonsultasjoner for enkelte sykdommer. Kontaktperson Richard White.

# Beskrivelse
NorSySS er et overvåkningssystem for smittsomme sykdommer som baserer seg på konsultasjonsdata fra Helfo. Disse forteller oss hvor mange konsultasjoner som fant sted i en gitt periode, og hvilken utfallskode disse konsultasjonene fikk. 

- Data stammer fra fastlege- og legevaktkonsultasjoner
- Kommunetilhørighet er pasients bostedskommune, som registrert i folkeregistreret.
    - Dette er dårlig for studenter som ikke har meldt flytting.
    - Det eneste alternativet er kommunen hvor legekontorets organisasjonsnummer er registrert i Brønnøysundregisteret, som er uheldig for selskaper som dekker flere kommuner (enten gjennom flere legekontorer eller en stor "catchment area").
- Spesialisthelsetjenesten (bl.a sykehus) og sykehjem er f.eks ikke med. 

# Tilgjengelighet
Oppdatert ca. daglig (skal automatiseres ytterligere)

# Datagrunnlag

## Variabler

**Dimensjoner:**
- Kommune
- Uke
- Aldersgruppe

**Responsvariabler:**
- Totalt antall konsultasjoner
- Antall konsultasjoner per responskode/sykdom (foreløpig kun influensa, kikhoste og covid19)

## Oppdatering
Daglig.

For brukere med tilgang til å lage egne visualiseringer: 
Fordi rapporteringen til Helfo fra enkelte leger kan være mange uker forsinket, må man være forsiktig med å se på antall konsultasjoner: Andel er et mye mer robust mål. 

Det er andeler som blir vist i dashboardene som er laget (her er et [eksempel-dashboard](https://fida-kol.fhi.no/dhis-web-dashboard/#/kdo19xiNgEL) som krever pålogging og som ikke alle har tilgang til) . 
Man må 7-8 uker tilbake i tid for å få pålitelige tall på antall konsultasjoner mens andelen er ofte riktig lenge før antall konsultasjoner er meldt inn.
