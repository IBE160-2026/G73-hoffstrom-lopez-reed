---
title: "Epics og stories"
status: aktiv
created: 2026-10-16
updated: 2026-11-11
bygger_på: docs/prd.md, docs/arkitektur.md, docs/ux/dashbord.md
---

# Epics og stories

**Bygger på:** [`docs/prd.md`](prd.md) (FR/UU/NFR), [`docs/arkitektur.md`](arkitektur.md) (A1–A8) og [`docs/ux/dashbord.md`](ux/dashbord.md) (skjerm A–C).

## Arbeidsregler

- **Én branch per epic:** `epic/e1-dashbord-v1`, `epic/e2-modell`, `epic/e3-ai-lag`. Én PR inn til main per epic. Store epics kan få delvise PR-er underveis, for eksempel etter E1-S06, så main alltid har noe som kjører.
- **Én commit per story.** Story-ID står først i commit-meldingen:
  ```
  E1-S04: Legg til prediktor-grensesnitt og kalibrert baseline
  ```
  Da finner sensor (og vi) koden til en story med `git log --oneline --grep 'E1-S04'`.
- **Ferdig betyr:** akseptansekriteriene er oppfylt, testen er skrevet og `pytest` er grønn, og statusen under er satt til ✅ *i samme commit*. Avviker oppførselen fra PRD- eller UX-dokumentet, oppdateres det dokumentet i samme commit, med en linje i endringsloggen.
- **Ny eller endret story underveis** legges til her med neste ledige nummer. Nummer gjenbrukes aldri, og forkastede stories markeres ✗ med begrunnelse.
- PR-beskrivelsen lister storyene og lenker til sesjonsloggene for øktene (`.logs/<bruker>/`). `docs/prompts/` er historikk til og med 27.10.

Status: ☐ ikke startet · ◐ pågår · ✅ ferdig · ✗ forkastet · ⏸ utsatt

---

## E0 — Planlegging (fase 2, 16.–23. okt) · branch `epic/e0-planlegging` (merget i PR #2), oppfølging på `epic/e0-oppfolging`

| ID | Story | Leveranse | Status |
|---|---|---|---|
| E0-S01 | PRD | `docs/prd.md` | ✅ |
| E0-S02 | UX-skisser | `docs/ux/dashbord.md` | ✅ |
| E0-S03 | Arkitektur | `docs/arkitektur.md` | ✅ |
| E0-S04 | Epics og stories | `docs/epics.md` | ✅ |
| E0-S05 | Plan, arbeidsflyt og promptlogg oppdatert | `docs/plan.md`, `docs/prompts/` | ✅ |
| E0-S06 | BMAD-validering av PRD, og PRD oppdatert med funnene | `_bmad-output/planning-artifacts/prds/…/validation-report.md`, `docs/prd.md` | ✅ |
| E0-S07 | Beslutning 08 (horisont ved rapportert ETA − H) og nedstrøms dokumenter oppdatert | `docs/beslutninger/08-…`, `docs/epics.md`, `docs/arkitektur.md`, `docs/ux/dashbord.md` | ✅ |
| E0-S08 | Halen rettet fra 24,3 % (absolutt) til 19,5 % (signert forsinket) i alle levende dokumenter | `docs/brief.md`, `docs/brief.no.md`, `docs/status.md`, `docs/addendum.md`, `docs/prd.md` | ✅ |
| E0-S09 | Kursmateriale (`docs/kilder/`) fjernet fra arbeidstreet; beslutning 10 om hvorfor historikken ikke skrives om | `.gitignore`, `docs/beslutninger/10-…` | ✅ |
| E0-S10 | Beslutning 09: AIS-dekning ved kuttpunktene avklart før modellfasen, PRD oppdatert | `docs/beslutninger/09-…`, `pipeline/sjekk_ais_dekning_kutt.py`, `docs/prd.md` | ✅ |
| E0-S11 | Promptlogg 22.10 med vurdering av BMAD-dev-flyten (beholdes for ikke-trivielle stories) | `docs/prompts/2026-10-22.md` | ✅ |
| E0-S12 | Tidsstempelfilteret for AIS-svar trukket ut som funksjon, med test som er vist å feile når filteret fjernes eller svekkes | `pipeline/sjekk_ais_dekning_kutt.py`, `tests/test_ais_filter.py` | ✅ |
| E0-S13 | Beslutning 07 korrigert (flagg/MMSI motbevist, ingen ny henting, 87,1 % som kjent underestimering), brief/status/addendum/PRD/UX fulgt opp | `docs/beslutninger/07-…`, `docs/prd.md` | ✅ |
| E0-S14 | Hentestegene i pipelinen merket som låst: `main()` stopper med forklaring, README og status oppdatert | `pipeline/fetch_ais.py`, `pipeline/fetch_voyages.py`, `README.md` | ✅ |
| E0-S15 | Refleksjonsnotater opprettet: KI-feil fanget logges samme dag (første oppføringer 22.10) | `docs/refleksjon/notater.md` | ✅ |
| E0-S16 | Løpende sesjonslogg: fast ID for alle loggcommits. `docs/prompts/` til og med 27.10, deretter faglærers format i `.logs/<bruker>/` (CLAUDE.md) | `docs/prompts/`, `.logs/` | ◐ løpende |
| E0-S17 | Omfangssjekk for E1: MÅ/KAN, UU-minimum lagt inn i MÅ, avhengigheter koblet om | `docs/epics.md` | ✅ |
| E0-S18 | To avgjørelser før E1-S06: vinduet velger på rapportert ETA i v1, og tider vises avrundet til nærmeste minutt (bare visning) | `docs/epics.md`, `docs/ux/dashbord.md` | ✅ |
| E0-S19 | Resten av faglærers tilbakemelding på PRD-en (punkt 4.2–4.5 og kapittel 5): FR11a og FR11b (feil og kostnad i AI-laget, mock-fallback), UJ-1 og UJ-2, testbare kriterier for FR5–FR7 og FR14, ordliste, FR9 før FR9a, A1 inline | `docs/prd.md` | ✅ |
| E0-S20 | Refleksjonsrapporten opprettet etter kursmalen, med utkast til svar på faglærers to refleksjonsspørsmål. De individuelle refleksjonene står tomme. | `docs/refleksjon/rapport.md` | ✅ |
| E0-S21 | Vercel-deploy: eget inngangspunkt (`wsgi.py`), Python 3.12, utelatelser i bunten, test av at appen ikke skriver til disk. Arkitektur §11. I produksjon på <https://g73-hoffstrom-lopez-reed.vercel.app> (PR #7). | `wsgi.py`, `.python-version`, `vercel.json`, `tests/test_wsgi.py`, `docs/arkitektur.md`, `README.md` | ✅ |
| E0-S22 | `technology.md` fjernet etter faglærers svar (rest, ikke et krav). `.env.example` har fått `OPENROUTER_API_KEY` for kursnøkkelen. Den lokale `.env` er ignorert av git. | `_bmad-output/planning-artifacts/architecture/`, `.env.example` | ✅ |
| E0-S23 | Sjekkliste før levering 15.12: krav fra sensorveiledningen og rapportmalen med status, det som gjenstår i E3, rapportarbeidet og forslag til fordeling | `docs/levering-sjekkliste.md` | ✅ |

---

## E1 — Dashbord v1 på kalibrert baseline (fase 3, 24. okt–6. nov) · `epic/e1-dashbord-v1`

**Mål:** en app sensor kan kjøre og vurdere selv om ingenting annet blir ferdig. **Ferdig når:** klone-testen i E1-S16 er under 20 min og UU-sjekklista er utfylt.

**Omfang (E0-S17, 27.10):** fase 3 slutter 6. nov.
- **MÅ** er det som trengs for at sensor kan klone repoet, følge README og se et fungerende dashbord med baseline-prediksjoner på under 20 min, med universell utforming på det som vises.
- **KAN** tas i rekkefølgen under hvis tiden strekker til. KAN-storyene er ikke flyttet ut av E1.

| | Stories, i rekkefølge |
|---|---|
| **MÅ** | E1-S04 ✅ → E1-S05 ✅ → E1-S06 ✅ → E1-S16 ✅. Første klone-test kjøres rett etter S06, og den gjentas til slutt. |
| **KAN** | E1-S07 → E1-S13 → E1-S08 → E1-S09 → E1-S11 → E1-S12 → E1-S10 → E1-S15 → E1-S14 → E1-S17 → E1-S18 → E1-S19 |

