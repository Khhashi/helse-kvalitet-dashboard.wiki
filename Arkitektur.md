# Arkitektur

Helsekvalitet er en Next.js-app som bygger sidene fra lokale JSON-data. Oversikten er statisk forhåndsbygd og leveres fra Vercel CDN. Det finnes ingen database eller innlogging.

| Del | Ansvar |
|---|---|
| src/data | Registerdata og indikatorbeskrivelser i JSON |
| src/lib/data.ts | Leser og validerer dataene; felles datatilgang |
| src/lib/filters.ts | Filtrering og sortering som rene funksjoner |
| src/lib/stats.ts | Vektet snitt, 95 % intervall og sammenligning |
| src/lib/viewState.ts | Validerer valg i URL-en og bygger delbare visninger |
| src/app | Oversikts- og detaljsider |
| src/components | Interaktive tabeller, kart og diagrammer |

## Dataflyt

1. JSON-filene leses gjennom src/lib/data.ts.
2. Next.js bygger oversikten og de kjente detaljsidene.
3. Brukerens valg for indikator, år og område ligger i URL-en.
4. Rene funksjoner filtrerer og regner ut snitt i klienten uten ekstra serverkall.
5. Detaljsiden viser utvikling per år for helseforetaket, sammenligningsforetaket og landssnittet.

## Beregninger og usikkerhet

Resultatene har ulik ønsket retning: noen indikatorer er best når resultatet er lavt, andre når det er høyt. Metadataene angir retningen. Dashboardet markerer forskjeller fra snittet bare når 95 % Wilson-intervallet ligger helt på én side av snittet. Antall pasienter vises fordi små grupper gir større usikkerhet.

Metoden korrigerer ikke for at mange helseforetak sammenlignes samtidig, så enkelte tilsynelatende forskjeller kan fortsatt skyldes tilfeldigheter. Se [[Data og tolkning|Data-og-tolkning]].

## KI-rute

KI-spørsmål går fra nettleseren via en serverrute og Vercel AI Gateway. Nøkkelen ligger derfor ikke i klientkoden. For noen spørsmål brukes faste svar fra datasettet dersom KI-tjenesten ikke svarer. KI-svar er forklaringer, ikke medisinske råd.

## Detaljer

Se [arkitekturdokumentet](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/docs/ARCHITECTURE.md) for diagrammer, datamodell og designbeslutninger. Kodekontroller og CI står i [[Lokal utvikling|Lokal-utvikling]].

Tilbake til [[Home]].