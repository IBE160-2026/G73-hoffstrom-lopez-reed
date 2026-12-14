# G73 — Gimnaldo og Lipe

Gruppeprosjekt i **IBE160 Programmering med KI** ved Høgskolen i Molde, høsten 2026 (15 studiepoeng).

Repoet inneholder gruppens applikasjon og dokumentasjon av utvikling, testing og kvalitetssikring med KI.

## Medlemmer

- Theodor Gimming Hoffstrøm
- Felipe Knudstad-Lopez
- Thomas Kvile-Reed

## Om prosjektet

Et AIS-basert beslutningsstøtteverktøy som predikerer når skip faktisk ankommer Bergen Havn — ikke bare når de selv rapporterer at de kommer. Kjernelabelen (`arrival_in_area`, soneinngang i havneområdet) måles mot hvert enkelt fartøys egen rapporterte ETA og skal etter hvert danne grunnlaget for prediksjoner på 6- og 24-timers horisont, rettet mot havnevakta ved Bergen Havns Maritime Operations Center.

Full produktbrief ligger i [`docs/brief.md`](docs/brief.md) (norsk versjon: [`docs/brief.no.md`](docs/brief.no.md)), med utdypende teknisk grunnlag i [`docs/addendum.md`](docs/addendum.md). Beslutninger tatt underveis i datapipelinen er logget enkeltvis i [`docs/beslutninger/`](docs/beslutninger/).

**Kjørende versjon:** <https://g73-hoffstrom-lopez-reed.vercel.app> er åpen uten innlogging og bygges fra `main` på Vercel (arkitektur §11). Den viser de samme dataene som appen lokalt, med standardvinduet 08.10.2025 kl. 08:00. KI-tekstene skrives der av språkmodellen mens siden kjører, merket «KI-GENERERT» (se «KI-laget»).

## Kom i gang

Appen er et dashbord som spiller av historiske anløp til Bergen Havn og viser når hvert skip er predikert å ankomme. Den bruker data som ligger i repoet, så du trenger verken API-nøkler, `.env` eller nettilgang etter installasjonen. Det gjelder også KI-laget: uten noe oppsett går det i testmodus (se «KI-laget» under).

**Du trenger:** Python 3.9 eller nyere, og git. Sjekk med `python3 --version` (Windows: `py --version`).

**Tid:** ca. 3–5 minutter fra steg 1 til siden viser «15 anløp». Det er et anslag fra klone-testen 09.12.2026, der tiden ikke ble tatt nøyaktig. Der fulgte et gruppemedlem som ikke bygde KI-laget, stegene under i en tom mappe på egen maskin mot `main` (Python 3.9.6). Den første klone-testen, 03.11.2026 og uten KI-laget, ble målt til ca. 4 minutter. Målet er under 20 minutter.

**1. Klon repoet og gå inn i mappa**

```
git clone https://github.com/IBE160-2026/G73-hoffstrom-lopez-reed.git
cd G73-hoffstrom-lopez-reed
```

**2. Lag et virtuelt miljø og installer avhengighetene**

macOS og Linux:

```
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows (PowerShell):

```
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**3. Kjør testene**

```
pytest
```

Alle testene skal være grønne, og det skal ikke være noen feil eller hoppede tester. Testene trenger ikke nett, nettleser eller noe annet enn det som står i `requirements.txt`.

Tallene prosjektet bygger på, er låst i en egen test. Den viser dem slik:

```
pytest tests/test_dataregresjon.py -v
```

Kalibrert baseline treffer innenfor ±30 min for **46,6 %** av ikke-rutegående anløp (Øvrige) og **79,6 %** av rutegående (Passasjer) i testperioden. Naiv ETA, altså skipets egen rapporterte tid, treffer for 12,8 % og 7,4 %. Endres data eller kode slik at tallene flytter seg, feiler testen.

**4. Start appen**

```
flask --app wsgi run --port 8000
```