UU1–UU7 er ikke KAN. Minimumskravene står som akseptansekriterier i E1-S06 (det MÅ viser), og UU-sjekklista fylles ut i E1-S16. Det som gjenstår av E1-S13, E1-S14 og E1-S15, gjelder skjermer og temaer som bygges i KAN-storyene.

### E1-S01 — Prosjektskjelett ✅ · MÅ
**Krav:** NFR1, NFR2, A1 · **Avhenger av:** —
- `app/__init__.py` med `create_app()`. `flask --app app run` svarer 200 på `/`.
- `requirements.txt` (flask, tzdata, pytest), `.env.example` som i arkitektur §7, og `tests/conftest.py` med app-fixture.
- Appen starter uten `.env`.

**Test:** `tests/test_app.py::test_forside_svarer_200`

### E1-S02 — Datautdrag og lagret baseline ✅ · MÅ
**Krav:** NFR1, A4 · **Avhenger av:** E1-S01
- `scripts/lag_utdrag.py` leser `pipeline/data/bergen_eta_avvik.csv` og skriver `data/utdrag/anlop.csv` (kolonnene i arkitektur §4) og `data/baseline.json`.
- Splitt og offset regnes på samme måte som i `derive_arrivals.py`: 6 260/1 566 rader og 44,8/64,2 min.
- Skriptet er deterministisk: to kjøringer gir identiske filer. Den genererte dataen committes i samme commit.

**Test:** `tests/test_lag_utdrag.py`, som kjører skriptet på `tests/fixtures/` og sjekker kolonner, splitt og offset.

### E1-S03 — Datalag ✅ · MÅ
**Krav:** FR2, FR5 · **Avhenger av:** E1-S02
- `last_utdrag()` gir `Anlop`-objekter med tz-aware UTC-tider. Tider uten suffiks tolkes som UTC.
- `anlop_i_vindu(naa, timer=24, vis="alle"|"passasjer"|"ovrige")` gir anløp med rapportert ETA i [naa, naa + 24 t).
- Anløp med `status_in_area ≠ ok` har `faktisk_ankomst = None`.

**Test:** `tests/test_data.py`, med vindusgrenser (inkludert start, ekskludert slutt), filter og manglende fasit.

### E1-S04 — Prediktor-grensesnitt og kalibrert baseline ✅ · MÅ
**Krav:** FR3, A5 · **Avhenger av:** E1-S03
- `Prediksjon`, `Prediktor` og `velg_prediktor()` som i arkitektur §3.
- `BaselinePrediktor`: `predikert = eta − offset[gruppe]`, `forventet_forsinket = None`, `kan_varsle = False`. `forklaring` inneholder gruppe og offset.
- Kontrakttesten er parametrisert, så E2 kan legge til sin prediktor.
- Prediktorer får `PrediksjonsInput` fra `lag_input(anlop, naa)`, aldri `Anlop`, så de ikke kan lese fasiten. `t_kutt = min(eta − H, naa)`.
- `test_kutt_ikke_etter_naa` er flyttet hit fra E2-S07.

**Test:** `tests/test_prediktor_kontrakt.py`, `tests/test_baseline.py` (BERGEN ENERGY: 11:00 → 09:55 norsk tid)

### E1-S05 — Metrikkmodul og dataregresjon ✅ · MÅ
**Krav:** FR8, NFR3, A6 · **Avhenger av:** E1-S04
- `andel_innenfor(prediksjoner, anlop, minutter=30)` regner bare på anløp med fasit.
- På testsplitten av det ekte utdraget gir baselinen **46,6 %** (Øvrige) og **79,6 %** (Passasjer). Naiv ETA gir **12,8 %** (Øvrige) og **7,4 %** (Passasjer). Alt avrundes til én desimal.
- `dekning()` gir antall per status. Testperioden har 1 427 av 1 566 med fasit: 126 `empty`, 8 `not_detected` og 5 `avkortet_av_neste_seilas`.
- Alle tallene lages gjennom S04-kontrakten (`lag_input(a, eta − H)` → `prediker`, H = 6 og 24). Naiv ETA er en egen referanseprediktor, `NaivPrediktor`, som står i `PREDIKTORER` og består kontrakttesten. Den kan ikke velges med `velg_prediktor`.
- ±30 min er inklusiv og regnes på uavrundede tider. Regresjonstesten låser eksakte antall (464/996, 343/431, 127/996, 32/431).

**Test:** `tests/test_metrikker.py` (fixture), `tests/test_dataregresjon.py` (ekte utdrag)

### E1-S06 — Hovedskjerm med anløpsliste ✅ · MÅ
**Krav:** FR2, FR3, UX skjerm A, UU1/UU2/UU4/UU6/UU7 (minimum) · **Avhenger av:** E1-S04
- `GET /` uten parametre viser vinduet fra 08.10.2025 08:00 norsk tid: 15 anløp, sortert etter predikert ankomst, med kolonnene fra skjerm A.
- Prediktor-stripa viser «Kalibrert baseline» og teksten om at baselinen ikke varsler. Varselkolonnen viser «–».
- **Vinduet velger på rapportert ETA i [nå, nå + 24 t)** (alternativ A i S04-specen, avgjort 27.10). Om predikert ankomst skal brukes, vurderes når modellen byttes inn (E2-S08).
- Tider vises i norsk tid, **avrundet til nærmeste minutt** (avgjort 27.10). BERGEN ENERGY (09:55:48) vises som «ons 09:56». Avrundingen gjelder bare visningen: ±30 min, avvik og alle beregninger bruker uavrundede tider. Testen dekker et tidspunkt med sekunder ≥ 30 og et med < 30.
- Horisonten regnes fra **rapportert ETA − nå**: ≤ 6 t eller 6–24 t (PRD FR2). Predikert ankomst før «nå» får hjelpeteksten «predikert før valgt tidspunkt».
- Tomt vindu gir meldingen fra UX §5.
- **UU-minimum (E0-S17):**
  - **UU1 kontrast:** `static/style.css` har tokenene for lyst tema fra UX §7 (`--bakgrunn`, `--flate`, `--tekst`, `--dempet`, `--aksent`, `--kant`). Alle par som brukes, har ≥ 4,5:1 for tekst og ≥ 3:1 for kant.
  - **UU2 tastatur:** «Hopp til innhold» er første element. Alle lenker og knapper kan nås med Tab i logisk rekkefølge, og fokusringen er 3 px `--aksent` (aldri `outline: none` uten erstatning).
  - **UU4 alt-tekst:** ikoner med mening har tekstalternativ, og pynteikoner har `aria-hidden`. Varselkolonnens «–» har en forklaring som kan leses (FR3).
  - **UU6 skjermstørrelser:** `<meta name="viewport">`. Under 640 px vises radene som kort med `data-label`. Ingen horisontal rulling på 360 px, 1280 px eller ved 200 % zoom.
  - **UU7 semantikk:** `lang="nb"`, én `h1`, ekte `<table>` med `<th scope="col">`, og landemerkene `header` og `main`.
  - **UU5 skjemaetiketter** gjelder ikke S06, siden MÅ ikke har noe skjema. Kravet står allerede i E1-S07 og E1-S08 for når de bygges.

**Test:** `tests/test_ruter.py::test_standardvindu`, `::test_tomt_vindu`, `tests/test_visning.py`, `tests/test_kontrast.py` (tokenene fra `style.css`), `tests/test_uu_struktur.py` (hopp-lenke, `lang`, én `h1`, `th scope`, landemerker, viewport, `data-label`), og manuell sjekk av 360 px / 200 % zoom og tastaturrekkefølge

### E1-S07 — Tidsvelger for «nå» med validering ☐ · KAN
**Krav:** FR1, UU5 · **Avhenger av:** E1-S06
- Skjemaet har dato og klokkeslett med synlige `<label>`, og knappen «Oppdater». Skjemaet sendes ikke automatisk.
- Gyldig `naa` i testperioden gir det vinduet. Ugyldig eller utenforliggende verdi gir status 200, feilmelding med `aria-describedby` og `aria-invalid`, og standardvinduet i lista.

**Test:** `tests/test_ruter.py::test_naa_gyldig`, `::test_naa_utenfor_testperiode`, `::test_naa_ugyldig_format`

