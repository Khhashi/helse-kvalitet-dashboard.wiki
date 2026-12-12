# Hvordan Helsekvalitet er bygget

Helsekvalitet er laget med Next.js. Dataene ligger i JSON-filer i repoet. Appen lager sidene på forhånd og Vercel viser dem. Det finnes ingen database eller innlogging.

| Del | Hva den gjør |
|---|---|
| `src/data` | Inneholder registertall og forklaringer på indikatorene |
| `src/lib/data.ts` | Leser og sjekker tallene |
| `src/lib/filters.ts` | Filtrerer og sorterer tallene |
| `src/lib/stats.ts` | Regner ut gjennomsnitt, usikkerhet og forskjeller |
| `src/lib/viewState.ts` | Leser valgene fra lenken og lager lenker som kan deles |
| `src/app` | Inneholder oversikten og detaljsidene |
| `src/components` | Inneholder tabell, kart og diagrammer |

## Slik kommer dataene fram

1. Appen leser JSON-filene gjennom `src/lib/data.ts`.
2. Next.js lager oversikten og detaljsidene.
3. Valg av indikator, år og område lagres i nettadressen.
4. Appen filtrerer og regner ut gjennomsnitt uten å hente mer data fra serveren.
5. Detaljsiden sammenligner valgt helseforetak med et annet foretak og landssnittet for hvert år.

## Tall og usikkerhet

For noen indikatorer er et lavt tall best. For andre er et høyt tall best. Appen leser hvilken retning som gjelder for hver indikator.

Appen merker bare en forskjell fra snittet når hele 95 %-intervallet ligger over eller under snittet. Intervallet viser hvor usikkert tallet er. Antall pasienter vises fordi tall fra små grupper er mer usikre.

Beregningen tar ikke hensyn til at mange helseforetak sammenlignes samtidig. Derfor kan noen forskjeller fortsatt skyldes tilfeldigheter. Les mer på [[Data og tolkning|Data-og-tolkning]].

## KI-spørsmål

Spørsmål går fra nettleseren til en serverrute og videre gjennom Vercel AI Gateway. Nøkkelen ligger på serveren, ikke i nettsiden. Hvis KI-tjenesten ikke svarer, kan appen bruke faste svar fra datasettet for noen spørsmål.

KI-svar forklarer tall. De er ikke medisinske råd.

## Les mer

Se [arkitekturdokumentet](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/docs/ARCHITECTURE.md) for diagrammer og flere detaljer om data og valg i appen. Se [[Lokal utvikling|Lokal-utvikling]] for tester og automatiske sjekker.

Tilbake til [[Home]].