`wsgi.py` bygger appen med `create_app()`. Det er det samme inngangspunktet som Vercel bruker, så appen oppfører seg likt lokalt og i produksjon (arkitektur §11).

Åpne <http://127.0.0.1:8000> i nettleseren (`http://localhost:8000` virker også). Stopp appen med Ctrl+C.

**Hva du skal se:** anløpene de neste 24 timene fra «nå» = onsdag 08.10.2025 kl. 08:00 (norsk tid).

- Overskriften sier «15 anløp · ons 08.10 08:00 – tor 09.10 08:00 (norsk tid)».
- Lista starter med EINARSON og slutter med MSC POESIA. Den er sortert etter predikert ankomst. BERGEN ENERGY har rapportert ETA ons 11:00 og predikert ankomst ons 09:56 (kalibrert baseline, fordi skipet allerede er i havneområdet).
- Prediktor-stripa viser «Modell v1». Testkjøringen (E2-S10) er gjort, så standard (`PREDIKTOR=auto`) viser modellen. Anløp modellen ikke dekker (Passasjer, anløp uten AIS-posisjon ved kuttet og turer inne i havneområdet), får kalibrert baseline, og varselkolonnen sier hvorfor. OCEAN RESPONSE har ▲ VARSEL. `PREDIKTOR=baseline` viser bare baselinen. Mangler modellartefaktet, viser appen baselinen og «Modell ikke funnet — viser kalibrert baseline».
- Panelet «Treffsikkerhet: modell mot baseline» viser testperioden med dom per horisont. På ±30 min står **bestått ved 6 t** (+9,4 prosentpoeng, 95 % KI [6,0; 12,8]) og **ikke påvist ved 24 t** (+0,8, [−2,0; 3,6]). Modellen må være minst 3 prosentpoeng bedre enn baselinen. Intervallet vises, men avgjør ikke dommen. Regelen kom fra faglærers tilbakemelding og ble tatt inn etter testkjøringen, i strengere retning. Etter den opprinnelige regelen var begge bestått. Varsel-F1 er bestått ved begge. Se [`docs/resultater.md`](docs/resultater.md).
- Varselet kan bare nå under halvparten av de forsinkede anløpene, uansett hvor god modellen er. Av 194 forsinkede ikke-rutegående anløp i testperioden ligger bare 57 (6 t) og 78 (24 t) i utvalget modellen brukes på. Resten er turer inne i havneområdet ved kuttet eller anløp uten AIS-posisjon, og de får baselinen (beslutning 12, `docs/brief.md`).
- Under 640 px bredde vises anløpene som kort i stedet for tabell.
- Øverst, over prediktor-stripa, står «Oversikt over vinduet». Det er briefen: noen setninger om anløpene med varsel, her OCEAN RESPONSE. Over teksten står merket «Testmodus (opptak av ekte svar), tatt opp 02.12.2026». Teksten er et ekte svar fra språkmodellen, tatt opp på forhånd, så du trenger ingen nøkkel for å se det.
- Klikk på et skip i lista, for eksempel G O SARS. Detaljsiden har en kort forklaring på prediksjonen, under overskriften «Om prediksjonen», eller «Hvorfor avvik er ventet» når anløpet har varsel (OCEAN RESPONSE). Den har samme merke og dato som briefen. Med standardinnstillingen har alle de 15 anløpene i vinduet et opptak.

![Hovedskjermen i standardvinduet, 1280 px](docs/ux/skjermbilder/hovedskjerm-desktop.png)

Skjermbildet lages med et eget skript som ikke er en del av testene. Se [`docs/ux/skjermbilder/README.md`](docs/ux/skjermbilder/README.md).

**Hvis noe går galt**

- *`flask: command not found` eller `pytest: command not found`:* det virtuelle miljøet er ikke aktivert. Kjør `source .venv/bin/activate` (Windows: `.venv\Scripts\Activate.ps1`) i samme terminal.
- *`Address already in use`:* et annet program bruker port 8000. Start med `flask --app wsgi run --port 8001` og åpne <http://127.0.0.1:8001>.
- *`WARNING: You are using pip version …`:* advarselen er ufarlig. Installasjonen er ferdig når det står `Successfully installed`.