### E1-S08 — Filter: alle / passasjer / øvrige ☐ · KAN
**Krav:** FR5 · **Avhenger av:** E1-S07
- Radiogruppe i `<fieldset>` med `<legend>`. `vis=ovrige` på standardvinduet gir 9 rader.
- Filteret beholdes i URL-en og på tvers av andre valg.

**Test:** `tests/test_ruter.py::test_filter_ovrige`

### E1-S09 — Fasit-bryter ☐ · KAN
**Krav:** FR4, UU3, UX skjerm A2 · **Avhenger av:** E1-S08
- `fasit=1` legger til kolonnene Faktisk og Avvik. Avvik = faktisk − **kalibrert baseline** (ordliste, PRD §3), aldri mot den aktive prediktoren. Avvik over 120 min viser ▲ + «FORSINKET» + varselfarge.
- I standardvinduet er BERGEN ENERGY, OCEAN RESPONSE og SIEM PEARL merket FORSINKET.
- Anløp uten fasit viser årsaken: tre ulike tekster for `empty`, `not_detected` og `avkortet_av_neste_seilas` (PRD FR4).
- `fasit=0` (standard) viser ingen fasitdata i HTML-en.

**Test:** `tests/test_ruter.py::test_fasit_av_skjuler`, `::test_fasit_merker_forsinket`, `::test_fasit_mangler_tre_aarsaker`

### E1-S10 — Sortering ☐ · KAN
**Krav:** FR6, UU7 · **Avhenger av:** E1-S09
- Sorteringsknappene ligger i `<th>`, og aktiv kolonne har `aria-sort`.
- `sorter=avvik` sorterer synkende (mest forsinket først) og virker bare når `fasit=1`. Ellers faller den tilbake til predikert ankomst uten feil.

**Test:** `tests/test_ruter.py::test_sorter_avvik`, `::test_sorter_avvik_uten_fasit`

### E1-S11 — Detaljside for anløp ☐ · KAN
**Krav:** FR7, UX skjerm C · **Avhenger av:** E1-S10
- `/anlop/<id>` viser skipsdata, tidspunkter i `<dl>` og forklaringen fra `Prediksjon.forklaring`, med malen per gruppe fra PRD FR7 (44,8 eller 64,2 min).
- «Tilbake» beholder `naa`, `vis`, `fasit` og `sorter`. Fasit vises bare hvis `fasit=1`.
- Ukjent ID gir 404 med lenke tilbake.

**Test:** `tests/test_ruter.py::test_detalj`, `::test_detalj_404`, `::test_detalj_tilbakelenke`

### E1-S12 — Treffsikkerhetspanel og metodeside ☐ · KAN
**Krav:** FR8 · **Avhenger av:** E1-S11
- Panelet viser de fire tallene og dekningen fra E1-S05, regnet med `metrikker.py` (ikke hardkodet) og merket «hele testperioden».
- Søylene har tekstverdi, så de ikke bare er grafikk. `/metode` forklarer baseline, ±30 min og testperioden, viser dekning per status og MAE/median som støttetall, har forklaringssetningen fra beslutning 04 og lenker til beslutning 04/05.

**Test:** `tests/test_ruter.py::test_panel_tall`, `::test_metode`

### E1-S13 — Visuelt design og kontrast ☐ · KAN
**Krav:** UU1, UX §7 · **Avhenger av:** E1-S06
- Lyst tema, fokusring og kontrasttest for tekst/kant er flyttet til E1-S06 (MÅ). Her gjenstår mørkt tema, `--varsel`/`--ok` og `tabular-nums`.
- `static/style.css` har tokenene fra UX §7, lyst og mørkt tema (`prefers-color-scheme`), fokusring og `tabular-nums`.
- Alle tokenpar i UX §7 har kontrast ≥ 4,5:1 (tekst) og ≥ 3:1 (`--kant`).

**Test:** `tests/test_kontrast.py`, som leser tokenene fra CSS-fila.

### E1-S14 — Responsiv layout ☐ · KAN
**Krav:** UU6, UX skjerm B · **Avhenger av:** E1-S13
- Kortvisning under 640 px for hovedlista er flyttet til E1-S06 (MÅ). Her gjenstår skjemaet i `<details>` og responsivitet for skjermene fra KAN-storyene.
- Under 640 px vises tabellradene som kort med `data-label`, og skjemaet ligger i `<details>`. Ingen horisontal rulling på 360 px eller ved 200 % zoom.

**Test:** manuell, med punkt UU6 i UX §6. `tests/test_uu_struktur.py::test_viewport_og_data_label`

### E1-S15 — UU-gjennomgang ☐ · KAN
**Krav:** UU2–UU7 · **Avhenger av:** E1-S14
- Minimumskravene for det MÅ viser, ligger i E1-S06, og sjekklista fylles ut i E1-S16. Her gjenstår gjennomgangen av skjermene fra KAN-storyene og skjermleser-sjekken (VoiceOver).
- Hopp-lenke, landemerker, `lang="nb"`, én `h1`, `th scope` og alt-tekst er på plass.
- Den manuelle sjekklista i UX §6 er gjennomført og utfylt med dato og resultat. Funn rettes i denne storyen eller føres opp som nye stories.

**Test:** `tests/test_uu_struktur.py` + utfylt sjekkliste

### E1-S16 — README og klone-test ✅ · MÅ
**Krav:** NFR1, UX §6 · **Avhenger av:** E1-S05, E1-S06
- README har en «Kom i gang»-seksjon: krav (Python ≥ 3.9), venv, `pip install -r requirements.txt`, `flask --app app run`, `pytest`, og hva man bør se: standardvinduet med 15 anløp, og 46,6 % fra dataregresjonen i E1-S05 (i panelet hvis E1-S12 er bygd).
- Et gruppemedlem som ikke bygde E1 kloner repoet på nytt og følger bare README. Tiden logges i README (mål: < 20 min), og alt som var uklart rettes.

- UU-sjekklista i UX §6 fylles ut med dato og resultat for alt som er bygd. Rader for skjermer som ikke er bygd, merkes «ikke bygd (KAN)». Med dette står «Ferdig når» for E1 uendret.

**Test:** klone-test med loggført tid, og utfylt sjekkliste

### E1-S17 — Skjermbilder mot skisse ☐ · KAN
**Krav:** kriterium 4 · **Avhenger av:** E1-S16
- `docs/ux/skjermbilder/` har skjerm A, A2, B og C fra den kjørende appen (1280 px og 360 px). UX-dokumentet får en seksjon om hva som ble annerledes enn skissen, og hvorfor.

**Test:** manuell. Filene finnes og avvikene er beskrevet.

### E1-S18 — Hopp-lenken dekker overskriften ved fokus ✅ · KAN
**Krav:** UU2 · **Avhenger av:** E1-S06
- Funn fra UU-sjekken 03.11.2026 (E1-S16): når hopp-lenken har fokus, ligger den over «ANKOMSTPREDIKSJON» og første bokstav i «Anløp».
- Hopp-lenken er fortsatt første Tab-stopp og synlig ved fokus, men dekker ikke overskriften eller annen tekst.

**Test:** manuell, med punkt UU2 i UX §6. `tests/test_uu_struktur.py` er fortsatt grønn.

### E1-S19 — Norsk visningsnavn for gruppen «Auxiliary» ✅ · KAN
**Krav:** UX §2 · **Avhenger av:** E1-S06
- Funn fra UU-sjekken 03.11.2026 (E1-S16), ikke et UU-krav: gruppenavnet «Auxiliary» (for eksempel G O SARS) er engelsk midt i norske gruppenavn. Det gjelder 524 anløp i `data/utdrag/anlop.csv`.
- Dashbordet viser et norsk navn. Hvilket navn, avgjøres av gruppa når storyen startes. Bare visningen endres: `ship_group` i utdraget beholdes slik kilden har det, så sjekksummer og dataregresjonen står urørt.
- PRD-ordlista og skissen i UX skjerm A2 bruker samme navn.
- **Valgt navn (Felipe, 05.11.2026, godkjent av gruppa):** «Spesialfartøy».

**Test:** test som viser at ingen rad viser «Auxiliary». `tests/test_dataregresjon.py` er uendret og grønn.

---

