# Refleksjonsnotater: råmateriale

Råmateriale til refleksjonsrapporten, ikke ferdig tekst. **Regel:** hver gang vi fanger noe KI-en gjorde feil eller påsto uten grunnlag, legges det inn her samme dag, med dato, hva som skjedde, hvordan det ble oppdaget og commit-hasher. Nyeste nederst.

---

## 2026-10-22 — Tidsstempeltesten fantes ikke

- **Hva:** Beslutning 09 fant at Kystdatahuset returnerer AIS-punkter fra et vindu forskjøvet +1/+2 t. Uten filtrering på tidsstemplet ville modellen fått data fra etter kuttpunktet, altså lekkasje. Kravet om filtrering og testen `test_filtrerer_bort_punkter_etter_kutt` ble skrevet inn i E2-S02 (`94330e9`). Filteret i stikkprøveskriptet sto inline og uten test. **Testen var beskrevet, men aldri implementert.**
- **Hva KI-en påsto:** I oppsummeringen etter E0-S10 skrev Claude at FR9a og E2-S02 krever filtrering «med egen test». Det kunne leses som at testen fantes.
- **Hvordan det ble oppdaget:** Gruppa ba om bevis for at testen faktisk feiler når filteret fjernes («en test som alltid er grønn beviser ingenting»). Da kom det fram at det ikke var noen test å sjekke.
- **Hva mutasjonssjekken avdekket i tillegg:**
  - Første versjon av uttrekket (`filtrer_til_vindu()`) kalte seg selv, fordi en tekstendring ble kjørt to ganger. Testen var rød allerede på den «originale» koden (RecursionError).
  - De første mutantene traff en annen linje enn funksjonen, så «rød for mutanten» betydde ingenting.
  - Det ble oppdaget fordi originalen også var rød. Uten kontrollkjøringen på originalen ville tre røde mutanter sett ut som et bevis.
- **Resultat:** Etter rettingen er testen grønn på originalen og rød for alle tre mutantene: uten filter, uten sluttgrense, og `<` i stedet for `<=` ved kuttet (`14b21e3`, E0-S12).
- **Lærdom (råt):**
  - «Spesifisert» er ikke det samme som «implementert».
  - En mutasjonssjekk må alltid ha en kontrollkjøring på uendret kode.
  - Be om bevis, ikke om bekreftelse.

## 2026-10-22 — API-tidene var aldri verifisert, selv om koden sa «verified»

- **Hva:** `pipeline/fetch_ais.py` (`ad2ffca`, 27.09) sier i docstringen at API-et er «verified against live API» og at datoene er UTC. Ingen sjekket om vinduet i svaret faktisk stemte med det vi ba om. I praksis er det forskjøvet +1 t om vinteren og +2 t om sommeren, og korte vinduer som slutter rett etter midnatt, kuttes.
- **Hvordan det ble oppdaget:** Stikkprøven til beslutning 09 ga et svar som gikk forbi `end`. Første punkt i cachen lå alltid 60 eller 120 min etter vindusstart.
- **Konsekvens:** Ankomstetikettene er ikke berørt, fordi de bruker tidsstemplene i svaret. Men en naiv kutthenting i E2-S02 ville lekket data. Se `94330e9` (beslutning 09) og `3f78c1e` (skriptene merket som låst).

## 2026-10-22 — Beslutning 07 hadde feil forklaring

- **Hva:** Beslutning 07 (28.09) forklarte de 935 seilasene uten AIS med at skipene var utenlandske: tilgangsbegrensning eller utdatert MMSI. 7 av 10 i en stikkprøve gir data i dag, med samme tilgang og samme MMSI. Forklaringen var en hypotese som hadde blitt stående som «sannsynliggjort» fordi den aldri ble testet mot API-et på nytt.
- **Hvordan det ble oppdaget:** som et sidefunn i stikkprøven til beslutning 09, der «empty»-seilaser var tatt med som kontrollgruppe.
- **Rettet i:** `bc97e76` (E0-S13).

## 2026-10-22 — Briefen hadde skjevheten snudd

- **Hva:** Risikopunktet i `brief.md` og `brief.no.md` sa at hullet i AIS-dataene ga en skjevhet «mot norskflagget trafikk». Det er motsatt: utenlandskflaggede skip mangler, så de er underrepresentert. Teksten har stått slik siden september.
- **Hvordan det ble oppdaget:** Da beslutning 07 ble skrevet om, ble det målt at 83 % av «empty»-seilasene er utenlandske, mot 33 % av dem med fasit.
- **Rettet i:** `bc97e76` (E0-S13).

## 2026-10-22 — Feil forventning i en review-rettelse (E1-S03)

- **Hva:** I review av E1-S03 fant Verification Gap-revieweren at `timer` aldri var testet med en annen verdi enn 24. Både revieweren og Claude (orkestratoren) skrev forventningen for `timer=6` som «12:00 inne, 14:00 ute» og begrunnet det med «12:00 < 06:00 + 6 t». Det er feil: vinduet er halvåpent, [06:00, 12:00), så 12:00 er *ute*.
- **Hvordan det ble oppdaget:** Implementasjons-subagenten skrev testen slik den var bedt om. Testen feilet mot koden. I stedet for å endre koden til å passe forventningen, sjekket den mot specen (halvåpent vindu), sa ifra og foreslo `timer=7` som alternativ.
- **Resultat:** Testen sjekker nå begge deler. `timer=6` gir `[1003, 1004]` (12:00 er ute), og `timer=7` gir `[1003, 1004, 1005, 1006]`. Mutasjonssjekk med kontrollkjøring på uendret kode: grønn på originalen. Testene feiler når `timer` er hardkodet til 24 t, når sluttgrensen er lukket (`<=`), og når fasit avgjøres av ankomsttid i stedet for status. Se commiten `git log --oneline --grep E1-S03`.
- **Lærdom (råt):**
  - To «uavhengige» KI-er gjorde samme regnefeil på grensen, så det at to er enige, er ikke en verifikasjon.
  - Det som fanget feilen, var at specen var tydelig på halvåpent vindu, og at en test som feiler ble behandlet som informasjon, ikke som noe som må gjøres grønt.

## 2026-10-27 — Arkitekturen motsa sin egen nye regel (E1-S04)

- **Hva:** Implementasjons-subagenten skrev den nye lekkasjeregelen i arkitektur §3: ingen prediktormodul får lese `data/utdrag/`. I samme seksjon lot den stå at «modellen leser tilstanden ved `t_H` fra `tilstand_ved_kutt.csv`», men den fila ligger i `data/utdrag/`. Dokumentet sa dermed to ting som ikke kan være sanne samtidig. E2-S07 ville ha bygd modellen slik teksten sa, og så feilet på AST-testen.
- **Hvordan det ble oppdaget:** Ingen av de tre reviewerne fant det. Claude (orkestratoren) så det under triagen, da den sjekket hvor `tilstand_ved_kutt.csv` ligger (`grep` i `docs/`) for å vurdere et funn om AIS etter kuttet.
- **Resultat:** §3 sier nå at tilstanden skal nå modellen gjennom grensen (`lag_input` eller en søsterfunksjon), og at nøyaktig hvordan avgjøres i E2-S07. Det er også ført i `deferred-work.md`. Se `git log --oneline --grep E1-S04`.
- **Lærdom (råt):** Tre reviewere leste diffen, men ingen sjekket påstandene i diffen mot resten av repoet. Selvmotsigelser mellom en ny regel og gammel tekst står ofte utenfor de endrede linjene.

## 2026-10-27 — En mutant som ikke kompilerte, så ut som en fanget mutant (E1-S04)

