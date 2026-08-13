### Innhold
*`NB!` Du må dobbeltrykke på linkene for at du skal komme til riktig sted på siden.*
- [Hva er Kommunens sykdomsoversikt (KoSy)?](#user-content-hva-er-kommunens-sykdomsoversikt-kosy)
- [Kan andre enn kommunelegen få tilgang til KoSy?](#user-content-kan-andre-enn-kommunelegen-få-tilgang-til-kosy)
- [Hvordan får jeg tilgang på dataene for kommunen min og hvordan logger jeg på?](#user-content-hvordan-får-jeg-tilgang-på-dataene-for-kommunen-min-og-hvordan-logger-jeg-på)
- [Jeg har fått tilgang av kommunen men får ikke logget på](#user-content-jeg-har-fått-tilgang-av-kommunen-men-får-ikke-logget-på)
  - [Slette nettleserdata/cache](#user-content-slette-nettleserdatacache)
- [Hvordan kan jeg se andre kommuner enn min egen?](#user-content-hvordan-kan-jeg-se-andre-kommuner-enn-min-egen)
- [Hva om jeg er kommunelege for flere kommuner, er stedfortreder eller skal i permisjon?](#user-content-hva-om-jeg-er-kommunelege-for-flere-kommuner-er-stedfortreder-eller-skal-i-permisjon)
- [Hvordan får jeg tilgang på data for landet/fylket?](#user-content-hvordan-får-jeg-tilgang-på-data-for-landetfylket)
- [Kan jeg få tilgang til bydeler i min kommune?](#user-content-kan-jeg-få-tilgang-til-bydeler-i-min-bydel)
- [Når er dataene fra?](#user-content-når-er-dataene-fra)
- [Hvordan håndteres kommunesammenslåinger og -oppsplittinger?](#user-content-hvordan-håndteres-kommunesammenslåinger-og--oppsplittinger)
- [Hvordan håndteres Svalbard?](#user-content-hvordan-håndteres-svalbard)
- [Jeg ønsker andre aldersinndelinger](#user-content-jeg-ønsker-andre-aldersinndelinger)
- [Hva er et dataprodukt?](#user-content-hva-er-et-dataprodukt)
- [Andre datakilder](#user-content-andre-datakilder)
  - [Jeg ønsker data om legemiddel-bruk i min kommune (antibiotika, antidepressiva etc)](#user-content-jeg-ønsker-data-om-legemiddel-bruk-i-min-kommune-antibiotika-antidepressiva-etc)
  - [Dødsårsaksregisteret](#user-content-dødsårsaksregisteret)
- [Hva er dette 'Teams'?](#user-content-hva-er-dette-teams)
- [Bruk av DHIS2](#user-content-bruk-av-dhis2)
  - [Jeg finner ikke alle dataelementer](#user-content-jeg-finner-ikke-alle-dataelementer)
  - [Hvordan filtrerer jeg et dashbord på f.eks. aldersgruppe?](#user-content-hvordan-filtrerer-jeg-et-dashbord-på-feks-aldersgruppe)
  - [Hvordan sammenlikne aldersgrupper?](#user-content-hvordan-sammenlikne-aldersgrupper)
  - [Jeg mistenker at data ikke er oppdatert. Hvordan kan jeg sjekke?](#user-content-jeg-mistenker-at-data-ikke-er-oppdatert-hvordan-kan-jeg-sjekke)
- [Bugs](#user-content-bugs)
  - [Jeg tror det er feil i tallene](#user-content-jeg-tror-det-er-feil-i-tallene)
  - [Når jeg logger på får jeg en fæl feilmelding](#user-content-når-jeg-logger-på-får-jeg-en-fæl-feilmelding)
  - [Gamle bydeler i Oslo](#user-content-gamle-bydeler-i-oslo)

### Hva er Kommunens sykdomsoversikt (KoSy)?
Se [FHIs offisielle sider om KoSy](https://www.fhi.no/hd/kommunens-sykdomsoversikt--kosy/). Denne dokumentasjonssiden (wiki) og FAQ har noe mer avansert informasjon.

### Hvordan får jeg tilgang på dataene for kommunen min og hvordan logger jeg på?
Se beskrivelse på [Slik får du tilgang til KoSy](https://www.fhi.no/hd/kommunens-sykdomsoversikt--kosy/slik-far-du-tilgang-til-kosy/).

### Kan andre enn kommunelegen få tilgang til KoSy?
Vi blir ofte spurt om f.eks helsesykepleiere som følger opp vaksinering kan få tilgang. Det korte svaret (pr 09.07.26) er nei. Det lange svaret: 

Det er to hovedutfordringer med å gi helsesykepleiere tilgang (selv om det diskuteres):
1. Juridisk: KoSy er primært basert på de pliktene og hjemlene som akkurat kommunelegene har. Vaksinasjon er bare et av bruksområdene til KoSy og vi må da gjøre noe med rettighetene/rollene til helsesykepleiere, samt endre DPIA (personvernskonsekvensene).
1. Logistisk: Vi har basert KoSy-løsningen på at kommunen tar på seg ansvaret for å sørge for at riktige kommuneleger får tilgang – det har kommunen god oversikt over. Helsesykepleiere er det mange fler av og de bytter rolle mye oftere.

Juridisk og teknisk behandler vi KoSy som at den inneholder sensitive, indirekte identifiserbare personopplysninger. Derfor er vi ekstra forsiktige og går varsomt fram. På sikt håper vi at informasjonen i KoSy kommer til å bli tilgjengelig for fler.


### Jeg har fått tilgang av kommunen men får ikke logget på
1. Dersom du ikke får opp brukervilkår ved innlogging, så tyder det på at kommunen ikke har gjort sin del. Sjekk at trinn 1 og trinn 2 [her](https://www.fhi.no/hd/kommunens-sykdomsoversikt--kosy/slik-far-du-tilgang-til-kosy/) er gjennomført.
2. Dersom du har ignorert/ikke sett/godkjent [brukervilkår](Forutsetning-for-bruk) vil du ikke kunne logge på. Sjekk om du har en fane med brukervilkår (der du også oppgir navn og din offisielle e-postadresse).

_Er ikke brukervilkår blitt godkjent vil det ikke hjelpe å trykke på snarveier/lenker til dashboards eller pålogging!_

Dersom du har lukket vinduet med bl.a brukervilkårene, så er det litt ugreit fordi ID-Porten mener at du alt er logget på. Enten prøver du igjen i morgen eller så kan du slette nettleserdata ('cache') forklart under.

#### Slette nettleserdata/cache
Klikk [her for et bilde](https://github.com/user-attachments/assets/7ce44ff9-0c32-43f3-8325-eaf81f12fd93) av hvordan man sletter cache for Chrome (siste døgn). Det du må gjøre er:
1. Klikk på de tre prikkene øverst til høyre i Chrome-nettleseren din.
1. Velg 'Slett nettlesingsdata'.
1. I popup-boksen velger du for tidsperioden 'Siste døgn', og sørg for at 'Informasjonskapsler og andre nettstedsdata' er huket av. (Her kan du velge om du vil fjerne bl.a nettleserloggen din også)
1. Deretter trykker du 'Slett fra denne enheten'.

Her er en mer [generell lenke på engelsk](https://its.uiowa.edu/services/how-clear-cache-and-cookies-your-web-browser) som gjelder flere nettlesere - pass gjerne på at du kun sletter cache for siste døgn.

### Hvordan kan jeg se andre kommuner enn min egen?
Dette kan du gjøre ved å bruke Kommuneplukkeren, som er en selvbetjeningsportal. Den er beskrevet nærmere under [Selvbetjening - Se tall fra andre kommuner](Selvbetjening-‐-Se-tall-fra-andre-kommuner). Det er også beskrevet i avsnittet "Hvordan kan jeg gi meg selv tilgang til andre kommuner" på [FHI sin KoSy nettside](https://www.fhi.no/hd/kommunens-sykdomsoversikt--kosy/slik-far-du-tilgang-til-kosy/). 

### Hva om jeg er kommunelege for flere kommuner, er stedfortreder eller skal i permisjon?
Det raskeste (men ikke beste, se under) er å gi deg selv tilgang ved hjelp av [Kommuneplukkeren](Selvbetjening-‐-Se-tall-fra-andre-kommuner). Dette vil være midlertidig og du må da begrunne hvorfor du har bedt om denne tilgangen. Egentlig bruker du en kommuneoverleges lovhjemmel til å se andre kommuner.

Det ryddigste er at hver av kommunene gir deg tilgang på samme måte som du fikk tilgang til den første kommunen (altså KS Fiks-administratorene i hver kommune må gi deg tilgang). 
En sideeffekt du må være klar over da, er at alle dashboards default vil vise deg samtlige kommuner som har gitt deg tilgang. I noen grafer vil du altså se summen av tilfeller i de kommunene du har ansvar for. 

Dersom du som stedfortreder blir gitt tilgang av kommunen, er det viktig at du minner kommunen på at de må fjerne tilgangen når stedfortreder-perioden er over. Når den du er stedfortreder for har et lengre fravær, skal kommunen fjerne de tilgangene som ikke lenger trengs. 

### Hvordan får jeg tilgang på data for landet/fylket?
Det er mulig å se data for landet i et dashbord ved å trykke på Filter -> Organisation unit, og deretter fjerne avhukingen på __User organisation unit__ og huke av på __Nasjonalt sammenlikningsgrunnlag__. Du får da se landet (og kanskje i en fremtidig versjon fylker) *i stedet* for kommunen. Dersom du ikke fjerner __User organisation unit__ vil du feilaktig få tall for landet summert med kommunene du har valgt. 

Dersom man er i et __dashbord for kommunesammenlikning__ trenger/bør man ikke fjerne avhukingen for "User organisation unit", og vil da få se egen kommune opp mot nasjonale tall. Noen ganger vil sammenlikning med nasjonale tall være bygd inn i dashboardet.

Man kan dessverre ikke få tilgang på eget fylke uten å ha gitt deg selv tilgang til alle kommuner i hele fylket. 
[FHI Statistikk](https://statistikk.fhi.no/) har statistikker som er åpne for alle, og de vil som regel ha oppløsning på fylke/land. 

### Kan jeg få tilgang til bydeler i min kommune?
Datakildene kommer gradvis til å levere bydelsdata: Disse vil da dukke opp i løsningen som en 'Organisation unit'. Noen dataprodukter er alt delt opp på bydeler, mens andre kun er det for de største byene. 

![image](https://github.com/user-attachments/assets/fbbb029d-f146-4d47-bf77-12ec454a719e)

Dessverre er det i en overgangsperiode inkonsekvens i hvordan registrene leverer data, se [Gamle bydeler i Oslo](#user-content-gamle-bydeler-i-oslo) under.

### Når er dataene fra?
Den enkleste måten å se når data er fra, er å se på nyeste tidsperiode i visualiseringen (se [jeg mistenker at data ikke er oppdatert hvordan kan jeg sjekke](#user-content-jeg-mistenker-at-data-ikke-er-oppdatert-hvordan-kan-jeg-sjekke) under). Det er noen fallgruver her p.g.a den tunge veien fra rapportering til presentasjon. 

DHIS2-tjenesten du bruker, laster data til de ulike [dataproduktene](Dataprodukt) på forskjellige tidspunkter. Dataproduktene har selv forsinkelser hos seg grunnet sen rapportering av pasientjournal-system/Helfo/laboratoriesystemer. Se dokumentasjon på dataprodukter for diskusjon om forsinkelser. For noen av dataproduktene er altså siste periode(r) ikke pålitelig. 

Det kan være opp til 24 timer forsinkelse før data er lastet til de faktisk finnes i statistikkene.

### Hvordan håndteres kommunesammenslåinger og -oppsplittinger?
I utgangspunkter skal kommunene i Kommunens Sykdomsoversikt reflektere nåværende kommuneinndeling, også for historiske år. I tilfeller der kommuner har blitt sammenslått, vil de historiske dataene være den aggregerte verdien for de daværende kommunene. For eksempel, vil antallet tilfeller av influensa som blir oppgitt for Stavanger i 2019, være summen av influensatilfeller som ble registrert i de historiske kommunene Stavanger, Finnøy og Rennesøy. 

Kommuneoppsplitting kan ikke håndteres på samme måte siden det ikke er klart hvilken av dagens kommuner de historiske dataen skulle blitt assosiert med. Dette vil som regel håndteres ved at de historiske kommunene vil være tilgjengelige i Kommunens Sykdomsoversikt, og at tallene som ble registrert i perioden kommuenen eksisterte blir assosiert med den kommunen. For eksempel, vil Ålesund (1507) fortsatt ha alle data som ble registrert i perioden 2020 til og med 2023, mens data for 2024 til dags dato vil være assosiert med Ålesund (1508) og Haram (1580). **OBS! Noen kilder vil ha annen logikk for dette.** Se dataproduktsidene om du er i tvil.

Kilde for kommuneendringer er [SSB](https://www.ssb.no/klass/klassifikasjoner/131/koder).

### Hvordan håndteres Svalbard?
Den generelle regelen er at data for Svalbard skal registreres på kommune 2100 - Svalbard. Det varierer dog hvorvidt registrene har informasjon om hendelser som skjedde på Svalbard. Det vil derfor variere fra kilde til kilde hvorvidt data for Svalbard rapporteres på kommune 2100 - Svalbard eller 9999 - Uoppgitt.

### Jeg ønsker andre aldersinndelinger
Det er forståelig, intervallene er av forskjellig lengde og varierer også fra statistikk til statistikk. Dessverre er det ingenting du kan gjøre for å endre intervallene. Og sannsynligvis vil ikke vi endre de heller.
Vi er veldig klar over at det gjør det vanskelig å lage grafer som sammenligner sykdommer med mindre aldersinndelingene er like.

Det er mange grunner til dette:
- Ulike sykdommer har egenskaper som gjør at f.eks intervallet 'barn' må granuleres forskjellig. Tenk barnesykdommer vs kreft.
- Det finnes offisiell statistikk fra FHI (og WHO) som bruker bestemte aldersgrupper og som er avhengig av sykdom. Tallene du ser i KoSy bruker ofte de samme aldersgruppene.
- Det er teoretisk mulig å la deg få bestemme/tilpasse aldersgrupper selv, men det skaper noen tekniske problemer vi ikke kan prioritere. 

### Hva er et dataprodukt?
Se egen side om [dataprodukter](Dataprodukt)

### Andre datakilder

#### Jeg ønsker data om legemiddel-bruk i min kommune (antibiotika, antidepressiva etc)
Det kan vi dessverre ikke tilby enda, her er det både utfordringer både i det juridiske, det logistiske og det datatekniske.
Her er noen lenker vi håper kan være nyttige:
- [Portal for legemiddelstatistikk](https://www.fhi.no/he/legemiddelbruk/)
   - [Legemiddelstatistikk](https://statistikk.fhi.no/lmr) pr ATC kode (nasjonale tall) 
- Antibiotika 
   - Statistikk [Antibiotika-bruk](https://www.helsedirektoratet.no/statistikk/kvalitetsindikatorer/legemidler)
   - [Antibiotikarapport](https://www.fhi.no/nyheter/2024/na-kan-leger-fa-en-oversikt-over-egne-forskrivninger-av-antibiotika/) - Dette er beregnet på hva du som lege har skrevet ut, ikke på statistikk i kommunen. Tilgang krever pålogging gjennom [Tjenesteportalen for helseaktører](https://internett-portal.helsedirektoratet.no/)

#### Dødsårsaksregisteret
KoSy er i dialog med dødsårsaksregisteret. Det er noen juridiske fallgruver her som vi prøver å avklare - Mye av det vi gjør skjer under hjemmel av smittevernloven mens dødsårsaksregisteret har sin egen hjemmel. 


### Hva er dette 'Teams'?
Vi bruker Microsoft Teams for å gi informasjon, svare på spørsmål og gi kommuneoverleger en mulighet til å dele erfaringer og tips.
Les om hvordan du får tilgang på [Forutsetning for bruk](Forutsetning-for-bruk). 
### Bruk av DHIS2
#### Jeg finner ikke alle dataelementer
6.11.24 Når man skal plukke dataelementer står Datatypes dropdownen på 'All types'. Med dette menyvalget er det ikke alltid alle dataelementer dukker opp. Velg 'Data elements' så finner du alle dataelementer som er tilgjengelig. 
![image](https://github.com/user-attachments/assets/4dab126c-54af-4345-97e4-4f2c22c2c7fc)

#### Hvordan filtrerer jeg et dashbord på f.eks. aldersgruppe?
Ved å trykke på menyvalget "Add filter" får man opp en rekke alternativer for filtrering av hele dashbordet:

**1**

![image](https://github.com/user-attachments/assets/8f61cc33-c0c9-4fb1-bfdf-61cb3a68691e)

**2**

![image](https://github.com/user-attachments/assets/5af2d006-a279-4ac9-b5ef-1d0cf27efa54)

Her dukker alle filtermuligheter for dashbordet opp. Om man deretter velger aldersgruppe, vil man få opp en meny hvor man kan velge de forskjellige gruppene som er tilgjengelig:

**3**

![image](https://github.com/user-attachments/assets/7475f68d-1bbe-409b-ac4c-356b23e7121d)

Etter å ha trykket på "Confirm" vil hele dashbordet representere data for de valgte gruppene, i dette tilfellet personer i aldersgruppene 0-4 _og_ 10-19.

#### Hvordan sammenlikne aldersgrupper?

For å sammenlikne aldersgrupper i en visualisering i et dashboard (her: _SYSVAK - influensavaksinasjonsdekning_), må man åpne visualiseringen i Data Visualizer.

**1**

Trykk på de tre prikkene øverst til høyre i det spesifikke dashboardet. Trykk deretter "Open in Data Visualizer app".

![image](https://github.com/user-attachments/assets/2b5ac2c1-5750-4193-a958-22848904f4f5)

**2**

Dra tilhørende aldersgruppe (her: _Aldersgruppe (influensavaksinasjon)_) til "Series"-feltet.

![image](https://github.com/user-attachments/assets/46dab023-75c9-48fc-b7c4-e60083fe2b04)

**3**

Da vil du få opp en boks der du kan velge hvilke aldersgrupper du vil sammenlikne (her: _65-74_ og _75+_). Flytt disse over til "Selected Items" ved å markere de og bruke pilene. Trykk deretter "Update" nederst i høyre hjørnet.

![image](https://github.com/user-attachments/assets/06bd0817-235a-479d-86b2-b01a8c7496a2)

Da vil du få et dashboard med to grafer - en for hver av aldersgruppene.



#### Jeg mistenker at data ikke er oppdatert. Hvordan kan jeg sjekke?
Når det blir trangt på aksene, kan det hende at DHIS2 vil fjerne akselabel for den siste tidsperioden det presenteres data for. Første steg er derfor å hovre over borterste datapunkt i visualiseringen for å se hvilken uke som er presentert:
![image](https://github.com/user-attachments/assets/aff7104c-9fcf-40ed-abc8-b59139a8592c)

Denne tilnærmingen fungerer ikke dersom det er null tilfeller i siste uke i visualiseringen. Dersom dette er tilfellet, kan man:

**1**

Gå til data visualizer appen

![image](https://github.com/user-attachments/assets/f32a0879-5dc9-41c3-b552-d1a648cb30f3)

**2**

Trykke på "Data", sette "Data Type" til "Data elements", søke på datapunktet du er interessert i, flytte det til "Selected Items" og trykke "Update"
![image](https://github.com/user-attachments/assets/5983a3a3-d809-4b75-a94c-c8d4fc943e21)

**3**

Trykk på "Period", sett "Period type" til "Weeks", flytt "This week" til "Selected Periods" og trykk "Update".
![image](https://github.com/user-attachments/assets/9358c941-e504-4ee1-927e-ca5e9af33cc2)

Du vil nå få opp en tabell som viser de siste tretten ukene, inkludert inneværende, og den siste av disse ukene med et tall i vil være siste uke det har kommet data for. Merk at det varierer fra dataprodukt til dataprodukt hvorvidt det sendes data for inneværende uke, så det er ikke sikkert det er et avvik dersom data kun er tilgjengelig til og med forrige uke.

### Bugs

#### Jeg tror det er feil i tallene
Se egen side om [Hvordan melde feil](Feil)

#### Når jeg logger på får jeg en fæl feilmelding
30.9.24: 
![image](https://github.com/user-attachments/assets/31c9c6ab-9f41-4415-824d-04f74c03cc04)
Dersom du får denne, er du egentlig logget inn. For å fikse det, kan du redigere bort service-worker.js fra nettadressen, eller trykke på en lenke direkte til et dashbord sånn som [denne](https://fida-kol.fhi.no/dhis-web-dashboard/#/kdo19xiNgEL).

#### Gamle bydeler i Oslo
Vi har noen sporadiske tilfeller (feil) på tellinger på data fra _Marka_ og _Sentrum_. Det er svært få, men det betyr og at de kommer opp som forslag der man kan navigere i geografi. 

Dette kan det hende vi rydder opp i i framtiden, men vi er ikke så glad i å slette data - og dataene må slettes før vi kan fjerne 'spøkelsesbydelene'. 