## E2 — Modell bak dashbordet (fase 4, 7.–27. nov) · `epic/e2-modell`

**Mål:** en modell som slår den kalibrerte baselinen, synlig i det samme dashbordet. Klarer den det ikke, skal det vises ærlig. **Ferdig når:** dashbordet viser modellen som standard, og resultatnotatet er skrevet. **Status 13.11.2026:** begge deler er oppfylt (E2-S10). E2-S01 står som ◐ til gruppa har godkjent beslutning 11 i PR-en.

**Grunnlag:** [beslutning 08](beslutninger/08-horisont-kuttes-pa-rapportert-eta.md). Kuttpunktet er `t_H = rapportert ETA − H`, aldri faktisk ankomst (PRD FR9a). Dagens AIS-cache har posisjon ved kuttpunktet for bare 31 % (6 t) og 7 % (24 t) av Øvrige i testperioden. Derfor kommer det en egen henting (S02) før noe trenes.

### E2-S01 — Gjenstående modellvalg ◐
**Krav:** PRD §8, §9 · **Avhenger av:** E1-S05
- Horisonten er avgjort i beslutning 08 (16.10.2026).
- Resten er avgjort i [beslutning 11](beslutninger/11-modellvalg-ovrige-og-features.md) (03.11.2026), og PRD FR9/FR10, §7, §8 og §9 er oppdatert først:
  - én modell, bare for Øvrige, trent per horisont, mens Passasjer beholder baselinen
  - A1 kan ikke verifiseres og føres som kjent begrensning
  - A2 er bekreftet
  - featurelista F1–F16 er låst, med ablasjon uten F13–F14 og rapportering med og uten rader i ankomstsonen (F6)
- Står som ◐ til gruppa har godkjent beslutningen i PR-en.

**Test:** beslutningen er gjennomgått av hele gruppa (godkjent i PR).

### E2-S02 — Målrettet AIS-henting ved kuttpunktene ✅
**Krav:** FR9a · **Avhenger av:** E2-S01
- `pipeline/fetch_ais_kutt.py` henter AIS for [`t_H` − 24 t, `t_H`] per anløp og H ∈ {6, 24}, med samme caching og pausing som `fetch_ais.py` (beslutning 09).
- Ny API-adresse (`kystdatahuset.kystverket.no`). Det bes om et vindu med minst én dags margin på hver side, og posisjonene filtreres på tidsstemplet i svaret, siden API-et forskyver vinduet +1/+2 t og kan kutte ved midnatt (beslutning 09, funn B–C).
- Vinduet regnes bare fra rapportert ETA. Skriptet leser ikke `arrival_in_area`.
- Dekning per horisont, gruppe og splitt logges i `data/utdrag/ais_kutt_dekning.csv`, som committes sammen med de andre utdragene.

**Test:** `tests/test_fetch_ais_kutt.py::test_vindu_fra_rapportert_eta` (vinduet endres ikke når faktisk ankomst endres), `::test_filtrerer_bort_punkter_etter_kutt` (et svar med punkter etter `t_H` gir ingen slike i cachen) og en loggført dekningstabell.

### E2-S03 — Tilstandsutdrag og lekkasjetest ✅
**Krav:** FR9a, NFR1 · **Avhenger av:** E2-S02
- `scripts/lag_tilstand.py` skriver `data/utdrag/tilstand_ved_kutt.csv`: én rad per anløp og H, med `ais_status`, posisjon, gjenstående distanse, fart, kurs og alder på posisjon. Scriptet leser ingen ankomstfelt. Fila committes.
- Kildens sjekksum står i `data/utdrag/tilstand_ved_kutt.json`, ikke i `data/baseline.json`, som er låst.
- Mangler posisjon i [`t_H` − 24 t, `t_H`], blir feltene tomme, og raden beholdes.
- Kode og tester committes før utdraget. Utdraget genereres og committes for seg når hentingen i E2-S02 er ferdig, og da settes E2-S03 til ✅.

**Test:** `tests/test_tilstand.py::test_ingen_lekkasje` (punkter etter `t_H` lagt til, fjernet eller flyttet, faktisk ankomst endret → byte-identisk utdrag, som i PRD FR9a), `::test_mangler_posisjon`, med flere. Etter genereringen kommer i tillegg `::test_committet_tilstand`.

### E2-S04 — Features og valideringssplitt ✅
**Krav:** FR9a, NFR3 · **Avhenger av:** E2-S03
- `app/prediksjon/features.py` bygger F1–F16 fra beslutning 11. Historikken (F15–F16) kommer bare fra treningsanløp med faktisk ankomst før `t_H`, og det gjelder også snittet for Øvrige som F15 trekkes mot.
- Skipstype, lengde, ETD og avgangshavn ligger bare i den gitignorerte seilasfila, og `data/utdrag/anlop.csv` er låst. `scripts/lag_features.py` skriver derfor F1–F16 til en committet `data/utdrag/features.csv`, uten rå ETD og uten noe eget rått utdrag (Felipe). Alt E2 committer under `data/` skal til sammen være under 10 MB (NFR1).
- Kode og tester committes før featurefila. Fila genereres og committes for seg når tilstandsutdraget fra E2-S03 finnes. Samtidig kjøres sjekken av lange avstander ved kuttet (25/45 kn) og etikettsjekken: soneinngang mer enn 24 t før ETA, fordelt på skipstype (beslutning 03).
- Valideringsdelen er de siste 20 % av treningsdataene, kronologisk, og testperioden røres ikke.

**Test:** `tests/test_features.py::test_historikk_uten_lekkasje`, `::test_valideringssplitt_kronologisk`, `::test_fartoyhistorikk_bare_fra_trening` (endres alle avvik i testperioden og radens eget, er F15, F16 og snittet det trekkes mot, identiske. Legges testrader til, fjernes de eller flyttes de, er F16 identisk. Endres én treningsrad, endres bare rader med `t_H` etter den radens ankomst), `::test_slakk_ved_lav_fart` (F7 ved fart 0, 0,3, 1,0 og 12 kn og manglende fart), `::test_ugyldig_fart_og_nan` (102,3 kn og NaN) og `::test_kurs_ugyldig` (kurs 360, manglende kurs, fart < 1 kn og distanse 0 gir tom F3) og `::test_valideringshistorikk_frosset_ved_grensen`

### E2-S05 — Tren 6 t- og 24 t-modell ✅
**Krav:** FR9, A7 · **Avhenger av:** E2-S04
- `scripts/tren.py` trener én modell per horisont med fast seed, bare på Øvrige. Modellvalget gjøres på valideringsdelen.
- I tillegg trenes en ablasjon per horisont uten F13–F14 (beslutning 11).
- Modellvalget på valideringsdelen bruker `fartoy_*_modellvalg`, der historikken er frosset ved grensen. Den endelige treningen bruker `fartoy_*`, med historikk fra trening og validering samlet.
- Resultatet lagres i `data/modell/modell_6t.joblib` og `modell_24t.joblib`, med ablasjonene ved siden av. scikit-learn legges i `requirements.txt`.

**Test:** `tests/test_tren.py`. Kjøring på fixturen gir samme prediksjon to ganger, ingen Passasjer-rader er med i treningen, og ablasjonen har ikke F13–F14.

### E2-S06 — Evalueringsskript ✅
**Krav:** FR10, NFR3, A6 · **Avhenger av:** E2-S05
- `scripts/evaluer.py` bruker `app/metrikker.py` og skriver `data/modell/metrikker.json`, med følgende per horisont og gruppe, for modell og baseline på samme anløp:
  - andel innenfor ±30 min
  - presisjon, recall og F1 på varsel, mot «varsle alle»
  - MAE og median
  - dekning av tilstand
  - antall rader i ankomstsonen ved `t_H`, regnet med F6 (posisjon ved kuttet)
  - alt over også for ablasjonen uten F13–F14. Hovedtallene gjelder anløp utenfor sonen ved kuttet (beslutning 12), og totalen for alle rader, med F6-rader som baseline, rapporteres i tillegg
  - én definisjon i hele rapporten: «allerede i ankomstsonen» er F6, aldri et flagg regnet fra faktisk ankomst. Flagget regnes i evalueringen fra tilstandsutdraget, ikke fra `anlop.csv`.
  - Passasjer bare som baseline
- Skriptet teller kjøringer mot testperioden (`--test`) og lagrer antallet.

