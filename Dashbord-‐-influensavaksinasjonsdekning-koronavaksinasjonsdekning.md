Det er to dashbord fra SYSVAK med formål å vise dekningsgrader for vaksinasjon:

- [SYSVAK - influensavaksinasjonsdekning](https://fida-kol.fhi.no/dhis-web-dashboard/#/sGaFqkBedhd)
- [SYSVAK - koronavaksinasjonsdekning](https://internal-fida.fhi.no/dhis-web-dashboard/#/stTHZOirjw2)

Disse viser andel vaksinerte i prosent og kan filtreres på kommune, kjønn og aldersgruppe.

**OBS!** Vi skulle gjerne opprettet visualiseringer som støttet sammenlikning av dekningsgrad mellom kommuner direkte, men det kolliderte med en bug i visualiseringsplattformen som vi ikke har funnet ut av. For å sammenlikne kommuner må man nå først se på tallene for én kommune og deretter den neste. Hvis ikke får man total dekningsgrad for de to kommunene.

## Datagrunnlag
- SYSVAK (se [dokumentasjon](/folkehelseinstituttet/FIDA/wiki/Dataprodukt-Vaksinasjoner-(SYSVAK)))
- Folkeregisteret (se [dokumentasjon](/folkehelseinstituttet/FIDA/wiki/Dataprodukt-Befolkningsgrunnlag-(Folkeregisteret)))

**OBS!** Siden deltagelse i vaksinasjonsprogram styres av fødselsår, ikke fødselsdato, beregnes aldersgruppen til referansepopulasjonen også basert på fødselsår slik at dekningsgraden skal reflektere den reelle andelen personer i _vaksinasjonsprogrammet_ som har blitt vaksinert, ikke i den faktiske _aldersgruppen_. Dette betyr i praksis at aldersgruppe baseres på alder per 31.12. i sesongen som prosesseres.

## Oppdateringsfrekvens
SYSVAK-dataene oppdateres daglig, mens folkeregisterdataene oppdateres en gang i uka.