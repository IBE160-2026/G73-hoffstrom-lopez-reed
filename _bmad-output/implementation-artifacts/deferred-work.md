- source_spec: `_bmad-output/implementation-artifacts/spec-e1-s01-prosjektskjelett.md`
  summary: Move inline comments in `.env.example` to their own lines before any story starts loading `.env`.
  evidence: maybe-false — copied verbatim from architecture §7; some loaders keep `  # …` in the value. Settle by loading the file with whatever loader the first config-reading story (E1-S04 `PREDIKTOR`) chooses.
- source_spec: `_bmad-output/implementation-artifacts/spec-e1-s04-prediktor-og-baseline.md`
  summary: E2-S07 must show that ModellPrediktor reads no AIS state newer than `t_kutt`, with the state delivered through the prediction boundary rather than read from `data/utdrag/` by the predictor module.
  evidence: E1-S04's contract test proves `t_kutt ≤ naa` and that the input carries no ground truth, but in E1 there is no AIS state to leak; the AST rule now forbids predictor modules from reading `data/utdrag/tilstand_ved_kutt.csv`, so E2 must route state through the boundary and test it there.

- source_spec: `_bmad-output/implementation-artifacts/spec-e2-s02-ais-henting-ved-kuttpunkt.md`
  summary: Detect truncated Kystdatahuset answers in `fetch_ais_kutt.py`, which are currently cached as `ok`.
  evidence: maybe-false, medium if true. Decision 09 saw truncation only on windows < 1 day ending just after midnight, and E2-S02 requests 90 h. To settle it, re-fetch a sample of `ok` voyages with a shifted window and compare the point counts in [t_H − 24 h, t_H].

## Deferred from: code review of spec-e2-s02-ais-henting-ved-kuttpunkt.md (2026-11-05)

- source_spec: `_bmad-output/implementation-artifacts/spec-e2-s02-ais-henting-ved-kuttpunkt.md`
  summary: Give permanent data holes their own status in `fetch_ais_kutt.py`, for example a cache status `mangler` together with a `--prov-*` flag.
  evidence: Today a `ManglerDag` that cannot be split leaves the voyage uncached. It is then retried on every run and counted like a downtime failure in `ais_kutt_dekning.csv`. A voyage with a hole is cached as `ok` and is never refetched, even if Kystdatahuset adds the table later. Affects 0 voyages so far (05.11). Deferred by Felipe 2026-11-05.
- source_spec: `_bmad-output/implementation-artifacts/spec-e2-s02-ais-henting-ved-kuttpunkt.md`
  summary: Record the sub-windows, the number of calls and the missing days in `ais_kutt_logg.csv`.
  evidence: The call log shows only the original window and status `ok` for split voyages. The missing days are in the cache (`manglende_dager`) and in `ais_kutt_dekning.csv`. Changing the columns would break a log CSV that is already half-written by the running fetch.
- source_spec: `_bmad-output/implementation-artifacts/spec-e2-s06-evalueringsskript.md`
  summary: The `--test` path of `scripts/evaluer.py` (argument mapping and model arm on the test split) is never exercised by a test.
  evidence: Medium if true, unverified. Settle with a dry run on a copy of `metrikker.json` before the single test run in E2-S10, or a pytest on the synthetic fixture if the group allows it.
- source_spec: `_bmad-output/implementation-artifacts/spec-e2-s07-modellprediktor.md`
  summary: The `velg_prediktor` docstring in `app/prediksjon/__init__.py` still says no model artifact exists; update it when E2-S08 wires `ModellPrediktor` into `velg_prediktor`.
  evidence: E2-S07 review finding 10; E2-S07 was not allowed to change `velg_prediktor`.
- source_spec: `_bmad-output/implementation-artifacts/spec-e2-s08-bytt-inn-i-dashbordet.md`
  summary: The Prediksjonsfeil column (actual − predicted) and `tests/test_ruter.py::test_fasit_uavhengig_av_prediktor` move from E2-S08 to E1-S09 (ground-truth toggle), after the E2-S10 test run.
  evidence: Both need `fasit=1` (E1-S09, not built), and Prediksjonsfeil on test-period calls is scoring the model on the test period before E2-S10 (Felipe, 2026-11-10, decision 2A).
- source_spec: `_bmad-output/implementation-artifacts/spec-e2-s10-resultatnotat.md`
  summary: Tester av sperrene i `scripts/mcnemar.py` (låste filer endret, summer ulike → `Avvik` og ingenting skrevet), med syntetiske data.
  evidence: review av E2-S10 etter kjøringen. Ingen test når `sjekk_uendret` eller sammenligningen av summene. Analysen er kjørt én gang, utdataene er festet av `test_committet_mcnemar_i_notatet`, og `main` stopper nå hvis `mcnemar.json` finnes. Testene trengs bare hvis skriptet noen gang skal kjøres igjen.
- source_spec: `_bmad-output/implementation-artifacts/spec-e3-s01-s04-begrunnelse-via-openrouter.md`
  summary: begrunnelse.js (POST, swapping the aria-live content, fallback on error or abort) is checked only as source text, not run.
  evidence: The repo has no JS harness. The manual UU check of screen C (UX §6) must explicitly cover a failed fetch (for example with the network turned off in the browser) and show «Testmodus (ekte kall feilet)».
- source_spec: `_bmad-output/implementation-artifacts/spec-e3-s01-s04-begrunnelse-via-openrouter.md`
  summary: OpenRouter's `reasoning` parameter is not set, so reasoning tokens may use up max_tokens = 300 (unverified, medium if true).
  evidence: Settled by the smoke call: check `finish_reason`, `usage` and whether the content is empty. If so, set `reasoning` (exclude/effort) in openrouter_klient.kall.

- source_spec: `_bmad-output/implementation-artifacts/spec-e3-s05-forstyrrelsesbrief.md`
  summary: The shared `app/static/begrunnelse.js` (screen A brief and screen C justification) is never executed by an automated test; only its source text is checked.
  evidence: The repo has no JS harness (no package.json, jsdom or browser runner). A misspelled `data-ki-*` attribute or a thrown error would pass every test. The manual UU rows for the brief in `docs/ux/dashbord.md` §6 cover it until a harness exists.
- source_spec: `_bmad-output/implementation-artifacts/spec-e3-s07-readme-for-ai-laget.md`
  summary: README hard-codes the recording date («tatt opp 02.12.2026») and that all 15 calls have a recording, and no test fails if a prompt bump or a new recording makes that stale.
  evidence: Recordings are dropped when the prompt version or facts hash changes (E3-S06). README must be updated by hand when `scripts/ta_opp_begrunnelser.py --kjor` is run again; a test reading the date from `data/begrunnelser_opptak.json` would settle it.
