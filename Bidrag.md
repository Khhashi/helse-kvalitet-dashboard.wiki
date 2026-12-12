# Bidrag

Takk for at du vil bidra til Helsekvalitet.

## Arbeidsflyt

1. Opprett eller finn en issue som beskriver hva som skal løses.
2. Lag en egen branch fra main.
3. Gjør endringen og legg til tester for ny funksjonalitet.
4. Kjør kontrollene lokalt:

       npm run lint
       npx tsc --noEmit
       npm test
       npm run build && npm run e2e

5. Åpne en pull request som viser til issuen. Hold endringen liten og forklar hva som er endret og hvorfor.

GitHub Actions kjører sjekkene på pull requests. Vercel lager en forhåndsvisning. Vent til sjekkene er grønne og se over forhåndsvisningen før merge.

## Retningslinjer

- Skriv på norsk og bruk klarspråk i brukergrensesnittet.
- Legg beregninger i src/lib så de kan testes uten nettleser.
- Ta hensyn til datakilde, indikatorretning, pasientantall og statistisk usikkerhet.
- Ikke presenter dashboardet som medisinsk rådgivning eller som en rangering av klinisk kvalitet.
- Ikke legg hemmeligheter, personopplysninger eller rådata som ikke er publisert av kilden i repoet.

Se [bidragsguiden](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/CONTRIBUTING.md) og [[Data og tolkning|Data-og-tolkning]].

## Sikkerhetsfeil

Ikke publiser detaljer om en sårbarhet i en offentlig issue eller pull request. Følg [sikkerhetspolicyen](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/SECURITY.md).

Tilbake til [[Home]].