**Test:** `tests/test_evaluer.py`. Baselinetallene er lik dataregresjonen fra E1-S05. `metrikker.json` har nøklene for ablasjonen og for uten F6, og Passasjer har bare baseline.

### E2-S07 — ModellPrediktor ✅
**Krav:** FR9, A5 · **Avhenger av:** E2-S06
- Implementerer kontrakten, med `kan_varsle = True`. Delegerte rader får `forventet_forsinket = None`. F1–F16 når prediktoren via `lag_input` eller en søsterfunksjon, aldri ved fillesing i prediktormodulen. Krever det nye felt i `PrediksjonsInput`, tas kontraktendringen i egen PR som Thomas og Felipe godkjenner. Horisonten velges fra `rapportert ETA − nå` (PRD FR2).
- Varselet er `predikert − kalibrert baseline > 120 min`. Passasjer-rader, rader uten tilstand og rader som er i sonen ved kuttet (F6) delegeres til baselinen og merkes med metoden i `forklaring` (beslutning 11 og 12).

**Test:** legges til i `PREDIKTORER` i `tests/test_prediktor_kontrakt.py` og må bestå alle kontrakt- og lekkasjetestene der. `::test_kutt_ikke_etter_naa` (`t_H ≤ nå` for alle rader i en avspilling) ble flyttet til E1-S04 og gjelder allerede.

### E2-S08 — Bytt inn i dashbordet ✅
**Krav:** FR3, FR4, FR9, UX §5 · **Avhenger av:** E2-S07
- Før testkjøringen (E2-S10) gir `PREDIKTOR=auto` baselinen. `PREDIKTOR=modell` viser modellen for vinduer før testperioden (trening og validering), og stripa sier da at modellen er trent på de anløpene. Etter testkjøringen velger `auto` og `modell` modellen. Prediktor-stripa viser «Modell v1», og varselkolonnen viser ▲ + «VARSEL», «–» eller grunnen til delegeringen.
- Mangler artefaktet, eller feiler det, faller appen tilbake til baseline med melding.
- Malene endres ikke utover stripa og varselkolonnen. Det er testen på at A5 holdt. Kolonnen Prediksjonsfeil (fasit på) er flyttet til E1-S09, etter E2-S10.
- Forklaringen av varselet sier at modellen bare varsler for anløp utenfor ankomstsonen med AIS-posisjon ved kuttet, og at det i testperioden var under halvparten av de forsinkede anløpene (57 og 78 av 194).
- **Testrader** (Felipe, 10.11.2026): testrader brukes bare til det som står eksplisitt i denne storyen eller specen. Alt annet, også prediksjon uten fasit, krever at agenten stopper og spør først.

- **Lås til testkjøringen** (Felipe, 10.11.2026): før `testkjoringer ≥ 1` gir `auto` baselinen, og `modell` viser modellen bare for vinduer som slutter før testperioden (trening og validering, rettet av Felipe etter review). Ellers står låseteksten i stripa. Prediksjonsfeil og `test_fasit_uavhengig_av_prediktor` er flyttet til E1-S09, etter E2-S10 (`deferred-work.md`).

**Test:** `tests/test_ruter.py::test_modell_i_valideringsvindu`, `::test_varselkolonnen_med_modellen`, `::test_laasen_alene_stopper_modellen_paa_testvindu`, `::test_laas_testperioden_standardvindu`, `::test_laas_testperioden_vindu_over_grensen`, `::test_fallback_baseline`, `::test_modell_foer_testperioden_sier_i_utvalg` m.fl. Modellrader rendres bare i vinduer før testperioden (15.06.2024 og 15.08.2025), og en autouse-vakt i `tests/conftest.py` stopper modellen på testrader utenfor kontrakttestene.

### E2-S09 — Panel: modell mot baseline ✅
**Krav:** FR10 · **Avhenger av:** E2-S08
- Panelet viser modell og baseline side om side per horisont, pluss presisjon, recall og F1 mot referansen, lest fra `metrikker.json`. Taper modellen, vises det med samme tydelighet.
- **Testrader** (Felipe, 10.11.2026): testrader brukes bare til det som står eksplisitt i denne storyen eller specen. Alt annet, også prediksjon uten fasit, krever at agenten stopper og spør først.

**Test:** `tests/test_ruter.py::test_panel_modell_mot_baseline` (ekte `metrikker.json`), de andre `test_panel_*`-testene i `tests/test_ruter.py` (etter testkjøringen, modellen taper, «kan ikke varsle», «Tall mangler», lista og stripa urørt, horisontene, UU-struktur) og `tests/test_panel.py`. Visningen etter testkjøringen testes bare med syntetiske filer.

### E2-S10 — Resultatnotat ✅
**Krav:** brief Success Criteria, NFR3 · **Avhenger av:** E2-S09
- `docs/resultater.md` dekker:
  - modell og baseline på testperioden per horisont
  - antall testkjøringer
  - dekning ved kutt
  - ablasjonen uten F13–F14, og tabellen med modellutvalget og all Øvrige-trafikk med delegering side om side
  - begrensningene: vintervridd test, AIS-hull, A1 (rapportert ETA ved `t_H`) og avgangshavn/ETD
  - om målene ble nådd
- Notatet har én tabell med to rader side om side, modellutvalget og all Øvrige-trafikk med delegering, med antall testanløp med fasit, modellandelen av Øvrige-anløpene, baseline ±30 min og modell ±30 min (samme tabell som i briefen). Bestått/ikke bestått avgjøres på modellutvalget (E2-S06, beslutning 1).
- Der varselkolonnen beskrives, står det tydelig at systemet bare kan varsle for under halvparten av de forsinkede anløpene, uansett modellens kvalitet: av 194 forsinkede Øvrige-anløp ligger bare 57 (6 t) og 78 (24 t) i modellutvalget. Resten er turer inne i sonen (F6) eller anløp uten AIS (Felipe, 09.11.2026).
- Et negativt resultat rapporteres. README nevner modellen.
- **Lås før testkjøringen** (E2-S06, beslutning 2): modell, konfigurasjon og valgregler er låst før den ene kjøringen av `scripts/evaluer.py --test`, og ingenting endres etterpå. Endres noe likevel, står det i resultatnotatet. Testkjøringen gjøres i denne storyen, ikke før.
- **Testrader** (Felipe, 10.11.2026): testrader brukes bare til det som står eksplisitt i denne storyen eller specen. Alt annet, også prediksjon uten fasit, krever at agenten stopper og spør først.

**Test:** tallene i notatet er lik `metrikker.json` (sjekkes i PR). Tabellene sjekkes også av testene: `tests/test_resultater.py::test_notat_lik_metrikker`, `::test_testkjoringen_har_full_commit` og `::test_etter_testkjoringen_viser_appen_modellen`, og `tests/test_mcnemar.py`.

**Resultat (13.11.2026):** én testkjøring, på commit `8920acb`. *Dommen nedenfor er etter det opprinnelige kriteriet. Den gjeldende dommen står i E2-S11.* Modellen består ved begge horisontene: ±30 min er 68,5 % mot 59,1 % ved 6 t og 57,1 % mot 56,3 % ved 24 t. Varsel-F1 er 0,46 mot 0,14 og 0,44 mot 0,19. Ved 24 t er forskjellen seks anløp, McNemar gir p = 0,64 (tilleggsanalyse), og ablasjonen uten F13–F14 ville ikke bestått. Se `docs/resultater.md`.