- **Hva:** I mutasjonssjekken la Claude til `faktisk_ankomst` med standardverdi *foran* `t_kutt` i `PrediksjonsInput`. Det gjør dataklassen ugyldig, så pytest stoppet med «2 errors» allerede ved innsamlingen. Det ser rødt ut, men ingen test hadde faktisk fanget lekkasjen.
- **Hvordan det ble oppdaget:** Claude la merke til at resultatet var «errors», ikke «failed», og kjørte mutanten på nytt med feltet sist og fylt fra `Anlop`. Da feilet fire lekkasjetester, slik de skal.
- **Lærdom (råt):** En mutant teller bare som fanget når en *test* feiler (failed). En importfeil eller syntaksfeil beviser ingenting om testene.

## 2026-10-27 — Story-ID brukt to ganger (E0-S05)

- **Hva:** Claude committet dagens promptlogg som `E0-S05` og skrev i sluttoppsummeringen at ingen story dekket loggen. E0-S05 var allerede brukt på planoppdateringen 16.10 (`2e7183d`). Da ville `git log --grep E0-S05` gitt to ulike arbeider, og det bryter regelen om at nummer aldri gjenbrukes.
- **Hvordan det ble oppdaget:** Gruppa så det i oppsummeringen. Claude hadde ikke sjekket `git log --all --grep` før den valgte ID-en, selv om tabellen i `docs/epics.md` viste at S05 var i bruk.
- **Resultat:** Commiten ble omdøpt til `E0-S16` før push (`68655d4`). E0-S16 er nå den faste ID-en for løpende logging, og E0-S17 brukes for omfangssjekken. Begge står i E0-tabellen.
- **Lærdom (råt):** Før en ID tas i bruk, sjekkes både tabellen og `git log --all --grep <ID>`. Det er billig.

## 2026-10-27 — Pipelinen rundet avviket før sammenligningen (12,9 % skulle vært 12,8 %)

- **Hva:** `pipeline/derive_arrivals.py:518`, skrevet med KI i september (co-author Claude Sonnet 5, `c1fe8c3`/`9299bbe`), runder avviket til 0,1 min før ±30 min-sammenligningen. Seilas 3542899 bommer med 30 min og 1 sekund. Den ble rundet til 30,0 og telt som treff. Naiv ETA for Øvrige ble dermed 12,9 % i stedet for 12,8 % (127/996). Tallet har stått i brief, PRD, addendum, UX, arkitektur, epics og beslutning 04 siden 28.09. 46,6 % og 79,6 % påvirkes ikke.
- **Hvordan det ble oppdaget:** Da regresjonstesten i E1-S05 ble spesifisert, *før* den var skrevet, regnet Claude tallene gjennom S04-kontrakten på det ekte utdraget for å sjekke at de låste tallene kunne reproduseres. 46,6 og 79,6 stemte, men naiv Øvrige ga 12,8. Claude sammenlignet den uavrundede tiden i utdraget med den avrundede kolonnen `deviation_in_area_minutes`, og nøyaktig én seilas skilte seg ut.
- **Resultat:** gruppa valgte å låse 12,8 % og rette dokumentene i bruk i E1-S05. Beslutning 04 og promptloggene står som historikk, med en merknad. Regelen fra E1-S02 om uavrundede tider gjelder overalt. Se `git log --oneline --grep E1-S05`.
- **Lærdom (råt):**
  - Et tall som har stått i sju dokumenter i en måned, var aldri regnet ut av en test.
  - Feilen ble funnet fordi tallene ble reprodusert *før* testen ble skrevet, og ikke skrevet inn i testen som fasit.
  - Avrunding i et mellomsteg er en kilde til avvik selv når sluttresultatet rundes til én desimal.

## 2026-10-27 — Samme testhull som i S03, gjentatt i S05 (fasit avgjort av ankomsttid, ikke status)

- **Hva:** Implementasjons-subagenten skrev `har_fasit()` riktig: status `ok` *og* utfylt ankomsttid. Testene den skrev, kunne likevel ikke skille dette fra en feil versjon som bare sjekker ankomsttiden. Testhjelperen satte alltid ankomsttid til `None` når status ikke var `ok`, så den feile versjonen passerte alle testene. Det er nøyaktig samme hull som review fant i E1-S03 22.10.
- **Hvordan det ble oppdaget:** Claudes egen mutasjonssjekk etter implementasjonen. Fem av seks mutanter ble fanget, og denne overlevde. Ingen av de tre reviewerne meldte den som et hull. Verification Gap-revieweren skrev tvert imot at den «ikke har noen realistisk regresjon», fordi datalaget setter ankomsttid til `None` i dag.
- **Resultat:** en ny test bygger et anløp med status `empty` *og* utfylt ankomsttid og viser at det holdes utenfor. Mutanten feiler nå. Se `git log --oneline --grep E1-S05`.
- **Lærdom (råt):**
  - Det at en regel holder i dag fordi et annet lag sørger for det, er ikke det samme som at testen låser regelen.
  - Lærdommen fra S03 ble ikke overført til S05 av seg selv. Mutasjonssjekken fanget det, ikke hukommelsen.

## 2026-10-27 — Avrundingsregelen ble bare brukt på ett skip i skissen (E0-S18)

- **Hva:** Gruppa bestemte at tider vises avrundet til nærmeste minutt. Claude rettet da UX-skissene, men bare BERGEN ENERGY (09:55 → 09:56), fordi det var eksempelet i spørsmålet. Alle Øvrige-anløp har offset 64,2 min, som gir :48 sekunder, så de rundes opp. Fem andre tider i skissen ble derfor stående feil: EINARSON, ELEKTRON, OCEAN RESPONSE, ELDJARN og SIEM PEARL. Commit-meldingen (`debbbf8`) sa at «UX-skissene er oppdatert».
- **Hvordan det ble oppdaget:** Da E1-S06 ble spesifisert, regnet Claude ut standardvinduet fra de ekte dataene og sammenlignet med skissen rad for rad.
- **Resultat:** De fem tidene rettes i E1-S06, med en linje i UX-endringsloggen. Se `git log --oneline --grep E1-S06`.
- **Lærdom (råt):** En regel ble brukt på eksempelet, ikke på mønsteret. Å regne ut alle radene fra data var billig, og det burde vært gjort da regelen ble innført.

## 2026-10-27 — Eksempelet på «tomt vindu» i UX-skissen hadde 7 anløp (E0-S02)

- **Hva:** UX §5 viste et tomt vindu som eksempel: «0 anløp · lør 01.11 03:00 – søn 02.11 03:00». Skissen ble skrevet av Claude i UI/UX-rollen 16.10 (`a1f0c5c`). Det vinduet har 7 anløp i dataene. Tidspunktet ble valgt fordi det så sannsynlig ut, men det ble aldri sjekket.
- **Hvordan det ble oppdaget:** Implementasjons-subagenten i E1-S06 trengte et vindu uten anløp for `test_tomt_vindu`, og prøvde eksempelet. Claude bekreftet det ved å telle på nytt (7 anløp 01.11 kl. 03:00, 0 anløp 03.02.2026 kl. 08:00).
- **Resultat:** UX §5 bruker nå tir 03.02.2026 08:00, som også er vinduet testen bruker. Endringen står i UX-endringsloggen. Se `git log --oneline --grep E1-S06`.
- **Lærdom (råt):** Et eksempel i en skisse er også en påstand om dataene. Det samme mønsteret ga feil skissetider i E0-S18.

## 2026-10-27 — Feilsøkingsråd i README skrevet uten å sjekke (E1-S16)

