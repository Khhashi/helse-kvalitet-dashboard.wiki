# Tall og usikkerhet

Dashboardet bruker samlede tall fra Tonsilleregisteret. SKDE publiserer dataene. Tallene gjelder grupper av pasienter ved hvert helseforetak, for en bestemt indikator og et bestemt år. De viser ikke opplysninger om enkeltpersoner.

## Slik leser du tallene

- **Resultat i prosent:** viser verdien for indikatoren du har valgt.
- **Antall pasienter:** viser hvor mange personer tallet bygger på. Få pasienter gir større usikkerhet.
- **Landssnitt:** viser gjennomsnittet for helseforetakene i visningen.
- **Utvikling over tid:** se både på resultatet, antall pasienter og usikkerheten for hvert år.

For noen indikatorer er et lavt tall ønskelig. For andre er et høyt tall ønskelig. Dashboardet bruker informasjon fra datasettet for å vise dette riktig.

## Usikkerhet og sammenligning

Når få pasienter inngår, kan tilfeldige utslag få et helseforetak til å se best eller dårligst ut. Derfor merker dashboardet bare et resultat som «bedre» eller «svakere» enn snittet når 95 %-intervallet ligger helt på én side av snittet. Intervallet viser hvor usikkert resultatet kan være.

Beregningen tar ikke hensyn til at mange helseforetak sammenlignes samtidig. Derfor kan noen tydelige forskjeller fortsatt skyldes tilfeldigheter.

Hvis et resultat ikke har merket «bedre» eller «svakere», betyr det ikke at helseforetakene er like. Det betyr at tallene ikke gir nok grunnlag til å vise en tydelig forskjell med denne metoden.

## Bruk tallene med omtanke

Dashboardet viser samlede kvalitetsdata. Det er ikke en rangering av hvor gode helseforetakene er, og tallene skal ikke brukes til å velge behandling for enkeltpasienter. Se dokumentasjonen fra registeret for detaljer om metode og definisjoner.

Dette er et uavhengig prosjekt. Det er ikke laget av eller for SKDE eller Helse Nord. KI-funksjonen kan forklare tallene, men kan ta feil. Den erstatter ikke registerets dokumentasjon eller faglig vurdering.

- [SKDE](https://www.skde.no/)
- [README og datakilde](https://github.com/Khhashi/helse-kvalitet-dashboard)
- [Hvordan tallene regnes ut](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/docs/ARCHITECTURE.md)

Tilbake til [[Home]].