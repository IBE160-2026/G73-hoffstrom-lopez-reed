# Refleksjonsrapport - Programmering med KI

> **Status: under arbeid (E0-S20, opprettet 17.11.2026). 02.12.2026 (E0-S25): faktautkast til de felles kapitlene er lagt inn. De er merket UTKAST eller FAKTA Å BYGGE PÅ, og hvert faktum viser til kilden. Råstoff til 7.4 per person står i kapittel 8.** Strukturen følger kursmalen (`reflection-report-template.md`). Tekst i hakeparentes er malens hjelpetekst og er ikke skrevet ennå. Svarene på faglærers to refleksjonsspørsmål fra tilbakemeldingen på PRD-en ([`docs/tilbakemelding-prd.md`](../tilbakemelding-prd.md) kapittel 7) står i 3.1. De er **utkast** skrevet med KI (Claude), bygd bare på det som er dokumentert i [`notater.md`](notater.md), [`docs/beslutninger/`](../beslutninger/), [`docs/resultater.md`](../resultater.md) og sesjonsloggene i `.logs/`. Gruppa må lese dem, rette dem og skrive dem om med egne ord før innlevering. De individuelle refleksjonene i 7.4 skriver hver av oss selv.

## 1. Gruppeinformasjon

**Gruppenavn:** G73 – G73-hoffstrom-lopez-reed

**Gruppemedlemmer:**
- Theodor Gimming Hoffstrøm - [Student-ID/E-post]
- Felipe Knudstad-Lopez - [Student-ID/E-post]
- Thomas Kvile-Reed - [Student-ID/E-post]

**Dato:** [DD.MM.ÅÅÅÅ]

---

## 2. Utviklingsprosessen

### 2.1 Oversikt over prosjektet

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

Vi har laget et beslutningsstøtteverktøy for havnevakta ved Bergen Havns Maritime Operations Center. Det predikerer når skip faktisk kommer inn i havneområdet, ikke bare når de selv sier at de kommer (rapportert ETA) (`docs/brief.md`, `README.md`). Målet er at vakta skal se hvilke anløp de neste 24 timene det er grunn til å mistro, og hvorfor (PRD §1).

- **Data:** åpne AIS- og seilasdata fra Kystverkets Kystdatahuset. Datasettet ble låst 28.09.2026 og har 7 826 anløp (PRD §1, README «Pipelinen (låst)»).
- **Appen er en avspilling** av det låste historiske datasettet, ikke et live-verktøy. Standardvinduet er onsdag 08.10.2025 kl. 08:00 (PRD §1, README).
- **Tre leveranser, i prioritert rekkefølge, som hver skal kunne leveres alene** (PRD §1):
  1. dashbordet på kalibrert baseline (E1);
  2. en modell bak samme dashbord (E2);
  3. et generativt KI-lag som forklarer prediksjonene, med testmodus som standard (E3).
- **Resultat:** modellen er bestått ved 6 timers horisont (+9,4 prosentpoeng innenfor ±30 min mot baselinen) og ikke påvist ved 24 t (+0,8) (`docs/resultater.md`).
- Appen kjører på <https://g73-hoffstrom-lopez-reed.vercel.app> (README, arkitektur §11).

### 2.2 Arbeidsmetodikk

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

**Fordeling av oppgaver.** Planen foreslo tre arbeidsstrømmer (`docs/plan.md`, «Forslag til arbeidsdeling»): data og pipeline (Theodor), dashbord og UX (Thomas), og modell (Felipe). Slik ble det faktisk:
- Theodor styrte øktene for E1 (dashbordet) og E3 (KI-laget) (`.logs/theodor-gimming/`).
- Felipe styrte øktene for E2 (modellen), og E1-S18–S19 (`.logs/felipe-knudstad-lopez/`).
- Thomas kjørte den manuelle UU-sjekken 03.11 (`.logs/thomas-kvile-reed/`) og merget PR #11 (`2cbb772`).