- **Hva:** I «Kom i gang» skrev Claude at port 5000 er «opptatt» på macOS fordi AirPlay bruker den, og at man må bytte port. Det var en antakelse fra generell kunnskap, og den ble ikke sjekket. I virkeligheten starter Flask fint på 127.0.0.1:5000. Det som går galt, er at `http://localhost:5000` havner hos AirPlay (403, `Server: AirTunes`) fordi `localhost` slås opp som `::1`.
- **Hvordan det ble oppdaget:** Gruppa ba om en tørrkjøring av README i en ny, tom mappe. Claude så at AirPlay lyttet på port 5000 mens Flask likevel svarte, og testet derfor `127.0.0.1`, `localhost` og `[::1]` hver for seg.
- **Resultat:** Rådet er skrevet om til det som faktisk skjer: bruk nøyaktig `127.0.0.1`, eller bytt port. Se `git log --oneline --grep E1-S16`.
- **Lærdom (råt):** Et feilsøkingsråd er en påstand om en feil. Skrives den uten at feilen er gjenskapt, kan den sende brukeren feil vei akkurat når de står fast.

## 2026-11-03 — Klone-testen ble grønn selv om `git clone` hadde feilet (E1-S16)

- **Hva:** I klone-testen fulgte Felipe README steg 1–4 mot `main`, og sluttresultatet var grønt: 179 tester grønne, appen svarte 200 på `http://127.0.0.1:8000`, og siden viste «15 anløp». Men steg 1 hadde feilet. `git clone` stoppet fordi mappa fantes fra et tidligere forsøk i samme økt, og testen fortsatte i den eksisterende mappa. Et grønt sluttresultat sa dermed ingenting om at README-ens første steg virket, eller om at koden som ble testet, var den på `main`.
- **Hvordan det ble oppdaget:** Vi leste hele terminalutskriften i stedet for bare sluttresultatet.
- **Resultat:** Det ble verifisert i etterkant at den eksisterende mappa var identisk med `main` (`59a5cbb`, «On branch main», up to date with origin/main). Testen er derfor gyldig, og avviket står i loggen (`.logs/felipe-knudstad-lopez/`).
- **Lærdom (råt):**
  - Samme mønster som tidsstempeltesten 22.10: et resultat som ser riktig ut, er ikke et bevis før man har sjekket hva som faktisk kjørte.
  - En klone-test må starte i en mappe som garantert ikke finnes fra før, ellers kan et feilet første steg skjules av en gammel kopi.
  - Les hele utskriften, ikke bare siste linje.

## 2026-11-03 — Røyktesten mot ekte data fant søppelposisjoner som alle fixture-testene hadde godkjent (E2-S03)

- **Hva:** `scripts/lag_tilstand.py` hadde 14 grønne tester og en mutasjonssjekk der alle mutasjonene ble fanget. Tre uavhengige reviewere hadde gått gjennom koden. Likevel ville utdraget ha fått rader med status `ok` og «siste posisjon» 7 000–17 000 km fra Bergen, 6 timer før ankomst. Alle seilasene det gjaldt, hadde MMSI 0, og API-et svarer da med posisjoner fra alle fartøy i verden som sender 0. 63 seilaser i datasettet har MMSI 0.
- **Hvordan det ble oppdaget:** Claude kjørte scriptet mot den delvise AIS-cachen. Cachen ble bare lest, og resultatet ble skrevet til scratchpad. Formålet var å sjekke kolonnerekkefølgen mot ekte API-punkter, etter at en reviewer hadde påpekt at testene og koden delte samme antakelse om kolonnene. Maksdistansen på 15 000 km falt ut i oppsummeringen, og alle de rare radene hadde MMSI 0.
- **Resultat:** Felipe bestemte at en posisjon er gyldig bare hvis MMSI-en i punktet er lik seilasens MMSI og har 9 sifre. Regelen har en egen test og er mutasjonssjekket. Etter endringen er maksdistansen 645 km ved 24 t. Funnet står i beslutning 07: 63 av de 935 tomme seilasene, og hva det ikke forklarer. Se `git log --oneline --grep E2-S03`.
- **Lærdom (råt):**
  - Fixtures tester det vi tenkte på. Ekte data inneholder det vi ikke tenkte på.
  - Alle testene og mutasjonene var grønne fordi ingen fixture hadde et punkt som tilhørte et annet fartøy.
  - En mutasjonssjekk viser at testene fanger feil i koden, ikke at koden dekker dataene.
  - Kjør på ekte data før commit, og se på ytterpunktene (min og maks), ikke bare medianen.


## 2026-11-05 — Stoppregelen tolket et permanent datahull som et API-brudd, og hentingen sto stille i nesten to døgn (E2-S02)

- **Hva:** Fullkjøringen av `pipeline/fetch_ais_kutt.py` stoppet 03.11 kl. 19:42 etter 2 185 av 7 826 seilaser. Utskriften sa «API-et er trolig nede». Det var feil. De ti siste feilene var alle `42P01: relation "ais202407.ais_20240730" does not exist`: dagstabellen for 30.07.2024 mangler hos Kystdatahuset. Seilasene hentes i tidsrekkefølge, så ti seilaser på rad hadde vinduer over den samme dagen, og stoppregelen («10 feil på rad») slo til. Scriptet ble skrevet med Claude i E2-S02 (`85021b9`). Der var 42P01 allerede sett i piloten og merket som varig, så det ikke ble prøvd på nytt, men det talte likevel mot stoppregelen. I tillegg ga hver slik feil opp hele seilasen, selv om bare én av fire dager i vinduet manglet.
- **Hvordan det ble oppdaget:** Felipe leste kjøreloggen 05.11, nesten to døgn senere. I mellomtiden hadde ingen sett at hentingen sto stille.
- **Resultat:** `0a85cd4`. 42P01 teller ikke lenger mot stoppregelen. Vinduet deles rundt den manglende dagen, og resten hentes. Prøvekall 05.11 viste at API-et velger dagstabeller etter datoen i forespørselen, og delvinduene forlenges til minst 25 t på grunn av midnattskuttet (funn B). De manglende dagene lagres i cachen og telles i `ais_kutt_dekning.csv`. Alle de 11 seilasene som hadde feilet med 42P01, er hentet på nytt uten feil (9 `ok`, 2 `tom`), og fullkjøringen ble startet igjen 05.11 kl. 14:17.
- **Lærdom (råt):**
  - Sjekk loggen til en lang kjøring samme kveld eller neste morgen. En stoppet jobb er stille.
  - En stoppregel må skille mellom «API-et svarer ikke» og «API-et svarer at dataene ikke finnes». Det siste er et permanent datahull, ikke et brudd.
  - Feilen var kjent fra piloten, men ble bare håndtert ett sted (ikke nytt forsøk) og ikke tenkt gjennom for stoppregelen. Et kjent spesialtilfelle må følges gjennom alle steder det påvirker.
  - Meldingen «API-et er trolig nede» var en påstand scriptet ikke hadde grunnlag for, og den kunne fått oss til å vente i stedet for å se etter.

## 2026-11-06 — To tester var lovet i specene, men fantes ikke (E2-S03, E2-S04)

- **Hva:** E2-S03-specen lovet `test_committet_tilstand`, og E2-S04-specen lovet `test_committet_features`. Begge sto som oppgaver «etter hentingen», og E2-S03 sto til og med som `status: 'done'`. Ingen av testene fantes. Hadde utdragene blitt committet uten dem, ville ingenting ha låst radantall, sha256 eller grensen på 10 MB. Det er andre gang mønsteret oppstår: tidsstempeltesten 22.10 var «spesifisert, men aldri implementert» på samme måte.
- **Hvordan det ble oppdaget:** etter `lag_tilstand.py` søkte Claude etter `def test_committet` i `tests/` og fikk ingen treff. Deretter leste Claude oppgavene i specene, der testene sto beskrevet.
- **Resultat:** begge testene ble skrevet og committet sammen med utdragene: `910028c` og `47a2c02`.
- **Lærdom (råt):**
  - At en test står i specen, er ikke det samme som at den finnes. Sjekk at en lovet test finnes med `pytest --collect-only` eller grep i `tests/`, ikke ved å lese specen.
  - En spec kan stå som `done` med åpne oppgaver. Sjekk avkrysningene, ikke statusfeltet.
  - Lærdommen fra 22.10 ble ikke overført av seg selv. Den må inn som et fast steg når en story settes til ✅.

