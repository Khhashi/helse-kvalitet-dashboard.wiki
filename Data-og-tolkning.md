# Data og tolkning

Dashboardet bruker aggregerte resultatdata fra Tonsilleregisteret, publisert av SKDE. Det viser gruppedata per helseforetak, indikator og år – ikke journalopplysninger om enkeltpersoner.

## Hva tallene betyr

- **Resultat/prosent** viser registerets mål for den valgte indikatoren og perioden.
- **Antall pasienter** viser hvor mange som inngår i resultatet. Små tall gir større usikkerhet.
- **Landssnitt** er sammenligningsgrunnlaget for helseforetakene i visningen.
- **Utvikling over tid** bør leses sammen med antall pasienter og usikkerheten for hvert år.

Indikatorene har ulik retning. For noen er lavere verdi ønskelig, for andre høyere. Dashboardet bruker metadata fra datasettet for å vise riktig retning.

## Usikkerhet og sammenligninger

En enkel rangering kan få små helseforetak til å se best eller dårligst ut på grunn av tilfeldige variasjoner. Derfor merker dashboardet «bedre» eller «svakere» enn snittet bare når hele 95 % Wilson-intervallet ligger på én side av snittet.

Sammenligningene korrigerer ikke for at mange helseforetak vurderes samtidig. Enkelte forskjeller kan derfor fortsatt oppstå tilfeldig. Et resultat uten merking betyr ikke nødvendigvis at foretakene er like; det betyr at dataene ikke gir grunnlag for å markere en tydelig forskjell med denne metoden.

## Bruk med omtanke

Dette dashboardet er et visningsverktøy for aggregerte kvalitetsdata, ikke en rangering av klinisk kvalitet eller et grunnlag for valg av behandling. Tallene skal ikke brukes til beslutninger om enkeltpasienter. Se registerets kildedokumentasjon for metode og definisjoner.

Prosjektet er uavhengig og ikke laget av eller for SKDE eller Helse Nord. KI-funksjonen kan hjelpe med å forklare tallene, men kan ta feil og erstatter ikke registerets dokumentasjon eller faglig vurdering.

- [SKDE](https://www.skde.no/)
- [README og datakilde](https://github.com/Khhashi/helse-kvalitet-dashboard)
- [Arkitektur og beregninger](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/docs/ARCHITECTURE.md)

Tilbake til [[Home]].