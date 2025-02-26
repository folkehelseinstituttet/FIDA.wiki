# Kilde
Data kommer fra Meldingssystem for smittsomme sykdommer, [MSIS](https://www.fhi.no/ut/msis/). Visualiseringer er presentert etter sykdomsgruppe eller for spesifikke sykdommer, disse beskrives i avsnitt under. 

## Generelle kommentarer til data fra MSIS:
- Data for de enkelte sykdommene er representert i DHIS2 ved såkalte data elements ("MSIS-_navn på sykdom_"). 
- Geografi (organisation unit) er basert på folkeregistrert adresse til den registrerte. 
- Med mindre annet er presisert, er tidsperiode (period) lik ISO-uke for tilfellets første prøvetakingsdato. 
- Aldersgruppeinndelingen er tilpasset den enkelte sykdom/sykdomsgruppe, og er ikke nødvendigvis like på tvers av sykdommene som presenteres fra MSIS.

## Kontaktinformasjon
Henvendelser om data fra MSIS sendes til msis.data@fhi.no.

## Anonymitetsvurderinger
Se [anonymitetsvurderinger](Anonymitetsvurderinger) for generelle momenter. Trenger du hjelp for anonymitetsvurderinger, se 'Kontaktinformasjon' over. 

## Oppdateringsfrekvens
Daglig.

# MSIS Luftvei
## Dataelements
- MSIS-Covid-19
- MSIS-Kikhoste

## Variabler
- Tid 
- Geografi
- Alder (Aldersgrupper (MSIS)) 
- Kjønn 

## Tellepunkter:
- Antall Tilfeller

## Se også
Fylke/landsoversikter på FHI Statistikk
- [Covid-19](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=713&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Kikhoste](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=101&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

# MSIS Mat/Vann/Dyr
## Dataelements:
- MSIS-Campylobacteriose
- MSIS-Salmonellose

## Variable
- Tid 
- Geografi 
- Alder (Aldersgrupper (MSIS))
- Kjønn 
- Smittemåte (Mat/Vann/Dyr)
- Smittet i utlandet (Smittet i Norge/Utland/Ukjent)
- Salmonella serovar - kun for salmonellose

## Tellepunkter:
- Antall Tilfeller

## Se også
Fylke/landsoversikter på FHI Statistikk
- [Campylobacteriose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=301&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Salmonellose](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=302&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

# MSIS Resistente mikrober
## Dataelements:
- MSIS-MRSA
- MSIS-Clostridioides difficile

## Variabler
- Tid
- Geografi
- Alder (Aldersgruppe (resistente mikrober))
- Kjønn 
- Infeksjonsstatus (Bærerskap/Infeksjon/Ukjent infeksjonsstatus) (gjelder ikke CDI)
- Smittet i utlandet (Norge/Utland/Ukjent smittested)

## Tellepunkter:
- Antall tilfeller

## Se også
Fylke/landsoversikter på FHI Statistikk
- [MRSA](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=806&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Clostridioides difficile](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=808&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

# MSIS Seksuelt overførbare infeksjoner
## Dataelements:
- MSIS-Gonore

## Variable
- Tid
- Geografi 
- Alder (Aldersgruppe (SOI tilfeller))
- Kjønn 
- Smittemåte (SOI)
- Smittet i utlandet (Norge/Utland/Ukjent)

## Tellepunkter:
- Antall tilfeller

## Se også
Fylke/landsoversikter på FHI Statistikk
- [Gonore](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=901&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,311)

# MSIS Systemiske sykdommer
## Dataelements:
- MSIS-Systemisk gruppe A streptokokksykdom
- MSIS-Systemisk gruppe B streptokokksykdom
- MSIS-Systemisk meningokokksykdom
- MSIS-Systemisk pneumokokksykdom

## Variable
- Tid 
- Geografi 
- Alder (Aldersgrupper (systemiske sykdommer))
- Kjønn 
- Serogruppe - kun for systemisk meningokokksykdom

## Tellepunkter:
- Antall Tilfeller

## Se også
Fylke/landsoversikter på FHI Statistikk
- [Systemisk meningokokksykdom](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=707&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)

# MSIS Tuberkulose
## Dataelements:
- MSIS-Tuberkulose - aktiv sykdom
- MSIS-Tuberkulose - forebyggende behandling

## Variabler
- Tid - for tilfeller av forebyggende behandling er tidsperiode basert på ISO-uke for oppstart behandling der denne er kjent, ellers på ISO-uke for registrering i MSIS.
- Geografi
- Alder (Aldersgrupper (MSIS))
- Kjønn 
- Organ lunge (Ja/Nei) - kun for aktiv sykdom: angir om tilfellet er lungetuberkulose eller at andre organ er rammet

## Tellepunkter:
- Antall tilfeller

## Se også
Fylke/landsoversikter på FHI Statistikk
- [Tuberkulose - aktiv sykdom](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=102&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)
- [Tuberkulose - forebyggende behandling](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=geografi&diagnose=111&fylke=42,32,33,56,34,15,18,03,11,40,55,50,39,46,31)