## KI-laget

Appen har et KI-lag som skriver to tekster: briefen øverst på hovedskjermen og forklaringen på detaljsiden for hvert anløp. Tekstene bygges bare av det modellen selv vet ved kuttet. Til OpenRouter sendes faktaene om anløpet: skipsnavn, skipsgruppe, tider, posisjon, fart og retning fra AIS, tidligere anløp og prediksjonen. MMSI og seilas-ID sendes ikke. Promptene står i [`app/begrunnelse/prompt.md`](app/begrunnelse/prompt.md) og [`app/begrunnelse/prompt_brief.md`](app/begrunnelse/prompt_brief.md). Fasiten (faktisk ankomst) sendes aldri. Hver tekst har et merke over seg, så du alltid ser hvor den kommer fra.

**Testmodus er standard.** Uten `.env`, nøkkel eller nett går KI-laget i testmodus (`LLM_MODUS=test`). Testmodus gjør aldri kall mot nettet.

- I demovinduet 08.10.2025 kl. 08:00 viser testmodus opptak av ekte svar fra språkmodellen. Merket er «Testmodus (opptak av ekte svar)» med datoen for opptaket, «tatt opp 02.12.2026». Opptakene ligger i `data/begrunnelser_opptak.json`.
- Et opptak brukes bare så lenge prediktoren, prompten og faktaene om anløpet er de samme som da det ble tatt opp. Ellers, og for andre vinduer, viser appen en fast mal-tekst merket «Testmodus».

**Ekte modus er valgfri.** Da skriver språkmodellen tekstene mens appen kjører. Den bruker `deepseek/deepseek-v4.1-flash-1017` gjennom OpenRouter (beslutning 13, [`docs/beslutninger/13-openrouter-og-modell.md`](docs/beslutninger/13-openrouter-og-modell.md)). Svar fra modellen er merket «KI-GENERERT».

Ekte modus trenger to miljøvariabler: `LLM_MODUS=ekte` og `OPENROUTER_API_KEY`. Nøkkelen er kursnøkkelen fra faglærer, med en grense på USD 20. Den står aldri i git. Appen leser ikke `.env` selv, så sett variablene i terminalen før du starter appen:

macOS og Linux (`read -rs` venter på nøkkelen uten å vise den, så den havner ikke i historikken. Lim inn nøkkelen og trykk Enter):

```
export LLM_MODUS=ekte
read -rs OPENROUTER_API_KEY
export OPENROUTER_API_KEY
flask --app wsgi run --port 8000
```

Windows (PowerShell):

```
$env:LLM_MODUS = "ekte"
$env:OPENROUTER_API_KEY = "<nøkkelen>"
flask --app wsgi run --port 8000
```

PowerShell lagrer linjen med nøkkelen i PSReadLine-historikken.

Variablene gjelder bare i den terminalen. Du går tilbake til testmodus med `unset LLM_MODUS OPENROUTER_API_KEY` (PowerShell: `Remove-Item Env:LLM_MODUS, Env:OPENROUTER_API_KEY`). Alle andre verdier enn `ekte` gir testmodus, så sjekk at merket sier «KI-GENERERT».

Siden venter aldri på språkmodellen. Den viser «Henter forklaring …» eller «Henter oversikt …» til svaret kommer. Hvert svar kontrolleres før det vises, og hvis noe går galt, viser appen mal-teksten i stedet. Siden virker som før og svarer alltid med status 200.

