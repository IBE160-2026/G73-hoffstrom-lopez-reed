---
title: 'E3-S07 — README for the AI layer'
type: 'chore'
created: '2026-12-02'
status: 'done'
baseline_commit: '3fbe4cd4374c5f4b3751bcf9ed0527badb28c7c4'
route: 'dispatch'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/implementation-artifacts/epic-3-context.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** README describes E1 and E2 only. The examiner who clones the repo is not told that the app has an AI layer, that it runs in test mode by default without a key, what the labels on screen A (brief) and screen C (justification) mean, or how to see real answers. NFR1 and the checklist (`docs/levering-sjekkliste.md` §1.6) count this against us, and E3 cannot close without it.

**Approach:** Add one README section about the AI layer, and extend «Hva du skal se» in «Kom i gang» with the brief and the justification as they look after a fresh clone (test mode, recorded answers for 08.10.2025 08:00 from E3-S06). The clone test is repeated later by Thomas on his own machine; this story only prepares README and the steps he follows.

## Spec choices R1–R3 (Theodor, 2026-12-02)

- **R1 — Real mode via the shell.** README shows how to set `LLM_MODUS=ekte` and `OPENROUTER_API_KEY` in the terminal before starting the app: `export` on macOS/Linux, `$env:` in PowerShell. The `.env.example` header gets one line saying the app does not read the file by itself. No code or dependency change (no `python-dotenv`).
- **R2 — AI layer only.** Links to PRD, architecture, epics, decisions and logs, the folder overview and the name form go in a separate PR after this one.
- **R3 — Text only.** No new screenshot. The production link is where the reader sees «KI-GENERERT».

## Boundaries & Constraints

**Always:**
- **Facts from the code, not from memory.** Every label, variable, default and number in README is checked against `app/begrunnelse/` (on the S06 branch where the recording lives), `.env.example` and decision 13 before it is written. Labels are quoted exactly: «Testmodus», «Testmodus (opptak av ekte svar)» with the date, «Testmodus (ekte kall feilet)», «Testmodus (kallgrensen er nådd)», «KI-GENERERT», «Laget av appen».
- **Test mode is the default and needs nothing.** The steps in «Kom i gang» still work with no `.env`, no key and no network after install, and say so.
- **Real mode is optional and described honestly:** what it needs (`LLM_MODUS=ekte` and `OPENROUTER_API_KEY`), that the key is the course key with a USD 20 limit and is never in git, the per-process call cap (`LLM_MAKS_KALL`, default 20), and that any problem falls back to test mode with a label and status 200.
- **Production is described as it is:** the Vercel deployment runs real mode (set 23.11, issues.md), so it shows «KI-GENERERT» where a fresh clone shows the recording.
- **Only 08.10.2025 08:00 is named as the demo window** (E3-S06, O1). 17.09 is not mentioned.
- **Norwegian, plain style,** matching the existing README. Short sentences.
- **Merge order:** the branch is cut from `main` (`3fbe4cd`) as Theodor asked, but README describes the recording that lives in PR #14. The PR body states that it must be merged after PR #14. The implementer verifies the described screens against a local, uncommitted merge of `story/e3-s06-opptak`, never by committing S06 files on this branch.
- `docs/epics.md`: E3-S07 is marked ◐ with the note that the clone test is pending (Thomas). It becomes ✅ only after his result is logged.

**Never:**
- Reading, printing or committing `.env` or the key. Running real mode or any paid call.
- Changing app code, prompts, tests' behaviour, the recording file, or Vercel settings.
- Running the clone test on this machine or writing a clone-test time into README; the «Tid» line keeps the 03.11 measurement until Thomas's run.
- Mentioning 17.09, a time picker, or the map (E3-S08).

## I/O & Edge-Case Matrix

| Reader situation | README tells them | Expected on screen |
|---|---|---|
| Fresh clone, no `.env` | nothing to set; AI layer is in test mode | brief on A and justification on C with «Testmodus (opptak av ekte svar)» + «tatt opp 02.12.2026» |
| Recording does not match (prompt or facts changed) | the template is shown instead | «Testmodus» |
| Real mode, valid key | how to set the two variables | «KI-GENERERT» |
| Real mode, key missing/invalid or network down | it falls back, page still works | «Testmodus (ekte kall feilet)» |
| Real mode, more than `LLM_MAKS_KALL` calls | it stops calling | «Testmodus (kallgrensen er nådd)» |
| Window without alerts, or baseline | the app writes the brief itself, no call | «Laget av appen» |
| Production URL | runs real mode | «KI-GENERERT» |

</frozen-after-approval>

## Code Map

