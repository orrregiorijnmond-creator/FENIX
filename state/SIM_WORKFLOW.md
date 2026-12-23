# B·ORCA — SIM_WORKFLOW: upgrade SIM 24U (beslissing 2026-12-16)
Plan goedgekeurd door gebruiker: **A nu → B daarna → C als lab**. Disk is bron van waarheid; chat-geheugen is vervangbaar.

## 0. HANDOFF-PROTOCOL (ELKE NIEUWE CHAT ZO OPENEN) — STANDAARD: nieuwe chat na elke output/batch
**Uitdijende kennis:** elke chat schrijft vóór handoff alles wat het leerde (formules, bevindingen, beslissingen, poortuitslagen) terug in PROJECT.md / dit bestand / `_qa_findings.md`; de volgende chat erft zo steeds meer.
**Token-efficiëntie (gebruiker, 2026-12-16):** gebruik per chat het volledige venster (~85k) productief — werk smart: greep-gerichte reads (nooit hele bestanden), zware rekenwork naar achtergrond-jobs (python/terminal background, GitHub Actions voor modellen), context vrijhouden voor beslissingen; schrijf tussentijds state naar disk; handoff pas wanneer het venster echt vol zit.
1. Lees in deze orde: `PROJECT.md` → dit bestand → de sectie van de actieve batch.
2. Plak deze zelf-prompt bovenaan je werk: "Doorloopt B·ORCA SIM_WORKFLOW batch S<n>. Gouden regels gelden. Testpoort vóór 'klaar'. Na afloop: PROJECT.md + _qa_findings.md + dit bestand bijwerken met datum + poortuitslag."
3. Contextruimte onder ~25%: **vraag de gebruiker om toestemming**, open daarna een nieuwe chat met §0-stappen 1–2 + de batch-prompt van de actieve sectie. Nooit halve batches achterlaten zonder state-update op disk.
4. Live-checks: worker `icy-queen-a1d7.borca.workers.dev`; HTTP-checks MET browser-UA (urllib-UA = 403). Deploy-recept: PROJECT.md §2.

## GOUDEN REGELS (erfhistorie ORCA_ALLESPLAN + uitbreiding)
- Eén thema per batch · test NA elke batch (poort groen vóór 'klaar') · counteragent-pass → `_qa_findings.md` · PROJECT.md bijwerken · DSR/valid-poort niet versoepelen · UI belooft geen alpha, alleen context · MODEL/PROXY-bronnen altijd gelabeld · zware modellen NOOIT in worker (batch-only GitHub Action → KV/R2).