- Mangler nøkkelen eller er den ugyldig, er nettet nede, eller blir svaret avvist i kontrollen, er merket «Testmodus (ekte kall feilet)».
- Hver prosess gjør høyst `LLM_MAKS_KALL` forsøk (standard 20). Mislykkede og avviste forsøk teller også, mens en manglende nøkkel ikke teller. Etter det er merket «Testmodus (kallgrensen er nådd)».
- Svarene caches i minnet, så samme side to ganger gir ikke et nytt kall. Etter en feil viser samme side «Testmodus (ekte kall feilet)» i opptil 300 sekunder (`LLM_FEIL_TTL_S`) før den prøver igjen.

Når vinduet ikke har noen varsler, eller prediktoren er baselinen (`PREDIKTOR=baseline`), skriver appen briefen selv uten noe kall, både i testmodus og ekte modus. Den er merket «Laget av appen».

Alle variablene og standardverdiene står i [`.env.example`](.env.example).

**Produksjon.** Den kjørende versjonen på Vercel går i ekte modus, med nøkkelen i Vercels miljøvariabler. Der står det derfor «KI-GENERERT» over tekstene, mens en fersk klone viser opptaket. Kallgrensen gjelder per Vercel-instans.

## Datakilder

- **Kystverkets Kystdatahuset Open API** (`https://kystdatahuset.no/ws/api/...`) — hovedkilden.
  - Seilasdata: `GET /api/voyage/between/{fromDate}/{toDate}`
  - AIS-posisjoner: `POST /api/ais/positions/for-mmsis-time`
  - Begge er åpne, uten innlogging — verifisert direkte mot det kjørende APIet i dette prosjektet.
- **BarentsWatch Live AIS** — dokumentert reserveløsning hvis Kystdatahuset-arkivet viser seg utilstrekkelig. Se reserveplanen i [`docs/addendum.md`](docs/addendum.md).

## Pipelinen (låst)

**Datasettet ble låst 28.09.2026, og hentestegene kjører ikke lenger.** Brief, PRD, beslutninger og tallet 46,6 % bygger på akkurat det datasettet. Appen bruker det committede utdraget i `data/`, ikke `pipeline/data/`, så sensor trenger verken nett eller pipelinen.

- **Steg 1 og 2 (`fetch_voyages.py`, `fetch_ais.py`) er bevart for sporbarhet.** Koden er slik den faktisk kjørte, men `main()` stopper med en forklaring. Kystdatahuset har flyttet til `kystdatahuset.kystverket.no`, og AIS-endepunktet forskyver tidsvinduer (beslutning 09). En ny kjøring ville dessuten gitt et annet datasett. Ny henting er videre arbeid (beslutning 07).
- **Steg 3 (`derive_arrivals.py`) virker fortsatt** for den som har den lokale AIS-cachen.

Alle skript bruker kun Python standardbibliotek. Beskrivelsen under viser hvordan datasettet ble laget.

**1. Hent seilaser som ankommer Bergen (NOBGO)**

```
python3 pipeline/fetch_voyages.py --from-date 2024-01-01 --to-date 2026-03-15   # låst: stopper med forklaring
```

Henter måned for måned (holder minnebruket nede over et flerårig spenn) og skriver én CSV med alle unike Bergen-ankomster i perioden til `pipeline/data/voyages_bergen_<from>_<to>.csv`.

**2. Hent AIS-posisjoner per seilas**

```
python3 pipeline/fetch_ais.py --voyages pipeline/data/voyages_bergen_2024-01-01_2026-03-15.csv   # låst: stopper med forklaring
```

