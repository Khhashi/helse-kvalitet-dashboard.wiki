# Bidra til Helsekvalitet

Takk for at du vil bidra.

## Slik gjør du en endring

1. Finn en issue om oppgaven, eller lag en ny.
2. Lag en egen gren fra `main`.
3. Gjør endringen. Legg til tester for ny funksjon.
4. Kjør kontrollene:

   ```bash
   npm run lint
   npx tsc --noEmit
   npm test
   npm run build && npm run e2e
   ```

5. Åpne en pull request som viser til issuen. Skriv hva du endret og hvorfor. Hold endringen liten.

GitHub Actions kjører kontrollene. Vercel lager en testversjon av appen. Vent til alle kontrollene er grønne, og se gjennom testversjonen før du ber om å få endringen slått sammen.

## Dette ber vi om

- Skriv på norsk og bruk enkle ord i appen.
- Legg beregninger i `src/lib`. Da kan de testes uten nettleser.
- Ta hensyn til datakilden, hva indikatoren måler, hvor mange pasienter som inngår og usikkerheten i tallene.
- Ikke framstill dashboardet som medisinske råd eller en rangering av kvaliteten på behandling.
- Ikke legg inn hemmeligheter, personopplysninger eller data som ikke er publisert av kilden.

Les [bidragsguiden](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/CONTRIBUTING.md) og [[Data og tolkning|Data-og-tolkning]].

## Meld fra om sikkerhetsfeil

Ikke legg detaljer om en sikkerhetsfeil i en offentlig issue eller pull request. Følg [sikkerhetspolicyen](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/SECURITY.md).

Tilbake til [[Home]].