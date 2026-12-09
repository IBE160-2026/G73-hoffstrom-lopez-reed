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

## 2026-12-09 kl. 20:41 — Theodor Gimming

### Oppgave
Føre inn Felipes klone-test for E3-S07, skrive funnet om den gamle lokale kopien i `notater.md`, oppdatere `issues.md`, og sette E3-S07 og «README stemmer med koden» til ✅. Merge når suiten er grønn.

### Plan
- Tiden manglet i det Theodor limte inn. Claude spurte, og Theodor oppga ca. 3–5 min som et anslag.
- Loggen for klone-testen ligger i Felipes mappe, som avtalt i `issues.md` og som ved klone-testen 03.11.

### Resultat
- Klone-testen er ført i [`.logs/felipe-knudstad-lopez/`](../felipe-knudstad-lopez/).
- **README:** «Tid»-linjen sier nå ca. 3–5 min, merket som et anslag.
- **`epics.md`:** E3-S07 er ✅, med en ny linje i endringsloggen.
- **Sjekklista §1.6:** «README stemmer med koden» er ✅.
- **`issues.md`:** punktet om klone-testen er lukket.
- **`notater.md`:** nytt funn om den gamle lokale kopien.

### Åpne punkter
Ingen nye. Lesersjekken av briefen (FR12) og omskrivingen av rapporten står fortsatt i `issues.md`.

## 2026-12-09 kl. 20:46 — Theodor Gimming

### Oppgave
Theodor bestemte at E3-S08 (kart) ikke blir bygd, fordi det ikke er tid før levering 15.12. Storyen skulle merkes som utsatt i `epics.md` med begrunnelse og nevnes under begrensninger og videre arbeid i rapportutkastet. Ingenting av kartet skulle lages, og arbeidet skulle merges når suiten var grønn.

### Plan
- Ny status ⏸ utsatt i forklaringen øverst i `epics.md`, fordi forklaringen bare hadde ✗ forkastet, som betyr noe annet.
- Ny 2.5 «Begrensninger og videre arbeid» i rapporten, merket UTKAST. 4.2 i malen handler om begrensninger ved KI, ikke ved produktet.

### Resultat
- **`epics.md`:** E3-S08 står som ⏸ utsatt, med begrunnelse og en linje i endringsloggen.
- **Sjekklista §2:** punkt 9 står som utsatt.
- **Rapporten:**
  - ny 2.5 om det som ikke er bygd (kart og tidsvelger), begrensningene i resultatet og i KI-laget, og videre arbeid, med kilder;
  - 7.2 viser til 2.5;
  - 2.4 sa at PR #14 og #16 var åpne, og er rettet til at de er merget 09.12.
- Ingen kode er endret.

### Åpne punkter
Ingen nye.
