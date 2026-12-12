# Lokal utvikling

Krever Node.js 22. Fra rotmappen i repoet kjør:

    npm ci
    npm run dev

Åpne http://localhost:3000.

## Kvalitetssjekker

Enhetstester og komponenttester:

    npm test

Lint og TypeScript:

    npm run lint
    npx tsc --noEmit

Produksjonsbygg og nettlesertester:

    npx playwright install chromium
    npm run build && npm run e2e

Chromium-installasjonen trengs første gang du kjører Playwright lokalt.

## Data og miljøvariabler

Dashboardet leser registerdata fra JSON-filer i repoet. Vanlig lokal kjøring krever ingen database eller API-nøkler. KI-funksjonen kan trenge Vercel AI Gateway-oppsett; se .env.example og koden for hvilke lokale variabler som trengs. Ikke legg nøkler i Git eller i wiki-en.

## Pull request

Vercel lager forhåndsvisning for pull requests. GitHub Actions kjører lint, typesjekk, tester, bygg og sikkerhetssjekker. Vent på grønne sjekker før endringen merges.

Se [README](https://github.com/Khhashi/helse-kvalitet-dashboard#kjør-lokalt) og [bidragsguiden](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/CONTRIBUTING.md) for mer.

Tilbake til [[Home]].