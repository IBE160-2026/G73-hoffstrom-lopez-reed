# Kostnadsoverslaget og sjekklista før lukking av E3

## 2026-12-09 kl. 20:07 — Theodor Gimming

### Oppgave
Theodor ba om å:
- merge PR #19;
- sjekke kostnadsoverslaget i beslutning 13 mot OpenRouters priser;
- oppdatere README-radene i sjekklista (§1.6);
- føre i `issues.md` at Felipe tar klone-testen i stedet for Thomas, fordi Thomas' Mac ble ødelagt.

Alt skulle ligge i én PR, som Claude merger når suiten er grønn.

### Plan
- Merge PR #19, så en ny gren `docs/lukk-e3-kostnad-sjekkliste` fra `main`.
- Hente OpenRouters offentlige liste over endepunkter for modellen (uten nøkkel) og regne ut overslaget på nytt for 700 og 300 tokens og for briefen.
- Oppdatere §1.6, `issues.md` og merknaden for E3-S07 i `epics.md` (Thomas → Felipe).

### Resultat
- **PR #19** er merget (`f7ea334`).
- **Beslutning 13:** overslaget holder.
  - Det billigste endepunktet koster nå 0,020 og 0,200 per million tokens (før 0,036 og 0,50), som gir omtrent USD 0,000074 per kall.
  - Det dyreste er uendret, 0,60 og 2,40, som gir omtrent USD 0,0011 per kall.
  - De målte kallene ligger under overslaget.
- **Sjekklista §1.6:** «Miljøvariabler» og «mappestruktur og lenker» står som ✅. «README stemmer med koden» står som ◐ til Felipe har kjørt klone-testen.
- **`issues.md`:** punktene om kostnadsoverslaget, om at Thomas tar klone-testen, og om README-radene er lukket. Et nytt punkt sier at Felipe tar klone-testen.
- **`notater.md`:** to nye KI-feil:
  - `[x ]`-avkryssingen fra 02.12;
  - «resultatet hans» i `epics.md` (02.12), og «Han følger» om Felipe, som ble fanget før commit i dag.

### Åpne punkter
- Felipe kjører klone-testen for E3-S07 (står i `issues.md`).
- Lesersjekken av briefen (FR12) og omskrivingen av rapporten gjenstår (står i `issues.md`).