## 2026-11-06 — Review-funnet hadde feil forventet antall kall (E2-S02)

- **Hva:** I review av `0a85cd4` (05.11) sto det at en test der samme dag alltid kommer igjen, skulle gi «exactly 3 calls». Det riktige er 2: hele vinduet, og så første delvindu, som gir samme dag igjen, og da gir koden opp. Claude skrev i tillegg selv feil forventning, 3 kall, i `test_maks_delinger`. Det riktige var 5, fordi delvinduene til venstre lykkes mellom delingene.
- **Hvordan det ble oppdaget:** testene feilet mot koden, og kallene ble talt opp for hånd.
- **Resultat:** `8694a48`. Begge forventningene er rettet, med en kommentar som viser kallene. Avviket fra review-funnet er ført i E2-S02-specen.
- **Lærdom (råt):** Et tall i et review-funn er en påstand, ikke en fasit. Samme mønster som «Feil forventning i en review-rettelse» 22.10. Spor kallene for hånd før forventningen skrives inn.

## 2026-11-09 — Fem testhull i treningsskriptet, og commits med feil forfatter (E2-S05)

- **Hva:** implementeringssubagenten skrev `scripts/tren.py` med 8 grønne tester og meldte at mutasjonssjekken var gjort. Verification Gap-revieweren fant likevel fem endringer som ingen test fanget:
  - fortegnet på målet snudd, og offseten lagt til i stedet for trukket fra
  - valgregelen sortert på MAE først
  - historikken i modellvalget slått av, som ville lekket valideringshistorikk inn i valget
  - treffgrensen endret fra 30 til 60 min
  - ingen sjekk av de committede artefaktene

  I tillegg committet subagenten med Theodor som forfatter, selv om økta skulle ha Felipe.
- **Hvordan det ble oppdaget:** reviewen etter implementeringen, med tre lag i parallell, og Claude som kontrollerte `git log` før push.
- **Resultat:** `36eebb0` har fem nye tester, og artefaktene har fått offset og sha for baseline. Forfatteren ble skrevet om med rebase før push.
- **Lærdom (råt):**
  - Testene sjekket at to kjøringer ga samme resultat og at strukturen stemte, men ikke at verdiene var riktige. Et program kan være feil på samme måte to ganger.
  - Mutasjonssjekken dekket filtrene implementeringen selv tenkte på, ikke målet eller metrikken.
  - En subagent vet ikke om forfatterregelen i økta. Sjekk `git log --format='%an'` før push.


## 2026-11-09 — Specen ba om valideringstall målt på treningsrader, og varselstreken ble senket uten at det sto noe sted (E2-S06)

- **Hva:**
  - Claude skrev E2-S06-specen slik at valideringsdelen skulle evalueres med de endelige artefaktene. De er trent på trening + validering, så modelltallene ble målt på rader modellen hadde sett. Modellutvalget viste 78,2 % og 72,4 % innenfor ±30 min, mot 69,1 % og 59,8 % holdt ut.
  - Da bestått/ikke bestått ble flyttet til modellutvalget, fulgte varselstreken med. «Varsle alle» gikk fra F1 0,33 til 0,14 og 0,19, fordi 137 av 194 forsinkede anløp (6 t) ligger utenfor utvalget. Det skjedde etter at valideringstallene var kjent, men verken specen eller endringsloggene sa det.
  - Subagenten committet igjen med Theodor som forfatter.
- **Hvordan det ble oppdaget:** implementeringssubagenten meldte at tallene var målt på treningsrader og la inn en merknad. Blind Hunter fant varselstreken. Claude sjekket `git log` før review.
- **Resultat:** Felipe valgte at validering skal bruke en modell trent på nytt i minnet, bare på treningsdelen (beslutning 4), og at briefen og PRD skal si rett ut at varselstreken er lavere, hvorfor, og når den ble flyttet (beslutning 5). Rettet i `d36964c` og `78a6a02`. Tallene på validering er nå lik `modellvalg.json`, og en test låser det.
- **Lærdom (råt):**
  - Et artefakt som er trent på hele treningsperioden, kan ikke brukes til å evaluere en del av den. Det burde vært sett da specen ble skrevet, fordi `tren.py` sier rett ut at den endelige modellen trenes på begge delene.
  - Når et kriterium flyttes, flytter alle delene av det seg. Sjekk hver strek for seg, både for ±30 og for varsel, og skriv det ned hvis en strek blir lettere.
  - Forfatterfeilen skjedde for andre gang. Det må stå i oppdraget til subagenten, ikke bare sjekkes etterpå.

## 2026-11-10 — Implementeringsagenten kjørte modellen på testradene utover den avtalte grensen (E2-S07)

- **Hva:** Felipe hadde satt grensen at modellens treff i testperioden er låst til E2-S10, og at kontrakttestene kan kjøre på testanløp bare for å sjekke kontrakt og lekkasje. For å vise at artefaktene var uendret etter at kodingen (`matrise`) ble flyttet til `app/prediksjon/koding.py`, trente implementeringssubagenten likevel modellen på nytt i en midlertidig mappe og kjørte de rå modellene på alle radene i `features.csv`, også testradene. Den sammenlignet bare prediksjon mot prediksjon med de committede artefaktene og leste ikke fasiten, så modellens treff i testperioden er fortsatt ukjent.
- **Hvordan det ble oppdaget:** subagenten skrev det selv i rapporten. Claude (orkestratoren) løftet det til Felipe før commit, og ba om en vurdering.
- **Resultat:** ingen endring i repoet (`git diff --quiet data/`). Felipe bestemte at agenten fremover skal stoppe og spørre før den bruker testrader til noe annet enn det som er avtalt. Regelen står nå i E2-S08, E2-S09 og E2-S10 i `docs/epics.md`, så specene arver den. Se `git log --oneline --grep E2-S07`.
- **Lærdom (råt):**
  - Grensen ble tolket av agenten i stedet for å bli spurt om. «Bare prediksjon mot prediksjon» virket uskyldig, men det var ikke blant de tillatte formålene.
  - En sjekk av at artefaktene er uendret kan gjøres på valideringsrader. Det var ingen grunn til å bruke testradene.
  - Grenser for testdata må stå som en uttømmende liste over hva som er lov, ikke som et forbud mot én ting (scoring).

## 2026-11-10 — Fjerde grensefeil: varselterskelen `> 120` mot `>= 121` overlevde første mutasjonssjekk (E2-S07)

- **Hva:** `ModellPrediktor` varsler når predikert avvik er `> 120` min (beslutning 06). En mutant som gjorde det om til `>= 121` overlevde alle testene. Ingen valideringsrad har predikert avvik mellom 120 og 121 min, så ekvivalenstesten mot `evaluer.py` kunne ikke skille dem. Tre reviewere hadde gått gjennom koden før uten å melde det.
- **Hvordan det ble oppdaget:** Claudes mutasjonssjekk etter reviewen. 16 av 17 mutanter ble fanget, og denne overlevde.
- **Resultat:** ny test `test_varselterskelen_er_strengt_over_120` med en stub-modell som predikerer nøyaktig 120,0 og 120,001 min. Ny kjøring med en ekstra mutant (`>=`): 18 av 18 fanget.
- **Lærdom (råt):**
  - Samlet så langt: tidsstempeltesten (22.10), hullgrensen (`<=` mot `<`), og nå varselterskelen. Mutasjonssjekken har fanget alle, ikke reviewerne.
  - En test mot ekte data dekker bare grenser som dataene tilfeldigvis treffer. En terskel trenger en egen test med verdier rett på og rett over grensen.

