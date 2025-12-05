Her kommer noen enkle guider for å lage eller modifisere visualiseringer i DHIS2. Om skjermen din er bred nok, vil du se en innholdsfortegnelse til høyre for denne teksten: 

![image](https://github.com/user-attachments/assets/d4232933-bd4f-4c06-9c12-fcb42204ab27)


For å komme i gang, logg den inn i DHIS2 og gå til "Data visualizer": 
(Du kan og klikke på de tre prikkene oppe til høyre i en visualisering du ser i et dashboard)

![image](https://github.com/user-attachments/assets/2b98c823-ad8e-4cf3-ae33-9c236ec5f8d3)

# Se data kun for din kommune
Før 19. november hadde DHIS2 støtte for at man kunne ha egen kommune som default i visualiseringer, men ha mulighet til å velge andre kommuner når det var aktuelt. Denne funksjonaliteten er borte etter en oppgradering, så nå får man alltid aggregerte data på tvers av alle kommuner man har tilgang på i standard dashbordvisninger. Det er ingen enkel fiks for dette nå annet enn å opprette kopier av hver visualisering man er interessert i, som er eksplisitt filtrert på egen kommune. Her er en guide for hvordan man gjør dette:
1. Gå til dashbordet du bruker og finn aktuell visualisering. Trykk på "..." og deretter "Open in data visualizer app"
   <img width="1200" height="697" alt="image" src="https://github.com/user-attachments/assets/0ff629e0-fa47-4e66-85c2-e3e05bfe2be6" />
1. Klikk på "Organisation unit". Merk at dette kan stå både under "Series" og "Filter" (markert i gult). Fjern flagget for "User organisation unit", trykk på egen kommune og til slutt "Update". 
   <img width="1345" height="821" alt="image" src="https://github.com/user-attachments/assets/b2a5662e-c29d-4099-bc37-916e3ef01b1f" />
1. Klikk på "File" og "Save as..." 
   <img width="1389" height="661" alt="image" src="https://github.com/user-attachments/assets/7205588e-d758-4d80-bc97-ed46d902379b" />
1. Sett navn og beskrivelse som gir mening for deg og trykk "Save" 
   <img width="1299" height="609" alt="image" src="https://github.com/user-attachments/assets/0d7b48e4-4026-4acc-bf3a-f8cafac197bd" />

Du kan nå bokmerke URLen du står på. Ved å gå tilbake til den ved en senere anledning får du opp data kun for din kommune.

# År for år sammenlikning

Gå til visualiseringstype og bytt til "Year over year (line)":
![image](https://github.com/user-attachments/assets/0f827dda-7f28-4a38-ad26-3570e233e3e9)

Trykk på nedrekksmenyen ved siden av "Series" og velg hvilke år du vil sammenlikne.

![image](https://github.com/user-attachments/assets/39586017-438c-41f7-bb36-9c8ed54cda82)

Trykk på nedtrekksmenyen ved siden av "Category" og velg tidsoppløsning og tidsperioden innad i årene du ønsker å sammenlikne.

![image](https://github.com/user-attachments/assets/66f828d1-906a-4d92-9da4-a69c885ad686)

Trykk på "data" og dobbeltklikk på den tidsserien du vil se på. Det kan hende du må filtrere på "Data Type" for at rett tidsserie skal dukke opp. For tellinger må man i så fall filtrere på "Data elements", eller "Indicators" for andelstall.

![image](https://github.com/user-attachments/assets/47fac2b7-e640-4f56-8d8c-5520706d8615)

Du skal nå ha en visualisering som viser sammenlikning av tidsserien år for år.
![image](https://github.com/user-attachments/assets/b57c82a6-f902-4f29-9efd-395a7da4b63d)

# Linjegraf som viser samme tidsserie for forskjellige kommuner

Trykk på "Data" og velg tidsserien du vil se på. Trykk på "Update".

![image](https://github.com/user-attachments/assets/d37ab586-73e4-4edb-b7b3-6e30a639585f)

Trykk på "Organisation unit".

![image](https://github.com/user-attachments/assets/5046a7be-8fa8-49df-9b4d-d1b2495be482)

Velg kommunene du vil sammenlikne og trykk "Update".

![image](https://github.com/user-attachments/assets/9573b8b3-a6ba-4f92-a22b-a20cfbcc2058)

Velg linjegraf som visualiseringstype.

![image](https://github.com/user-attachments/assets/3782923e-d9d2-4d57-8b50-8969dc1c4bf8)

Ta tak i boksen det står "Organisation unit" på og flytt den over til "Series". Trykk "Update" etterpå.

![image](https://github.com/user-attachments/assets/de6c6903-9f4a-4824-98f8-15e4cfd8ae6a)

Du vil nå ha en sammenlikning av de valgte kommunene for default perioden (siste 12 uker). Trykk "Period" og endre om ønskelig.

# Søylediagram med linje på sekundærakse

Noen ganger vil man sammenlikne to størrelser på forskjellig skala, for eksempel et antall og en prosentandel. DHIS2 har støtte for dette.

Trykk på "Data" og dobbeltklikk på de to størrelsene du vil sammenlikne. Trykk "Update".

![image](https://github.com/user-attachments/assets/2cc72ca3-6b5b-49d5-9ca1-0a14e6bdc163)

Velg visualiseringstype "Column".

![image](https://github.com/user-attachments/assets/9ca856e1-f733-414e-b574-9aa6ed0edf9a)

Trykk på "Options" og "Series".

![image](https://github.com/user-attachments/assets/e8635f1b-16cc-409c-a010-a35d8bfc99a1)

Trykk på linjeikonet og "Axis 2" for størrelsen du vil ha på sekundæraksen. Trykk "Update".

![image](https://github.com/user-attachments/assets/e1a5608e-a851-4106-953d-69900ef2c094)

Du skal nå ha en visualisering med både stolper og en linje.

![image](https://github.com/user-attachments/assets/9d58f146-381b-47e5-8b8d-c579cc2e01ba)






