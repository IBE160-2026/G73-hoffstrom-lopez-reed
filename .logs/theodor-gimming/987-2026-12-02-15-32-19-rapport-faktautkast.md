# Faktautkast til refleksjonsrapporten

## 2026-12-02 kl. 15:32 — Theodor Gimming

### Oppgave
Theodor ba om faktautkast til de felles kapitlene i `docs/refleksjon/rapport.md` på en ny gren fra `main`, bygd bare på det som står i repoet:
- hvert avsnitt skulle merkes som UTKAST og vise til kilden for hvert faktum;
- de individuelle refleksjonene (7.4) skulle ikke skrives, men det skulle lages 5–8 hendelser fra `notater.md` per person, etter hvem som styrte øktene;
- arbeidet skulle pushes og få en PR, uten merge.

### Plan
- Lese rapporten, `notater.md` (38 oppføringer), PRD §1, `plan.md`, `resultater.md`, beslutningene, `issues.md` og loggene.
- Kartlegge hvem som styrte øktene ut fra mappene i `.logs/` og forfatteren av commitene.
- Følge fordelingen i `docs/levering-sjekkliste.md` §3 (PR #15). Kapitler med meninger får bare «fakta å bygge på».
- Ikke røre linjene med navnet, så PR-en ikke kolliderer med PR #17.
- Story-ID E0-S25 (ledig, sjekket med `git log --all`).

### Resultat
- **Grenen** `docs/rapport-utkast` er pushet, og PR #18 er åpnet: https://github.com/IBE160-2026/G73-hoffstrom-lopez-reed/pull/18
- **Utkastene:**
  - UTKAST i 2.1–2.4, 3.3, 4.1, 4.2, 5.5, 6.1, 6.2 og 8;
  - FAKTA Å BYGGE PÅ i 3.2, 4.3, 5.1, 5.2, 7.1 og 7.2;
  - bare en merknad om at gruppa skriver selv i 4.4, 6.3 og 7.3.
- **Råstoff til 7.4** står i kapittel 8: 8 hendelser for Theodor og 8 for Felipe. Thomas har ingen oppføringer i `notater.md`. For ham står bare UU-sjekken 03.11, de to funnene (E1-S18 og E1-S19) og merge av PR #11, og det står tydelig.
- **Rettet før commit:**
  - kursmaterialet ligger fortsatt i git-historikken (beslutning 10);
  - Thomas' UU-sjekk ble kjørt på Felipes Mac;
  - fakta som bare finnes på PR #14 og #16, er merket med det.
- **Ordtelling** (`wc -w`): 2 019 før og 5 168 etter, inkludert 513 ord råstoff som skal ut. `pytest`: 812 grønne.

### Åpne punkter
- Gruppa skriver om alle UTKAST-avsnitt med egne ord, og skriver vurderingene i 3.2, 4.3, 4.4, 5.1–5.4, 6.3 og 7.1–7.3.
- Thomas har ikke råstoff til 7.4 i `notater.md`. Han må selv finne hendelser fra felles arbeid.
- Råstoffet til 7.4 i kapittel 8 fjernes før innlevering. Student-ID, dato og ordantall fylles inn.