Hvert fartøys posisjoner hentes i et vindu rundt egen ETA (fra seilasens etd, eller ETA−24t som reserve, til ETA+48t — trimmet av neste seilas' ETD for samme MMSI der det finnes). Ett resultat cachet per seilas i `pipeline/data/ais_cache/{voyageid}.json`, så et nytt kjør aldri henter en allerede cachet seilas på nytt. Dekning logges fortløpende til `pipeline/data/ais_coverage.csv`. Bruk `--limit N` for å kun kjøre en pilotbatch.

Dette er et offentlig API — skriptet holder en liten pause mellom hvert kall og prøver på nytt ved feil, i stedet for å presse på.

**3. Utled ankomsttidspunkt og avvik**

```
python3 pipeline/derive_arrivals.py --voyages pipeline/data/voyages_bergen_2024-01-01_2026-03-15.csv
```

Leser de cachede AIS-sporene og utleder to etiketter per seilas: `arrival_in_area` (hovedetikett — soneinngang, ingen fartsterskel) og `arrival_at_quay` (sekundær, mer presis men lavere dekning). Beregner en kalibrert baseline (rapportert ETA justert med medianliggetid fra havneområde til kai, estimert kun på treningsdata) og forsinkelsesflagget `er_forsinket`. Full kolonneliste finnes i `fieldnames` i skriptet; resultatet skrives til `pipeline/data/bergen_eta_avvik.csv`. Legg til `--sample N` for en manuell stikkprøve mot konsollen.

## Hvor data havner

Alt hentet og utledet data havner i `pipeline/data/` — **gitignored**, aldri committet. Den kan **ikke** lenger regenereres fra API-et (se «Pipelinen (låst)»). Mistes den, mister man bare muligheten til å kjøre `derive_arrivals.py` på nytt. Appen og testene trenger den ikke. Den kan bli flere gigabyte ved full historikk. Ikke forsøk å legge den til i git.

## Dokumentasjon og prosess

Planene ble brukt og oppdatert underveis. Hvert dokument har en endringslogg med datoer.

- [`docs/brief.md`](docs/brief.md): produktbriefen, altså problemet, brukeren og målene.
- [`docs/prd.md`](docs/prd.md): kravene (FR og NFR) og akseptkriteriene.
- [`docs/arkitektur.md`](docs/arkitektur.md): arkitekturen (A1–A8), mappestrukturen (§5) og driften på Vercel (§11).
- [`docs/epics.md`](docs/epics.md): epics og stories med status, og sporbarheten fra krav til stories.
- [`docs/ux/dashbord.md`](docs/ux/dashbord.md): skjermskisser, tilstander, fargetokener og UU-sjekklista (§6).
- [`docs/beslutninger/`](docs/beslutninger/): 13 nummererte beslutninger med begrunnelse.
- [`docs/resultater.md`](docs/resultater.md): resultatnotatet for modellen mot baselinen.
- [`docs/plan.md`](docs/plan.md): faseplanen og arbeidsdelingen.
- [`_bmad-output/implementation-artifacts/`](_bmad-output/implementation-artifacts/): én spec per story, med review- og triage-logg.

**KI-bruk og logger**

- [`.logs/`](.logs/): én mappe per gruppemedlem, med en logg per arbeidsøkt (oppgave, plan, resultat og åpne punkter). Åpne punkter står i `issues.md` i hver mappe.
- [`docs/refleksjon/notater.md`](docs/refleksjon/notater.md): KI-feil vi fanget, med dato og commit.
- [`docs/prompts/`](docs/prompts/): promptloggen fra den tidlige fasen (september og oktober).
- [`docs/refleksjon/rapport.md`](docs/refleksjon/rapport.md): den endelige refleksjonsrapporten er levert som Markdown (.md) på Wiseflow. Utkastene ligger i git-historikken.

## Mappestruktur

```
app/            Flask-appen: ruter, maler, stilark, prediktorer og KI-laget (app/begrunnelse/)
data/           committede data appen bruker: utdrag, baseline og modellartefakter (låst)
docs/           brief, PRD, arkitektur, epics, UX, beslutninger, resultater og refleksjon
pipeline/       hentestegene som laget datasettet (låst, se «Pipelinen (låst)»)
scripts/        skript for utdrag, features, trening, evaluering og skjermbilder
tests/          pytest-testene (og JS-tester i tests/js/)
_bmad-output/   specene for hver story
.logs/          sesjonslogger per gruppemedlem
wsgi.py         inngangspunktet for appen, lokalt og på Vercel
```

Den fullstendige strukturen står i arkitektur §5, og filene bak hvert krav står i §10.