### E2-S11 — Margin og konfidensintervall i suksesskriteriet ✅
**Krav:** PRD FR10, brief Success Criteria, NFR3 · **Avhenger av:** E2-S10 · **Grunnlag:** [`docs/tilbakemelding-prd.md`](tilbakemelding-prd.md) punkt 4.1 (faglærer, 12.11.2026)
- Gruppa følger faglærer, ordrett etter punkt 4.1: modellen lykkes på ±30 min hvis forskjellen fra baselinen på modellutvalget (punktestimatet) er minst 3,0 prosentpoeng. 95 % KI (bootstrap over anløp) rapporteres, men avgjør ikke dommen. Ellers «ikke påvist». Varsel-F1 har ingen margin.
- Intervallene regnes fra krysstabellen i `mcnemar.json` og varseltallene i `metrikker.json`, med fast seed og 10 000 trekk, og det analytiske intervallet står ved siden av. Testradene leses ikke.
- Resultatnotatet har den nye dommen først, med den opprinnelige rett under, og sier at kriteriet ble endret etter testkjøringen, i strengere retning. PRD FR10 og begge briefene er oppdatert, med en linje i endringsloggene.
- Panelet leser `konfidensintervall.json` og avgjør ±30 min med samme regel: «bestått» når forskjellen er minst marginen fra fila, ellers «ikke påvist». Sammenligningen gjøres på heltall (treff og n). Mangler fila, eller passer den ikke med `metrikker.json`, står «kan ikke avgjøres». README, `docs/status.md` og UX §2 og §5 er rettet, og skjermbildene er tatt på nytt (Theodor Gimming, 17.11.2026).
- Grensen: nøyaktig 3,0 pp er «bestått» (minst). Første versjon krevde at nedre grense i KI lå over marginen. Det var strengere enn faglærer skrev, og ble rettet samme dag uten at dommen endret seg (Theodor Gimming, 17.11.2026).

**Test:** `tests/test_konfidensintervall.py` (grenser i dommen, samme regel som panelet, kjente verdier, den committede fila er lik en ny beregning, og tabellen står ordrett i notatet), `tests/test_panel.py` (KI avgjør ikke dommen, grensen der nøyaktig 3,0 pp er bestått, også der flyttall gir 0,0299…, marginen fra fila, manglende og feil fil), de oppdaterte dommene i `tests/test_ruter.py`, og `tests/test_resultater.py::test_panelet_viser_den_nye_dommen` (de committede filene). Mutasjonssjekk med kontrollkjøring etter rettelsen: 14 av 16 fanget. De to som overlever, er ekvivalente flyttallsvarianter, `antall/n` og den lagrede differansen avrundet til 6 desimaler, som gir samme svar. Varianten som går i fella (rå andeler, 0,59 − 0,56), fanges.

**Resultat (17.11.2026):** bestått ved 6 t (+9,4 pp, 95 % KI [6,0; 12,8], analytisk [5,9; 12,9]), ikke påvist ved 24 t (+0,8 pp [−2,0; 3,6]). Varsel-F1 over «varsle alle» ved begge (+0,32 [0,19; 0,44] og +0,25 [0,12; 0,36]).

---

## E3 — Generativt AI-lag med testmodus (fase 5, 28. nov–5. des) · `epic/e3-ai-lag`

**Mål:** begrunnelser sensor kan se uten nøkkel. **Ferdig når:** appen kjører med `LLM_MODUS=test` uten nett, og ekte modus er vist og logget minst én gang.

### E3-S01 — Adapter og testmodus ✅
**Krav:** FR13, A8, NFR6 · **Avhenger av:** E2-S07 (eller E1-S04 hvis E2 glipper)
- `hent_begrunnelse(inp, prediksjon, prediktor_navn)` og `cachet(...)` i `app/begrunnelse/`. Adapteren tar `PrediksjonsInput` + `Prediksjon`, aldri et `Anlop`. `hent_brief(vindu)` kommer i E3-S05. `LLM_MODUS=test` er standard og gir en deterministisk mal-tekst merket «Testmodus».
- Ingen nettkall i testmodus. All konfigurasjon leses i `app/begrunnelse/konfig.py`. Cache og kallgrense per prosess (FR11b slik den er endret 18.11.2026).

**Test:** `tests/test_begrunnelse.py::test_testmodus_uten_nett` (nettkall blokkert i testen), `::test_kallgrense_20`, `::test_feil_caches_i_300_s`, `::test_cache_gir_null_nye_kall` (FR11b)

### E3-S02 — Input bygd fra modellens faktiske data ✅
**Krav:** FR11 · **Avhenger av:** E3-S01
- Input til AI-laget bygges bare fra `PrediksjonsInput` og `Prediksjon.forklaring` (`app/begrunnelse/input.py`, `lag_fakta`), med norske etiketter og tider formatert som på skjermen. Fasit sendes aldri med, siden vakta ikke kjenner den, og heller ikke MMSI eller seilas-ID (beslutning 13).

**Test:** `tests/test_begrunnelse.py::test_input_uten_fasit`

### E3-S03 — Ekte klient og versjonert prompt ✅
**Krav:** FR11, A8 · **Avhenger av:** E3-S02
- `openrouter_klient.py` kaller OpenRouter med `urllib.request`. Nøkkelen leses fra `OPENROUTER_API_KEY`, og modellstrengen bygges i `konfig.py` fra `LLM_MODELL` og `LLM_ROUTING` (beslutning 13). Prompten ligger i `app/begrunnelse/prompt.md`, og svaret kontrolleres i `kontroll.py` før det vises.
- Ved tidsavbrudd eller feil faller den tilbake til testmodus med merket fra UX §5.
- Den første ekte prompten og et svar logges i sesjonsloggen (`.logs/<bruker>/`).

**Test:** `tests/test_begrunnelse.py::test_ekte_med_mock`, `::test_fallback_ved_feil`

### E3-S04 — Begrunnelse på detaljsiden ✅
**Krav:** FR11 · **Avhenger av:** E3-S03
- Skjerm C viser begrunnelsen merket «KI-GENERERT» (eller «Testmodus»): høyst 3 setninger og ≤ 400 tegn (PRD FR11).
- Alle tall og skipsnavn i teksten finnes i inputen. På baseline påstår teksten aldri at et avvik er ventet.
- Siden venter aldri på språkmodellen: et cachet svar er server-rendret, ellers står «Henter forklaring …» i en `aria-live`-region, og svaret hentes med `POST /anlop/<voyageid>/begrunnelse`. Uten JavaScript vises mal-teksten merket «Testmodus». Skjerm C er bygd minimalt her (kjernen i E1-S11).

**Test:** `tests/test_ruter.py::test_detalj_begrunnelse`, `::test_detalj_venter_ikke_paa_spraakmodellen`, `::test_cachet_svar_vises_server_rendret` (FR11a), `tests/test_begrunnelse.py::test_tall_finnes_i_input`

### E3-S05 — Forstyrrelsesbrief på hovedskjermen ✅
**Krav:** FR12 · **Avhenger av:** E3-S04
- 3–5 setninger øverst på skjerm A om høyst 3 varslede anløp, sortert etter predikert avvik. Uten varsler, eller på baseline, sier briefen det rett ut (PRD FR12).
- Manuell sjekk: en person utenfor gruppa leser briefen for standardvinduet. Resultatet logges i `docs/ux/dashbord.md` §6.

- Bygd (spec `spec-e3-s05-forstyrrelsesbrief`): `hent_brief`/`cachet_brief` i `app/begrunnelse/` med samme cache og kallgrense som begrunnelsen, prompt `brief-v1` i `prompt_brief.md`, `POST /brief`, og `begrunnelse.js` henter alle `[data-ki-url]`-regioner. Uten varsler, eller på baseline, skriver appen briefen selv, merket «Laget av appen», uten kall (spec-valg B1). Med varsler skriver appen innledningen, og modellen legger til grunnene (B2).

**Test:** `tests/test_ruter.py::test_brief_nevner_varslede`, `::test_brief_uten_varsler`, `::test_brief_venter_ikke_paa_spraakmodellen` (FR11a), `tests/test_begrunnelse.py::test_brief_velger_varslede_sortert_etter_avvik`, `::test_brief_deler_kallgrensen_med_begrunnelsene` (FR11b), og den manuelle sjekken (åpen)

### E3-S06 — Opptak av ekte svar for demodager ✅
**Krav:** FR13 · **Avhenger av:** E3-S05
- `scripts/ta_opp_begrunnelser.py` kjører ekte modus for demovinduet 08.10.2025 08:00 gjennom adapteren (`hent_begrunnelse`, `hent_brief`) og lagrer de godkjente svarene («KI-GENERERT») i `data/begrunnelser_opptak.json`. Testmodus viser opptaket når det finnes, så sensor ser ekte output uten nøkkel.
- Bare 08.10 tas opp: appen viser bare standardvinduet til tidsvelgeren (E1-S07) er bygd (spec-valg O1). Merket er «Testmodus (opptak av ekte svar)» med datoen for opptaket (O2). Opptaket brukes bare når nøkkelen (vindu, anløp eller «brief», prediktor), prompt-versjonen og SHA-256 av faktaene stemmer, ellers vises malen.
- Opptakskjøringen lar Modell v1 predikere 08.10, som ligger i testperioden. Det er bare til visning: ingen fasit sendes eller leses, og ingen låste filer endres (O3). Felipe bekrefter før kjøringen, og Theodor starter den. Kjøringen og kostnaden logges i `.logs/` og i beslutning 13. Koden og testene er ferdige, mens selve opptaket er et eget steg.