- `README.md` -- «Kom i gang» step 4 «Hva du skal se» (add brief on A and justification on C), new section «KI-laget» after «Kom i gang» (modes, labels, demo window, real mode, cost guard, production). Do not touch «Datakilder», «Pipelinen (låst)», the 03.11 time line or the regression numbers.
- `.env.example` -- one header line (R1). Values unchanged.
- `app/begrunnelse/testmodus.py` (S06 branch: `MERKE_*`, `MERKE_OPPTAK`) -- source of the exact labels. Read only.
- `app/begrunnelse/konfig.py` -- variable names and defaults. Read only.
- `app/templates/anlop.html`, `app/templates/forside.html` -- headings the reader sees («Om prediksjonen» on rows without alerts, brief position). Read only.
- `docs/beslutninger/13-openrouter-og-modell.md` -- model, routing, USD 20 limit, recording cost (S06 branch). Link to it; do not copy the cost table.
- `docs/epics.md:412` -- E3-S07 status ◐ and change-log line.

## Tasks & Acceptance

**Execution:**
- [x] `README.md` -- extend «Hva du skal se» and add «KI-laget» as in the Code Map -- the examiner learns the AI layer from README alone
- [x] `.env.example` -- header line per R1 -- avoid the false belief that the app reads `.env`
- [x] `docs/epics.md` -- E3-S07 ◐ with «klone-test gjenstår (Thomas)», change-log line -- status matches the repo
- [x] PR body -- merge after PR #14; a short clone-test checklist for Thomas (steps 1–4, then check A and C labels, note the time and Python version, log under `.logs/thomas-kvile-reed/`)

**Acceptance Criteria:**
- Given a fresh clone with PR #14 and this PR merged locally and no `.env`, when the reader follows «Kom i gang», then every label and text README promises appears on screen A and C, and `pytest` is green.
- Given README, when every variable name, default and label in it is searched in `app/` and `.env.example`, then each one exists with exactly that spelling.
- Given the diff, when it is inspected, then no file under `app/`, `tests/`, `data/` or `scripts/` is changed.

## Implementation Notes

## Spec Change Log

## Review Triage Log

Review pass 1 (2026-12-02): blind hunter (11), edge-case hunter (11), verification gap (0).

| # | Layer | Finding | Verdict | Evidence / route |
|---|---|---|---|---|
| 1 | blind | «Kjørende versjon» says production shows the same as local, contradicting «Produksjon» | medium | README line 19 unchanged by the diff; patch |
| 2 | blind, edge | `.env.example:5` still says the key stands only in `.env` | medium | Comment contradicts the new header (R1); patch, values unchanged |
| 3 | blind | epics E3-S07 bullet still says real mode via `.env` | medium | `docs/epics.md:414` unchanged next to the R1 note; patch |
| 4 | blind, edge | Cap counts attempts, and failures are cached 300 s; README says neither | medium | `_hent_med_cache` increments `_kall` before the call; `feil_ttl_s()` on failure; patch |
| 5 | blind, edge | Recording also needs the same predictor; "alle 15" holds only with the default | low | Every entry has `"prediktor": "Modell v1"`; patch (one phrase) |
| 6 | edge | «Laget av appen» listed under test mode, applies in real mode too | low | B1 brief makes no call in either mode; patch (move sentence) |
| 7 | blind, edge | Key lands in shell history; variables last only for the terminal; no way back shown | medium | Plain `export KEY=…` is saved by zsh/bash; patch (`read -rs`, `unset`) |
| 8 | edge | Misspelled `LLM_MODUS` silently gives test mode | low | `konfig.modus()` returns `test` for unknown values; patch, folded into #7 |
| 9 | blind | README does not say what is sent to OpenRouter | low | Intro names only what is not sent; patch (one sentence + prompt links) |
| 10 | blind | Recording date and "15 opptak" hard-coded in README, no test catches drift | medium | Real after a prompt bump; fix needs a new test, outside this docs story; defer |
| 11 | blind, edge | Spec verification grep only searches `testmodus.py` | false | Fix is an edit to this spec; rejected by rule |
| 12 | blind | Merge order guarded only by PR text | low | Handled when the PR is opened (title and body name PR #14); rejected as a code change |
| 13 | edge | cmd.exe has no `$env:` | false | README and «Kom i gang» say PowerShell explicitly |
| 14 | edge | 404 for an unknown call contradicts "alltid 200" | false | The sentence is about AI failures on an existing page; 404 is for an unknown ID |
| 15 | edge | With `python-dotenv` installed, `flask run` loads `.env` | low | Not in `requirements.txt`, and a fresh venv does not have it; unlikely, rejected |

## Verification

**Commands:**
- `.venv/bin/python -m pytest -q` -- expected: all green (841 with S06 merged locally, 812 on this branch alone)
- `grep -o "«[^»]*»" README.md` -- expected: every label also found in `app/begrunnelse/testmodus.py` on the S06 branch

**Manual checks:**
- Local merge of `story/e3-s06-opptak` (not committed), `LLM_MODUS` unset, `flask --app wsgi run --port 8000`: screen A brief and screen C for G O SARS show «Testmodus (opptak av ekte svar)» and «02.12.2026».
