# Kjør appen på din maskin

Du trenger Node.js 22. Kjør disse kommandoene fra hovedmappen:

```bash
npm ci
npm run dev
```

Åpne [http://localhost:3000](http://localhost:3000).

## Sjekk appen

Kjør tester:

```bash
npm test
```

Sjekk koden:

```bash
npm run lint
npx tsc --noEmit
```

Bygg appen og kjør nettlesertestene:

```bash
npx playwright install chromium
npm run build && npm run e2e
```

Du trenger bare å installere Chromium første gang du kjører Playwright på maskinen din.

## Data og nøkler

Appen leser tall fra JSON-filer i repoet. Du trenger ikke database eller API-nøkler for vanlig lokal bruk.

KI-funksjonen kan trenge oppsett for Vercel AI Gateway. Se .env.example og koden for hvilke verdier du trenger. Ikke legg nøkler i Git eller Wiki-en.

## Send inn en endring

Vercel lager en testversjon for hver pull request. GitHub Actions kjører kodekontroll, tester, bygg og sikkerhetssjekker. Vent til alle sjekkene er grønne før du ber om å få endringen slått sammen.

Les [README](https://github.com/Khhashi/helse-kvalitet-dashboard#kjør-lokalt) og [bidragsguiden](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/CONTRIBUTING.md) for mer hjelp.

Tilbake til [[Home]].