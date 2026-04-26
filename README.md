# LK20 Årsplanlegger — Demo

En klikkbar prototype som kjører helt lokalt i nettleseren. Ingen konto, ingen LMS, ingen data sendes ut.

## Slik starter du

Dobbeltklikk `index.html` for å åpne i nettleseren. Alt fungerer som en vanlig fil — du trenger ingen server.

State lagres i `localStorage`, så du kan stenge og åpne fanen igjen og finne planen du jobbet med.

## Ny struktur (april 2026)

Hver fag har sin egen **fagplan**. I tillegg får du:

- **Oversikt** — en kalender på tvers av alle fag som viser når temaer ligger parallelt
- **Per-fag fane** — én fane per fag (Norsk, Naturfag, …) med fagets egen periodeliste
- **Målsporing** — alle kompetansemål samlet, gruppert per fag
- **Ukeplan** — generer en arbeidsoversikt eller utskriftsversjon for én valgt uke

Når du jobber i en fagplan og åpner en periode, sjekker AI om det finnes parallelle perioder i andre fag. Hvis ja, foreslår den hvilke mål som kan kobles inn slik at samme arbeid dekker begge fag.

## Tre demoflyter

### 1. Anne Berg (kontaktlærer · 6. trinn) — Norsk + Samfunnsfag

For å demonstrere **tverrfaglige koblinger på tvers av fagplaner**.

Forslag til klikk-rute:

1. Start i **Oversikt** — ser du tre uker (uke 41–43) der både Norsk og SAF har en aktiv periode.
2. Klikk **Norsk**-fanen og se «⇄ Parallelt» merkingen på «Tekstskaping om reklame og medier».
3. Åpne den perioden — i drawer ser du «✦ Tverrfaglige koblinger fra AI» som peker direkte til SAF-perioden «Kommersialisme og forbruk».
4. Klikk **«Koble»** — målet (NOR-KM07) blir lagt til SAF-perioden. Toast bekrefter.
5. Bytt til **Ukeplan**-fanen, velg uke 41 i dropdownen — du ser begge fagaktiviteter for samme uke.
6. Bytt til **«Utskrift til hjem»** — pen ukeplan klar for foreldre.

### 2. Marius Lien (faglærer naturfag · 7. trinn) — kun Naturfag

For å vise **dybde i ett fag** + hva tverrfaglig forslag ser ut som når kun ett fag finnes.

Forslag til klikk-rute:

1. Direkte i **Naturfag**-fanen, åpne «Biologisk mangfold i nærmiljøet».
2. Tverrfaglig panel viser at *hvis* SAF var i planen ville disse målene koblet seg på (men knappen er disabled — riktig oppførsel når faget ikke finnes).
3. Få AI-forslag på alle tre feltene — vis hvor spesifikke de er.
4. Bytt til **Målsporing** — 21 mål, telleren viser hvor langt han er kommet.

### 3. Eldar Nilsen (ny lærer · 5. trinn) — onboarding

Veiviseren er forhåndsutfylt med to eksempel-temaer (Vannets kretsløp og Min familie og min historie) og to fag (NAT, SAF). Etter «Fullfør» får du to fagplaner — én tema havner i hver fagplan automatisk. Du kan deretter legge til flere perioder via **«+ Ny periode»**-knappen i hver fagplan.

## Hva er ekte og hva er demo

| Ekte | Demo / hardkodet |
| --- | --- |
| Alle 60+ LK20-kompetansemål for 5.-7. trinn (gjengitt ordrett fra Udir) | AI-svar er forhåndsskrevne per persona × periode × felt |
| State management, localStorage-persistens, kalender, ukeplan-generator | Tverrfaglige forslag er kuratert per persona |
| Parallell-deteksjon (overlapp i ukenummer på tvers av fagplaner) | Chat-svar matches på nøkkelord |
| Periode-koblinger som faktisk legger til mål i annen fagplan | — |

I produktet vil alle AI-svar være ekte — generert av Claude med dine fagplaner som kontekst.

## Tilbakestilling

«↩ Bytt persona» øverst til høyre nullstiller demoen. State er lagret under `lk20demo:v2` i localStorage.