## S1 — ANALOG-STORM ENGINE (OPTIE A-kern) — ACTIEF, NIET GEBOUWD
**Doel:** vervang binnenste van `runSim()` (template.html ~regels 4635–4665; `toggleSim` ~4721; waaier-tekening ~2757; insight-citaat ~6037) door analog-voorwaardelijke filtered block bootstrap.
**Input/data:** `bars()`, `series()`, inline DATA (OHLCV kb's) in template.html; ECHO/kNN-matcher (grep `echo`/`vergelijk` in template.html) hergebruiken voor anker-selectie; evidence-cijfers uit `VERBETERINGSLAAG_10.md` (cluster-α-tabel: cci_brk +40.7bp t=2.86; 12-signalen-cluster) — in-page gewichten via AGENTS/DEFS.
**Formules (besloten):**
- Residualen: `rₜ=ln(Pₜ/Pₜ₋₁)` over laatste ~500 bars huidige TF; `σₜ`=EWMA(λ=0.94); `εₜ=rₜ/σₜ`.
- Ankers: k=25 meest vergelijkbare vensters op z-score-afstand van [20-bar-rendement, RSI-niveau, ATR%, vol-percentiel] (ECHO-afstand hergebruikt).
- Pad: trek 1 van k ankers (gewogen op afstand), kopieer diens 96-staps-ε-blok (circulair verschoven → autocorrelatie intact), schaal met GARCH(1,1)-pad `σ²ᵢ₊₁=ω+αr²+βσ²` (params uit B27 als ze er zijn, anders EWMA-forecast met verval naar langetermijnvariantie) → vetstaart + vol-clustering + jumps non-parametrisch.
- Drift: uit evidence-laag (shrunk cluster-α × regime-indicator, cap ±10%/24u); evidence verouderd >30d → eerlijke 0-drift + badge.
- Seed per uur blijft (reproduceerbaarheid) en gaat in `simStore` voor kalibratie.
**UI:** popup-regels eerste-passage toevoegen: P(raakt niveau-A/B) (invalidatie + volgende zone), verwachte tijd-tot-raik, P(max drawdown in pad); bestaande regels blijven. ZIN/ECHO mogen "x% van paden raakt {level}" citem.
**Testpoort:** (1) walk-forward coverage: laatste ~60 ankerdagen, gerealiseerde 24u valt 68%/90% van de tijd ±5pp binnen band; (2) PIT-histogram vlak; (3) qa_harness 0 pageerrors + desktop/mobiel-screenshots; (4) counteragent-pass → findings-log.

## S2 — KALIBRATIE-LOG + ACI (cliënt-v1)
Ledger in localStorage per run {ts, seed, engine, q10/50/90, touch-probs, realized_24u (bij), covered-vlaggen}; ACI-update `αₜ₊₁=αₜ+γ(fout−target)` per band; DIEPTE toont "68%-band zat n/m keer goed (x%)". Poort: ledger overleeft reload; cijfers eerlijk (geen gesmokkelde data); bandbreedtes reageren op reeks fouten.

## S3 — BACKEND-GEHEUGEN (B31-haak)
Worker: `POST/GET /simcal` naar KV (free tier ruim: <<1k writes/dag), rij `{ts, engine, kwantielen, regime, realized_24u}` + `/metrics`-JSON (hit-rate, coverage per engine/regime). Poort: write/read-cycle op deployed worker + schema-getest; localStorage blijft fallback.

## S4 — ENSEMBLE + ONLINE GEWICHTE (OPTIE B)
Engines: E1 parametrisch (baseline), E2 filtered block bootstrap (S1), E3 4-statens MS-GARCH (B26), E4 zero-shot-kwantielen (B30, batch-only). Gewichten: exponentiële gradiënt/Hedge op CRPS per regime-cel, floor 0.1; popup toont engine-vertrouwen (n + CRPS + datum). Poort: ensemble wint van ELKE engine OOS (Diebold-Mariano); anders UI zegt dat eerlijk.

## S5 — GENERATIEF SCENARIO-LAB (OPTIE C, batch-only)
TSDiff/GBM-geleide diffusie of kwantiel-NN op regime+tsfresh-features (B29) in GitHub Action → padenbibliotheek per regime-cel → KV/R2; worker только ophaalt+interpoleert; MODEL-badge + MAPIE-conformale correctie erbovenop. Poort: structureel beter op OOS-CRPS dan S4-ensemble, anders blijft lab.

## BATCH-DISCIPLINE
Na elke batch: PROJECT.md §3 + `_qa_findings.md` + dit bestand bijwerken (batch = DONE + datum + poortuitslag). Poort rood → fixen of rollback; nooit rood shippen. Volgende batch pas na toestemming gebruiker als contextruimte onder ~25%.

## Handoff-prompt nieuwe chat (S1-fixronde)
"Doorloop B·ORCA SIM_WORKFLOW batch S1, fixronde: lees _qa_findings.md sectie '2026-12-16 · S1 tussentands' en los daar de 6 bugs (1-6). Testpoort: qa_sim1.py (PLAYWRIGHT_BROWSERS_PATH=<project>\ms-playwright) met mono=true, cov68≈0.68±0.05, cov90≈0.90±0.05, 0 pageerrors, >=40 ankers. Daarna worker-deploy met md5-roundtrip + bestanden bijwerken. Gouden regels gelden."


## STATUS-LIJN · 2026-12-17
S3-deel (simcal-KV-sync) al in v0.62 gebouwd (POST/GET /api/simcal + /api/metrics + simcalPush/Pull). Parallel daarop draaide de audit-batch **v0.63** (feed cyclisch histTick/tailMerge, k_m5 bij boot, t24 vw/qv/tc → brain o.tc/o.qv24/o.vw24, VWAP-anker afgebouwd want 24u-rollend) — live, QA groen, details in PROJECT.md §v0.63 en _qa_findings.md. Volgende SIM-stap: S4-ensemble-kalibratie zodra de KV-ledger events verzameld heeft.


## 2026-12-17 · UI-batch v0.67 LIVE
- Brief/verdict-first (B) + terminal-laag (A) gedeployed met verify + rollback-pad (`python _deploy_v067.py --rollback`). SIM-logica zelf ongewijzigd; alleen presentatielaag + sim auto-start bij laden.