**Test:** `tests/test_begrunnelse.py::test_testmodus_bruker_opptak`, `tests/test_ruter.py::test_skjerm_a_og_c_viser_opptaket`, `tests/test_opptak_skript.py`

### E3-S07 — README for AI-laget ✅
**Krav:** NFR1 · **Avhenger av:** E3-S06
- README forklarer testmodus (standard) og ekte modus (miljøvariabler i terminalen, spec-valg R1), og hva sensor ser i hvert av dem.
- Skrevet (spec `spec-e3-s07-readme-for-ai-laget`): README har avsnittet «KI-laget» og briefen og forklaringen under «Hva du skal se». Ekte modus settes med miljøvariabler i terminalen, fordi appen ikke leser `.env` selv (spec-valg R1). Klone-testen er kjørt av Felipe 09.12 på egen Mac i en tom mappe mot `main`, fordi Thomas' Mac ble ødelagt. Den virket: `pytest` ga 841 grønne, appen viste 15 anløp, Modell v1 og merket «Testmodus (opptak av ekte svar)». Tiden er anslått til ca. 3–5 min (`.logs/felipe-knudstad-lopez/`).

**Test:** klone-testen fra E1-S16 gjentas med AI-laget.

### E3-S08 — Kart (valgfri) ⏸ utsatt
**Krav:** FR14, UU4 · **Avhenger av:** E3-S07
- **Utsatt 09.12.2026 (Theodor Gimming):** blir ikke bygd før levering 15.12. Storyen skulle bare startes hvis E3-S01–S07 var ferdige før 3. des., men E3-S07 ble ferdig 09.12, og det er ikke tid til å avklare omfanget, bygge og teste kartet før fristen. FR14 er valgfritt og har lavest prioritet i hele prosjektet (PRD §4 og §7). Ingenting av kartet er laget. Storyen er videre arbeid.
- Bare hvis E3-S01–S07 er ferdige før 3. des. Utdraget har ingen posisjoner, så omfanget avklares først.
- Kartet har en tekstlig ekvivalent og alt-tekst.

**Test:** avklares når storyen startes

---

## Sporbarhet: krav → stories

| Krav | Stories |
|---|---|
| FR1 | E1-S07 |
| FR2 | E1-S03, E1-S06 |
| FR3 | E1-S04, E1-S06, E2-S08 |
| FR4 | E1-S09, E2-S08 |
| FR5 | E1-S03, E1-S08 |
| FR6 | E1-S10 |
| FR7 | E1-S11 |
| FR8 | E1-S05, E1-S12 |
| FR9 | E2-S05, E2-S07, E2-S08 |
| FR9a | E2-S02, E2-S03, E2-S04, E2-S07 |
| FR10 | E2-S06, E2-S09, E2-S10, E2-S11 |
| FR11 | E3-S02, E3-S03, E3-S04 |
| FR11a, FR11b | E3-S03 |
| FR12 | E3-S05 |
| FR13 | E3-S01, E3-S06 |
| FR14 | E3-S08 |
| UU1 | E1-S06, E1-S13 |
| UU2–UU7 | E1-S06, E1-S07, E1-S08, E1-S10, E1-S14, E1-S15, E1-S16, E1-S18 |
| NFR1 | E1-S01, E1-S02, E1-S16, E2-S03, E3-S07 |
| NFR2 | alle (test per story) |
| NFR3 | E1-S05, E2-S04, E2-S06, E2-S10 |
| NFR4 | arbeidsreglene øverst |
| NFR5 | E1-S01 (A1–A3) |
| NFR6 | E1-S01, E3-S01, E3-S03 |

## Endringslogg

- **2026-10-16** — Første versjon (E0-S04): E0 ferdig, og E1 (17 stories), E2 (9) og E3 (8) planlagt.
- **2026-10-16** — Etter PRD-validering og beslutning 08 (E0-S07):
  - E2 er skrevet om til 10 stories. Det er nye stories for AIS-henting ved kuttpunkt (S02), tilstandsutdrag med lekkasjetest (S03) og valideringssplitt (S04). E2 var ikke startet, så nummereringen er lagt om nå, før merge.
  - E1-S05/S06/S09/S10/S11/S12 og E3-S04/S05/S06 er tilpasset PRD-oppdateringen.
- **2026-10-22** — E0-S08–S10 lagt til som oppfølging etter merge av PR #2: halen rettet til 19,5 %, kursmateriale ut av repoet, og AIS-dekning ved kuttpunktene avklares (beslutning 09) før E2-S02.
- **2026-10-22** — E0-S10, beslutning 09: E2-S02 og E2-S03 bruker 24 t tilbakeblikk og filtrerer på tidsstemplet i svaret. Ny test i E2-S02 for at ingen punkter etter `t_H` slipper gjennom.
- **2026-10-27** — E1-S04: prediktorene får `PrediksjonsInput` i stedet for `Anlop` (arkitektur §3). `test_kutt_ikke_etter_naa` er flyttet fra E2-S07 til E1-S04.
- **2026-10-27** — E0-S17, omfangssjekk for E1 med 10 dager igjen av fase 3:
  - MÅ er S04–S06 og S16, og resten er KAN. KAN-storyene står fortsatt i E1.
  - UU-minimum (UU1, UU2, UU4, UU6, UU7) er flyttet inn i S06, og sjekklista inn i S16, så «Ferdig når» står uendret. Restene av S13, S14 og S15 er KAN.
  - S06 avhenger nå av S04, og S16 av S05 og S06.
  - E0-S16 er en fast ID for løpende sesjonslogg.
