# Helsekvalitet

Helsekvalitet viser samlede tall fra Tonsilleregisteret. Du kan sammenligne helseforetak i en tabell og på et kart, eller åpne en side med detaljer.

> Tallene gjelder grupper, ikke enkeltpasienter. Ikke bruk dem til å velge behandling. Dette er et uavhengig prosjekt, ikke laget av eller for SKDE eller Helse Nord.

## Start her

- [[Lokal utvikling|Lokal-utvikling]] – start appen og kjør testene.
- [[Arkitektur|Arkitektur]] – se hvordan appen bruker data og lager diagrammer.
- [[Data og tolkning|Data-og-tolkning]] – lær hva tallene viser og hvor usikre de kan være.
- [[Bidrag|Bidrag]] – se hvordan du kan hjelpe til.

## Dette viser dashboardet

- Tall for blødning, smerter og symptomfrihet.
- Sammenligning av helseforetak, år og landssnitt.
- Kart, søk og lenker som lagrer valgene dine.
- Detaljsider med tall for hvert år, antall pasienter og usikkerhet.
- KI-svar på spørsmål om tallene. Noen spørsmål får faste svar hvis KI-tjenesten ikke virker.

## Teknologi

| Del | Teknologi |
|---|---|
| App | Next.js 16, React 19, TypeScript |
| Utseende | Tailwind CSS |
| Data | JSON-filer fra Tonsilleregisteret |
| Tester | Vitest, Playwright og axe |
| Drift | Vercel |

## Lenker

- [Prøv live demoen](https://helse-kvalitet-dashboard.vercel.app)
- [README og oppstart](https://github.com/Khhashi/helse-kvalitet-dashboard#kjør-lokalt)
- [Arkitekturdokument](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/docs/ARCHITECTURE.md)
- [Bidragsguide](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/CONTRIBUTING.md)
- [Sikkerhetspolicy](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/SECURITY.md)

Dataene er publisert av [SKDE](https://www.skde.no/). Tall basert på få pasienter er mer usikre. Les [[Data og tolkning|Data-og-tolkning]] før du sammenligner.