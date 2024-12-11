# Kilde
Data kommer fra Meldingssystem for smittsomme sykdommer, [MSIS](https://www.fhi.no/ut/msis/).
Visualisering deles inn etter sykdomsgruppe eller spesifikke sykdommer, som beskrives i avsnitt under. Merk at aldersgruppeinndelingen er tilpasset den enkelte sykdom/sykdomsgruppe, og ikke nødvendigvis er like på tvers av sykdommene som presenteres fra MSIS.   

## Kontaktinformasjon

Henvendelser om data fra MSIS sendes til msis.data@fhi.no.

## Anonymitetsvurderinger
Se [anonymitetsvurderinger](Anonymitetsvurderinger) for generelle momenter. Trenger du hjelp for anonymitetsvurderinger, se 'Kontaktinformasjon' over. 


## Oppdateringsfrekvens
Daglig.

# MSIS Luftvei
## Dataelements
(Dataelements (engelsk) er termen brukt i (engelsk) DHIS2 når man skal plukke dataelementer (norsk) til sine grafer)

- MSIS-Covid-19
- MSIS-Kikhoste

## Variabler
- Tid (uke)
- Geografi - basert på folkeregistrert adresse til den registrerte (nasjonalt, fylke, kommune, bydel)
- Alder (Aldersgrupper (MSIS)) 
- Kjønn 

Tellepunkter:
- Antall Tilfeller

# MSIS Mat-Dyr-Vann
## Dataelements:
- MSIS-Campylobacteriose

## Variable
- Tid (uke)
- Geografi - basert på folkeregistrert adresse til den registrerte (nasjonalt, fylke, kommune, bydel)
- Alder (Aldersgrupper (MSIS))
- Kjønn 
- Smittemåte (Mat/Vann/Dyr)
- Smittet i utlandet (Smittet i Norge/Utland/Ukjent)

Tellepunkter:
- Antall Tilfeller

# MSIS Tuberkulose
## Dataelements:
- MSIS-Tuberkulose - aktiv sykdom
- MSIS-Tuberkulose - forebyggende behandling

## Variable
- Tid (uke)
- Geografi - basert på folkeregistrert adresse til den registrerte (nasjonalt, fylke, kommune, bydel)
- Alder (Aldersgrupper (MSIS))
- Kjønn 
- Organ lunge (Ja/Nei) Angir om tilfellet er lungetuberkulose eller at andre organ er rammet.

Tellepunkter:
- Antall tilfeller

# MSIS Seksuelt overførbare infeksjoner
## Dataelements:
- MSIS-Gonore

## Variable
- Tid (uke)
- Geografi - basert på folkeregistrert adresse til den registrerte (nasjonalt, fylke, kommune, bydel)
- Alder (Aldersgruppe (SOI tilfeller)) - 
- Kjønn 
- Smittemåte (Seksuelt overførbare smittemåter)
- Smittet i utlandet (Norge/Utland/Ukjent)

Tellepunkter:
- Antall tilfeller

# MSIS Resistente mikrober
## Dataelements:
- MSIS-MRSA
- MSIS-Clostridioides difficile

## Variable
- Tid (uke)
- Geografi - basert på folkeregistrert adresse til den registrerte (nasjonalt, fylke, kommune, bydel)
- Alder (Aldersgruppe (resistente mikrober))
- Kjønn 
- Infeksjonsstatus (Bærerskap/Infeksjon/Ukjent infeksjonsstatus) (gjelder ikke CDI)
- Smittet i utlandet (Norge/Utland/Ukjent smittested)

Tellepunkter:
- Antall tilfeller

# Se også

- [FHI Statistikk](https://allvis.fhi.no/msis) Du kan velge sykdommer og lage egne grafer her. Det finnes egen ferdig oppsatt statistikk/eksempel for [Covid](https://allvis.fhi.no/msis/sykdomshendelser?etter=diagnose&fordeltPaa=maaned&diagnose=713)