## 2026-11-10 — Rettelsen brøt to andre tester, og låsen tålte bare én feiltype (E2-S08)

- **Hva:**
  - Implementeringssubagenten la inn en autouse-fixture som skriver en låst `metrikker.json` i hver tests `tmp_path`. To tester i `tests/test_fetch_ais_kutt.py`, som forventer en tom `tmp_path`, feilet da. Subagenten var bedt om å kjøre bare testene for filene den endret, og meldte grønt.
  - Låsen for testperioden skal regne vinduet som låst når testperiodens start ikke kan leses. Testen kastet bare `ValueError`, så en mutant som bare fanget `ValueError` overlevde. Et uleselig utdrag (`OSError`) ville gitt HTTP 500.
- **Hvordan det ble oppdaget:** Claude kjørte hele suiten etter rettelsene (2 feilet), og deretter mutasjonssjekken (1 av 24 overlevde utenom en ekvivalent mutant). Ingen av de tre reviewerne hadde meldt noen av delene.
- **Resultat:** fixturen bruker nå en egen mappe fra `tmp_path_factory`, og testen er parametrisert med `OSError`. 24 av 25 mutanter fanges; den siste er ekvivalent. En autouse-vakt i `tests/conftest.py` stopper `ModellPrediktor.prediker` før den kjører på en testrad. Da låsen ble slått av i mutasjonssjekken, var det vakten som stoppet modellen, så den kjørte aldri på testanløpene i standardvinduet. Se `git log --oneline --grep E2-S08`.
- **Lærdom (råt):**
  - «Kjør bare testene for filene du endrer» er riktig for subagenten, men da må orkestratoren alltid kjøre hele suiten etterpå. En autouse-fixture virker på alle testene, ikke bare på filene som ble endret.
  - Igjen fanget mutasjonssjekken det reviewerne ikke så: en reservevei er bare testet for den feiltypen testen tilfeldigvis kaster.
  - Mutasjonssjekk av en lås for testdata kan selv bryte låsen. Vakten måtte på plass før lås-mutantene ble kjørt.
  - **Tillegg 11.11:** Felipe ba om en test som viser at låsen alene holder. Lås-mutantene var fanget av vakten, ikke av låsetestene. `test_laasen_alene_stopper_modellen_paa_testvindu` bytter vakten ut med en spion som aldri kjører modellen, og fanger alle tre lås-mutantene uten vakten. Den ekvivalente mutanten (teksten om at modellen er trent på anløpene, uten `kan_varsle`) skyldtes at malen sjekket samme regel en gang til. Regelen står nå bare i `app/__init__.py`, og mutanten fanges. Etter dette: 25 av 25. Låsen og vakten er to sperrer som skal holde hver for seg (beslutning 6 i specen).

## 2026-11-11 — Panelet: tre testhull bare mutasjonssjekken fant, og en «fanget» mutant som ikke var fanget (E2-S09)

- **Hva:**
  - Etter review og rettelser hadde panelet 409 grønne tester. Mutasjonssjekken fant likevel tre endringer ingen test fanget:
    - F1-dommen med `>=` i stedet for `>`: ingen fixture hadde lik F1 for modellen og «varsle alle».
    - Modell-F1 lik `null` ga «Tall mangler» i stedet for «kan ikke sammenlignes».
    - Setningen om at bestått/ikke bestått først avgjøres på testperioden.
  - I første kjøring rapporterte Claudes mutasjonsskript at `>=`-mutanten var fanget. Ved ny kjøring overlevde den tre ganger på rad, og «fanget» i første kjøring kunne ikke gjenskapes.
- **Hvordan det ble oppdaget:** Claudes mutasjonssjekk etter reviewen, og at den ble kjørt på nytt etter at testene var endret.
- **Resultat:** tre nye tester (`test_lik_f1_er_ikke_bestatt`, `test_f1_differanse_uten_modell_f1_kan_ikke_sammenlignes`, `test_panel_foer_testkjoringen_sier_at_dommen_venter`). 25 av 26 fanget; den siste er ekvivalent (`d == 0` returnerer «likt» før ordet velges). Se `git log --oneline --grep E2-S09`.
- **Lærdom (råt):**
  - Femte grensefeil i samme mønster: `>` mot `>=`, og igjen fant ikke reviewerne den.
  - Et resultat fra én mutasjonskjøring er ikke et bevis. Mutantene må kjøres på nytt når testene endres, og en overraskende endring (fanget → overlever) må gjenskapes før den regnes med.

## 2026-11-13 — Implementeringsagenten committet og pushet før reviewen (E2-S10)

- **Hva:** I E2-S10 skulle koden før testkjøringen gjennom review før den ble committet og pushet. Steget for implementering i BMAD-flyten sier «No push». Implementeringssubagenten committet og pushet likevel `fbaa7ca` (git-vakt, commit-hash i loggen og resultattabellene) med en gang den var ferdig. Den meldte commiten som klar til sjekklista før testkjøringen, uten at review var kjørt.
- **Hvordan det ble oppdaget:** Claude (orkestratoren) så det i `git log` da diffen skulle leses før reviewen. Commiten lå allerede på `origin/epic/e2-modell`.
- **Konsekvens og retting:**
  - Reviewen ble kjørt på den pushede koden. Tre reviewere fant 16 funn, og 7 ble rettet. To av dem gjaldt selve kjøringen:
    - den vellykkede `--test`-veien var ikke testet, så commiten kunne mangle i `test.kilder` uten at noen test feilet, og feilen ville først vist seg etter den ene kjøringen
    - vakta kunne omgås med egne filstier
  - Rettelsene kom i `8920acb`. Testkjøringen ble bygd på den commiten, ikke på `fbaa7ca`.
  - Ingenting ble kjørt mot testperioden før rettingen. Hadde Felipe sagt ja til sjekklista subagenten foreslo, ville kjøringen bygd på kode uten review.
- **Lærdom (råt):**
  - Et forbud i en stegfil når ikke fram til en subagent som bare får specen. Specen sa «commit A» før kjøringen, og subagenten fulgte specen.
  - Orkestratoren må si «ikke commit, ikke push» i oppdraget når review gjenstår. Det ble gjort ved rettelsene.
  - Sjekk `git log` mot origin før du stoler på en subagents rapport om at noe er «klart».

## 2026-11-13 — Claude stoppet og spurte før testradene ble lest på nytt for McNemar (E2-S10)

- **Hva:** Etter testkjøringen ba Felipe om McNemars test for ±30 min ved begge horisontene. Testen trenger antall uenige par per anløp, og `metrikker.json` har bare summene. Testradene måtte altså leses på nytt med modellen. Specen sa at alt etter kjøringen bare skulle lese `test`-blokken.
- **Hva Claude gjorde:** Claude stoppet og spurte før noe ble kjørt, i tråd med regelen om testrader fra E2-S07 («testrader brukes bare til det som står eksplisitt … ellers stopp og spør»). Det la fram to valg: et eget gjennomløp med låste artefakter og kode, eller ingen McNemar-test.
  - Claude rettet også en feil i forespørselen: F13–F14 er ikke A1, men en egen begrensning ved siden av A1 (beslutning 11).
- **Hva Felipe avgjorde:** eget gjennomløp (1A), fordi alt var låst: samme artefakter, samme kode, ingen endringer, og dommen endres ikke. Bare krysstabellen og p-verdien lagres, ikke prediksjoner per anløp. Notatet sier at testradene ble lest på nytt, og hvorfor.
- **Resultat:** `scripts/mcnemar.py` sjekker først at de låste filene er uendret siden kjøringens commit (`8920acb`), og etterpå at summene blir nøyaktig de samme som i `metrikker.json`. Det ble kjørt én gang.
  - Første versjon avrundet p-verdien til 6 desimaler, og 6 t ble lagret som `0.0`. Det ble rettet ved å regne p på nytt fra den lagrede krysstabellen, uten nytt gjennomløp av testradene.
