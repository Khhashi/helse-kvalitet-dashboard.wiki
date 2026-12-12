# Helsekvalitet

Velkommen til utviklerwikien for Helsekvalitet. Dashboardet viser aggregerte kvalitetsdata fra Tonsilleregisteret og lar deg sammenligne helseforetak i tabell, på kart og på egne detaljsider.

> Tallene beskriver grupper og skal ikke brukes til beslutninger om enkeltpasienter. Dette er et uavhengig prosjekt, ikke laget av eller for SKDE eller Helse Nord.

## Kom i gang

- [[Lokal utvikling|Lokal-utvikling]] – kjør appen og sjekk endringer
- [[Arkitektur|Arkitektur]] – forstå datakilden, beregningene og appens oppbygning
- [[Data og tolkning|Data-og-tolkning]] – hva tallene betyr og hvordan usikkerhet vises
- [[Bidrag|Bidrag]] – tester, pull requests og sikkerhetsfeil

## Hva dashboardet viser

- Resultater for blødning, smerter og symptomfrihet
- Sammenligning av helseforetak, år og landssnitt
- Interaktivt kart, søk og delbare lenker til valgte visninger
- Detaljsider med utvikling over tid, antall pasienter og usikkerhet
- KI-spørsmål om tallene, med faste datasvar som reserve når KI-tjenesten ikke svarer

| Område | Teknologi |
|---|---|
| App | Next.js 16, React 19, TypeScript |
| Stil | Tailwind CSS |
| Data | JSON-filer fra Tonsilleregisteret |
| Tester | Vitest, Playwright og axe |
| Hosting | Vercel |

## Kilder og dokumentasjon

- [Live demo](https://helse-kvalitet-dashboard.vercel.app)
- [README og oppstart](https://github.com/Khhashi/helse-kvalitet-dashboard#kjør-lokalt)
- [Arkitekturdokument](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/docs/ARCHITECTURE.md)
- [Bidragsguide](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/CONTRIBUTING.md)
- [Sikkerhetspolicy](https://github.com/Khhashi/helse-kvalitet-dashboard/blob/main/SECURITY.md)

Tonsilleregisterets data er publisert av [SKDE](https://www.skde.no/). Tallene kan være usikre når få pasienter inngår; se [[Data og tolkning|Data-og-tolkning]].