**Samarbeidsverktøy.**
- Git og GitHub, med én gren per epic eller story og PR mot `main` (`docs/plan.md`, «Arbeidsflyt fra nå av»). Det er 17 PR-er per 02.12.
- Story-ID først i hver commit-melding, så `git log --grep <ID>` finner alt om en story (`docs/epics.md`).
- Åpne punkter er ført i `.logs/<navn>/issues.md` i stedet for GitHub Issues (`docs/levering-sjekkliste.md` §1.1, PR #15).

**KI-verktøy.** Claude Code var hovedverktøyet. Commit-meldingene på `main` har 190 med Claude Opus 5.5 som medforfatter, 10 med Claude Sonnet 5 (pipelinen i september) og 4 med Claude Sonnet 5.5 (`git log main`). Arbeidet fulgte BMAD-flyten:
- planleggingsdokumentene (PRD, arkitektur, epics og UX) ble skrevet først (PR #2);
- hver story fikk en spec som en av oss godkjente før det ble skrevet kode (`_bmad-output/implementation-artifacts/`, 20 specer);
- en underagent implementerte, og tre review-lag i parallell (blind, kanttilfeller og verifiseringshull) gikk gjennom diffen, med en triage-logg i specen;
- i tillegg kom mutasjonssjekker med kontrollkjøring på uendret kode (`docs/refleksjon/notater.md`, 22.10 og senere).

Hver økt ble logget i `.logs/` (21 logger), og KI-feil vi fanget, ble ført i `notater.md` samme dag (38 oppføringer).

### 2.3 Teknologi og verktøy

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

- **Frontend:** server-rendret HTML med Jinja-maler, egen CSS og litt JavaScript (`app/static/begrunnelse.js`) som henter KI-tekstene etter at siden er lastet (arkitektur A1, E3-S04).
- **Backend:** Python (3.9 eller nyere) med Flask 3 (arkitektur A1, `requirements.txt`).
  - Next.js og Streamlit ble vurdert og valgt bort, fordi vi ville ha ett språk og full kontroll over UU (arkitektur §2).
- **Modell:** scikit-learn 1.6.1, numpy og joblib, med modellartefaktene committet i `data/modell/` (`requirements.txt`, beslutning 11).
- **Database:** ingen. Appen leser committede CSV- og JSON-utdrag i `data/` (arkitektur §4).
- **Data:** Kystdatahuset Open API (AIS og seilaser), hentet med skript som bare bruker Python standardbibliotek (README, `pipeline/`).
- **KI i appen:** OpenRouter med modellen `deepseek/deepseek-v4.1-flash-1017`, som faglærer valgte, kalt med `urllib` fra standardbiblioteket (beslutning 13).
- **KI i utviklingen:** Claude Code (Opus 5.5, Sonnet 5 og 5.5) med BMAD-skills og egne skills, for eksempel `sesjonslogg` (`.claude/skills/`, `CLAUDE.md`).
- **Testing:** pytest, med 812 tester på `main` 02.12, og Node for JavaScript-testene (README, `tests/js/`).
- **Drift:** Vercel, der `wsgi.py` er inngangspunktet (arkitektur §11, E0-S21).

### 2.4 Utviklingsfaser
[Beskriv de ulike fasene i utviklingen]

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

Faseplanen står i `docs/plan.md`. Fasene ble snudd 16.10, så dashbordet skulle finnes tidlig og ikke komme sist (`docs/plan.md`, «Hvorfor fasene snudd om»).

**Fase 1: Planlegging (17.09–23.10)**
- **Datapipeline (17.–28.09):** full AIS-henting for 8 094 seilaser (2024–2026), ankomstetiketter og kalibrert baseline. Datasettet ble låst 28.09 (`docs/plan.md` fase 1, `docs/addendum.md`, beslutning 01–07).
- **BMAD-dokumentene (16.–22.10):** PRD, arkitektur (A1–A8), UX-skisser og epics med stories, merget i PR #2 22.10. Faglærer ga tilbakemelding på brief og PRD (`docs/tilbakemelding-*.md`), og den ble arbeidet inn i E0-S19 og E2-S11.
- **KI i denne fasen:** promptene ble lagret i `docs/prompts/` (17.09–27.10). Beslutningene ble skrevet som egne filer (`docs/beslutninger/`). Stikkprøver mot API-et avslørte feil i tidligere KI-tekst, blant annet «verified against live API» som aldri var sjekket (beslutning 09, `notater.md` 22.10).

**Fase 2: Utvikling (24.10–i dag)**
- **E1, dashbordet (PR #4, merget 03.11):** datalag, prediktor-grensesnitt (A5), metrikker med regresjonstest, hovedskjermen og README med klone-test (Felipe, ca. 4 min) og UU-sjekk (Thomas).
- **E2, modellen (PR #5, merget 17.11):** AIS-henting ved kuttpunktet, tilstandsutdrag, features, trening, evaluering og én testkjøring 13.11 (`docs/resultater.md`). Den nye dommen etter faglærers tilbakemelding kom i E2-S11.
- **Drift (PR #7 og #8, 17.11):** Vercel-deploy.
- **E3, KI-laget (PR #11 og #12, merget 23.11; PR #14 og #16, merget 09.12):**
  - begrunnelse per anløp og forstyrrelsesbrief via OpenRouter, med testmodus som standard;
  - opptak av ekte svar for demovinduet (16 kall, USD 0,000254, beslutning 13);
  - README for KI-laget, med klone-test av Felipe 09.12 (PR #16 og #21).
- **E3-S08 (kart)** ble ikke bygd. Se 2.5.
- **KI i denne fasen:** den faste flyten var spec → godkjenning → underagent → tre review-lag → triage → mutasjonssjekk (specene i `_bmad-output/implementation-artifacts/`). Ekte kall mot språkmodellen ble bare gjort i avtalte røykkall, og prompt og svar ble logget (beslutning 13, `.logs/theodor-gimming/992-…`).


### 2.5 Begrensninger og videre arbeid

> **UTKAST** — laget av KI (Claude) 09.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

**Ikke bygd:**
- **Kart (E3-S08, FR14).** Det er utsatt, fordi det ikke er tid før levering 15.12. Storyen skulle bare startes hvis E3-S01–S07 var ferdige før 3. desember, og E3-S07 ble ferdig 09.12. FR14 er valgfritt og har lavest prioritet i hele prosjektet. Ingenting av kartet er laget (`docs/epics.md`, PRD §4 og §7).
- **Tidsvelger (E1-S07).** Appen viser bare standardvinduet 08.10.2025 kl. 08:00. Derfor er bare det vinduet tatt opp for testmodus, og ikke 17.09 (`docs/epics.md`, E3-S06 spec-valg O1).

**Begrensninger i resultatet** (`docs/resultater.md`, «Begrensninger»):
- **Varselet når under halvparten av de forsinkede anløpene.** Av 194 forsinkede Øvrige-anløp ligger bare 57 (6 t) og 78 (24 t) i utvalget modellen brukes på.
- **Bestått ved 24 t er ikke påvist,** og det lille som var, hviler på avgangshavn og ETD (F13–F14), som vi ikke kan verifisere (beslutning 11).
- **Rapportert ETA ved kuttet (A1)** har ikke tidsstempel i dataene.
- **Testperioden er bare høst og vinter.**

**Begrensninger i KI-laget:**
- **Kallgrensen og cachen gjelder per Vercel-instans,** ikke totalt. Det totale forbruket stoppes av grensen på USD 20 på nøkkelen (beslutning 13, FR11b).
- **Snittavvik i minutter.** Skipets historiske snittavvik vises i minutter også over 90 min. Det rettes ikke, fordi en retting gjør opptaket ugyldig (E3-S06-specen, 02.12).

**Videre arbeid:**
- kart (E3-S08);
- tidsvelger (E1-S07) og opptak for flere vinduer;
- ny henting av data fra Kystdatahusets nye adresse (beslutning 07 og 09, README «Pipelinen (låst)»);
- de andre KAN-storyene i E1 som står som ☐ (`docs/epics.md`).
---

## 3. Utfordringer og løsninger

### 3.1 Tekniske utfordringer

**Utfordring 1: Å hindre lekkasje i prediksjonen (FR9a)** — *UTKAST, svar på refleksjonsspørsmål 1: «Hvordan sjekket dere at FR9a faktisk hindrer lekkasje, og hva fant dere i KI-forslagene som måtte rettes?»*

- **Problem:** En prediksjon med horisont H skal bare bruke det vakta kunne vite H timer før ankomst. Hvis kuttet hadde vært forankret i faktisk ankomst, ville fasiten selv bestemt hvilke data modellen fikk se. Vi valgte derfor å kutte ved rapportert ETA − H (beslutning 08, PRD FR9a), og kravet ble at prediksjonen skal være uendret når alle AIS-punkter etter kuttet fjernes, og når faktisk ankomst endres.
- **Løsning, slik vi sjekket det:**
  - **Tester som låser hvert ledd i kjeden**, ikke bare sluttresultatet:
    - Hentingen henter aldri etter ETA − 6 t (`test_ingenting_etter_eta_minus_6t`, `85021b9`), og punkter etter kuttet filtreres bort på tidsstemplet i svaret (`test_filtrerer_bort_punkter_etter_kutt`, `14b21e3`).
    - Tilstandsutdraget har en egen lekkasjetest (`test_ingen_lekkasje`, `901f5c3`). Historikkfeaturene og ETD skal ikke bruke noe etter kuttet (`test_historikk_uten_lekkasje`, `test_etd_etter_kutt_brukes_ikke`).
    - Prediktorkontrakten gir ingen vei til fasit, og endret fasit gir identiske prediksjoner (`test_input_har_ingen_vei_til_fasit`, `test_endret_fasit_gir_identiske_prediksjoner`). En AST-sjekk stopper prediktormoduler som prøver å lese utdraget direkte (`5db2e45`, E1-S04).
  - **Mutasjonssjekk med kontrollkjøring.** For hver lekkasjetest endret vi koden slik at den lekker, og sjekket at testen ble rød. Vi kjørte også testen på uendret kode, for å se at den var grønn der.
  - **En lås og en vakt for testperioden** (E2-S08): appen viser ikke modellen på testvinduer før den ene testkjøringen, og en egen vakt i testene stopper modellen før den kjører på en testrad.
- **KI sin rolle, det vi måtte rette** (alle står i `notater.md` med dato):
  - **En test som bare fantes i teksten** (22.10). Filtreringen på tidsstempel var spesifisert med egen test i E2-S02 (`94330e9`), og Claude skrev i en oppsummering at FR9a krever filtrering «med egen test». Testen fantes ikke. Vi fant det fordi vi ba om bevis for at testen feiler når filteret fjernes. Den første versjonen av uttrekket kalte seg selv, og de første mutantene traff feil linje. Det ble avslørt av kontrollkjøringen på uendret kode, ikke av mutantene (`14b21e3`).
  - **«Verified against live API» uten at det var sjekket.** Hentekoden fra september (`ad2ffca`) sa i docstringen at tidene var verifisert. I virkeligheten forskjøv API-et vinduet med +1 t om vinteren og +2 t om sommeren. Uten filtrering på tidsstemplet ville modellen fått data fra etter kuttet (beslutning 09, `94330e9`).
  - **Arkitekturen motsa sin egen nye regel** (E1-S04). Lekkasjeregelen forbød prediktormoduler å lese `data/utdrag/`, men samme seksjon sa at modellen skulle lese tilstanden derfra. Ingen av de tre reviewerne så det. Claude fant det under triagen (`5db2e45`).
  - **En mutant som ikke kompilerte, så ut som en fanget mutant** (E1-S04). Pytest ga «errors», ikke «failed». Først da mutanten ble skrevet riktig, feilet fire lekkasjetester slik de skulle.
  - **Valideringstall målt på rader modellen hadde sett** (E2-S06). Claude skrev specen slik at valideringen brukte de endelige artefaktene, som er trent på trening og validering. Implementeringsagenten meldte det selv. Rettet med en modell som trenes på nytt bare på treningsdelen (`d36964c`, `78a6a02`).
  - **Testrader brukt utover det som var avtalt** (E2-S07). Implementeringsagenten kjørte modellen på testradene for å sjekke at artefaktene var uendret. Den leste ikke fasiten, men formålet var ikke tillatt. Etter det står regelen «testrader bare til det som er avtalt, ellers stopp og spør» i alle senere stories (`8e1f01f`).
- **Det vi ikke kan sjekke:** om rapportert ETA er slik den var kjent ved kuttet (A1), og om avgangshavn og ETD (F13–F14) er satt sammen i etterkant (beslutning 11). Begge står som kjente begrensninger i resultatnotatet.

**Utfordring 2: Resultat eller støy?** — *UTKAST, svar på refleksjonsspørsmål 2: «Hvis modellen bare slår baselinen med et par prosentpoeng, hvordan avgjør dere om det er et resultat eller støy, og hva skal stå i rapporten?»*

- **Problem:** Kriteriet vi låste før testkjøringen, var at modellen skulle ha *høyere* andel innenfor ±30 min enn baselinen på modellutvalget. Det hadde ingen margin, så 0,1 prosentpoeng ville også telt. Testkjøringen 13.11 (`8920acb`, `a30ddd7`) ga 68,5 % mot 59,1 % ved 6 t og 57,1 % mot 56,3 % ved 24 t. Ved 24 t var forskjellen seks anløp av 742, og formelt bestått.
- **Løsning:**
  - **Først en tilleggsanalyse.** Samme dag ba Felipe om McNemars test. Den trengte svar per anløp, og `metrikker.json` hadde bare summene. Claude stoppet og spurte før testradene ble lest på nytt. Felipe godkjente ett eget gjennomløp med de låste artefaktene, og bare krysstabellen og p-verdien ble lagret. Resultatet var p ≈ 2,3 · 10⁻⁷ ved 6 t og p = 0,64 ved 24 t (`a30ddd7`).
  - **Så faglærers tilbakemelding.** Tilbakemeldingen på PRD-en (`2fbc096`) foreslo en margin på 3 prosentpoeng og et 95 % konfidensintervall (bootstrap over anløp), og «ikke påvist» når forskjellen er mindre. Den lå på `main` fra 12.11, dagen før testkjøringen, men ble lest etter den. Gruppa bestemte å følge den (E2-S11, 17.11). Intervallene ble regnet fra krysstabellen som allerede var lagret, uten å lese testradene på nytt. Resultatet var +9,4 pp [6,0; 12,8] ved 6 t, som er bestått, og +0,8 pp [−2,0; 3,6] ved 24 t, som er ikke påvist.
  - **Hva som står i rapporten:** den nye dommen først, og den opprinnelige rett under. Vi sier rett ut at kriteriet ble endret etter testkjøringen, og at endringen gikk i strengere retning: den gjorde resultatet svakere, ikke sterkere. Ved 24 t står også ablasjonen uten F13–F14 (53,8 % mot 56,3 %), som viser at det lille som var, hvilte på felt vi ikke kan verifisere.
- **KI sin rolle:**
  - KI-en foreslo ikke selv en margin da kriteriet ble skrevet. Det var faglærer som så hullet.
  - Det som fungerte, var regelen om å stoppe og spørre før testrader brukes til noe nytt (fra E2-S07). Den gjorde at McNemar-gjennomløpet ble godkjent og dokumentert før det skjedde, ikke forklart etterpå.
  - Ved første lagring ble p-verdien ved 6 t avrundet til `0.0`, fordi skriptet runder til 6 desimaler. Den ble regnet på nytt fra krysstabellen.
  - Regelen ble først skrevet strengere enn faglærer foreslo: nedre grense i intervallet måtte også ligge over marginen. Den ble implementert slik (`7f69bd2`), og rettet samme dag til faglærers regel, der punktestimatet avgjør og intervallet bare rapporteres. Dommen ble ikke endret, fordi begge reglene gir samme svar (nedre grense 6,0 og −2,0).
- **Lærdom (utkast):** Margin og rapporteringsregel må låses *før* den første testkjøringen. «Høyere» er ikke et kriterium når forskjellen kan være seks anløp. Når et kriterium likevel endres etterpå, må begge dommene stå, sammen med hvilken vei endringen gikk.

### 3.2 Samarbeidsutfordringer

> **FAKTA Å BYGGE PÅ, UTKAST** — laget av KI (Claude) 02.12.2026. Dette er bare fakta fra repoet. Vurderingene og meningene skriver gruppa selv.

- **Ujevn fordeling i historikken.** `git shortlog` på `main` 02.12: Theodor Gimming 150, Felipe Knudstad-Lopez 67, og én commit fra Thomas (GibbaGeir67, merge av PR #11) (`docs/levering-sjekkliste.md` §1.1).
- **Arbeidsdelingen ble en annen enn planen.** Planen hadde Thomas på dashbord, UX og KI-laget (`docs/plan.md`). Øktene for E1 og E3 ble styrt av Theodor (`.logs/theodor-gimming/`).
- **Review før merge ble avtalt, men ikke fulgt:**
  - Ingen PR har en godkjent review (Approve) per 02.12 (`gh pr view`, sjekklista §1.1).
  - PR #5 ble merget av Felipe 7 sekunder etter kommentaren «Godt gjennom og godkjenner». Thomas kommenterte etter merge (`issues.md`, 17.11).
  - PR #11 ble merget av Thomas uten review og uten kommentarer. PR #12 ble merget uten review (`issues.md`, 23.11).
- **Eksamen i november.** 19.11 ventet PR #11 på review fordi Felipe og Thomas hadde eksamen (`.logs/theodor-gimming/991-…`).
- **Feil forfatter på commits.** I to av Felipes økter committet underagenten med Theodor som forfatter, og det ble rettet med rebase før push (E2-S05 og E2-S06, `notater.md` 09.11). Thomas' UU-sjekk ble kjørt på Felipes Mac og logget av Theodor (`.logs/thomas-kvile-reed/`).
- **Det som fungerte:**
  - Avgjørelser ble tatt av riktig person og skrevet ned. Felipe bestemte MMSI-regelen (E2-S03), valideringsregelen (E2-S06) og testrad-regelen (E2-S07) (`notater.md`).
  - Thomas' UU-funn ble til to stories, E1-S18 og E1-S19 (`.logs/thomas-kvile-reed/`).

*Gruppa beskriver selv hvordan dette var å jobbe med, og hva vi gjorde for å løse det.*

### 3.3 KI-spesifikke utfordringer

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

De 38 oppføringene i `notater.md` faller i noen få mønstre:

- **Påstander uten grunnlag.**
  - «Verified against live API» i hentekoden (22.10).
  - Et feilsøkingsråd i README om AirPlay som ikke var prøvd (27.10).
  - To påstander om Vercel-deployen: at avhengighetene ble installert, og at feilen var borte (17.11).
  - *Håndtering:* vi krever at påstander om eksterne systemer er prøvd mot systemet før de står i en tekst.
- **«Spesifisert» er ikke «implementert».** Tidsstempeltesten (22.10) og to tester i E2-S03–S04 (06.11) sto i specene, men fantes ikke. *Håndtering:* sjekk at en lovet test finnes, med grep eller `pytest --collect-only`.
- **Grensefeil reviewerne ikke så.** `<` mot `<=` og `>` mot `>=` overlevde review fem ganger: tidsstempelet, hullgrensen, varselterskelen (10.11) og F1-dommen (11.11). *Håndtering:* mutasjonssjekk med kontrollkjøring, og egne tester rett på grensen.
- **Regler tolket i stedet for spurt om.**
  - Implementeringsagenten brukte testrader utover det som var avtalt (E2-S07, 10.11).
  - En underagent committet og pushet før review (E2-S10, 13.11).
  - *Håndtering:* regelen «testrader bare til det som er avtalt, ellers stopp og spør» står nå i alle specer fra E2-S08. Oppdraget til underagenten sier «ikke commit, ikke push».
- **Regel brukt på eksempelet, ikke på mønsteret.** Avrundingen ble rettet for bare ett skip i UX-skissen (27.10). Eksempelet på et «tomt vindu» hadde 7 anløp (27.10).
- **KI-laget i appen.**
  - Resonneringen brukte opp hele token-grensen, så det kom ingen tekst (18.11).
  - Feltet «rekker fram» ble sendt for et skip på vei bort fra havna (23.11).
  - Kontrollen av tallene i svaret så ikke fortegn (18.11).
  - *Håndtering:* røykkall med få ekte kall før produksjon, og en kontroll av hvert svar med tilbakefall til testmodus (beslutning 13).

---

## 4. Kritisk vurdering av KI sin påvirkning

### 4.1 Fordeler med KI-assistanse
[Reflekter over de positive aspektene]

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

**Effektivitet og produktivitet:**
- Historikken på `main` har 11 commits i september, 49 i oktober og 163 i november (`git log main`). E3-S01–S04 (adapter, input, OpenRouter-klient og skjerm C) ble spesifisert, implementert og reviewet på `epic/e3-ai-lag` 18.–19.11, og E3-S05 23.11 (PR #11 og #12).
- Dokumentasjonen holdt følge med koden: storyene oppdaterte PRD, arkitektur, UX og epics med daterte linjer i endringsloggene (endringsloggene i `docs/`).

**Læring og forståelse:**
- KI-en forklarte og fant ting vi ikke hadde sett:
  - avrundingsfeilen som ga 12,9 % i stedet for 12,8 % (27.10);
  - selvmotsigelsen i arkitektur §3 (27.10);
  - søppelposisjonene med MMSI 0 i ekte data (03.11) (`notater.md`).
- McNemars test og bootstrap-intervall ble lagt til som tilleggsanalyse og ny dom (`docs/resultater.md`, E2-S10–S11).

**Kvalitet på koden:**
- Review-lagene og mutasjonssjekkene fant testhull før merge. Et eksempel er fem testhull i `tren.py` (E2-S05, `36eebb0`), og mutasjonssjekken ga 25 av 25 fanget for låsen for testperioden (E2-S08) (`notater.md`).
- KI-en stoppet og spurte før testrader ble brukt til noe nytt (McNemar, 13.11, `notater.md`).

*Vurderingen av hvor mye KI faktisk hjalp, skriver gruppa selv.*

### 4.2 Begrensninger og ulemper
[Reflekter over de negative aspektene]

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

**Kvalitet og pålitelighet:**
- **To KI-er som er enige, er ikke en verifikasjon.** Reviewer og orkestrator gjorde samme regnefeil på et halvåpent vindu (E1-S03, 22.10).
- **Review dekker ikke alt.** Tre reviewere leste diffen uten å sjekke påstandene mot resten av repoet, og fant ikke selvmotsigelsen i arkitekturen (E1-S04, 27.10).
- **En mutant kan se fanget ut uten å være det:**
  - en mutant som ikke kompilerte, så fanget ut (27.10);
  - et «fanget» resultat kunne ikke gjenskapes (11.11);
  - gamle `.pyc`-filer ga feil svar (18.11).
- **Regelen ble skrevet strengere enn kilden.** Faglærers regel ble skrevet strengere og implementert slik før vi så det (E2-S11, `7f69bd2`, 17.11).
- *Oppdaget av:* mutasjonssjekk, røyktest mot ekte data, at vi leste hele utskriften, og at gruppa leste kilden på nytt (`notater.md`).

**Avhengighet og forståelse:**
- Fordelingen i 3.2 viser at én person styrte de fleste øktene (`git shortlog`).
- *Om vi ble for avhengige, og om KI hindret læring, skriver gruppa selv.*

**Kreativitet og problemløsning:**
- Valgene som formet prosjektet, ble tatt av gruppa. Eksempler er kuttet på rapportert ETA (beslutning 08), at modellen bare brukes utenfor sonen (beslutning 12), MMSI-regelen (Felipe, E2-S03) og at bare 08.10 tas opp (Theodor, E3-S06 O1).
- KI-en la fram alternativer med konsekvenser, for eksempel spec-valgene O1–O3 og R1–R3 i specene.
- *Om KI begrenset vår egen tenkning, skriver gruppa selv.*

### 4.3 Sammenligning: Med og uten KI

> **FAKTA Å BYGGE PÅ, UTKAST** — laget av KI (Claude) 02.12.2026. Dette er bare fakta fra repoet. Vurderingene og meningene skriver gruppa selv.

- Omfanget som er levert: 3 epics, 20 specer, 13 beslutninger, 812 tester og en deploy med et KI-lag, på om lag 10 uker (17.09–02.12) (`git log`, `docs/epics.md`).
- Feil KI-en innførte selv, og som vi brukte tid på å finne og rette: 38 oppføringer i `notater.md`.

*Sammenligningen, hva som ville vært vanskeligere eller lettere, og om resultatet ville vært bedre, skriver gruppa selv.*
- Hva ville vært annerledes?
- Hvilke deler av prosjektet ville vært vanskeligere/lettere?
- Ville sluttresultatet vært bedre eller dårligere?

### 4.4 Samlet vurdering

*Skrives av gruppa. Tallene i 4.1–4.3 og mønstrene i 3.3 kan brukes som grunnlag.*
- Var KI en netto positiv eller negativ faktor?
- Hva var den viktigste lærdommen om å bruke KI i utviklingsprosessen?

---

## 5. Etiske implikasjoner

### 5.1 Ansvar og eierskap

> **FAKTA Å BYGGE PÅ, UTKAST** — laget av KI (Claude) 02.12.2026. Dette er bare fakta fra repoet. Vurderingene og meningene skriver gruppa selv.

- Hver spec ble godkjent av en av oss før det ble skrevet kode, og spec-valgene står med navn og dato, for eksempel «Spec choices O1–O3 (Theodor, 2026-11-24)» (`_bmad-output/implementation-artifacts/`).
- KI-bidraget står i hver commit som «Co-Authored-By: Claude …» (`git log`).
- Kopier av kursmateriale er fjernet fra `main` og lagt i `.gitignore`, men ligger bevisst igjen i git-historikken fra `0615845` (beslutning 10).

*Diskusjonen skriver gruppa selv.*

- Hvem er ansvarlig for koden når KI har bidratt?
- Hvordan sikrer man kvalitet når KI genererer kode?
- Diskuter spørsmål om opphavsrett og intellektuell eiendom

### 5.2 Transparens

> **FAKTA Å BYGGE PÅ, UTKAST** — laget av KI (Claude) 02.12.2026. Dette er bare fakta fra repoet. Vurderingene og meningene skriver gruppa selv.

- **KI-bruken er dokumentert:** promptloggen (`docs/prompts/`), sesjonsloggene (`.logs/`), feilnotatene (`notater.md`) og triage-loggene i specene.
- **Appen merker hver KI-tekst:** for eksempel «KI-GENERERT» eller «Testmodus (ekte kall feilet)», og merket er tekst, ikke bare farge (UX §4, `app/begrunnelse/testmodus.py`). Merket «Testmodus (opptak av ekte svar)» kommer med PR #14.
- **Rapportutkastene er merket som KI-utkast** (denne fila).

*Diskusjonen skriver gruppa selv.*

- Bør det være transparent at KI er brukt?
- Hvordan dokumenterer man KI sin bidrag?
- Hva er konsekvensene av å ikke være åpen om KI-bruk?

### 5.3 Påvirkning på læring og kompetanse
- Hvordan påvirker KI-avhengighet fremtidig kompetanse?
- Hvilke ferdigheter risikerer man å ikke utvikle?
- Balanse mellom effektivitet og læring

### 5.4 Arbeidsmarkedet
- Hvordan kan utbredt KI-bruk påvirke fremtidige jobber i IT?
- Hvilke roller vil bli viktigere/mindre viktige?
- Deres refleksjoner om fremtidig karriere i en KI-drevet verden

### 5.5 Datasikkerhet og personvern

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

- **Dataene er åpne.** AIS og seilaser kommer fra Kystdatahuset Open API, uten innlogging (README «Datakilder»). De inneholder MMSI og skipsnavn, men ingen personopplysninger om mannskap.
- **Til OpenRouter sendes bare faktaene om anløpet:** skipsnavn, gruppe, tider, posisjon, fart og retning fra AIS, tidligere anløp og prediksjonen. MMSI, seilas-ID og fasiten (faktisk ankomst) sendes ikke (`app/begrunnelse/input.py`, epic-3-konteksten, og README «KI-laget» i PR #16).
- **Nøkkelen:**
  - OpenRouter-nøkkelen står bare i lokal `.env` og i Vercels miljøvariabler (beslutning 13, `.env.example`).
  - `.env` er aldri committet, sjekket med `git log --all -- .env` (sjekklista §1.3).
  - Claude sjekket bare at variabelen hadde en verdi, uten å lese den ut (`issues.md`, 18.11).
- **Kostnaden er begrenset.** Nøkkelen har en hard grense på USD 20. Per 02.12 er USD 0,0041 brukt (beslutning 13 og `issues.md` på grenen til PR #14).
- **Til Claude Code** delte vi hele repoet: kode, data og dokumenter. Kursmaterialet ligger bare lokalt og er ignorert i git, men det finnes fortsatt i historikken (beslutning 10).

- Hvilke data delte dere med KI-verktøy?
- Potensielle risikoer ved å dele kode og data med KI
- Hvordan skal man tenke på sikkerhet når man bruker KI?

---

## 6. Teknologiske implikasjoner

### 6.1 Kodekvalitet og vedlikehold

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

- **Det som gjør koden lettere å vedlikeholde:** hver story har en spec med kodekart og triage-logg, og hver commit har en story-ID (`_bmad-output/implementation-artifacts/`, `docs/epics.md`).
- **Kjente svakheter:**
  - ingen linter eller formatterer (sjekklista §1.5);
  - funn er avvist som kosmetiske flere steder;
  - en samlet opprydning er ikke gjort.
- **Feilsøking i KI-kode:** markøren i `prompt.md` ble satt inn på feil sted av en tekstendring, så hvert ekte kall ville feilet. Det ble funnet fordi testene i ekte modus går gjennom `bygg_prompt` (`bb19734`, `notater.md` 18.11).

- Hvordan påvirker KI-generert kode langsiktig vedlikehold?
- Er KI-kode like forståelig som menneskeskrevet kode?
- Utfordringer med å debugge KI-generert kode

### 6.2 Standarder og beste praksis

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

- **Avrunding i et mellomsteg.** Pipelinen fra september rundet avviket før sammenligningen (`derive_arrivals.py`, co-author Claude Sonnet 5, `notater.md` 27.10).
- **p-verdier avrundet til 6 desimaler,** så 6 t ble lagret som `0.0` (E2-S10, `notater.md` 13.11).
- **Validering på data modellen hadde sett.** Specen ba om valideringstall målt på treningsrader (E2-S06, `notater.md` 09.11).
- **Gjeldende siffer og flyttall.** Grensetesten for 3,0 prosentpoeng sammenligner heltall, fordi 59/100 − 56/100 er 0,0299… i flyttall (E2-S11, `notater.md` 17.11).

- Følger KI alltid beste praksis og industristandarder?
- Eksempler på hvor KI foreslo utdaterte eller dårlige løsninger
- Viktigheten av å validere KI sine forslag

### 6.3 Fremtidig utvikling

*Skrives av gruppa.*

- Hvordan tror dere KI vil påvirke programvareutvikling fremover?
- Hvilke ferdigheter blir viktigere for utviklere?
- Deres anbefalinger for hvordan man bør bruke KI i utviklingsprosesser

---

## 7. Konklusjon og læring

### 7.1 Viktigste lærdommer

> **FAKTA Å BYGGE PÅ, UTKAST** — laget av KI (Claude) 02.12.2026. Dette er bare fakta fra repoet. Vurderingene og meningene skriver gruppa selv.

Lærdommene som går igjen i `notater.md`, i KI-ens egne råformuleringer:
- «Spesifisert» er ikke det samme som «implementert» (22.10, 06.11).
- En mutasjonssjekk må alltid ha en kontrollkjøring på uendret kode (22.10).
- En terskel trenger en egen test rett på og rett over grensen (10.11).
- Fixtures tester det vi tenkte på, og ekte data inneholder det vi ikke tenkte på (03.11).
- En påstand om et eksternt system må prøves mot systemet (22.10, 17.11).
- Et kriterium må låses før testkjøringen (3.1, utfordring 2).

*Gruppa velger 3–5 og skriver dem med egne ord.*
1. [Lærdom 1]
2. [Lærdom 2]
3. [Lærdom 3]

### 7.2 Hva ville dere gjort annerledes?

> **FAKTA Å BYGGE PÅ, UTKAST** — laget av KI (Claude) 02.12.2026. Dette er bare fakta fra repoet. Vurderingene og meningene skriver gruppa selv.

- Kriteriet for modellen hadde ingen margin før testkjøringen (`docs/resultater.md`).
- Review før merge ble avtalt, men ingen PR har fått Approve (3.2).
- Arbeidsdelingen i planen ble ikke fulgt (3.2).
- Det finnes ingen tidsvelger (E1-S07), og kartet (E3-S08) er utsatt fordi det ikke var tid før levering (2.5, `docs/epics.md`).

*Gruppa skriver selv hva vi ville gjort annerledes.*
- [Tekniske valg]
- [Bruk av KI]
- [Samarbeid og organisering]

### 7.3 Anbefalinger

*Skrives av gruppa. 3.3 og 7.1 gir konkrete eksempler å vise til.*
- [Råd om effektiv bruk av KI]
- [Fallgruver å unngå]
- [Beste praksis dere oppdaget]

### 7.4 Personlig refleksjon (individuelt)

**Theodor Gimming Hoffstrøm:**
[Personlig refleksjon over egen læring og utvikling]

**Felipe Knudstad-Lopez:**
[Personlig refleksjon over egen læring og utvikling]

**Thomas Kvile-Reed:**
[Personlig refleksjon over egen læring og utvikling]

---

## 8. Vedlegg (valgfritt)

> **UTKAST** — laget av KI (Claude) 02.12.2026 bare fra det som står i repoet. Gruppa skriver det om med egne ord før innlevering. Kildene står i parentes.

- **Repository:** <https://github.com/IBE160-2026/G73-hoffstrom-lopez-reed>
- **Kjørende app:** <https://g73-hoffstrom-lopez-reed.vercel.app>
- **Skjermbilder:** [`docs/ux/skjermbilder/`](../ux/skjermbilder/), blant annet hovedskjermen ved 1280 px.
- **Prosessdokumenter:** [`docs/prd.md`](../prd.md), [`docs/arkitektur.md`](../arkitektur.md), [`docs/epics.md`](../epics.md), [`docs/ux/dashbord.md`](../ux/dashbord.md), [`docs/beslutninger/`](../beslutninger/), [`docs/resultater.md`](../resultater.md).
- **KI-bruk:** [`docs/prompts/`](../prompts/), [`notater.md`](notater.md), `.logs/` og specene i `_bmad-output/implementation-artifacts/`.

### Råstoff til 7.4: hendelser per person

> **UTKAST, laget av KI (Claude) 02.12.2026.** Dette er bare et utvalg av hendelser i `notater.md`, fordelt etter hvem som styrte økta. Det bygger på mappene i `.logs/` og på commit-forfatteren. Det er ikke tekst til rapporten. Hver av oss skriver 7.4 selv, og velger gjerne andre hendelser. Fjern dette avsnittet før innlevering.

**Theodor** (økter i `.logs/theodor-gimming/`, 27.10 og 17.11–02.12):
1. 27.10, E1-S05: tallet 12,9 % hadde stått i sju dokumenter i en måned, og var feil (12,8 %). Det ble funnet fordi tallene ble regnet ut på nytt før regresjonstesten ble skrevet.
2. 27.10, E1-S04: arkitekturen motsa sin egen nye lekkasjeregel, og ingen av de tre reviewerne så det.
3. 27.10, E0-S05: en story-ID ble brukt to ganger. Det ga regelen om å sjekke `git log --all --grep` før en ID tas i bruk.
4. 17.11, E2-S11: regelen ble skrevet strengere enn faglærer foreslo, og ble først oppdaget da Theodor leste faglærers tekst på nytt.
5. 17.11, E0-S21: to påstander om Vercel-deployen var ikke sjekket. Theodor fant `ModuleNotFoundError` i Vercel-loggen.
6. 18.11, E3-S03: det første røykkallet ga ingen tekst, fordi resonneringen brukte opp alle 300 tokens.
7. 23.11, E3-S05: «rekker fram» ble sendt for et skip på vei bort fra havna. Theodor så det ved å lese svaret fra røykkallet.
8. 23.11, E3-S05: blokkeringsmønsteret i UU-sjekken stoppet selve skriptet. Theodor ba om årsaken før noe ble endret.

**Felipe** (økter i `.logs/felipe-knudstad-lopez/`, 03.11–13.11):
1. 03.11, E1-S16: klone-testen ble grønn selv om `git clone` hadde feilet. Det ble oppdaget fordi hele utskriften ble lest.
2. 03.11, E2-S03: røyktesten mot ekte data fant posisjoner 7 000–17 000 km unna (MMSI 0). Felipe bestemte MMSI-regelen.
3. 05.11, E2-S02: hentingen sto stille i nesten to døgn, fordi stoppregelen tolket en manglende dagstabell som API-brudd. Felipe leste kjøreloggen.
4. 09.11, E2-S05: fem testhull i `tren.py` som bare reviewen fant, og commits med feil forfatter.
5. 09.11, E2-S06: valideringstall målt på treningsrader, og en varselstrek som ble senket uten at det sto noe sted. Felipe valgte en modell trent på nytt bare på treningsdelen.
6. 10.11, E2-S07: implementeringsagenten brukte testrader utover grensen. Felipe innførte regelen «stopp og spør».
7. 13.11, E2-S10: underagenten committet og pushet før review, og testkjøringen ble bygd på den rettede commiten.
8. 13.11, E2-S10: Claude stoppet og spurte før McNemar, og Felipe valgte et eget gjennomløp.

**Thomas** (økter i `.logs/thomas-kvile-reed/`):
- `notater.md` har **ingen oppføringer fra økter Thomas styrte**, så det finnes ikke 5–8 hendelser derfra. Det som står i repoet om Thomas' arbeid:
  1. 03.11, E1-S16: den manuelle UU-sjekken (tastatur, smal skjerm, VoiceOver og 200 % zoom), alt bestått, med to funn (`.logs/thomas-kvile-reed/999-…`).
  2. De to funnene ble til E1-S18 (hopp-lenken dekket overskriften) og E1-S19 («Auxiliary» som «Spesialfartøy») (PR #6).
  3. 23.11: Thomas merget PR #11 uten review og uten kommentarer (`2cbb772`, `issues.md`).
- Thomas kan også skrive om hendelser fra felles arbeid som han var med på. Det står ikke i repoet hvilke det var, så det må han avgjøre selv.

---

**Ordantall:** [Ca. antall ord]

**Forventet lengde:** 3000-5000 ord (avhengig av gruppestørrelse og prosjektets kompleksitet)