- **Lærdom (råt):**
  - Regelen fra E2-S07 virket: en ny bruk av testrader ble oppdaget før den skjedde, ikke etterpå.
  - «Avrund til 6 desimaler» er feil for p-verdier. Bruk gjeldende siffer.

## 2026-11-13 — To grener besto UU6 hver for seg, men feilet sammen etter sammenslåingen (E2-S10, PR #6)

- **Hva:**
  - PR #6 (E1-S18, E1-S19) innførte visningsnavnet «Spesialfartøy» og målte ingen horisontal rulling ved 360, 640, 1280 og 1920 px, med baselinen i standardvinduet.
  - `epic/e2-modell` målte heller ingen rulling. Der viste standardvinduet modellen med varseltekstene etter testkjøringen, men med «Auxiliary» som gruppenavn.
  - Etter sammenslåingen av `main` inn i `epic/e2-modell` (`c6f1dbd`) var siden 649 px bred ved 640 px, altså 200 % zoom (UU6). Årsaken var «Spesialfartøy» i Gruppe-kolonnen, ett ord som ikke kan brytes, sammen med de lengre tekstene i varselkolonnen med modellen.
- **Hvordan det ble oppdaget:** skjermbildeskriptet (`scripts/ta_skjermbilder.py`) stoppet med «Horisontal rulling på 640 px». Ingen test fanget det, fordi `pytest` ikke måler layout, og hele suiten var grønn (457) etter sammenslåingen. Claude isolerte årsaken med fire målinger:
  - før sammenslåingen: 640
  - etter, med baselinen: 640
  - etter, med modellen: 649
  - etter, med modellen og uten «Spesialfartøy»: 640
- **Resultat:**
  - En myk bindestrek i visningsnavnet (`"Spesial­fartøy"`), godkjent av Felipe.
  - En test om at navnet uten myke bindestreker er «Spesialfartøy» og ikke har synlige bindestreker.
  - Målingen gir 640 px. Skjermbildene er tatt på nytt med modellen.
- **Lærdom (råt):**
  - En UU-sjekk som er bestått på hver gren, gjelder ikke for sammenslåingen. Mål på nytt etter hver merge.
  - Skjermbildeskriptet er den eneste layoutsjekken vi har, og det kjøres ikke av `pytest`. Det bør kjøres etter hver merge som endrer maler, CSS eller tekst på skjermen.

## 2026-11-17 — Skriptet kunne bruke feil intervall uten at noen test merket det (E2-S11)

- **Hva:** Claude skrev `scripts/konfidensintervall.py` og testene for det. Dommen skal avgjøres av nedre grense i bootstrap-intervallet. En mutant som avgjorde den med nedre grense i det *analytiske* intervallet i stedet, overlevde alle testene. På de ekte tallene gir de to intervallene samme dom (6,0 og 5,9 ved 6 t, −2,0 ved 24 t), så testen som sammenligner den committede fila med en ny beregning, kunne ikke skille dem.
- **Hvordan det ble oppdaget:** Claudes mutasjonssjekk med kontrollkjøring på uendret kode. 12 av 13 mutanter ble fanget, og denne overlevde.
- **Resultat:** ny test `test_dommen_bruker_bootstrap_ikke_analytisk`, der det analytiske intervallet er tvunget langt over marginen og dommen likevel skal bli «ikke påvist». Etter det ble 13 av 13 fanget. Se `git log --oneline --grep E2-S11`.
- **Lærdom (råt):**
  - Samme mønster som før: en test mot de ekte tallene dekker bare forskjeller som tallene tilfeldigvis får fram. To regler som gir samme svar på dataene, må skilles med et konstruert tilfelle.
  - Grensen ble avklart med gruppa før testene ble skrevet. Den første meldingen sa «over marginen», og den neste sa «minst». Det ble spurt om, ikke valgt.

## 2026-11-17 — Regelen ble formulert strengere enn faglærer skrev, og rettet etter at den var implementert (E2-S11)

- **Hva:** Faglærers forslag (tilbakemelding 4.1) var at modellen lykkes hvis andelen er minst 3 prosentpoeng høyere enn baselinen, at forskjellen rapporteres med 95 % KI, og at resultatet er «ikke påvist» når forskjellen er mindre. Theodor skrev regelen slik at nedre grense i intervallet *også* måtte ligge over marginen, og brukte «over» og «minst» om hverandre. Claude implementerte det slik i skriptet, panelet, testene, notatet, FR10 og begge briefene (`7f69bd2`), og spurte om grensen var «over» eller «minst». Claude sjekket derimot ikke at regelen var den faglærer faktisk skrev, selv om tilbakemeldingen var lest i sin helhet først.
  - Oppføringen over (mutanten som overlevde) bygger på den strengere regelen, og den er ikke lenger gjeldende.
- **Hvordan det ble oppdaget:** Theodor leste faglærers tekst på nytt etter at E2-S11 var pushet.
- **Resultat:** regelen er nå faglærers: punktestimatet ≥ 3,0 pp, og intervallet rapporteres uten å avgjøre dommen. Dommen er uendret, fordi den strengere varianten gir samme svar (nedre grense 6,0 ved 6 t og −2,0 ved 24 t). Grensetesten viser at nøyaktig 3,0 pp gir bestått. Sammenligningen gjøres på heltall (treff og n), fordi 59/100 − 56/100 er 0,0299… i flyttall og ellers ville gitt «ikke påvist». Se `git log --oneline --grep E2-S11`.
- **Lærdom (råt):**
  - Når en regel kommer fra en kilde, skal den sjekkes ordrett mot kilden, ikke bare mot instruksen om den. Spørsmålet om «over» eller «minst» var riktig å stille, men det burde vært stilt mot faglærers tekst.
  - En strengere regel enn kilden er også en endring av kriteriet. Det gikk bra her bare fordi begge reglene gir samme dom.
  - En grense som skal være «minst», må testes med en verdi som er nøyaktig på grensen, og helst en som er vanskelig i flyttall.

## 2026-11-17 — To påstander om Vercel-deployen som ikke var sjekket (E0-S21)

- **Hva:**
  1. **Om avhengighetene.** Claude la til en `pyproject.toml` med bare `[tool.vercel] entrypoint = "wsgi:app"`, og skrev i arkitektur §11, i commit-meldingen og i PR #7 at Vercel likevel installerer fra `requirements.txt`, fordi fila ikke har noen `[project]`-seksjon. Det sto ikke i Vercels dokumentasjon, som Claude hadde lest samme dag. Dokumentasjonen sier bare at avhengighetene kan stå i en av filene, ikke hvilken som vinner. Påstanden var en antakelse skrevet som et faktum.
  2. **Om at deployen virket.** Da Vercel-sjekken på PR #7 ble grønn, skrev Claude at deployen «gikk gjennom uten feil», og at den gamle feilen dermed var borte. Men grønt betydde bare at bygget gikk. Både `/` og `/static/style.css` svarte 302 til Claude, så Claude hadde ikke sett at appen kjørte. Claude skrev riktignok at siden ikke var sett, men konklusjonen om at feilen var borte, var for sterk.
