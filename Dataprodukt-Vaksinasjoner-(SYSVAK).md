# Kilde
Nasjonalt vaksinasjonsregister SYSVAK inneholder opplysninger om vaksinasjoner på individnivå. Alle vaksinasjoner er meldepliktige til SYSVAK, og skal registreres uten samtykke.

Statistikk fra [SYSVAK](https://statistikk.fhi.no/sysvak/lVZP7gy37LbTSTh0xgF7rg) om vaksinasjon for kommuner i forskjellige aldersgrupper.

## Tilgjengelighet
Data om influensa- og koronavaksinasjon.
sesonger:
2024/2025
2025/2026 kommer

 
Vaksinasjoner mot andre sykdommer vil også komme etter hvert. 

## Kontaktinformasjon

Henvendelser om Nasjonalt vaksinasjonsregister SYSVAK kan sendes på e-post til: sysvak@fhi.no

## Anonymitetsvurderinger
Se [anonymitetsvurderinger](Anonymitetsvurderinger) for generelle momenter. Trenger du hjelp for anonymitetsvurderinger, se 'Kontaktinformasjon' over. 

For data fra SYSVAK er en vanlig problemstilling kombinasjonen av en liten kommune og høy vaksinasjonsdekning. Statistikk fra SYSVAK der antall vaksinerte eller ikke-vaksinerte er under 5, eller nevner er under 10, skal fjernes fra datasettet. Dette gjelder også i tilfeller der det ikke leveres andeler, men der data fra SYSVAK kan sammenstilles med befolkningstall som er offentlig tilgjengelig informasjon. 


# Datagrunnlag
Det leveres data på vaksinasjon mot influensa og korona.
## Variabler
- Antall vaksinerte personer
- Geografi - basert på folkeregistrert adresse til den vaksinerte (nasjonalt, fylke, kommune, bydel)
- Alder ved vaksinasjonstidspunkt
- Kjønn
- Tid (uke)
- Preparat 
- Årsak til vaksinasjon (**OBS!** Høy usikkerhet)

For korona oppgis preparat som SYSVAK-kode, mens for influensa oppgis det med preparatnavn. Verken årsak til vaksinasjon eller preparat er obligatorisk i innmeldingen til SYSVAK, så variablene har dårlig kvalitet da de ikke alltid er utfylt. 

Årsaker til vaksinasjon som er tilgjengelige:
- Helsepersonell
- Risikogruppe
- Graviditet 2. trimester 
- Graviditet 3. trimester
- Annen årsak
- Ukjent årsak

## Oppdateringsfrekvens
Daglig. Inneværende uke blir ikke korrekt før den er fullført.
Dataoverføring for 2024/2025-sesongen for influensa- og koronavaksinasjoner ble stoppet i uke 24. Dvs. at dataene for influensa og koronavaksinasjon som ligger i KoSY for 2024/2025 ikke er oppdatert siden 2025 - uke 24. Dataene er fortsatt tilgjengelige som normalt. Det er ytterst få vaksinasjoner i månedene juni-september. I tillegg, siden vi kun leverer data for personer som er registrert som "bosatt" i folkeregisteret, ser vi at dekningen for influensa- og koronavaksinasjon daler da det er de eldste i befolkningen som får vaksine, og et visst frafall er å forvente i de eldste aldersgruppene.

## Avvik fra annen publisert statistikk
Tallene fra SYSVAK som vises på FHI statistikk og i KoSy og tallene i statusrapporten hentet fra Stat19 vil kunne være ulike. Dette skyldes at SYSVAK berikes med folkeregisteropplysninger fra Persontjenesten/Grunndata, mens Stat19 bruker opplysninger fra siste tilgjengelig versjon av Folkeregisteret hos Folkehelseinstituttet (‘FHIs gamle folkeregister’). Persontjenesten inneholder flere personer registrert som bosatt med fødselsnummer enn ‘FHIs gamle folkeregister’. Når vi kun inkluderer personer som er bosatt og har fødselsnummer (ved beregning av dekning og sammenstilling mot befolkningsgrunnlag), vil derfor vaksinasjonstallene direkte fra SYSVAK være høyere. Begge kildene bruker ‘FHIs gamle folkeregister’ som nevner, så befolkningsgrunnlaget for både SYSVAK og Stat19 er like. Løpende vaksinasjonsstatistikk vil kunne variere fra dag til dag, og må derfor betraktes som et estimat for den faktiske dekningen. 

# Se og

- [Anonym fylkesstatistikk Influensavaksinasjon](https://statistikk.fhi.no/sysvak/lVZP7gy37LbTSTh0xgF7rg?MEASURE_TYPE=Antall&Geografi=03,11,15,18,31,32,33,34,39,40,42,46,50,55,56&Aldersgruppe=Alle&Kjonn=Begge&Uke=2024.48,2024.49,2024.50)
- [Anonym fylkesstatistikk Koronavaksinasjon](https://statistikk.fhi.no/sysvak/xUfrAVu2ee3mLX82cesVgQ?MEASURE_TYPE=Antall&Geografi=03,11,15,18,31,32,33,34,39,40,42,46,50,55,56&Preparat=Alle&Aldersgruppe=Alle&Kjonn=Begge&Uke=2024.47,2024.48,2024.49,2024.50)


