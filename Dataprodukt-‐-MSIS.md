# Kilde
Data kommer fra Meldingssystem for smittsomme sykdommer, [MSIS](https://www.fhi.no/ut/msis/). Visualiseringer er presentert etter sykdomsgruppe eller for spesifikke sykdommer, disse beskrives i avsnitt under. 

### Generelle kommentarer til data fra MSIS
- Data for de enkelte sykdommene er representert i DHIS2 ved såkalte data elements (`MSIS-<navn på sykdom>`). 
- Geografi (organisation unit) er basert på folkeregistrert adresse til den registrerte. 
- Med mindre annet er presisert, er tidsperiode (period) lik ISO-uke for tilfellets første prøvetakingsdato. 
- Aldersgruppeinndelingen er tilpasset den enkelte sykdom/sykdomsgruppe, og er ikke nødvendigvis like på tvers av sykdommene som presenteres fra MSIS.

### Kontaktinformasjon
Henvendelser om data fra MSIS sendes til msis.data@fhi.no.

### Anonymitetsvurderinger
Se [anonymitetsvurderinger](Anonymitetsvurderinger) for generelle momenter. Trenger du hjelp for anonymitetsvurderinger, se 'Kontaktinformasjon' over. 

### Oppdateringsfrekvens
Daglig.

## MSIS - Luftvei
### Dataelements
- `MSIS-Covid-19` (antall tilfeller 2020-2025 - for nyere data bruk MSISLab-Luftvei-SARS-CoV-2)
- `MSIS-Kikhoste`

### Variable
- Tid 
- Geografi
- Alder (Aldersgruppe (MSIS)) 
- Kjønn 

### Tellepunkter
- Antall tilfeller

### Se også
Fylke/landsoversikter på FHI Statistikk
- [Covid-19](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=713&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Kikhoste](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=101&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

## MSIS - Mat/Vann/Dyr
### Dataelements
- `MSIS-Botulisme`
- `MSIS-Brucellose`
- `MSIS-Campylobacteriose`
- `MSIS-Cryptosporidiose`
- `MSIS-E. coli-enteritt`
- `MSIS-Ekinokokkose`
- `MSIS-Giardiasis`
- `MSIS-Hepatitt A`
- `MSIS-Kolera`
- `MSIS-Legionellose`
- `MSIS-Listeriose`
- `MSIS-Nephropathia epidemica`
- `MSIS-Paratyfoidfeber`
- `MSIS-Q-feber`
- `MSIS-Salmonellose`
- `MSIS-Shewanellainfeksjon`
- `MSIS-Shigellose`
- `MSIS-Tularemi`
- `MSIS-Tyfoidfeber`
- `MSIS-Vibrioinfeksjon`
- `MSIS-Yersiniose`

### Variable
- Tid 
- Geografi 
- Alder (Aldersgruppe (MSIS))
- Kjønn 
- Smittemåte (Mat/Vann/Dyr)
- Smittet i utlandet (Smittet i Norge/Utland/Ukjent)
- Salmonella serovar - kun for salmonellose
- E. coli-enteritt undertype - kun for E. coli-enteritter

### Tellepunkter
- Antall tilfeller

### Se også
Fylke/landsoversikter på FHI Statistikk
- [Botulisme](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=307&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Brucellose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=404&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Campylobacteriose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=301&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Cryptosporidiose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=309&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [E. coli-enteritt](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=304&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Ekinokokkose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=405&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Giardiasis](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=305&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Hepatitt A](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=201&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Kolera](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=505&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Legionellose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=602&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Listeriose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=306&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Nephropathia epidemica](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=402&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Paratyfoidfeber](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=705&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Q-feber](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=511&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Salmonellose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=302&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Shewanellainfeksjon](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=604&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Shigellose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=502&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Tularemi](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=403&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Tyfoidfeber](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=711&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Vibrioinfeksjon](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=603&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Yersiniose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=303&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

## MSIS - Mat/Vann/Dyr - vektorbårne sykdommer
### Dataelements
- `MSIS-Denguefeber`
- `MSIS-Lyme borreliose`
- `MSIS-Malaria`
- `MSIS-Skogflåttencefalitt`
- `MSIS-Zikafeber-infeksjon`

### Variable
- Tid 
- Geografi 
- Alder (Aldersgruppe (MSIS))
- Kjønn 
- Smittemåte (Mat/Vann/Dyr)
- Smittet i utlandet (Smittet i Norge/Utland/Ukjent)

### Tellepunkter
- Antall tilfeller

### Se også
Fylke/landsoversikter på FHI Statistikk
- [Denguefeber](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=510&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Lyme borreliose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=401&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Malaria](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=501&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Virale infeksjoner i sentralnervesystemet (inkl. skogflåttencefalitt)](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=703&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Zikafeber-infeksjon](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=513&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

## MSIS - Resistente mikrober
### Dataelements
- `MSIS-MRSA`
- `MSIS-Clostridioides difficile`

### Variable
- Tid
- Geografi
- Alder (Aldersgruppe (resistente mikrober))
- Kjønn 
- Infeksjonsstatus (Bærerskap/Infeksjon/Ukjent infeksjonsstatus) (gjelder ikke CDI)
- Smittet i utlandet (Norge/Utland/Ukjent smittested)

### Tellepunkter
- Antall tilfeller

### Se også
Fylke/landsoversikter på FHI Statistikk
- [MRSA](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=806&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Clostridioides difficile](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=808&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

## MSIS - Seksuelt overførbare infeksjoner
### Dataelements
- `MSIS-Gonore`
- `MSIS-M-kopper`

### Variable
- Tid
- Geografi 
- Alder (Aldersgruppe (SOI tilfeller))
- Kjønn 
- Smittemåte (SOI)
- Smittet i utlandet (Norge/Utland/Ukjent)

### Tellepunkter
- Antall tilfeller

### Se også
Fylke/landsoversikter på FHI Statistikk
- [Gonore](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=901&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,311)

## MSIS - Systemiske sykdommer
### Dataelements
- `MSIS-Systemisk gruppe A streptokokksykdom`
- `MSIS-Systemisk gruppe B streptokokksykdom`
- `MSIS-Systemisk meningokokksykdom`
- `MSIS-Systemisk pneumokokksykdom`

### Variable
- Tid 
- Geografi 
- Alder (Aldersgruppe (systemiske sykdommer))
- Kjønn 
- Serogruppe - kun for systemisk meningokokksykdom

### Tellepunkter
- Antall tilfeller

### Se også
Fylke/landsoversikter på FHI Statistikk
- [Systemisk meningokokksykdom](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=707&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

## MSIS Tuberkulose
### Dataelements
- `MSIS-Tuberkulose - aktiv sykdom`
- `MSIS-Tuberkulose - forebyggende behandling`

### Variabler
- Tid - for tilfeller av forebyggende behandling er tidsperiode basert på ISO-uke for oppstart behandling der denne er kjent, ellers på ISO-uke for registrering i MSIS.
- Geografi
- Alder (Aldersgruppe (MSIS))
- Kjønn 
- Organ lunge (Ja/Nei) - kun for aktiv sykdom: angir om tilfellet er lungetuberkulose eller at andre organ er rammet

### Tellepunkter
- Antall tilfeller

### Se også
Fylke/landsoversikter på FHI Statistikk
- [Tuberkulose - aktiv sykdom](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=102&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Tuberkulose - forebyggende behandling](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=111&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)