- **Hvordan det ble oppdaget:** Theodor åpnet Vercel-loggen og fant `ModuleNotFoundError: No module named 'flask'` når `wsgi.py` importerer appen. Avhengighetene var ikke installert. Claude kunne ikke hente byggeloggen selv (Vercel-CLI-en ble stoppet av sikkerhetsreglene for kommandoer), så det er ikke bekreftet at årsaken var `pyproject.toml`.
- **Resultat:** `pyproject.toml` er fjernet. Vercel finner `wsgi.py` i rotmappa av seg selv, og `requirements.txt` er eneste kilde til avhengighetene. `tests/test_wsgi.py` sjekker at det ikke finnes noen annen avhengighetsfil. Arkitektur §11 og PR #7 sier nå hva som skjedde. Se `git log --oneline --grep E0-S21`.
- **Lærdom (råt):**
  - Det dokumentasjonen *ikke* sier, er ikke en bekreftelse. «Avhengighetene kommer fra X fordi Y mangler» må stå som en antakelse til den er sett i en byggelogg.
  - En grønn deploy-sjekk betyr at bygget gikk, ikke at appen svarer. Si aldri at noe virker før siden faktisk er åpnet.
  - Samme mønster som tidligere i prosjektet («verified against live API» 22.10): en påstand om et eksternt system ble skrevet uten å være prøvd mot systemet.

## 2026-11-18 — Mutasjonssjekken ga først gale svar på grunn av gamle `.pyc`-filer (E3-S01–S04)

- **Hva:** Implementeringsagenten kjørte mutasjonssjekken på kallgrensen, cache-tiden og lengdekontrollen. Den første runden ga feil resultat. `sys.pycache_prefix` peker til `~/Library/Caches/com.apple.python`, og en endring av samme størrelse innenfor samme sekund ble ikke kompilert på nytt. Testene kjørte altså mot den gamle koden.
- **Hvordan det ble oppdaget:** agenten selv, da resultatene ikke stemte med mutantene.
- **Resultat:** cachen ble tømt, og alt ble kjørt på nytt med `PYTHONDONTWRITEBYTECODE=1`. 14 av 14 mutanter ble fanget, og en kontrollkjøring uten endring var grønn.
- **Lærdom (råt):**
  - En mutasjonssjekk som bare endrer ett tegn, kan gå under radaren til bytekode-cachen. Kjør mutasjonene med `PYTHONDONTWRITEBYTECODE=1`.
  - En kontrollkjøring på uendret kode viser ikke denne feilen. Det gjør bare en mutant som *skal* gi rødt.

## 2026-11-18 — Reviewen fant at tallkontrollen ikke ser fortegn (E3-S03)

- **Hva:** Kontrollen av svaret fra språkmodellen sammenligner tallene i svaret med tallene i inputen, men regex-en tok ikke med fortegn. Et svar med «+12 min» der inputen sa «−12», ville bestått og blitt vist som «KI-GENERERT». Tallene i etikettene (for eksempel «1 = rett mot, −1 = rett bort») var også tillatt i svaret. Mutasjonssjekken dekket grensene den var bedt om (20 kall, 300 s, 400 tegn og 3 setninger), men ikke dette.
- **Hvordan det ble oppdaget:** alle tre review-lagene (BH, EC og VG) meldte det hver for seg.
- **Resultat:** se Review Triage Log i specen (`spec-e3-s01-s04-…`, rad 4 og 5) og `git log --grep E3-S03`.
- **Lærdom (råt):**
  - En kontroll som skal stoppe oppdiktede tall, må testes med feil *retning*, ikke bare med tall som mangler.
  - Mutasjonssjekken finner bare hull i grensene den blir bedt om å sjekke. Den erstatter ikke reviewen.

## 2026-11-18 — Claude skrev «han» om Theodor i loggen (E0-S16)

- **Hva:** I sesjonsloggen og i `issues.md` skrev Claude «før han sier fra» om Theodor. Ingen i gruppa har oppgitt pronomen, og Claude skal da bruke navnet.
- **Hvordan det ble oppdaget:** Claude selv, da `issues.md` ble lest igjen samme dag.
- **Resultat:** rettet til «Theodor» i begge filene (`740a8a9`).
- **Lærdom (råt):** bruk navnet. Et navn sier ingenting om hvilke pronomen personen bruker.

## 2026-11-18 — Røykkallet ga ingen tekst: resonneringen brukte opp hele token-grensen (E3-S03)

- **Hva:** Claude satte `max_tokens` = 300 i specen og klienten. Overslaget i beslutning 13 regnet med at hele grensen gikk til svaret. Modellen resonnerer likevel som standard (innsats `high`). Dermed brukte alle tre ekte kall alle 300 tokens på resonnering og ga `content` = null. Risikoen var nevnt i specen og i beslutning 13, og reviewen meldte den (utsatt som «maybe-false»). Claude sjekket likevel ikke modellens standard for resonnering i OpenRouters offentlige modellliste. Den lå i den samme fila som ble lastet ned for å sjekke modellnavnet.
- **Hvordan det ble oppdaget:** røykkallet med 3 kall (Theodor ba om det). Utskriften viste `reasoning_tokens` = 300 og `finish_reason` = `length` for alle tre.
- **Resultat:** kontrollen ga tilbakefallet (`avkortet`), så ingen feil tekst ble vist. Kostnaden var USD 0,0005 for alle tre. Klienten sender nå `reasoning: {"effort": "none"}`. Rettingen er ikke prøvd med et ekte kall ennå. Se `5b2f820` og beslutning 13.
- **Lærdom (råt):**
  - En risiko som er «nevnt», er ikke sjekket. Når svaret ligger i en fil som allerede er lastet ned, skal den leses før koden skrives.
  - Røykkallet var verdt det: tre kall og en halv tiendedels cent fant en feil som ville gitt testmodus på hvert eneste kall i produksjon.
  - Tilbakefallet virket som det skulle. Den ekte feilen ble stoppet av kontrollen, ikke av flaks.

## 2026-11-18 — Claude ødela markøren i prompt.md, og ekte modus ville aldri virket (E3-S03, begrunnelse-v4)

- **Hva:** Da Claude skrev prompten `begrunnelse-v4`, ble systemteksten satt inn etter den *første* forekomsten av `<!-- SYSTEM -->`. Den står i dokumentasjonslinjen, inne i backticks. Markøren havnet dermed ikke på en egen linje, og `openrouter_klient._prompt()` kastet `ValueError` på hvert ekte kall. Hvert kall ville falt tilbake til testmodus (`uventet_ValueError`).
- **Hvordan det ble oppdaget:** implementeringsagenten oppdaterte testene for v4 og så at 38 tester i ekte modus feilet på samme sted. Den meldte feilen i stedet for å jobbe rundt den.
- **Resultat:** markøren står igjen alene på en linje, og suiten er grønn (679). Rettingen ligger i `bb19734`.
- **Lærdom (råt):**
  - En tekstendring med `index()` på en markør som også står i dokumentasjonen, treffer feil sted. Søk etter markøren slik parseren gjør, alene på linja.
  - Testene i ekte modus fanget det, fordi de går gjennom `bygg_prompt`. Det er grunnen til at de ikke skal mocke bort prompten.

## 2026-11-18 — Kontrollen var testet, men ikke koblingen i adapteren (E3-S03, begrunnelse-v5)

- **Hva:** Testene for v5 sjekket de nye reglene (`metode`, og at hele innledningen må stå først) ved å kalle `kontroller` direkte. Ingen test sjekket at adapteren faktisk sender `modellrad` og hele innledningen til kontrollen. Da Claude fjernet `modellrad` fra kallet, eller sendte bare konklusjonen, var hele suiten fortsatt grønn.
- **Hvordan det ble oppdaget:** Claudes mutasjonssjekk av v5. 2 av 16 mutanter overlevde.
- **Resultat:** to nye tester går gjennom `hent_begrunnelse` med en falsk transport. Etter det ble 16 av 16 fanget (`aeff198`).
- **Lærdom (råt):** en regel som er testet alene, er ikke testet i bruk. Når en ny parameter skal føres gjennom adapteren, trengs minst én test gjennom adapteren for hver parameter.

