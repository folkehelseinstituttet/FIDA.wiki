### Hva er FIDA
FIDA er et prosjekt på FHI, som i første omgang (2024-2026) skal levere ikke-offentlige statistikker til kommuneoverlegene sammen med KS. Statistikkene er ikke offentlig tilgjengelig av personvernhensyn: De kan inneholder informasjon som for sjeldne sykdommer/små kommuner kan brukes til å identifisere mennesker. 


### Hvordan får jeg tilgang på dataene for kommunen min
Beklager men dette er et pilotprosjekt veldig få får tilgang på. Data er bare tilgjengelige for 

1. Kommuneoverleger fra kommuner som er med på piloten. Disse får innsyn i sine kommuner og andre de trenger. Kommunene er Bodø, Drammen, Lier, Molde, Oslo, Sunndal, Ullensaker.
1. Registrene/produsenter av data til kommuneoverlegene. De får innsyn i sine egne data. 

Dersom du er en av pilotbrukerne må kommunen din ha gitt deg tilgang til løsningen - det skjer via en administrator som kan gi deg tilgang til KS produkter. Du vil default se data fra den kommunen som har gitt deg tilgang. 

#### Hvordan kan jeg se andre kommuner enn min egen
Kommuneleger har tilgang på kommunestatistikken hjemlet i smittevernloven §2-2 (se mer informasjon i [bruksvilkårene](Bruksvilkår)). Dette er en svært vid hjemmel, og du kan derfor selv bestemme hvilke kommuner du skal ha tilgang til, men du må beskrive hvorfor og hvor lenge. 

Smittevernloven gir deg rett på å se de data du trenger. Etterhvert vil det bli en selvbetjeningsløsning på dette, til å begynne med kan du melde fra om behov/begrunnelse og varighet via mail (adressen får du i slack-kanalen som pilotbrukerne har tilgang på ).

#### Formelle avtaler som må være på plass for kommuneleger
Foreløpig beskrivelse av prosessen for å få tilgang til statistikk for kommuneoverlege:
1. Kommune v/ kommunedirektør bekrefter at de vil ta i bruk FHI-tjenester i KS FIKS (avtale mellom KS og kommunen). De fleste har denne på plass
1. Kommune v/ kommunedirektør tildeler rettigheter til ansatte i kommunen (her kommuneoverlege) som skal ha tilgang til applikasjonen (her statistikk for kommuneoverleger) i KS FIKS. Ofte vil da kommunelegen ta kontakt med den i kommunen som kan gi tilgang (varierer fra kommune til kommune)
1. Kommuneoverlege logger seg inn i DHIS2 og må bekrefte å ha lest og forstått de viktigste delene av bruksvilkårene (ingen formell avtale men da vet vi sikker at de har sett dem). Bekrefter dem ikke dette får de heller ikke tilgang til DHIS2.

### Hvordan får jeg tilgang på data for landet/fylket
Det kan du dessverre ikke få, uten å ha gitt deg selv tilgang til hele landet. 
[FHI Statistikk](https://statistikk.fhi.no/) har statistikker som er åpne for alle, og de vil som regel ha oppløsning på fylke/land. 
<Her vil vi beskrive noen statistikker ukesrapporter etterhvert>

### Kan jeg få tilgang til bydeler i min bydel
Ingen av datakildene har levert data på bydelsnivå, men så snart vi får de vil de være tilgjengelig. Datakildene kommer gradvis til å levere bydelsdata: Enten har kilden bydelsdata for alle byer eller ingen. 


### Når blir data tilgjengelig for alle
Statistikken er regnet som sensitiv og blir ikke tilgjengelig for alle. Alle landets kommuneleger skal få tilgang. Vi har ett håp om at noe data kan bli tilgjengelig alt på slutten av 2024.


### Når er dataene fra
Enkleste måte er å se når data er fra er å se på nyeste tidsperiode. Men det er noen fallgruver her p.g.a den tunge veien fra rapportering til presentasjon. 

DHIS2-tjeneren du bruker laster data til de ulike [dataproduktene](Dataprodukt) på forskjellige tidspunkter. Dataproduktene har selv forsinkelser hos seg 
grunnet sen rapportering pasientjournal-system/Helfo/laboratoriesystemer.  Se dokumentasjon på dataprodukter for diskusjon om forsinkelser for noen av dataproduktene er altså siste periode(r) ikke pålitelig. 

Bruker med riktige privilegier kan (om logget på DHIS2) se laste-tidspunktene i [denne rapporten](https://fida-kol.fhi.no/dhis-web-maintenance/index.html#/sqlViews/ZetUz5k1X3g). 

Det kan være opp til 24 timer forsinkelse før data er lastet til de faktisk finnes i statistikkene.

### Hva er et dataprodukt?
Se egen side om [dataprodukter](Dataprodukt)

### Hva er dette Slack
Det er en meldingstjeneste som er tilgjengelig for alle pilotbrukere og der prosjektet kan kommunisere. [Dette er adressen](https://ksfiks.slack.com/archives/C062X15H2R5), men den virker bare dersom du alt har vært invitert og laget en bruker. 

Slack kan kjøres fra en nettleser, eller det kan installeres app på [mobil/pc](https://slack.com/downloads/windows)(mobil-lenker ligger nederst på 'windows'-siden)

<Om det er nødvendig beskriver vi mer her>

### Bugs
#### Når jeg logger på får jeg en fæl feilmelding
30.9.24: 
![image](https://github.com/user-attachments/assets/31c9c6ab-9f41-4415-824d-04f74c03cc04)
DERSOM du får denne, så kan du bare redigere bort service-worker.js fra nettadressen - eller kanskje enklere: Trykke på lenken du brukte om igjen. Du er nemlig pålogget og vil komme rett dit du skal.