- **2026-10-27** — E0-S18: E1-S06 har fått to avgjørelser. Vinduet velger på rapportert ETA (A), og predikert ankomst vurderes i E2-S08. Tider vises avrundet til nærmeste minutt, men beregningene er uavrundet.
- **2026-10-27** — E1-S05: naiv ETA for Øvrige er 12,8 % (127/996), ikke 12,9 %. Pipelinen avrundet avviket til 0,1 min før ±30-sammenligningen, så seilas 3542899 (+30 min 1 s) ble telt som treff. `NaivPrediktor` er lagt til som referanseprediktor i kontrakttesten.
- **2026-10-27** — E1-S06: hovedskjermen viser standardvinduet (15 anløp) med UU-minimum og kort under 640 px. Testene er `test_ruter.py`, `test_visning.py`, `test_uu_struktur.py` og `test_kontrast.py`. Skjermbilder ligger i `docs/ux/skjermbilder/` og lages med `scripts/ta_skjermbilder.py` utenfor `pytest`. Avvikene fra skissene står i UX-endringsloggen.
- **2026-11-03** — E1-S16 er ferdig. Klone-testen tok ca. 4 min (Felipe), og UU-sjekklista i UX §6 er fylt ut (Thomas). E1-S18 (hopp-lenken dekker overskriften) og E1-S19 (norsk navn for «Auxiliary») er lagt til som KAN etter funn i UU-sjekken.
- **2026-11-03** — E2-S01, beslutning 11: én modell for Øvrige, trent per horisont, og Passasjer beholder baselinen. Featurelista F1–F16 er lagt inn i E2-S04 med to nye tester, ablasjonen i E2-S05 og E2-S06, og rapportering med og uten F6 i E2-S06 og E2-S10. E2-S07 delegerer Passasjer til baselinen.
- **2026-11-03** — E2-S03: tilstandsutdraget får `ais_status` og metadata i `tilstand_ved_kutt.json`, og `allerede_ankommet` er tatt ut. E2-S06 bruker F6 som eneste definisjon av «allerede i ankomstsonen» (Felipe).
- **2026-11-03** — E2-S04: `features.csv` erstatter det rå statiske utdraget, og rå ETD committes ikke. Sjekken av lange avstander og etikettsjekken kjøres etter hentingen (Felipe).
- **2026-11-05** — E1-S19 er ferdig: «Auxiliary» vises som «Spesialfartøy» (Felipe). Bare visningen er endret, og dataregresjonen står urørt. E1-S18 er ferdig: hopp-lenken går inn i flyten ved fokus. UU2 i UX §6 er sjekket manuelt av Theodor Gimming samme dag.
- **2026-11-09** — E2-S05, beslutning 12: modellen brukes bare utenfor ankomstsonen ved kuttet, og F6-rader går til baselinen. Det påvirker E2-S06 og E2-S07 (Felipe).
- **2026-11-09** — E2-S06 er ferdig: `scripts/evaluer.py` skriver valideringstallene til `metrikker.json`, og baselinen på testperioden (uten modell) ligger under `test_bare_baseline`. Bestått/ikke bestått avgjøres på modellutvalget, og all Øvrige-trafikk med delegering står i samme tabell (brief, PRD FR10). E2-S10 har fått låsen før den ene testkjøringen og tabellen med begge radene og modellandelen (Felipe).
- **2026-11-09** — Etter E2-S06: varselet kan bare nå under halvparten av de forsinkede Øvrige-anløpene (57 og 78 av 194 i modellutvalget). Det står i briefen, README og på skjermen, og E2-S08 og E2-S10 skal si det der varselet forklares (Felipe).
- **2026-11-10** — E2-S07 er ferdig: `ModellPrediktor` (`app/prediksjon/modell.py`) får F1–F16 gjennom `featurer_ved_kutt` i `app/prediksjon/__init__.py`, uten nye felt i `PrediksjonsInput`. Den delegerer Passasjer, rader uten tilstand, F6-rader og rader uten featurerad ved kuttet til baselinen, og gir samme tider og varsel som modellarmen i `scripts/evaluer.py` på valideringsradene. Dashbordet bruker fortsatt baselinen (byttet er E2-S08). Testen er `tests/test_modellprediktor.py` (Felipe).
- **2026-11-10** — Etter E2-S07: E2-S08, E2-S09 og E2-S10 har fått regelen om at testrader bare brukes til det som står eksplisitt, og at agenten ellers stopper og spør først. Specene for de tre storyene skal ha den med (Felipe).
- **2026-11-10** — E2-S08 er ferdig: `velg_prediktor` velger `ModellPrediktor` bak en lås for testperioden til testkjøringen i E2-S10 (vinduer før testperioden viser modellen med teksten om at den er trent på anløpene), og faller tilbake til baselinen med melding når artefaktet mangler. Stripa viser «Modell v1» og dekningsgrensen, og varselkolonnen viser ▲ + «VARSEL», «–» eller grunnen til delegeringen. Vinduet velger fortsatt på rapportert ETA. Prediksjonsfeil er flyttet til E1-S09 (Felipe).
- **2026-11-11** — E2-S09 er ferdig: panelet «Treffsikkerhet: modell mot baseline» står i høyre kolonne på hovedskjermen og leser bare `data/modell/metrikker.json` (`app/panel.py`). Før testkjøringen viser det valideringsblokken, merket som utviklingstall og uten dom. Etter E2-S10 viser det `test`-blokken med bestått/ikke bestått per horisont på modellutvalget. Per horisont står modellutvalget, all Øvrige-trafikk med delegering og Passasjer (bare baseline), med ±30 min, presisjon, recall og F1 mot «varsle alle», og modellandelen. `null` vises som «kan ikke varsle». Ablasjonen og `test_bare_baseline` vises ikke. Testene er `tests/test_ruter.py::test_panel_modell_mot_baseline`, de andre `test_panel_*`-testene i `tests/test_ruter.py` og `tests/test_panel.py` (Felipe).
- **2026-11-13** — E2-S10 er ferdig: én testkjøring av `scripts/evaluer.py --test` på commit `8920acb`. Commiten står i `metrikker.json`. Notatet `docs/resultater.md` er skrevet, cellene i briefen er fylt inn, og `auto` viser modellen. Etter kjøringen godkjente Felipe McNemars test som tilleggsanalyse (`scripts/mcnemar.py`, testradene ble lest på nytt). Etter sammenslåingen med `main` (PR #6) ga «Spesialfartøy» og varseltekstene horisontal rulling ved 640 px (UU6). Det er rettet med en myk bindestrek i visningsnavnet (Felipe).
- **2026-11-17** — E2-S11 er ferdig: suksesskriteriet for ±30 min har fått margin og konfidensintervall etter faglærers tilbakemelding på PRD-en. Ny dom: bestått ved 6 t, ikke påvist ved 24 t. Panelet avgjør dommen fra `konfidensintervall.json` (Theodor Gimming).
- **2026-11-17** — E0-S19 er ferdig: resten av faglærers tilbakemelding på PRD-en er ført inn. FR11a og FR11b har sporbarhet til E3-S03 (Theodor Gimming).
- **2026-11-17** — E0-S20 er lagt til: refleksjonsrapporten er opprettet med utkast til svar på faglærers to refleksjonsspørsmål. Den står som ◐ til gruppa har skrevet ferdig (Theodor Gimming).
- **2026-11-17** — E0-S21 er lagt til: Vercel-deploy fra `deploy/vercel`. Deployen av `main` feilet med `FLASK_ENTRYPOINT_NOT_FOUND`. Vercel foreslo `tests.conftest:app`, men det er en testfikstur og er ikke brukt (Theodor Gimming).
- **2026-11-17** — E0-S21: `pyproject.toml` er fjernet etter at avhengighetene ikke ble installert på Vercel, og `requirements.txt` er eneste kilde. Vercel finner `wsgi.py` selv (Theodor Gimming).
- **2026-11-17** — E0-S21 er ferdig. Theodor åpnet forhåndsvisningen og så at siden virker, og PR #7 er merget (`f6da1d7`). Produksjonsadressen er åpen uten innlogging og står i README (Theodor Gimming).
- **2026-11-18** — E0-S22 er ferdig. Faglærer svarte at `technology.md` var en rest og ikke skal brukes, så den er fjernet. Han deler ut en OpenRouter-nøkkel med bruksgrense til testing. Navnet `OPENROUTER_API_KEY` står i `.env.example`, og nøkkelen legges bare i den lokale `.env`. Hvilken leverandør E3 bruker (arkitekturen sier fortsatt Anthropic), er ikke avgjort her (Theodor Gimming).
- **2026-11-18** — E3-S01–S03 er ferdige på `epic/e3-ai-lag`: adapter med testmodus, input fra modellens egne data og ekte klient mot OpenRouter (beslutning 13). E3-S03 sier nå `openrouter_klient.py` og `OPENROUTER_API_KEY` i stedet for `anthropic_klient.py` og `ANTHROPIC_API_KEY` (Theodor Gimming).
- **2026-11-18** — E3-S04 er ferdig på `epic/e3-ai-lag`: skjerm C med begrunnelsen, JSON-endepunktet og UU-radene i UX §6 (☐ til manuell sjekk). Kjernen i E1-S11 er levert her (Theodor Gimming).
- **2026-11-24** — E3-S06: opptak av ekte svar bare for 08.10.2025 08:00 (spec-valg O1), merket «Testmodus (opptak av ekte svar)» med dato (O2), og testrader bare til visning i opptakskjøringen (O3). Koden og testene er ferdige, og selve opptaket kjøres etter at Felipe har bekreftet (Theodor Gimming).
- **2026-12-02** — E3-S07 er ◐: README forklarer KI-laget, testmodus som standard, merkene på skjerm A og C, ekte modus med miljøvariabler og kallgrensen. README beskriver opptaket fra PR #14, så PR-en merges etter den. Klone-testen gjenstår (Thomas) (Theodor Gimming).
- **2026-12-09** — E3-S07 er ferdig. Felipe kjørte klone-testen med KI-laget mot `main` (841 grønne, ca. 3–5 min, anslått), og tiden står i README. E3-S01–S07 er dermed ferdige, og E3-S08 (kart) er ikke startet (Theodor Gimming).
- **2026-12-09** — E3-S08 (kart, FR14) er utsatt, fordi det ikke er tid før levering 15.12. Ingenting er bygd, og storyen står som videre arbeid (Theodor Gimming).
- **2026-12-15** — E0-S20 er ferdig. Den endelige refleksjonsrapporten er levert som Markdown (.md) på Wiseflow. `docs/refleksjon/rapport.md` sier nå bare det, og utkastene ligger i git-historikken (Theodor Gimming).