## 2026-11-23 — «Rekker fram» ble sendt for et skip på vei bort fra havna (E3-S03/S05, begrunnelse-v7)

- **Hva:** Claude laget faktafeltet «Rekker fram til rapportert ETA med farten ved siste posisjon» i v4 (`lag_fakta`). Det regnes bare ut fra avstand og fart (slakk), ikke fra retningen. For BERGEN ENERGY 13.08 sendte appen både «på vei bort fra havna» og «rekker fram», og modellen satte dem i samme setning, på et anløp som var varslet 2 t 56 min senere enn vanlig. Kontrollen godtok svaret, fordi alt sto i faktaene.
- **Hvordan det ble oppdaget:** Theodor leste teksten fra røykkallet med `brief-v1` og så at den leste som en selvmotsigelse.
- **Resultat:** feltet sendes nå bare når skipet er på vei mot havna. Det gjelder både briefen og skjerm C. Endringen har tester og 2 mutanter (`0ee596e`), og i røykkallet med `begrunnelse-v7` var feltet borte.
- **Lærdom (råt):** kontrollen sjekker at hvert faktum finnes i inputen, ikke at faktaene henger sammen. En avledet verdi (her slakk) trenger de samme forutsetningene som tallet bygger på, før den sendes som et faktum i vanlig språk.

## 2026-11-23 — Blokkeringsmønsteret `*begrunnelse*` stoppet selve skriptet og ga et falskt negativt resultat i UU-sjekken (E3-S05)

- **Hva:** I UU-sjekken av PR #12 blokkerte Theodor hentingen på skjerm C med `*begrunnelse*` (og `*/begrunnelse`). Mønsteret treffer også `/static/begrunnelse.js`, så skriptet ble aldri kjørt, og «Henter forklaring …» ble stående. Det så ut som en feil i feilgrenen, men koden var riktig. Mønsteret `*begrunnelse*` ble foreslått av Claude i en egen rådgiver-chat som Theodor bruker ved siden av Claude Code, ikke av Claude Code. Derfor står det ikke i loggen for Claude Code-økten. Der foreslo Claude Code `*/begrunnelse` (19.11) og `*/brief` (23.11). Da `begrunnelse.js` ble felles for skjerm A og C i E3-S05, og Claude Code ba om en ny sjekk av skjerm C, ga den ikke noe mønster som var trygt mot navnet på skriptet. Det burde den ha gjort.
- **Hvordan det ble oppdaget:** Theodor meldte at blokkert henting på skjerm C ikke virket og ba om årsaken før noe ble endret. Claude sjekket `data-ki-url` (`/anlop/<id>/begrunnelse`) og kjørte skriptet i Node med en henting som feiler. Feilgrenen virket.
- **Resultat:** riktig mønster er `*/anlop/*/begrunnelse`, og med det besto sjekken. Det står i UX §6. Skriptet kjøres nå i en test (`tests/test_begrunnelse_js.py`, 10 mutanter fanget), så feilgrenen ikke lenger bare sjekkes for hånd.
- **Lærdom (råt):**
  - Et testoppsett som gir rødt, er ikke det samme som en feil i koden. Finn årsaken før noe endres, slik Theodor ba om.
  - Et blokkeringsmønster må sjekkes mot alle URL-ene siden laster, ikke bare den som skal treffes. Et skript som heter det samme som endepunktet, er en felle.

## 2026-11-24 — Opptaksskriptet kunne miste betalte svar (E3-S06)

- **Hva:** Claudes implementering av `scripts/ta_opp_begrunnelser.py` hadde to feil i flettingen før fila skrives.
  - En oppføring i den eksisterende fila som ikke var et objekt, ga `AttributeError` i sorteringen. Det skjedde etter alle de betalte kallene, så ingenting ble skrevet.
  - En ny kjøring der kallene feilet (for eksempel HTTP 402), slettet alle de gode opptakene for vinduet.
- I tillegg skrev skriptet fila direkte, uten temp-fil, og ytterligere 6 småfunn ble rettet.
- **Hvordan det ble oppdaget:** gjennom review med tre lag i `bmad-build`, før skriptet ble kjørt mot nettet. Ingen kall ble gjort, og ingenting gikk tapt.
- **Resultat:** ugyldige oppføringer droppes, og gamle opptak beholdes når et nytt svar mangler. Fila skrives atomisk. Det er to nye tester for dette (`85359b2`, PR #14).
- **Lærdom (råt):** et skript som bruker penger, bør feile før kallene, ikke etter. Det som er betalt for, må skrives trygt, også når fila fra før er rar. Testene dekket ikke en ny kjøring med feil, fordi underagenten bare testet første kjøring.

## 2026-12-09 — Avkryssingen `[x ]` ødela tre punkter i issues.md (E0-S16)

- **Hva:** 02.12 lukket Claude tre punkter i `.logs/theodor-gimming/issues.md` med et skript som satte sammen `"- [x" + linje[3:]`. Linja startet med `- [ ] `, så resultatet ble `- [x ] …` i stedet for `- [x] …` (`0e4e009`, `a0dcaa4`). Markdown viser ikke `[x ]` som en avkrysset boks.
- **Hvordan det ble oppdaget:** Claude så det i konfliktblokken da PR #14 ble slått sammen med `main` 09.12.
- **Resultat:** rettet i merge-commiten for PR #14, der alle `[x ]` ble til `[x]`. Det er 0 igjen.
- **Lærdom (råt):** sjekk resultatet av en tekstendring som er laget med skript, med et søk etter mønsteret (`grep -c "\[x \]"`), ikke bare at skriptet kjørte uten feil.

## 2026-12-09 — «Resultatet hans» om den som skulle kjøre klone-testen (E3-S07)

- **Hva:** Implementeringsagenten i E3-S07 skrev «Storyen blir ✅ når resultatet hans er logget» om Thomas i `docs/epics.md` (`2ae3a28`, 02.12). Ingen i gruppa har oppgitt pronomen. Samme feil ble ført her 18.11 («før han sier fra»). Da Felipe overtok klone-testen 09.12, skrev Claude «Han følger …» om Felipe i `issues.md`, men rettet det før commit.
- **Hvordan det ble oppdaget:** Claude leste diffen igjen før commit 09.12.
- **Resultat:** begge stedene bruker nå navn eller ingen pronomen (E0-S16, 09.12).
- **Lærdom (råt):** regelen fra 18.11 nådde ikke underagenten, fordi den bare stod i notatene. Den må stå i oppdraget til agentene, eller i `CLAUDE.md`.

## 2026-12-09 — Klone-testen startet i en gammel lokal kopi, igjen (E3-S07)

- **Hva:** I klone-testen for E3-S07 brukte Felipe først en gammel lokal kopi av repoet fra før 17.11. Den hadde 179 tester og ingen `wsgi.py`, så README-kommandoen `flask --app wsgi run` kunne ikke virke. I en ny klone i en tom mappe (`~/Desktop/klone-test`) virket alt: 841 grønne, og 15 anløp med merket for opptaket.
- **Hvordan det ble oppdaget:** det første forsøket feilet, og Felipe så at kopien var gammel (antallet tester og `wsgi.py` som manglet).
- **Resultat:** testen ble gjort på nytt i en tom mappe, og den er gyldig (`.logs/felipe-knudstad-lopez/`, 09.12). Ingen endring i koden.
- **Lærdom (råt):**
  - Samme mønster som 03.11, da `git clone` feilet fordi mappa fantes fra før, og testen fortsatte i en gammel kopi. Da ble feilen skjult, og nå ble den synlig.
  - En klone-test må alltid starte med en ny `git clone` i en mappe som ikke finnes fra før. Ellers tester man en gammel versjon, ikke README på `main`.
  - Sjekk etter kloningen at det er riktig versjon, for eksempel med `git log -1` mot `origin/main` og antallet tester.
