# Kilde
[MSIS-Labdatabasen](https://www.fhi.no/ut/msis/elektronisk-laboratoriemelding-til-msis-og-laboratoriedatabasen/) inneholder prøvesvar fra landets mikrobiologiske laboratorier.
Statistikk fra databasen viser testaktivitet i form av antall positive og negative prøvesvar, samt positivitetsrate som en trend, fordelt på geografi og prøveuke og -år. 

Data i statistikkene oppdateres daglig, men det kan være litt forsinkelse fra laboratoriene som utfører testene til de blir rapportert til MSIS Labdatabasen. Se avsnittet [Oppdatering](#Oppdatering) under.

Merk at det i MSIS labdatabasen telles prøver og ikke personer - i motsetning til f.eks på data fra MSIS der det er personer som telles. (En person kan ha tatt mange prøver)


Statistikk fra MSIS-Labdatabasen i denne løsningen er indirekte identifiserbar, og er beregnet for tilgjengeliggjøring til kommuneleger etter autentisering og autorisering.

## Tilgjengelighet
Data er synlig i [dette dashbordet](https://fida-kol.fhi.no/dhis-web-dashboard/#/xsulFt7ZV4Q)

## Kontaktinformasjon
Henvendelser om MSIS-labdatabase sendes til [labdatabasen@fhi.no](mailto:labdatabasen@fhi.no)


## Anonymitetsvurderinger
Se [anonymitetsvurderinger](Anonymitetsvurderinger) for generelle momenter. 

# Datagrunnlag
Generelt: All geografisk informasjon baserer seg på bosted registrert i folkeregistrert.

Testaktivitet viser antall tester utført, og en pasient kan ha tatt flere tester. Testaktivitet vil derfor ikke sammenfalle med «antall tilfeller» fra [MSIS-register](https://github.com/folkehelseinstituttet/FIDA/wiki/Dataprodukt-MSIS). For eksempel vil Covid-19-tilfeller ikke være antall positive prøver. 'Tilfellet' registreres ved første positive prøvesvar. Dersom pasienten får flere positive prøver innenfor 60 dager vil disse ikke bli registrert som nye tilfeller.

## Variabler
Testaktivitet for luftveisagens
- Geografi: Kommunenummer (og bydelsnummer for Oslo, Bergen, Trondheim og Stavanger). Se detaljer om [Gamle bydeler i Oslo](FAQ#Gamle-bydeler-i-Oslo). 
- Alderskategorier
- Totalt tester
- Antall positive tester 
- Prøveår og uke


## Oppdatering
Tallene oppdateres daglig, men prøvesvar vil ofte være forsinkede inn til MSIS labdatabasen. Testaktivitet og andel positive prøvesvar for en gitt uke vil som regel være stabil først fra onsdag uken etter.

## Spesielle detaljer

### Sykdommer/Agens

Resultatene stammer fra prøver tatt i luftveiene
- Adenovirus
- Bordetella pertussis (kikhoste)
- Chlamydia pneumoniae
- Influensavirus
- Metapneumovirus
- Mycoplasma pneumoniae
- Parainfluensavirus
- Rhinovirus
- RS-virus
- SARS-CoV-2

### Kjente feil og manlger
- Per 2024-11-04 blir bydel som regel satt til "Uoppgitt" for barn i MSIS Lab Databasen. Dette gjør at de yngste vil være underrepresentert for når man ser på data per bydel.

# Se også
<Her kommer det lenker til andre statistikker, f.eks anonyme på kommune & landsbasis>