# Release v1.272.3

**Datum:** 2026-12-02  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.627** — Success ledger: credit the battery-stored lead of gap-interrupted episodes (`core_restart`)
- **STG-2.628** — Control success: an HA restart must not interrupt the open episode (defer live bucket until counters load) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.272.2

**Datum:** 2026-11-30  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.626** — alphaess_evaluation: load HA Stores before the update_before_add update and recompute plan-curve consumers on availability (`core_restart`)
- **STG-9.17** — api_health: stale-check timer writes state from an executor thread (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.272.1

**Datum:** 2026-11-30  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-7.89** — Triage red live verification v1.272.0 (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.272.0

**Datum:** 2026-11-30  
**Items:** 5  
**Gesamt-Deployment:** db_migration

## Neue Features

- **STG-2.625** — Publish shadow self-use SOC as recorder-safe series with backfill and forecast projection (`core_restart, db_migration`)
- **STG-4.205** — Statistik chart: real vs shadow SOC with episode markers and forecast extension (`yaml_reload`)
- **STG-7.85** — Release pipeline: refuse a release without a green full-suite result for HEAD (`none`)

## Bugfixes

- **STG-5.35** — Register ha-dashboard-dwd/tests in pytest testpaths and the CI public test list (`none`)
- **STG-5.36** — test_run_tests_bg worker tests must not inherit an ambient RUN_TESTS_BG_SHA (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`
1. `db_migration`


---

# Release v1.271.0

**Datum:** 2026-11-29  
**Items:** 11  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-7.82** — Detached release lane: enqueue a release and return immediately (`none`)
- **STG-7.83** — Record live-verify evidence into released items asynchronously (`none`)
- **STG-7.84** — Release train: batch queued items into fewer releases (`none`)

## Bugfixes

- **STG-2.604** — Force-load and release state helpers: survive HA restart (drop initial) (`core_restart`)

## Ops

- **STG-7.78** — Persist per-attempt live-verify details for every run (`none`)
- **STG-7.79** — Poll live verification at short intervals with readiness-based start (`none`)
- **STG-7.80** — End the release coordinator window at deploy end and serialize via a verify lock (`none`)
- **STG-7.81** — Add per-phase timestamps to deploy logs (`none`)

## Test

- **STG-5.32** — Parallel full test runs with pytest-xdist and slow-test fixes (`none`)
- **STG-5.33** — run_tests.sh --affected: run only tests for changed scope (`none`)
- **STG-5.34** — Background full test run with per-commit result checked before merge (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.270.1

**Datum:** 2026-11-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.622** — Outage table explanation names the counted instants precisely (incl. dark days) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.270.0

**Datum:** 2026-11-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.620** — Backfill the 30-night outage coverage table from the recorder (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.269.1

**Datum:** 2026-11-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.621** — Control success replay seeds every recorder series with its state at the window start (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.269.0

**Datum:** 2026-11-29  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.617** — Rolling 30-night outage duration coverage table, control vs self-use (`core_restart`)
- **STG-2.619** — Rolling 30-day cost window on the control success sensor (`core_restart`)
- **STG-4.204** — Home dashboard Statistik view with rolling 30-day cost and outage-coverage tables (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.268.0

**Datum:** 2026-11-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.618** — Success ledger attributes sub-tolerance flows by cause (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.267.1

**Datum:** 2026-11-29  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-4.203** — Remove the old hold balance from the Home dashboard after the parallel run (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.267.0

**Datum:** 2026-11-28  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.614** — Render German success-balance markdown attribute (`core_restart`)
- **STG-4.202** — Home dashboard card Erfolgsbilanz next to the existing balance (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.266.0

**Datum:** 2026-11-28  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.612** — Live outage-range KPIs per night (control vs self-use) (`core_restart`)
- **STG-2.613** — Grid-relief and battery-care benefits with per-hold cost/benefit ratios (`core_restart`)

## Bugfixes

- **STG-2.616** — Control success evaluation recovers when the fresh-install baseline races integration startup (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.265.0

**Datum:** 2026-11-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.611** — Price helpers and EUR valuation of control episodes (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.264.1

**Datum:** 2026-11-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.615** — Control success ledger store never becomes writable on fresh install (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.264.0

**Datum:** 2026-11-28  
**Items:** 5  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.607** — Backtest: shadow self-use battery with model-quality report (`none`)
- **STG-2.608** — Backtest: episode ledger with hold-attributed costs in kWh and EUR (`none`)
- **STG-2.609** — Backtest: outage range and coverage, control vs self-use (`none`)
- **STG-2.610** — Live shadow battery and episode ledger sensor (kWh) (`core_restart`)

## Technisch

- **STG-2.606** — Split SAFETY_FLOOR_PCT into battery-protection cutoff and UPS reserve (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.263.2

**Datum:** 2026-11-28  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.594** — Force-load state write-back: skip write when runtime sensor attribute is unavailable (`yaml_reload`)

## Technisch

- **STG-2.530** — Remove Shadow-Vergleich dashboard view and shadow comparison sensor (`yaml_reload`)
- **STG-4.116** — Refactor alphaess_battery_control_v2.yaml into per-view includes (`yaml_reload`)
- **STG-9.16** — Migrate alphaess_evaluation target_timeline and hold_energy_balance_recorder to the shared recorder adapter (`core_restart`)

## Test

- **STG-2.551** — STG-2.546 Gate-Agent follow-ups: trajectory payload polish (`none`)
- **STG-2.552** — Restore guard-only explanation renderer test coverage (wording pins lost in STG-2.443) (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.263.1

**Datum:** 2026-11-28  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.603** — House load sensor unavailable at night (PV freshness check) — flow card shows Home 0 W (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.263.0

**Datum:** 2026-11-27  
**Items:** 10  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.63** — House Consumption Forecast: replace sys.path manipulation for the src import (`core_restart`)

## Bugfixes

- **STG-4.201** — zs7status-Printer: Supply-Alert-Liste aus Sensor-State in Attribut auslagern (255-Zeichen-Limit) (`yaml_reload`)

## Technisch

- **STG-2.237** — Dynamische SOC-Floor-Konfiguration in Dataclass bündeln (`core_restart`)
- **STG-2.498** — STG-2.497 follow-ups: provenance mirror refactor, fallback equality test, low test hardening (`core_restart`)
- **STG-8.65** — Hardening follow-ups from STG-8.60 Gate-Agent review (evaluator + negative-observation templates) (`yaml_reload`)
- **STG-9.13** — Migrate alphaess_evaluation db_queries to the shared recorder adapter (`core_restart`)

## Chore

- **STG-3.99** — Consumption Forecast: Temperatur-Feature ohne messbaren Beitrag — entfernen oder Schwellenlogik prüfen (`core_restart`)

## Ops

- **STG-7.65** — Remove retired backup shim directory from hadock.local after observation period (`none`)

## Test

- **STG-2.509** — Grid-stress: SSOT drift guard for kept detection entity-ID constants (`none`)
- **STG-2.543** — Force-load test hardening: latch-clear order, mode-switch mid-session, window-abort paths (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.262.2

**Datum:** 2026-11-27  
**Items:** 7  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-10.15** — dwd_radar_camera minor batch: remove misleading manifest key, add entity-level tests (`none`)
- **STG-4.114** — Refactor system_info.yaml into per-view includes (`yaml_reload`)
- **STG-4.24** — zs7status-Printer: Supply-Alert-Logik deduplizieren und Schwellwerte konfigurierbar machen (`yaml_reload`)

## Spikes & Analysen

- **STG-7.77** — Audit unavailable/unknown entities: investigate causes and recommend handling (`none`)

## Ops

- **STG-8.62** — Recalibrate negative Bayesian observation weights from accumulated labels (`yaml_reload`)

## Test

- **STG-5.8** — Fehlende Tests: DWD-Package-Test und nowcast-Guards für ha-dashboard-dwd (`yaml_reload`)
- **STG-8.57** — api_health + rpi_power hardening batch: service-path test coverage, staleness, blocking ZoneInfo, repair-issue cleanup (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.262.1

**Datum:** 2026-11-27  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.602** — House consumption drops to 0 W on skewed Modbus samples (energy flow hero) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.262.0

**Datum:** 2026-11-27  
**Items:** 8  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.153** — BoD freeze follow-ups: quality gate on first write, write amplification, None-point guard (`core_restart`)
- **STG-9.1** — Performance-Regression-Tests für kritische Pfade einführen (`none`)

## Bugfixes

- **STG-2.460** — Supergreen in-phase P2 requirement optimistic (0.0 kWh) with Max day target while P3 uses never-0 ceiling proxy (`core_restart`)
- **STG-6.76** — Fix CI context checks without private submodules (`none`)

## Technisch

- **STG-3.120** — STG-3.117 follow-up: harden anomaly timezone handling and align naming (`core_restart`)
- **STG-4.115** — Refactor pv_forecast_dashboard_v2.yaml into per-view includes (`yaml_reload`)
- **STG-9.11** — Migrate house_consumption_forecast state_reader recorder reads to the shared adapter (`core_restart`)

## Test

- **STG-2.545** — Guard near-window tests: class membership + shared 8h-dip series helper (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.261.0

**Datum:** 2026-11-26  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-6.74** — Vertical backlog slices and session retrospectives (`none`)

## Bugfixes

- **STG-3.159** — Recorder attribute budget: apply HA-attribute reserve to house_consumption_forecast and make it the default for entity callers (`core_restart`)

## Technisch

- **STG-7.58** — Smoke-test entity retry budgets stack sequentially; cap with a shared deadline (`none`)

## Dokumentation

- **STG-6.43** — Docs: translate post-rule German sections and fix absolute-path links in root README and repo_topology (`none`)
- **STG-6.75** — Sustainable agent context headroom (`none`)

## Ops

- **STG-2.417** — Review rollout flag (adaptive night buffer) for legacy-path removal (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.261.0

**Datum:** 2026-11-26  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-6.74** — Vertical backlog slices and session retrospectives (`none`)

## Bugfixes

- **STG-3.159** — Recorder attribute budget: apply HA-attribute reserve to house_consumption_forecast and make it the default for entity callers (`core_restart`)

## Technisch

- **STG-7.58** — Smoke-test entity retry budgets stack sequentially; cap with a shared deadline (`none`)

## Dokumentation

- **STG-6.43** — Docs: translate post-rule German sections and fix absolute-path links in root README and repo_topology (`none`)
- **STG-6.75** — Sustainable agent context headroom (`none`)

## Ops

- **STG-2.417** — Review rollout flag (adaptive night buffer) for legacy-path removal (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.260.6

**Datum:** 2026-11-26  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.601** — physically_full pulse tolerance: cumulative pulse budget per sustain streak (STG-2.473 Gate-Agent follow-up) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.260.5

**Datum:** 2026-11-26  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.473** — physically_full detector: tolerate short charge-power pulses near 100 % (pulse-tolerant low-charge streak) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.260.4

**Datum:** 2026-11-25  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.600** — Smooth virtual-SOC display after the raw 100% release (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.260.3

**Datum:** 2026-11-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.160** — MOS dawn bias: dedupe history per hour and require distinct days (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.260.2

**Datum:** 2026-11-24  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.199** — Battery control dashboard: show measured battery power and clarify dispatch power labels (`yaml_reload`)

## Ops

- **STG-6.73** — Python environment: direnv .envrc and clear failure on system Python 3.9 (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.260.1

**Datum:** 2026-11-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.599** — Discharge guard: compare the raw SOC instead of the virtual SOC (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.260.0

**Datum:** 2026-11-23  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.598** — Fall back to 100 % for unavailable measured SOC maximum (`core_restart`)
- **STG-4.198** — Home dashboard Verbrauch: consumption forecast accuracy chart (14 days + 30-day rolling) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.259.3

**Datum:** 2026-11-23  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.597** — Accept measured SOC maxima above the load-up ceiling in the guard (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.259.2

**Datum:** 2026-11-20  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Spikes & Analysen

- **STG-3.154** — Investigate: sensor.pv_forecast_intraday_latest_today publishes state without hourly attributes for hours (triggered the STG-2.537 false-drain plan) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.259.1

**Datum:** 2026-11-20  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Ops

- **STG-2.595** — Silence AlphaESS coordinator warning (integration v0.9.0, upstream #291) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.259.0

**Datum:** 2026-11-20  
**Items:** 9  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.74** — house_consumption_forecast: k-NN Distanzberechnung vektorisieren (`core_restart`)
- **STG-4.176** — Circulation pump presence boost: master toggle + System dashboard cards (Zirkulation view) (`yaml_reload`)
- **STG-7.62** — Remote deploy lease: PID-liveness reclaim for same-host dead holders (`none`)

## Bugfixes

- **STG-2.467** — Propagate Max day target to charge control — None day/day_start must reach runtime as charge_until_full (`core_restart`)
- **STG-2.503** — Grid-stress dismiss automation: add boolean-tolerant to-state check; document window_key hour-bucket collision (`yaml_reload`)
- **STG-2.540** — Release-State Write-Back: bei unverfügbarem Runtime-Sensor nicht löschen (`yaml_reload`)

## Technisch

- **STG-9.5** — PV-Forecast: History backfill liest Recorder-DB pro Tag separat – auf einen Bulk-Range-Query umstellen (`core_restart`)

## Ops

- **STG-2.581** — Remove orphaned entity-registry entries (legacy AlphaESS dynamic-Min-SOC/grid-stress helpers) (`none`)
- **STG-2.582** — Remove remaining non-project registry orphans (owner decision, follow-up to STG-2.581) (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.258.11

**Datum:** 2026-11-19  
**Items:** 1  
**Gesamt-Deployment:** none

## Technisch

- **STG-6.72** — Move legacy verdict files and loose archive items out of the way (`none`)


---

# Release v1.258.10

**Datum:** 2026-11-19  
**Items:** 2  
**Gesamt-Deployment:** none

## Technisch

- **STG-6.71** — Shrink the critical-path list that forces a full Gate-Agent review (`none`)
- **STG-7.76** — Bump custom-component manifest versions only when the component changed (`none`)


---

# Release v1.258.9

**Datum:** 2026-11-19  
**Items:** 1  
**Gesamt-Deployment:** none

## Dokumentation

- **STG-6.70** — Make superpowers skills optional help instead of a mandatory pre-check (`none`)


---

# Release v1.258.8

**Datum:** 2026-11-19  
**Items:** 1  
**Gesamt-Deployment:** none

## Technisch

- **STG-7.75** — Releases with deployment step none skip the deploy automatically (`none`)


---

# Release v1.258.7

**Datum:** 2026-11-19  
**Items:** 3  
**Gesamt-Deployment:** none

## Technisch

- **STG-6.68** — Make project rules independent of AI vendor and model names (`none`)
- **STG-6.69** — Simplify Gate-Agent review: inline by default, full protocol only for critical paths (`none`)
- **STG-7.74** — Script-first post-deploy verification; agent only on failure (`none`)


---

# Release v1.258.6

**Datum:** 2026-11-18  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.550** — Fix apply_target UndefinedError: use reserve_soc_raw for dispatch_soc_raw (`yaml_reload`)
- **STG-5.30** — Fix agent-context budget overflow — check_agent_context BUDGET_EXCEEDED breaks CI and one test on main (`none`)

## Technisch

- **STG-2.542** — Control mode: resolve effective mode once per tick and thread through both collectors (`core_restart`)

## Test

- **STG-5.26** — Live regression: widen night-plan anchor bound for measured SOC above 100 % (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.258.5

**Datum:** 2026-11-18  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.73** — Exclude PV forecast runtime files from the local deploy plan (`none`)


---

# Release v1.258.4

**Datum:** 2026-11-18  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.68** — Roll back the failing project after a partial apply (`none`)


---

# Release v1.258.3

**Datum:** 2026-11-15  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.158** — Cap additive MOS dawn bias at weather baseline (`core_restart`)

## Ops

- **STG-4.197** — energy-flow-card-plus: Vendor-Pin und Deploy-Eintrag abbauen (Marketplace-Verwaltung) (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.258.2

**Datum:** 2026-11-12  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.593** — Hold-Bilanz: Zähler-Lücken in flachen (batterieversorgten) Phasen fälschlich nicht auswertbar (`core_restart`)

## Ops

- **STG-4.196** — Vendor-Bump energy-flow-card-plus auf v0.5.1 inkl. collection_key-Patch (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.258.1

**Datum:** 2026-11-09  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.592** — Hold-Bilanz: Entlade-Nachtauswertung nie auswertbar (Reserve-None an dunklen Tagen) (`core_restart`)

## Ops

- **STG-5.29** — Dev-stack refresh: HA dev pin to deployed generation 2026.10, GitHub Actions v7, venv tooling update (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.258.0

**Datum:** 2026-11-07  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.589** — SOC-Floor-Erklärungskarte: Energie-Gate als eigener Entscheidungspfad darstellen (`core_restart`)
- **STG-2.591** — Energie-Gate: Bypass durch Nutzer-Variante B ersetzen (Gate als Weg 1.d, Prüfung 2 gilt immer) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.257.0

**Datum:** 2026-11-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.587** — Dynamischer SOC-Floor: energiebasierter Kappungs-Gate für Weg C mit Feature-Toggle (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.256.2

**Datum:** 2026-11-07  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.585** — Stale-Zero-Ausnahme: fehlende PV-Daten mit letztem Wert < 200 W als bekannte 0 W behandeln (`core_restart`)
- **STG-2.586** — Cloud-Fallback-Freshness an realen Cloud-Takt anpassen (90 s → 300 s) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.256.1

**Datum:** 2026-11-06  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.584** — Fix hold balance store schema bump: HA Store v1->v2 migration missing (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.256.0

**Datum:** 2026-11-06  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.583** — Make hold energy balance resilient against data gaps (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.255.0

**Datum:** 2026-11-06  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.580** — Guard way C: drop the fixed 5 h imminent-rebound gate (early clipping release) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.254.3

**Datum:** 2026-11-06  
**Items:** 1  
**Gesamt-Deployment:** none

## Technisch

- **STG-6.67** — Condense ha-pv-config/AGENTS.md to restore agent-context budget headroom (`none`)


---

# Release v1.254.2

**Datum:** 2026-11-06  
**Items:** 1  
**Gesamt-Deployment:** none

## Technisch

- **STG-6.66** — Governance overhead: cheap hotfix lane + small-change Gate tier + Superpowers subordination (`none`)


---

# Release v1.254.1

**Datum:** 2026-11-05  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-4.195** — Fill the SoC hero card within its span-2 section (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.254.0

**Datum:** 2026-11-05  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.193** — Split Home into task-oriented monitoring views (`core_restart`)
- **STG-4.194** — Add concise battery decision summaries to Home Start (`core_restart`)

## Bugfixes

- **STG-4.192** — Make the Home SoC hero genuinely full-width (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.253.1

**Datum:** 2026-11-04  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.578** — Guard explanation: show overall verdicts directly after way labels (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.253.0

**Datum:** 2026-11-04  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.577** — Guard: conditional early discharge release before PV clipping (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.252.4

**Datum:** 2026-11-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.576** — Tolerate five-minute runtime gaps in hold energy balance (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.252.3

**Datum:** 2026-11-03  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.191** — Resolve ApexCharts theme text colors through EVAL configuration (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.252.2

**Datum:** 2026-11-03  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.190** — Use actual ApexCharts axis label classes in light-mode overrides (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.252.1

**Datum:** 2026-11-03  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.188** — Restore ZS7 chart text legibility in light mode (`yaml_reload`)

## Technisch

- **STG-4.189** — Replace deprecated section titles and enforce heading-card governance (`yaml_reload`)

## Spikes & Analysen

- **STG-4.187** — Measure chart-heavy Lovelace rendering and define optimization (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.252.0

**Datum:** 2026-11-03  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.90** — Consumption-Forecast-Dashboard V2: P10/P90 corridor in view 'Ausblick' (`yaml_reload`)

## Bugfixes

- **STG-2.574** — Gate SOC plan archive on stabilized startup inputs (`core_restart`)

## Test

- **STG-5.28** — Separate hardware Min-SOC expectation from outage protection (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.251.0

**Datum:** 2026-11-03  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.575** — Measure avoidable grid import caused by charge and discharge holds (`core_restart`)
- **STG-4.186** — Rename Home night-low card to Entladung & Bilanz (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.250.0

**Datum:** 2026-10-30  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.573** — Anchor SOC plan archive at evening crossover (`core_restart`)
- **STG-4.185** — Show complete evening SOC plan cycle (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.249.1

**Datum:** 2026-10-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.572** — SOC-Floor explanation: disclose non-uplifted reserve forecast (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.249.0

**Datum:** 2026-10-27  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.507** — Deploy-time config validation: catch platform-level YAML schema errors (input_text lesson) before/with deploys (`none`)
- **STG-2.525** — Correct loadup top-off energy model from learned vsoc measurements (NONLINEAR_TOPOFF_ENERGY_RATIO) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.248.1

**Datum:** 2026-10-27  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.157** — House Consumption Forecast: bound weather pins to completed hours (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.248.0

**Datum:** 2026-10-27  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.149** — House Consumption Forecast: calibrate train/query weather endpoint skew (archive vs forecast) (`core_restart`)
- **STG-3.150** — House Consumption Forecast: pin recent archive weather rows instead of wholesale full-sync replacement (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.247.5

**Datum:** 2026-10-27  
**Items:** 2  
**Gesamt-Deployment:** none

## Technisch

- **STG-4.2** — Add a mypy baseline for scripts/ to CI (`none`)

## Dokumentation

- **STG-6.65** — Restore agent-context budget and pointer hygiene (`none`)


---

# Release v1.247.4

**Datum:** 2026-10-27  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-3.68** — House Consumption Forecast: Totes HTTP-/Profil-Engine-Cleanup (src/ Shared Layer bleibt) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.247.3

**Datum:** 2026-10-27  
**Items:** 1  
**Gesamt-Deployment:** submodule_update

## Technisch

- **STG-2.571** — Remove tomorrow-reserve learning from charge control (`core_restart, yaml_reload, submodule_update`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`
1. `submodule_update`


---

# Release v1.247.2

**Datum:** 2026-10-27  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.569** — Preserve virtual-SOC top-off energy across restore (`core_restart`)
- **STG-2.570** — Unify virtual-SOC chart and plan energy scale (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.247.1

**Datum:** 2026-10-26  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.568** — Use 5% protection cutoff in outage simulation (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.247.0

**Datum:** 2026-10-26  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.184** — Accuracy-Karte: 30-Tage-Rolling und 14 Tage X-Achse (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.246.0

**Datum:** 2026-10-25  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.567** — Add grid-outage reserve duration to Tiefststand card (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.245.0

**Datum:** 2026-10-25  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-6.63** — Allow k3.1-pro as exception model (whitelist, template, rules) (`none`)

## Technisch

- **STG-2.566** — Clarify dynamic SOC-floor guard explanation (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.244.7

**Datum:** 2026-10-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.565** — Guard level way: netday-gate the live-SOC anchor echo of the closed 4 h level window (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.244.6

**Datum:** 2026-10-24  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.564** — SOC Min-Floor und Recovery-SoC verlieren Owner-Werte bei HA-Neustart (initial: entfernen) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.244.5

**Datum:** 2026-10-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.156** — DST-fold audit follow-ups: producer payloads, weather archive, interval integration (ha-pv-forecast, ha-house-consumption-forecast, ha-dashboard-energy) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.244.4

**Datum:** 2026-10-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.563** — DST-fold hardening: remaining wall-stepped integrations and walks in ha-pv-config (audit follow-up to STG-2.562) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.244.3

**Datum:** 2026-10-24  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.562** — Guard: DST-fold coverage gap routes dynamic SOC-Floor to missing_forecast for ~24 h (`core_restart`)

## Technisch

- **STG-12.51** — Mobility: HA host runtime cleanup (OpenPublicTransport, kvv_trip, kvv-cards) (`core_restart`)
- **STG-12.52** — Mobility: remove ha-dashboard-oepnv and ha-kvv-trip subprojects + deploy registry (`none`)
- **STG-12.53** — Mobility: governance docs cleanup + epic STG-12 discontinuation (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.244.2

**Datum:** 2026-10-23  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.155** — Morning uplift (STG-3.141): include partial start hour and switch to additive expected-peak semantics (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.244.1

**Datum:** 2026-10-22  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.183** — Fix zs7-energy Verlauf charts: wrong per-period values from cumulative AlphaESS counters (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.244.0

**Datum:** 2026-10-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.561** — Erklärungskarte: Level- und Netday-Zeilen vereinfachen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.243.0

**Datum:** 2026-10-21  
**Items:** 7  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.555** — Erklärungskarte: 24h-Block auf Zwei-Wege-Modell umbauen (Level / Tageszyklus) (`core_restart`)
- **STG-2.557** — Guard Level-Fenster links abgeschlossen: Live-Komponente in 4h-Peak absorbieren (`core_restart`)
- **STG-2.559** — MaxFloor (55-%-Recovery-Level) konfigurierbar machen, restart-robust (`core_restart`)

## Bugfixes

- **STG-2.560** — Guard Near-Window-Helfer restart-robust machen (initial: 12 entfernen) (`core_restart`)

## Technisch

- **STG-2.554** — Guard Check B: klassische 24h-Margin-Regel entfernen (subsumiert durch Tagespeak) (`core_restart`)

## Dokumentation

- **STG-2.558** — Tagespeak-Marge (+5 pp) als Schutz invariant dokumentieren (`none`)

## Test

- **STG-2.556** — Guard-Regeln gegen Zukunft pinnen: Subsumptions-Test und Live-Band-Test (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.242.0

**Datum:** 2026-10-21  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.553** — Guard-Release: Level-Hysterese um festen 4-h-Level-Peak > 55 % erweitert (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.241.0

**Datum:** 2026-10-21  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.485** — Discharge floor guard via dispatch (replace Dynamic SOC-Floor register writes) (`core_restart, yaml_reload`)

## Technisch

- **STG-2.443** — Remove legacy Dynamic SOC-Floor strategy and guard feature toggle (`core_restart`)
- **STG-2.488** — Remove Dynamic SOC-Floor upward output damping (STG-2.257 30-min rate limit) (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.240.3

**Datum:** 2026-10-20  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.546** — SOC-Floor card: fix inverted Tagespeak bullet, state saldo basis, add 24 h saldo chart (`core_restart, yaml_reload`)

## Technisch

- **STG-2.548** — Single mean SoC-plan computation: plan sensor owns the curve, crossover consumes it (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.240.2

**Datum:** 2026-10-20  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.549** — Load-up: explicit Max target demoted to helper value in resolve_target_loadup (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.240.1

**Datum:** 2026-10-20  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.547** — Thread SOC band curve summary into crossover/night-low-point sensor (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.240.0

**Datum:** 2026-10-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.544** — Guard-Modus: konfigurierbares Kurzzeit-Fenster (Near-Window 1-12 h, Start 12 h) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.239.0

**Datum:** 2026-10-18  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-2.517** — Dashboard: rebuild Steuerung card for the control-mode model (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.238.1

**Datum:** 2026-10-18  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.515** — Remove period-bands toggle: P10/P50/P90 band logic always active (`core_restart, yaml_reload`)
- **STG-2.516** — Remove Dynamic SOC-Floor enable toggle: dynamic floor always active (`core_restart, yaml_reload`)

## Dokumentation

- **STG-2.519** — Document residual role of the STG-2.257 output damping (see-saw protection) (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.238.0

**Datum:** 2026-10-18  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.512** — Force-load placeholder: decision logic + sensor for safety/emergency grid charging, no Modbus writes (`core_restart, yaml_reload`)
- **STG-2.514** — Day phases in safety/emergency: direct load-up between sunrise and sunset (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.237.0

**Datum:** 2026-10-18  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.511** — Control mode foundation: mode request helpers, effective mode and mode-profile override layer (`core_restart, yaml_reload`)
- **STG-4.182** — Live-Modus-Chip: Freigabegrund mit Live-Richtung (Release-Context) (`core_restart, yaml_reload`)

## Spikes & Analysen

- **STG-2.513** — Spike: verify grid force-charge Modbus path on AlphaESS SMILE-G3 (registers, limits, test protocol) (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.236.2

**Datum:** 2026-10-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-4.181** — SOC-Floor-Karte: Gruppen-Trennung (Markdown-Fix) und präzisere Freigabe-Ketten-Formulierung (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.236.1

**Datum:** 2026-10-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.538** — Plan-curve guard forecast horizon: stitch day-after-tomorrow PV/load like the floor sensor so late-window steps can compute real guard verdicts (pre-sunrise release was invisible) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.236.0

**Datum:** 2026-10-18  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.180** — SOC-Floor-Erklärungskarte: verständlicheres Redesign der Entscheidungskette (`core_restart`)

## Bugfixes

- **STG-2.539** — Guard 24h-Regel: Tagespeak-Verzweigung nur bei nicht-negativem Tagesnetto (Ratschen-Stopp) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.235.1

**Datum:** 2026-10-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.537** — Plan-curve guard simulation: carry the floor forward on forecast-coverage gaps instead of safety-fallback drain (false nightly dip to 10 %) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.235.0

**Datum:** 2026-10-17  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.536** — Simulate dynamic SOC-Floor (incl. guard mode) 24 h ahead in the plan-curve sensor and derive floor-faithful SOC plan + night low point (`core_restart`)
- **STG-4.179** — SoC-Verlauf cards: render the 24-h dynamic SOC-Floor forecast series from plan_curve[].soc_floor again (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.234.0

**Datum:** 2026-10-17  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.535** — SOC-Floor-Erklärungskarte: Freigabe-Sicht statt Setz-Sicht (reine Textumformulierung) (`core_restart`)
- **STG-4.178** — Home-Chipreihe: Live-Modus-Chip Batteriesteuerung (Self-use / Hold (Load) / Hold (Floor)) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.233.4

**Datum:** 2026-10-17  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.533** — Guard-Modus: Dunkeltag-Hold einfrieren (Ceil-Hold-Floor, 24/7-Entlade-Guard, Release-Hysterese) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.233.3

**Datum:** 2026-10-17  
**Items:** 7  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-6.42** — Release pipeline: roll back released_items.json commit when tag creation fails (`none`)
- **STG-7.44** — Release lock: require minimum age before breaking an ownerless lock (`none`)
- **STG-7.52** — deploy_core: Rollback kann nach Single-File-Rename die alte Datei nicht wiederherstellen (`none`)
- **STG-7.60** — Deploy-Ordering: ha-dashboard-home depends_on fehlt Saldo-Template-Projekte (`none`)
- **STG-7.64** — Treat docs/backlog paths as bookkeeping so docs-only merges do not block deploy authorization (`none`)
- **STG-8.66** — Circulation pump persist save should also fire at HA start (`yaml_reload`)

## Technisch

- **STG-8.14** — Circulation-Pump: Helper-Dreifachdefinition auflösen und Persistenz-Mechanismus gegen nativen Restore prüfen (`yaml_reload, ha-circulation-pump/customize.yaml, ha-circulation-pump/README.md`)

## Erforderliche Schritte

1. `yaml_reload`
1. `ha-circulation-pump/customize.yaml`
1. `ha-circulation-pump/README.md`


---

# Release v1.233.2

**Datum:** 2026-10-16  
**Items:** 2  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.51** — deploy_manifest: basename(source) == basename(target) fuer Single-File-Projekte validieren (`none`)

## Dokumentation

- **STG-6.44** — Document external repo dependency ha-energy-forecast in ha-dashboard-energy (`none`)


---

# Release v1.233.1

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.152** — Freeze day-start (BoD) consumption plan curve: persist once per day, never overwrite (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.233.0

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.177** — Rework Berechnung Dynamischer SOC-Floor view for guard-mode floor control (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.232.4

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** none

## Technisch

- **STG-13.32** — PULSE: Remove ha-pulse subproject (project discontinued) (`none`)


---

# Release v1.232.3

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.532** — Remove Nacht-Auswertung dashboard view and night-history table rendering (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.232.2

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.531** — Pin contracted entity ids in evaluation sensor classes (STG-2.379) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.232.1

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** submodule_update

## Technisch

- **STG-2.528** — Unify battery floor terminology: Min-SOC vs Dynamic SOC-Floor vs SOC Min-Floor vs Night Low Point (`core_restart, yaml_reload, submodule_update`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`
1. `submodule_update`


---

# Release v1.232.0

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-6.62** — Backlog claim transactions must not live uncommitted on main (guard staleness + checkout refusal) (`none`)


---

# Release v1.231.0

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.529** — Show effective per-band kWh used by the night floor in the band-curve table (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.230.1

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-4.147** — pv_forecast sensor naming fragility: fresh install creates sensor.pv_forecast_latest_today vs registry-pinned sensor.pv_forecast_today (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.230.0

**Datum:** 2026-10-16  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.524** — Consume learned SOC-energy band curve in dynamic MIN-SOC conversions (band-aware floor/reserve) (`core_restart`)
- **STG-2.526** — Present learned SOC band curve table on the battery control dashboard (`yaml_reload`)

## Bugfixes

- **STG-2.527** — Harden band walk linear branch against non-finite energy input (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.229.0

**Datum:** 2026-10-16  
**Items:** 2  
**Gesamt-Deployment:** none

## Neue Features

- **STG-6.61** — Strengthen parallel-session coordination: guard main-checkout occupation and prevent duplicate backlog items (`none`)

## Bugfixes

- **STG-6.60** — Fix Gate-Agent model routing: subagent pool instead of force-pin (`none`)


---

# Release v1.228.1

**Datum:** 2026-10-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.523** — Fix duplicate unique_id: STG-2.522 band-curve sensor dropped by HA (entity never registered) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.228.0

**Datum:** 2026-10-16  
**Items:** 5  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.522** — Learned SOC-energy band curve: rolling per-band kWh learning from pure discharge segments (data collection only) (`core_restart`)
- **STG-6.57** — Agent context budget ratchet: check_agent_context.py + CI gate (`none`)
- **STG-6.58** — Session governance: model routing, cache discipline, exploration subagent rule (`none`)

## Bugfixes

- **STG-3.126** — House Consumption Forecast: URI-encode recorder DB path in read-only sqlite3 URI (`core_restart`)

## Technisch

- **STG-6.59** — Cap pytest output in run_tests.sh (context-safe failure reporting) (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.227.2

**Datum:** 2026-10-15  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.518** — Discharge guard unconditional — remove rollout toggle and all register 2128 writes (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.227.1

**Datum:** 2026-10-15  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.487** — Remove legacy dynamic MIN-SOC register write path (`core_restart, yaml_reload`)

## Test

- **STG-2.510** — Pin accepted behavior: guard floor above live SOC (hold trickle-charges toward the floor) (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.227.0

**Datum:** 2026-10-15  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-6.56** — Mandatory 'Affected Files / Scope' section for backlog items (`none`)

## Technisch

- **STG-2.508** — Grid-stress: remove battery-control override for Stromgedacht orange/red — announce-only phases (`core_restart, yaml_reload`)

## Dokumentation

- **STG-6.55** — Slim agent context: fixed session overhead from ~165 KB to < 35 KB (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.226.1

**Datum:** 2026-10-15  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.506** — Fix invalid input_text max: 1000 (grid-stress notified-keys) that kills the whole input_text platform (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.226.0

**Datum:** 2026-10-14  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.504** — Guard mode: configurable SOC Min-Floor (Mindest-Floor) anchors the 4-h rule (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.225.0

**Datum:** 2026-10-14  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.499** — Phase start latching: fix reached phase starts as 'seit', in-phase target-only updates, persistent self_use at Max target (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.224.0

**Datum:** 2026-10-14  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.497** — Max/over-capacity path: numeric day target = measured_max - p2_delta (restore pre-STG-2.458 hold behavior) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.223.2

**Datum:** 2026-10-14  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.496** — SOC-Floor wording in the dynamic-floor explanation renderer (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.223.1

**Datum:** 2026-10-14  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.495** — Fix energy SOC-floor alias availability (has_value entity-id form) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.223.0

**Datum:** 2026-10-14  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-2.486** — Frontend: switch MIN-SOC displays from register readback to software floor (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.222.0

**Datum:** 2026-10-13  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.494** — measured_max: downward re-anchor from full-stop evidence + capacity cross-check + 30-day calibration notification (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.221.1

**Datum:** 2026-10-13  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.493** — Rollback: Day-Ziel-Semantik zurueck zur Vorbild (Revert STG-2.481/2.482/2.491/2.492) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.221.0

**Datum:** 2026-10-13  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.491** — Overdelivery-Promotion: ueberlieferte Tage laden frueher aufs Load-up-Ziel (`core_restart`)
- **STG-2.492** — Dark-Day-Regel: Max-Pfad faellt bei Unerreichbarkeit auf Max statt Max-20 (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.220.0

**Datum:** 2026-10-13  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.490** — SoC-Plan nutzt pending full_candidate_virtual_soc_pct als Max-Planziel waehrend laufendem Top-off (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.219.4

**Datum:** 2026-10-13  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.489** — Guard R24: peak branch needs real margin (>= SOC + 5 pp), not EPS hair-trigger (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.219.3

**Datum:** 2026-10-12  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.485** — Discharge floor guard via dispatch (replace dynamic MIN-SOC register writes) (`core_restart` — ausgeliefert mit Rollout-Flag OFF; erste Nacht läuft unter Live-Wache, Archivierung nach Clearance)

## Spikes & Analysen

- **STG-2.484** — Spike: validate dispatch charge-direction hold (discharge stop) on SMILE-G3-B10 (`none`)

## Erforderliche Schritte

1. `core_restart`

---

# Release v1.219.2

**Datum:** 2026-10-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.483** — Guard R24: level branch must test live SOC (>50%), not +24h value (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.219.1

**Datum:** 2026-10-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.482** — Runtime never holds at reached numeric day target: hold gated behind 5-tick surplus streak that the absorbed surplus resets (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.219.0

**Datum:** 2026-10-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.481** — Over-capacity/Max days: numeric day target = measured_max - p2_delta (battery health: avoid hours at high SOC) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.218.4

**Datum:** 2026-10-12  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-1.14** — forecast_common recorder_reader: SQLite-Connection cross-thread close noise bei jedem Shutdown (`core_restart`)
- **STG-9.15** — forecast_common: RecorderReader 'Failed to close Recorder DB' on core stop (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.218.3

**Datum:** 2026-10-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.480** — Day explanation claims 'no PV crossover' although the crossover search never ran (phase3_not_needed / missing_interval_inputs not distinguished) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.218.2

**Datum:** 2026-10-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.479** — SoC-Plan: Day-Max (P1/P2=None) als Vollladen-Rampe + Collapse-Konsistenz (T1>=T2 tageweise mit P2 planen) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.218.1

**Datum:** 2026-10-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.474** — Day-Start reason chain: explicit max_battery branch instead of 'Unbekannte Auflösungsregel' fall-through (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.218.0

**Datum:** 2026-10-11  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.409** — Harden night-residual store against duplicate finalize after ambiguous save failure (`core_restart`)
- **STG-2.461** — day_charge_feasibility reports DEFAULT_TARGET_DAY stand-in 80 without signalling target_day_is_max (`core_restart`)

## Technisch

- **STG-2.318** — MIN-SOC helper friendly-name compliance (dashboard_terminology.md) (`yaml_reload`)
- **STG-2.333** — Hygiene: pre-existing ruff F841 in dynamic_min_soc.py and submodule ruff-config anchoring (`none`)
- **STG-2.378** — Supergruen follow-up: gate-review low findings (test hardening, attribute naming, cosmetics) (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.217.3

**Datum:** 2026-10-11  
**Items:** 2  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-6.53** — Release pipeline: fail-silent git error in collect_items_since_tag yields empty release notes (`none`)


---

# Release v1.217.2

**Datum:** 2026-10-11  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-8.63** — Fix presence_labels.jsonl shell_command — HA runs templated commands without a shell, so >> never redirects (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.217.1

**Datum:** 2026-10-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.151** — House Consumption Forecast: rank-based pair classification + gap-separation signal check in metric learning (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.217.0

**Datum:** 2026-10-11  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.146** — Implement the evening-forecast stability fix decided by spike STG-3.145 (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.216.0

**Datum:** 2026-10-11  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-8.60** — Negative Bayesian observations for intraday absence confidence (posterior-only) (`yaml_reload`)

## Bugfixes

- **STG-2.478** — control_targets payload traegt control_target_phase3_calculation (None=Max) — Plan-Sensor Override greift live (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.215.0

**Datum:** 2026-10-11  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-8.59** — Circulation pump presence boost: extra run/pause cycles while presence is confirmed home (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.214.1

**Datum:** 2026-10-11  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.477** — SoC-Plan plant Max-Ziel (None) als Top-off bis gemessenes Maximum (bzw. LOADUP_TARGET_MAX), 105-Anchor ersetzt (`core_restart`)
- **STG-6.52** — Release pipeline: collect_items_since_tag uses commit date instead of ancestry, skipping items merged after a tag (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.214.0

**Datum:** 2026-10-11  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.472** — Over-capacity sentence names evening/morning crossover times (`core_restart`)

## Technisch

- **STG-2.470** — STG-2.469 hardening: precedence pins, marker/status gate, rounding, constant import (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.213.1

**Datum:** 2026-10-11  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.174** — Plotly v4.0.0: Achsen-Titel auf Objektform umstellen (String-title Removal) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.213.0

**Datum:** 2026-10-11  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.471** — Crossover-Terminologie alltagssprachlich: pessimistischer Fall vs. Durchschnittsprognose (`core_restart`)
- **STG-4.173** — Consumption chart: blue forecast only from the current hour, green area fills the last measured hour (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.212.4

**Datum:** 2026-10-11  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.172** — CI fix: sync Verbrauch chart copy in home.yaml with canonical STG-4.170 card (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.212.3

**Datum:** 2026-10-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.469** — Over-capacity Max falsely rendered as strategy calculation failure (Grund: unbekannt) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.212.2

**Datum:** 2026-10-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.147** — House Consumption Forecast: BOD resolver must skip restored stale-day rows instead of publishing zeros (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.212.1

**Datum:** 2026-10-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.212.0

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.466** — SoC-Plan berücksichtigt Überladen über 100 %; Min-SoC-Plan-Linie entfernen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.211.1

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.171** — Intraday chart x-axis window computed 2h early (sun.sun UTC vs browser tz) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.211.0

**Datum:** 2026-10-10  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.464** — Min-SoC-Guard-Karte strukturiert: Bullets, Einzel-Verdicts mit Haken/Kreuz, Gesamtverdict (`core_restart`)

## Bugfixes

- **STG-2.463** — Tagesende-Gate fuer 'Heute geplant': auf T2 statt Abend-Crossover verankern (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.210.2

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.462** — Tiefststand-Kachel: Abends immer frischen Live-Plan für heute Nacht, nicht Morgen-Archiv (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.210.1

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.459** — Hotfix: None day target crashes _compute_day_start after STG-2.458 (sensor unavailable) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.210.0

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.458** — Decouple Max signal from numeric 105 target; precise virtual-SOC loadup targets >100 (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.209.0

**Datum:** 2026-10-10  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.170** — Consumption dashboard: show bias-corrected forecast instead of raw values (`yaml_reload`)

## Bugfixes

- **STG-3.144** — House Consumption Forecast: bias correction sign inverted since STG-3.98 (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.208.0

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.457** — Ladestrategie 'Heute geplant': Ziel-SOC direkt in den Bullets rendern (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.207.0

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-7.63** — Deploy timeout resilience: pipeline killed mid-deploy leaves apply-without-verify (`none`)


---

# Release v1.206.1

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.143** — House Consumption Forecast: short recorder gaps must not distort the intraday correction (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.206.0

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.169** — SoC-Hero Nachjustierung: Stat-Tiles unter Energie-Hero, kurze Seriennamen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.205.1

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.456** — Quote crossover night low in Ladestrategie 'Danach' section (parity with Tiefstand card) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.205.0

**Datum:** 2026-10-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.455** — Tiefststand-Kachel: Lead fokussiert laufenden Morgen-Tiefpunkt bis zur Finalisierung (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.204.0

**Datum:** 2026-10-10  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.454** — Day-Start-Warum: Supergrün-Kontext auch anzeigen, wenn P1-Adjustment gegriffen hat (`core_restart`)
- **STG-4.168** — SoC-Verlauf auf Home als Hero-Chart (400 px, kompakte Bottom-Legende) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.203.1

**Datum:** 2026-10-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.453** — Ladestrategie-Karte: chronologischer Tagesverlauf (Bisher/Jetzt/Danach) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.203.0

**Datum:** 2026-10-09  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.452** — Surface SOC plan-curve staleness in the dashboard (preserve-path indicator) (`core_restart, yaml_reload`)

## Bugfixes

- **STG-2.451** — Align SOC plan curve load forecast with rolling 24h source (parity with crossover/dynamic Min-SOC) (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.202.0

**Datum:** 2026-10-09  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-7.61** — Deployment lock: prevent concurrent/parallel deploys across agents (`none`)


---

# Release v1.201.0

**Datum:** 2026-10-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.449** — Usable-capacity sensor: retry with backoff after recorder_unavailable (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.200.1

**Datum:** 2026-10-09  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.167** — Home: Verbrauchsabweichung-Ist-Kurve endet am Jetzt-Zeitpunkt, gruen, duenner (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.200.0

**Datum:** 2026-10-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.450** — Guard mode: R24 peak-recovery branch (24h peak >= live SOC releases) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.199.0

**Datum:** 2026-10-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.448** — Guard mode: 10% fallback on missing/partial forecast, midnight-robust PV stitching (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.198.0

**Datum:** 2026-10-08  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.447** — Archive daily sunrise-anchored SOC plan curve and render 24h plan history in the SoC chart (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.197.0

**Datum:** 2026-10-08  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.446** — Guard mode: graduated 4-h response (hold vs. one-step-deeper) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.196.1

**Datum:** 2026-10-08  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.445** — Guard explanation: drop redundant value bullet lines (formatting broken) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.196.0

**Datum:** 2026-10-08  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.166** — Home-Dashboard: kumulierte Verbrauchsabweichung zum BoD (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.195.0

**Datum:** 2026-10-08  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.444** — Guard mode: show both guard checks in explanation, restart-safe toggle (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.194.0

**Datum:** 2026-10-08  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.442** — Dynamic MIN-SOC: simple guard mode with recovery margin (feature toggle) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.193.1

**Datum:** 2026-10-08  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.441** — Retire the artificial 105 % top-off sentinel in favor of the measured physical maximum (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.193.0

**Datum:** 2026-10-07  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.440** — alphaess_evaluation: publish planned min-soc trajectory in plan_curve (`core_restart`)
- **STG-4.165** — Home dashboard: SoC chart 24h forward, phase targets, 2/3 width (`yaml_reload`)

## Technisch

- **STG-4.164** — Home dashboard: remove Nachtpuffer status card (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.192.1

**Datum:** 2026-10-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-9.12** — Migrate pv_forecast coordinator recorder reads to the shared adapter (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.192.0

**Datum:** 2026-10-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.137** — PV forecast: persist remaining-day period bands for calibration pair enrichment (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.191.0

**Datum:** 2026-10-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.141** — Fix D Option A: presence-conditioned morning-peak uplift for the battery plan curve (consumer-side, incl. morning-peak probability producer) (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.190.1

**Datum:** 2026-10-07  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.439** — Hotfix: choose/default mis-indentation disabled the apply-failure fallback script (STG-2.437 regression) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.190.0

**Datum:** 2026-10-07  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.437** — Apply-failure grace: require consecutive dispatch apply failures before auto-disabling Charge Control (`core_restart`)
- **STG-2.438** — Notify when Charge Control auto-disables after persistent dispatch apply failure (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.189.3

**Datum:** 2026-10-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.436** — Honest dark-day Tiefpunkt lead: quote the real expected low, fix clock-night min semantics (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.189.2

**Datum:** 2026-10-07  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.434** — Sun-aware intra-hour distribution of hourly PV forecast energy in the SOC plan-curve simulation (`core_restart`)
- **STG-2.435** — Reject pre-sunrise timestamps in the morning crossover search (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.189.1

**Datum:** 2026-10-06  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.139** — Publish band-consistent Forecast Latest point (calibrated median) in intraday comparison rows (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.189.0

**Datum:** 2026-10-04  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.433** — Virtual SOC: learn the display release offset so the virtual and display curves meet at 100 % (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.188.0

**Datum:** 2026-10-04  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.163** — Home dashboard: measured virtual SOC series in the SoC-Verlauf chart (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.187.3

**Datum:** 2026-10-03  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.432** — Virtual SOC: physically_full must exclude controller holds and unconfirmed stops (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.187.2

**Datum:** 2026-10-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-9.14** — house_consumption_forecast interval sensors: recorder query runs on the event loop (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.187.1

**Datum:** 2026-10-03  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.423** — sensor.py: _LOGGER is undefined in _target_timeline_payload except path (NameError) (`core_restart`)
- **STG-4.158** — ZS7 energy today-kWh template sensors: recorder total_increasing jitter warnings (`yaml_reload`)
- **STG-7.59** — Emergency deploy applies files but skips core restart and deploy-history record (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.187.0

**Datum:** 2026-10-02  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.428** — Estimates consume virtual SOC (flag-gated, stage 2) (`core_restart, yaml_reload`)
- **STG-2.429** — Charge control consumes virtual SOC (flag-gated, stage 3) (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.186.0

**Datum:** 2026-10-02  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.427** — Virtual SOC sensor: measured SOC above 100 % via charge/discharge counters (stage 1) (`core_restart`)

## Bugfixes

- **STG-2.430** — measure_topoff_ratio.py: export-gated run end and quantization-aware summary (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.185.3

**Datum:** 2026-10-01  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.162** — Intraday chart x-axis start: floor(sunrise), not floor(sunrise)-1h (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.185.2

**Datum:** 2026-10-01  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.424** — Current/ended-day window labels must not use the coming night's recovery time as morning anchor (`core_restart`)
- **STG-2.425** — Drop the inverted load-up window end (T2 at/after the evening crossover) (`core_restart`)
- **STG-2.426** — Day no-crossover \"Warum\": name the day-charge profile context (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.185.1

**Datum:** 2026-10-01  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.161** — Intraday chart: autorange overrides the STG-4.160 sunrise/sunset range (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.185.0

**Datum:** 2026-10-01  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.160** — Intraday chart: X-axis limited to sunrise-1h .. sunset+1h (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.184.2

**Datum:** 2026-10-01  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.420** — Load-up retrospective must not present Day-Start helper fallback (20 %) as an effective/historical hold target (`core_restart`)
- **STG-2.422** — Clarify load-up \"Netto-Nachtverbrauch\" wording to name the PV offset (`core_restart`)

## Technisch

- **STG-2.421** — Dedup repeated load-up-phase statements in the charge-strategy explanation card (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.184.1

**Datum:** 2026-09-30  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.418** — Rollout flags must persist their state across restarts (remove initial: from helper YAML) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.184.0

**Datum:** 2026-09-30  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.415** — Account for top-off headroom in battery energy estimates (`yaml_reload, core_restart`)

## Bugfixes

- **STG-2.411** — Hotfix: publish adaptive night-buffer attributes (v1.183.0 live finding) (`core_restart`)
- **STG-2.412** — Backtest: metric A must handle load-up targets above 100 % (SOC entity caps at 100) (`none`)

## Technisch

- **STG-2.416** — Runtime: explicit decision reason for charge-until-full targets above 100 % (`core_restart`)

## Dokumentation

- **STG-2.414** — Document AlphaESS SOC 100 % cap and the nonlinear top-off model (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.183.0

**Datum:** 2026-09-30  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.407** — Adaptive load-up night buffer from measured night residuals (stage 2 of STG-2.358) (`core_restart, yaml_reload`)
- **STG-2.408** — Tomorrow-reserve outcome measurement with auto-activation once enough data exists (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.182.2

**Datum:** 2026-09-30  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.138** — Quantile calibration: row-coverage filter for intraday remaining pairs (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.182.1

**Datum:** 2026-09-29  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.57** — Post-deploy smoke check races integration setup for new entities (20s stabilization) (`none`)


---

# Release v1.182.0

**Datum:** 2026-09-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.136** — Quantile calibration: enrich period-scope training pairs (structural fix for degenerate fits) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.181.0

**Datum:** 2026-09-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.159** — Consumption chart: plan vs. actual for the past 24 h on the Home dashboard (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.180.3

**Datum:** 2026-09-28  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.135** — House consumption forecast: quantile calibration produces zero-width intervals (`core_restart`)
- **STG-4.149** — Hotfix: !include paths in migrated dashboards have 4 dots instead of 6 — dashboards fail to load (v1.164.0 regression) (`yaml_reload`)
- **STG-4.152** — Design governance lint: skip migrated dashboards in uninitialized (private) submodules so CI passes (`none`)
- **STG-4.153** — Design governance lint: skip unavailable dashboards in test_each_migrated_dashboard_individually (CI residual) (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.180.2

**Datum:** 2026-09-25  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-13.24** — PULSE proxy: unbounded memory growth with all-entities subscription (full-collection copy per delta) (`none`)


---

# Release v1.180.1

**Datum:** 2026-09-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-4.157** — Fix Saldo-BoD %-axis card hang (ApexCharts setSeriesYAxisMappings crash) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.180.0

**Datum:** 2026-09-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.156** — Saldo-zum-BoD chart: secondary percentage axis (right) referenced to BoD (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.179.2

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-13.31** — PULSE history parser expects REST wire format — real proxy path (WS) returns dict of compressed states (`none`)


---

# Release v1.179.1

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-13.30** — PULSE SoC-Verlauf: Min-SoC Soll as constant line instead of varying stepline (`none`)


---

# Release v1.179.0

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.28** — PULSE: remember login (stay signed in across browser restarts and redeploys) (`none`)


---

# Release v1.178.0

**Datum:** 2026-09-21  
**Items:** 3  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.25** — PULSE Home: EnergyFlowHero neben SoC-Verlauf oben, Hero halbe Breite (`none`)

## Bugfixes

- **STG-13.26** — PULSE EnergyFlowHero: flow lines overlap value/direction labels (`none`)
- **STG-13.27** — PULSE SoC-Verlauf: Min-SOC Ist (gemessen) missing for past days (`none`)


---

# Release v1.177.1

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-13.22** — PULSE: login screen (browser cookie session has no UI path to authenticate) (`none`)


---

# Release v1.177.0

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.20** — PULSE M3: Energy view migration (ha-dashboard-energy topics → PULSE view) (`none`)


---

# Release v1.176.0

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.14** — PULSE M3: StatusChipRow cross-view integration (view migrations split out) (`none`)


---

# Release v1.175.0

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.13** — PULSE M2: Kiosk mode, hardening, contract tests and performance budgets (`none`)


---

# Release v1.174.1

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none


---

# Release v1.174.0

**Datum:** 2026-09-21  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.9** — PULSE: PresencePanel (admin-only, proxy-enforced, feedback with confirm) (`none`)


---

# Release v1.173.0

**Datum:** 2026-09-21  
**Items:** 2  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.6** — PULSE: EnergyFlowHero component (custom SVG flow, SoC ring, detail drawer) (`none`)
- **STG-13.7** — PULSE: Base components (KpiTile, StatusChipRow, ExplanationDrawer, helpers) (`none`)


---

# Release v1.172.0

**Datum:** 2026-09-21  
**Items:** 5  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.16** — PULSE chart-layer hardening: hidden-view setOption deferral + legend-independent now marker (`none`)

## Bugfixes

- **STG-13.15** — PULSE: explicit connect() must clear pending client reconnect timer (`none`)
- **STG-13.18** — PULSE chart polish: oversized shared tooltip + intraday band rendering (`none`)
- **STG-13.19** — PULSE proxy: real-HA delta forwarding broken (compressed format) + states snapshot on connect (`none`)

## Dokumentation

- **STG-13.17** — PULSE: reconcile area-fill alpha rule between UX concept (10–25 %) and mapping doc (§6 fill 30 %) (`none`)


---

# Release v1.171.1

**Datum:** 2026-09-20  
**Items:** 1  
**Gesamt-Deployment:** none


---

# Release v1.171.0

**Datum:** 2026-09-20  
**Items:** 2  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.10** — PULSE: Home view composition, navigation and responsive behavior (`none`)
- **STG-13.8** — PULSE: Home view chart cards (SoC, PV bands, intraday, balance, consumption, accuracy) (`none`)


---

# Release v1.170.0

**Datum:** 2026-09-20  
**Items:** 2  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.4** — PULSE: Transform library (pure HassEntity → ChartSeries ports, fixture-tested) (`none`)
- **STG-13.5** — PULSE: ECharts pulseTheme, TimeSeriesCard and BandChart components (`none`)


---

# Release v1.169.0

**Datum:** 2026-09-20  
**Items:** 2  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.2** — PULSE: Backend proxy (Fastify, HA WebSocket, roles, service gateway) (`none`)
- **STG-13.3** — PULSE: Frontend data layer (WS client, entity registry, store, formatting) (`none`)


---

# Release v1.168.1

**Datum:** 2026-09-20  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.155** — Accuracy-Karten: Phantom-Punkt für aktuellen Tag entfernen (extend_to) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.168.0

**Datum:** 2026-09-20  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-13.1** — PULSE: Scaffold ha-pulse subproject (app skeleton, tokens, app shell) (`none`)


---

# Release v1.167.4

**Datum:** 2026-09-19  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-4.154** — ApexCharts standard template: right-edge x-axis labels clipped (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.167.3

**Datum:** 2026-09-19  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-10.17** — Precipitation radar card: migrate picture card to picture-entity (HA 2026.9) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.167.2

**Datum:** 2026-09-19  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-12.49** — kvv-trip: stopfinder client swallows upstream errors — outages render as 'no results' (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.167.1

**Datum:** 2026-09-19  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-10.13** — dwd_radar_camera: DWD WMS endpoint returns HTTP 403 on image fetch (`none`)
- **STG-5.21** — Best-hour minimum-energy threshold: all-zero forecast produces a T1 artefact at 21:00 (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.167.0

**Datum:** 2026-09-19  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.151** — Saldo-zum-BoD-Chart: gelbe Ist-Linie mit gestrichelter Erwartungsfortsetzung (`yaml_reload`)

## Bugfixes

- **STG-2.406** — Charge-control runtime: phase downgrade to day after restart (lost phase anchor + frozen T2) (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.166.0

**Datum:** 2026-09-19  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.150** — Static check: validate dashboard !include paths against the deployment layout (`none`)

## Bugfixes

- **STG-6.49** — sensor.ha_config_deploy_overview attributes exceed the 16 KB recorder limit (17.6 KB) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.165.1

**Datum:** 2026-09-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.405** — Target timeline: collapse restart/boot transients and flip-flop islands (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.165.0

**Datum:** 2026-09-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.396** — Expose loadup_start provenance so load-up labels never claim a non-frozen T2 (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.164.0

**Datum:** 2026-09-18  
**Items:** 3  
**Gesamt-Deployment:** submodule_update

## Neue Features

- **STG-4.146a** — Design governance: fix violations in alphaess_battery_control_v2.yaml (ha-pv-config) (`yaml_reload, submodule_update`)
- **STG-4.146b** — Design governance: fix violations in consumption_forecast_dashboard_v2.yaml (`yaml_reload`)
- **STG-4.146c** — Design governance: register both v2 dashboards in MIGRATED_DASHBOARDS and deduplicate home.yaml charts (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `submodule_update`


---

# Release v1.163.0

**Datum:** 2026-09-18  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-6.47** — Process: enforce gate_preflight before every commit (pre-commit hook) (`none`)


---

# Release v1.162.5

**Datum:** 2026-09-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.403** — Hotfix: STG-2.402 import placement SyntaxError killed the integration (v1.162.4 outage) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.162.4

**Datum:** 2026-09-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.402** — Target timeline: use the runtime sensor (actually steered values) as the data source (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.162.3

**Datum:** 2026-09-17  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.401** — Target timeline: segment by visible label — one line per regime and displayed target (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.162.2

**Datum:** 2026-09-17  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.400** — Target timeline: segment on phase + targets only — T1/T2 become display annotations (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.162.1

**Datum:** 2026-09-17  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.399** — Target timeline: segment count exceeds cap on live data — quantize segment keys or raise cap (`core_restart`)
- **STG-6.48** — Fix CI: portable mtime lookup in check_repo_hygiene.sh (BSD stat breaks Linux runners) (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.162.0

**Datum:** 2026-09-17  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.398** — Charge-strategy card: ex-post timeline of the actually applied targets from the recorder (`core_restart`)

## Bugfixes

- **STG-2.397** — Charge-strategy card: render supergreen collapse path as one day target (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.161.4

**Datum:** 2026-09-17  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.134** — MOS dawn bias adds phantom generation on zero-irradiance night hours (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.161.3

**Datum:** 2026-09-17  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.394** — Fix AlphaESS modbus phase power registers L1-L3 (all read total register 161) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.161.2

**Datum:** 2026-09-17  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.395** — Charge-strategy card: use frozen T2 for time labels during load-up phase (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.161.1

**Datum:** 2026-09-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.132** — pv_forecast: coordinator teardown on config-entry reload leaks process pool, DB connections and bus listener (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.161.0

**Datum:** 2026-09-16  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-6.45** — Agent workspace guard: lease-lock and session-start protocol for the main checkout (`none`)
- **STG-6.46** — Hygiene alert: warn when the main checkout has uncommitted changes older than N hours (`none`)

## Bugfixes

- **STG-4.145** — Dead card: max_radiation_wm2 attribute never defined (PV Forecast V2 dashboards) (`yaml_reload`)
- **STG-5.23** — Remove continue-on-error from CI quality-gates job (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.160.1

**Datum:** 2026-09-15  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-8.56** — Remove Alexa integration and Nabu Casa dependencies (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.160.0

**Datum:** 2026-09-15  
**Items:** 1  
**Gesamt-Deployment:** submodule_update

## Neue Features

- **STG-2.393** — Charge-strategy card: clearer explanation texts and retrospective phase-end summary (`core_restart, submodule_update`)

## Erforderliche Schritte

1. `core_restart`
1. `submodule_update`


---

# Release v1.159.2

**Datum:** 2026-09-15  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.144** — Fix dynamic accuracy y-axis: column zero-baseline feeds 0 into min function; render daily accuracy as marker-only line series (`yaml_reload`)
- **STG-7.53** — ha_env: .env-Fallback auf Haupt-Checkout, damit Worktrees Token/URL fuer HA API nutzen koennen (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.159.1

**Datum:** 2026-09-15  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.50** — deploy_core: Rename/Loeschung bei Single-File-Projekten zielt auf neuen Zielpfad (DELETE_CONFLICT bzw. rm der neuen Datei) (`none`)


---

# Release v1.159.0

**Datum:** 2026-09-14  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-6.40** — Feature-Arbeit in Git-Worktrees statt nur Feature-Branch (`none`)

## Technisch

- **STG-4.54** — Energie-Dashboard V2: Cutover — Altdashboard zs7-energy abschalten (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.158.0

**Datum:** 2026-09-14  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.143** — Accuracy chart: dynamic y-axis (data range + buffer, hard bounds 0-100) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.157.0

**Datum:** 2026-09-14  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.140** — Accuracy chart: rolling raw/corrected accuracy curves + daily scatter points (PV & Home dashboard) (`core_restart, yaml_reload`)
- **STG-4.141** — Forecast-vs-Ist chart: additional corrected-forecast bar (PV dashboard) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.156.5

**Datum:** 2026-09-14  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.156.4

**Datum:** 2026-09-14  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-8.54** — iPhone umbenannt (divae-M4W99WY610): notify.mobile_app_iphone_bjorn durch divae-Service ersetzen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.156.3

**Datum:** 2026-09-14  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-9.9** — Shared recorder-read adapter in forecast_common encapsulating direct SQLite schema access (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.156.2

**Datum:** 2026-09-14  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.392** — alphaess_evaluation: add services.yaml for log_charge_control_event (`core_restart`)
- **STG-7.49** — Release pipeline: non-zero exit code and persisted log on deploy failure (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.156.1

**Datum:** 2026-09-14  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.156.0

**Datum:** 2026-09-14  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.231** — Charge-Control: Langzeit-Ereignis-Historie über 24er-Ringpuffer hinaus (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.155.6

**Datum:** 2026-09-13  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.301** — Min-SOC control: extract pure math and utility helpers (`core_restart`)
- **STG-2.302** — Min-SOC control: extract PV excess window search and multi-day reserve (`core_restart`)
- **STG-2.303** — Min-SOC control: extract night plan lifecycle (`core_restart`)
- **STG-2.304** — Min-SOC control: extract night log persistence and merging (`core_restart`)
- **STG-2.305** — Min-SOC control: decouple sensor into input resolution, storage and attribute builders (`core_restart`)
- **STG-2.306** — Min-SOC control: reorganize tests and update architecture docs (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.155.5

**Datum:** 2026-09-13  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-8.52** — Circulation pump: remove invalid entity_registry smoke check for utility meter (not registry-managed) (`none`)


---

# Release v1.155.4

**Datum:** 2026-09-13  
**Items:** 2  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.48** — zs7status: test_dashboard_registration_consistent fails — deploy path mismatch after HAOS-to-Docker migration (`none`)
- **STG-8.51** — Circulation pump: align project.yaml contract with live entity IDs (controller automation, daily energy sensor) (`none`)


---

# Release v1.155.3

**Datum:** 2026-09-13  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-4.27** — Energy-Dashboard: Intraday-Solar-Forecast auf DataUpdateCoordinator umstellen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.155.2

**Datum:** 2026-09-13  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-8.8** — Circulation pump: remove leftover hardcoded plug references after SmartPlug abstraction (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.155.1

**Datum:** 2026-09-13  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.389** — Charge strategy explanation: add target validity times (Day-Start/Day/Load-up apply at different times of day) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.155.0

**Datum:** 2026-09-13  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-8.50** — Presence dashboard section: readability, design conformance and confidence explainability (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.154.3

**Datum:** 2026-09-13  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-8.48** — Presence helpers lose runtime state on every HA restart (YAML initial wins over restore_state) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.154.2

**Datum:** 2026-09-13  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-8.46** — Presence source unavailable nightly (~23:30–04:00) — rolling baseline starved, SQL warning spam (`yaml_reload`)
- **STG-8.47** — Presence card: broken uplift entity reference + status label contradicts state machine (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.154.1

**Datum:** 2026-09-12  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-8.45** — Hotfix: presence detection wired to energy counter instead of live power sensor (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.154.0

**Datum:** 2026-09-12  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-8.41** — Presence detection from live power data: subproject scaffolding + detection core (`core_restart`)
- **STG-8.42** — Presence detection: sticky state machine, Bayesian confidence, away mode (`core_restart`)
- **STG-8.43** — Presence detection: admin-only dashboard card with feedback buttons (`core_restart`)
- **STG-8.44** — Presence detection: actionable push queries (active learning) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.153.2

**Datum:** 2026-09-12  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-10.14** — DWD WMS: decommissioned layer dwd:RX-Produkt durch Radar_wn-product_1x1km_ger ersetzen (`yaml_reload`)
- **STG-3.131** — Forecast-Trainingspools: ProcessPoolExecutor auf fork-Kontext pinnen (Python 3.14) (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.153.1

**Datum:** 2026-09-12  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-4.26** — Energy-Dashboard: SOC-Kurvenberechnung deduplizieren (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.153.0

**Datum:** 2026-09-12  
**Items:** 6  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.30** — PV-Forecast Dashboard V2: Skalierungsfaktor-Berechnung mit aktuellen Werten erklären (`none`)
- **STG-4.41** — Batterie-Steuerung Dashboard V2: Gesamt-Abnahme (Begriffs-Checkliste, README, Sichtprüfung) (`none`)
- **STG-8.10** — Circulation pump: deploy persistence script via tree deploy, remove stale manual setup docs (`yaml_reload`)

## Technisch

- **STG-3.41** — IntervalEvaluator: StateReaderService direkt injizieren und Coordinator-Typisierung verbessern (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.152.3

**Datum:** 2026-09-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-10.12** — DWD forecast sensors: forecast attribute empty due to Jinja loop scoping (STG-10.11 follow-up) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.152.2

**Datum:** 2026-09-12  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-10.10** — dwd_radar_camera: ModuleNotFoundError homeassistant.util.slug (inkompatibel mit aktueller HA-Core-Version) (`core_restart`)
- **STG-10.11** — sensor.dwd_forecast_json liefert leeren State ([]) seit >= 2026-08-31 (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.152.1

**Datum:** 2026-09-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.388** — Measured night-min SOC misses the post-sunrise discharge tail (window ends at sunrise) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.152.0

**Datum:** 2026-09-03  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.139** — Energy dashboard: rework day card 'Batterie & Prognose' around evening crossover (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.151.1

**Datum:** 2026-09-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.130** — PV forecast: freeze raw daily forecast at BOD anchor hour (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.151.0

**Datum:** 2026-09-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.387** — Supergreen hold-low: T1 lead time only when the in-phase surplus is insufficient (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.150.2

**Datum:** 2026-09-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.386** — Remove discharge-above-target mechanism from charge control runtime (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.150.1

**Datum:** 2026-09-02  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.138** — Home dashboard: explanation cards as separate sections (mobile fix) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.150.0

**Datum:** 2026-09-02  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.385** — Split resolution explanation into charge-strategy and night-low attributes (`core_restart`)

## Technisch

- **STG-4.137** — Home dashboard: explanation trio full-width, remove grid-state chip (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.149.6

**Datum:** 2026-09-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.384** — Supergrün phases_today must include today's elapsed phases (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.149.5

**Datum:** 2026-09-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.383** — StromGedacht state-code mapping wrong (1=gruen, not gelb) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.149.4

**Datum:** 2026-09-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.382** — Load-up why-sentence hides weather-buffer max fallback (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.149.3

**Datum:** 2026-09-02  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-4.136** — Home dashboard: thematic section order and desktop column balance (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.149.2

**Datum:** 2026-09-02  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.380** — Resolution card: supergreen collapse wording is contradictory (base P1 vs resolved P1, 'Unbekannte Auflösungsregel') (`core_restart`)
- **STG-2.381** — Readiness gate: tomorrow_weather_buffer:missing_recovery_time freezes the whole control on restored values (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.149.1

**Datum:** 2026-09-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.379** — Supergruen status sensor: entity_id gets device prefix under HA 2026.8 (contract broken) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.149.0

**Datum:** 2026-09-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.377** — Charge-Control: Halte-Niedrig (P1/T1) über StromGedacht-Supergrün-Phasen statt Best-Hour-Heuristik steuern (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.148.2

**Datum:** 2026-09-01  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.376** — Night residual realized measurement broken: load counter template omits battery flows (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.148.1

**Datum:** 2026-09-01  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.135** — Fix SoC-Verlauf Configuration error (scatter series rejected by apexcharts-card) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.148.0

**Datum:** 2026-09-01  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.134** — Rebuild Home dashboard as energy/PV monitoring page (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.147.4

**Datum:** 2026-09-01  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.375** — Night low-point: bound until-crossover scan to the coming night, honest late-PV-start wording (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.147.3

**Datum:** 2026-09-01  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.309** — Dynamic Min-SOC: guard against zero usable battery capacity (`core_restart`)

## Technisch

- **STG-2.250** — Dynamische MIN-SOC: Debugging entfernen (`core_restart`)
- **STG-2.360** — Night residual & plan curve: deferred gate-review findings (`core_restart`)
- **STG-8.30** — API Health: SmartPlug-Health auf SwitchBot-Cloud-Quellen ausrichten (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.147.2

**Datum:** 2026-09-01  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.133** — SoC-Verlauf chart: pass epoch-ms x values for SoC Ist/Plan series (ISO strings shift the trace ~2 h) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.147.1

**Datum:** 2026-08-31  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.372** — Night-min-SoC tracker: reconcile with recorder history at sunrise (missed 7.2 % dip) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.147.0

**Datum:** 2026-08-31  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.371** — Night low-point statements: separate clock-night from PV-crossover horizon on dark days (`core_restart`)

## Bugfixes

- **STG-4.132** — SoC-Verlauf chart: rename misleading \"Min-SoC Ist\" series and show measured night minimum (`core_restart`)
- **STG-5.22** — Fix red plan_curve_sensor tests on ha-pv-config main (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.146.6

**Datum:** 2026-08-31  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.353** — render_day_until_rule reads phantom phase2_soc_delta_pct key (silent 20.0 default) (`core_restart`)
- **STG-2.354** — charge_control_targets stuck in recomputing/helper_fallback after core restart (phase2_feasibility invalid_window) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.146.5

**Datum:** 2026-08-30  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.370** — min_soc_before_crossover: Plan curve ignores dynamic Min-SOC, floors at hardware UPS register (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.146.4

**Datum:** 2026-08-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-4.131** — Consumption dashboard broken: BOD line flat at 0 (midnight transient race) and profile charts read pruned table_rows (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.146.3

**Datum:** 2026-08-29  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.368** — Pessimistic night low point: today-side load source carries no P90 band (`core_restart`)
- **STG-2.369** — Night-min-SoC: past night shows measured actual, anchor no longer masks coming night (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.146.2

**Datum:** 2026-08-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.367** — Pessimistic night low point: read PV band from band-carrying daily sensors (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.146.1

**Datum:** 2026-08-29  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.130** — Hotfix: zs7 theme forced light mode — dark values into modes.dark (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.146.0

**Datum:** 2026-08-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.129** — Dual CUSUM drift: raw vs. scale-corrected forecast evaluation (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.145.0

**Datum:** 2026-08-29  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.366** — Show pessimistic (P10/P90) night low point alongside the mean scenario (`core_restart`)

## Bugfixes

- **STG-2.365** — Display consistency: unify morning-crossover scenario (mean vs P10), night labeling, and chart windows (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.144.0

**Datum:** 2026-08-28  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.362** — SOC plan curve: extend horizon to cover the coming night (`core_restart`)

## Bugfixes

- **STG-2.363** — Crossover/min-SOC sensors: cover morning-crossover bound year-round and flag truncated forecast data (`core_restart`)
- **STG-2.364** — Dynamic MIN-SOC: stabilize daytime-preview reserve ratchet (`core_restart`)
- **STG-3.127** — Forecast sensors: recorder pruning must not strip consumer-critical hourly series (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.143.1

**Datum:** 2026-08-27  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.361** — Dynamic MIN-SOC: morning spike from plan-deviation guard in the last partial bucket before the PV window (`core_restart`)
- **STG-4.129** — Nachtplan view: make the referenced night explicit and follow the night (`yaml_reload`)
- **STG-7.47** — Release notification: fix click action on iOS companion app (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.143.0

**Datum:** 2026-08-27  
**Items:** 5  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.358** — Load-up night buffer: measure nightly forecast residual (stage 1) (`core_restart`)
- **STG-2.359** — Control resolution explanation: include expected minimum SOC tonight (`core_restart`)
- **STG-7.46** — Release-Notification in der HA-Oberfläche (persistent_notification) (`none`)

## Bugfixes

- **STG-2.357** — SOC plan curve: align forecast series with the P3 mean scenario (`core_restart`)
- **STG-4.128** — Nachtplan view: night-scoped plan chart and readable stat cards (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.142.1

**Datum:** 2026-08-26  
**Items:** 2  
**Gesamt-Deployment:** submodule_update

## Bugfixes

- **STG-2.355** — Suppress day-start hold in helper_fallback (fallback must be passive, not grid-hold + PV export) (`core_restart, submodule_update`)
- **STG-2.356** — Resolution card must not label values 'Effektiv' while the control runs on helper_fallback (`core_restart, submodule_update`)

## Erforderliche Schritte

1. `core_restart`
1. `submodule_update`


---

# Release v1.142.0

**Datum:** 2026-08-25  
**Items:** 2  
**Gesamt-Deployment:** submodule_update

## Neue Features

- **STG-2.351** — Explanation sentences for charge-control targets (Load-up / Day / Day-Start) (`core_restart, submodule_update`)
- **STG-2.352** — Explanation sentence for dynamic MIN-SOC decisions (`core_restart, submodule_update`)

## Erforderliche Schritte

1. `core_restart`
1. `submodule_update`


---

# Release v1.141.3

**Datum:** 2026-08-25  
**Items:** 1  
**Gesamt-Deployment:** submodule_update

## Bugfixes

- **STG-2.349** — Night ramp monotonicity guard: Min-SOC must not jump up around midnight (`core_restart, submodule_update`)

## Erforderliche Schritte

1. `core_restart`
1. `submodule_update`


---

# Release v1.141.2

**Datum:** 2026-08-24  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.127** — ZS7 Energy: PV-Start SoC und Uhrzeit an SoC-Plan-Kurve ausrichten (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.141.1

**Datum:** 2026-08-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.348** — Load-up strategy: mean-based night integral + configurable kWh buffer instead of P90 dependence (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.141.0

**Datum:** 2026-08-24  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.347** — Capacity estimate: persist aggregated statistics in HA Store beyond recorder retention (`core_restart`)
- **STG-4.126** — Battery control dashboard: expose Recovery-SoC input on the main view Steuerung card (`yaml_reload`)

## Bugfixes

- **STG-2.346** — Capacity estimate: aggregate long intervals instead of per-tick micro-intervals (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.140.1

**Datum:** 2026-08-23  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.345** — Crossover Forecast: morgiger Cross-over wird nicht berechnet (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.140.0

**Datum:** 2026-08-23  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.62** — House Consumption Forecast: Direkten SQLite-Zugriff absichern oder ersetzen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.139.0

**Datum:** 2026-08-23  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.65** — House Consumption Forecast: Intraday-Korrektur stundenweise differenzieren (`core_restart`)
- **STG-3.66** — House Consumption Forecast: Modellpersistenz einfuehren (`core_restart`)
- **STG-3.69** — House Consumption Forecast: Interaktionsterme fuer Wetter- und Zeitfeatures (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.138.0

**Datum:** 2026-08-23  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.6** — PV-Forecast: Neighbor-Match Detail für stündliche Vorhersagen (`core_restart`)
- **STG-3.64** — House Consumption Forecast: Quantile kalibrieren (`core_restart`)
- **STG-3.77** — PV-Forecast: Quantile kalibrieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.137.6

**Datum:** 2026-08-23  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-5.16** — Fix pre-existing red test test_excluded_samples_reduce_evaluated_count (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.137.5

**Datum:** 2026-08-23  
**Items:** 1  
**Gesamt-Deployment:** submodule_update

## Bugfixes

- **STG-2.344** — Dynamic MIN-SOC: stop oscillation at evening cross-over and morning load-up (`core_restart, submodule_update`)

## Erforderliche Schritte

1. `core_restart`
1. `submodule_update`


---

# Release v1.137.4

**Datum:** 2026-08-23  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.124** — Historie view: fix 'Tage im Detail' table overflow and smartphone chart clipping (`yaml_reload`)
- **STG-4.125** — Forecast vs Ist per day: align bar timestamps so daily pairs group correctly (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.137.3

**Datum:** 2026-08-23  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.125** — Restore 14-day quality metrics (MAE/Bias/Drift) zeroed by over-strict anomaly day exclusion (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.137.2

**Datum:** 2026-08-22  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.137.1

**Datum:** 2026-08-22  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.340** — Load-up deficit feedback: gate-review low findings (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.137.0

**Datum:** 2026-08-22  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.335** — Clamp charge-control dispatch discharge to the dynamic MIN-SOC floor + margin (`core_restart`)

## Bugfixes

- **STG-2.334** — Plan-curve simulation drifts below the safety floor in dark spells (no grid-hold model) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.136.0

**Datum:** 2026-08-22  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.339** — Load-up T2: feed back realized surplus deficit (intraday actuals) (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.135.1

**Datum:** 2026-08-21  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.320** — Load-up freeze locks P2/T2 to manual helper defaults instead of computed values (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.135.0

**Datum:** 2026-08-21  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.323** — Multi-day reserve underestimates when the over-next PV window is beyond the 48 h horizon (`core_restart`)
- **STG-2.328** — Reserve-maximizing night floor: dynamic headroom cap instead of fixed 60 % strategy max (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.134.1

**Datum:** 2026-08-21  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.319** — P3 weather-buffer uplift no longer affects the effective load-up target (STG-4.69 side effect) (`core_restart`)
- **STG-2.322** — Night-plan revision ignores PV window start shifts (only energy is compared) (`core_restart`)
- **STG-2.330** — Late-day guard weather-buffer branch can hold a legitimately computed strategy max (`core_restart`)
- **STG-2.331** — Morning-crossover consumer should apply the absolute cap when sunrise is unavailable (`core_restart`)
- **STG-2.332** — Plan-curve simulation ignores the configurable safety fallback (STG-2.326) (`core_restart`)

## Dokumentation

- **STG-2.329** — Dashboard help text still describes the removed lead-release ramp (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.134.0

**Datum:** 2026-08-21  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.326** — Configurable winter floor for the no_excess_window safety path (`core_restart`)

## Bugfixes

- **STG-2.321** — Late-day guard is inert with the default load-up helper (105) and untested for winter sunsets (`core_restart`)
- **STG-2.324** — Morning-crossover gap: source drops crossings after 12:00 while the lag guard allows sunrise+6h (`core_restart`)

## Technisch

- **STG-2.327** — Cleanup: dead lead-release constants and battery-doc drift from the winter analysis (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.133.1

**Datum:** 2026-08-20  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.123** — Fix live-acceptance UX findings on view berechnung-steuerung (STG-4.121 follow-up) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.133.0

**Datum:** 2026-08-20  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.121** — Radical rework of view 'berechnung-steuerung' per concept §3 (structure, Mushroom/Sections, reason lines) (`yaml_reload`)
- **STG-4.122** — Day-timeline chart with phase/crossover markers (ApexCharts standard template) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.132.2

**Datum:** 2026-08-20  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.314** — Separate manual helpers for Ziel-SoC Day-Start vs. Tag and T1 vs. T2 in resolution + dashboard (`core_restart, yaml_reload`)

## Technisch

- **STG-2.315** — Helper/sensor cleanup: legacy dispatch duplicates, dead Verbrauchsmodell config, dead freeze texts (`yaml_reload`)
- **STG-2.316** — Consolidate magic numbers and defaults into single source of truth (constants.py) (`core_restart`)
- **STG-2.317** — Align T1 naming with dashboard_terminology.md (entity + card labels) (`yaml_reload`)

## Dokumentation

- **STG-2.313** — Clarify P1/T1 as live hold-low control inputs (docs + presentation) (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.132.1

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.45** — Release pipeline: commit submodule artifacts before remote-ahead rebase (`none`)


---

# Release v1.132.0

**Datum:** 2026-08-13  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-7.43** — Release lock on the deploy host against concurrent release pipelines (`none`)

## Bugfixes

- **STG-3.124** — Write bootstrap CSV with 0644 permissions so deploy backups stay readable (`core_restart`)
- **STG-5.15** — Fix test_dashboard_registration_consistent: missing host-to-container path normalization (`none`)
- **STG-5.17** — Fix red test test_dashboard_registration_consistent (ha-dashboard-system-info) (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.131.2

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.120** — Pump status chart: reduce graph span to 6h for readable resolution (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.131.1

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.119** — Pump status chart: render binary states as stepline, not smooth ramps (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.131.0

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-7.42** — Push notification to iPhone/Watch after successful release deploy (`none`)


---

# Release v1.130.2

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.118** — Pump status chart stuck on Loading (update_interval regression) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.130.1

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.123** — Config entry import ignores YAML changes (stale ac_entities) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.130.0

**Datum:** 2026-08-13  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-9.10** — state_class/device_class und availability für YAML-Energie- und Template-Sensoren nachrüsten (`yaml_reload`)

## Bugfixes

- **STG-8.38** — Circulation pump: false no-power alert with cloud plug + apexcharts config error on pump status chart (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.129.3

**Datum:** 2026-08-13  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-8.36** — AC plugs: switch measurement from SwitchBot BLE to SwitchBot Cloud (`yaml_reload`)
- **STG-8.37** — Circulation pump: switch measurement and control from SwitchBot BLE to SwitchBot Cloud (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.129.2

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-4.111** — System dashboard: Zirkulation and Status views design-system compliance (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.129.2

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-4.111** — System dashboard: Zirkulation and Status views design-system compliance (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.129.1

**Datum:** 2026-08-13  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-12.47** — kvv_trip: POI and locality searches find no connection — wrong EFA type mapping (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.129.0

**Datum:** 2026-08-12  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.45** — Show realtime delays and actual departure time in the trip display (`core_restart, yaml_reload`)

## Bugfixes

- **STG-12.46** — kvv-search-card: fix click-through from suggestion dropdown to favourites and add keyboard navigation (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.128.0

**Datum:** 2026-08-12  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.44** — Query 6 connections and hide alternatives no longer reachable due to initial walking time (`core_restart`)

## Bugfixes

- **STG-12.43** — kvv-cards: permanent fix for the kvv-base.js load-order race (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.127.1

**Datum:** 2026-08-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-12.42** — kvv trip search / kvv-search-card: follow-up review and hardening after STG-12.37-12.41 (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.127.0

**Datum:** 2026-08-12  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.41** — kvv-search-card: expandable alternatives in the same style as the main connection (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.126.2

**Datum:** 2026-08-12  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-12.40** — kvv-search-card: favourites cannot be deleted (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.126.1

**Datum:** 2026-08-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-12.39** — kvv_trip search: filter or mark connections unreachable due to origin footpath (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.126.0

**Datum:** 2026-08-12  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.38** — kvv-search-card: rework connection detail view per itinerary UX best practices (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.125.0

**Datum:** 2026-08-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.37** — kvv_trip: expose line headsign and departure platform in search legs (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.124.0

**Datum:** 2026-08-11  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.28** — Location favourites: storage and management (`core_restart`)
- **STG-12.29** — Connection favourites (`core_restart`)
- **STG-12.30** — Hardening and documentation for trip planner rollout (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.123.8

**Datum:** 2026-08-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-12.36** — Fix kvv_trip/search datetime schema to accept string input (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.123.7

**Datum:** 2026-08-10  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-12.35** — Fix kvv-search-card datetime payload type for kvv_trip/search (`none`)


---

# Release v1.123.6

**Datum:** 2026-08-10  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-12.34** — Fix kvv-search-card losing focus after every keystroke (`none`)


---

# Release v1.123.5

**Datum:** 2026-08-10  
**Items:** 1  
**Gesamt-Deployment:** none


---

# Release v1.123.4

**Datum:** 2026-08-10  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-12.33** — Fix search inputs still not accepting keystrokes after STG-12.31 (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.123.3

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-12.31** — Fix origin/destination input fields in kvv-search-card (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.123.2

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.122** — Keep daily forecast history metrics visible for anomaly-excluded days (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.123.1

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.117** — PV Forecast V2 Historie-View shows undefined for anomaly-excluded days (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.123.0

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.27** — New dashboard view 'Verbindungssuche' (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.122.0

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.26** — Render search results in prototype style (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.121.0

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.25** — kvv-search-card: input form with autocomplete (`core_restart, yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.120.0

**Datum:** 2026-08-09  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.24** — Ensure destination footpath is parsed and displayed (`core_restart`)

## Bugfixes

- **STG-5.14** — Fix pytest conftest name collision between ha-kvv-trip and ha-house-consumption-forecast (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.119.0

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.23** — Dynamic trip service kvv_trip.search (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.118.0

**Datum:** 2026-08-09  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.22** — Stopfinder wrapper in kvv_trip (`merge stopfinder wrapper to main, emergency deploy ha-kvv-trip-component`)
- **STG-8.27** — SmartPlug abstraction: add templates and input_selects (`core_restart`)

## Technisch

- **STG-8.9** — Zirkulationspumpe: Zeitfenster-Logik zusammenfuehren und Templates robust machen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`
1. `emergency deploy ha-kvv-trip-component`
1. `merge ADR to main`
1. `merge stopfinder wrapper to main`


---

# Release v1.118.0

**Datum:** 2026-08-09  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.22** — Stopfinder wrapper in kvv_trip (`merge stopfinder wrapper to main, emergency deploy ha-kvv-trip-component`)
- **STG-8.27** — SmartPlug abstraction: add templates and input_selects (`core_restart`)

## Technisch

- **STG-8.9** — Zirkulationspumpe: Zeitfenster-Logik zusammenfuehren und Templates robust machen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`
1. `emergency deploy ha-kvv-trip-component`
1. `merge stopfinder wrapper to main`
1. `merge ADR to main`


---

# Release v1.117.0

**Datum:** 2026-08-09  
**Items:** 5  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.119** — Forecast quality metrics: exclude data gap periods from MAE, drift and skill calculations (`core_restart`)

## Bugfixes

- **STG-7.40** — Deploy inventory: add missing dwd_radar_camera custom component (`core_restart`)
- **STG-8.18** — Circulation pump: power sensor returns invalid 'unavailable' state for numeric sensor (`yaml_reload`)

## Technisch

- **STG-1.13** — Custom components: attach devices via config entry to avoid HA 2027.8 deprecation (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.116.3

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.121** — PV Forecast: anomaly filtering removes all training data (training_failed) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.116.1

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.41** — Fix PV forecast dashboard smoke test container path (`none`)


---

# Release v1.116.0

**Datum:** 2026-08-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.117** — PV Forecast: exclude recorder data gaps from training and backtesting (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.115.0

**Datum:** 2026-08-09  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.118** — House Consumption Forecast: exclude recorder data gaps from training and backtesting (`core_restart`)

## Bugfixes

- **STG-4.113** — Frontend: fix duplicate Mushroom custom element registration (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.114.0

**Datum:** 2026-08-08  
**Items:** 7  
**Gesamt-Deployment:** submodule_update

## Neue Features

- **STG-1.12** — Shared recorder gap and recovery-artifact detection and annotation utility (`core_restart`)
- **STG-7.34** — HAOS-to-Docker migration: replace ha CLI with docker commands in deploy_verify (`none`)

## Technisch

- **STG-7.33** — HAOS-to-Docker migration: SSH target and central remote config root (`none`)

## Dokumentation

- **STG-7.36** — HAOS-to-Docker migration: update docs, prompts and rules for the Docker host (`none`)

## Erforderliche Schritte

1. `core_restart`
1. `submodule_update`


---

# Release v1.113.1

**Datum:** 2026-08-08  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.310** — Night-log 'Puffer' column shows pv_buffer_kwh instead of crossover_buffer_kwh (`core_restart`)
- **STG-2.311** — MIN-SOC floor reaches 5% before the crossover buffer is consumed (`core_restart`)
- **STG-2.312** — Morning MIN-SOC spike near PV crossover leaves battery underutilised (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.113.0

**Datum:** 2026-08-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.308** — Dynamic Min-SOC: replace early target release with backward staircase from crossover (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.112.3

**Datum:** 2026-08-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-12.20** — KVV Trip API returns mojibake for umlauts in stop/address names (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.112.2

**Datum:** 2026-08-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.307** — Min-SOC plan-deviation floor guard uses wrong trajectory deadline (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.112.1

**Datum:** 2026-08-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-12.19** — KVV Trip sensor shows stale trip data / past departures (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.112.0

**Datum:** 2026-08-06  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.17** — Mobility dashboard: use home-adjacent stop as trip origin instead of Hagsfeld Bahnhof (`yaml_reload`)

## Technisch

- **STG-4.110** — System dashboard design-system compliance (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.111.1

**Datum:** 2026-08-06  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.116** — Use continuous rolling consumption forecast in dynamic Min-SOC (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.111.0

**Datum:** 2026-08-06  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.115** — Expose continuous rolling consumption forecast for Min-SOC consumption (`core_restart`)

## Bugfixes

- **STG-3.114** — Fix midnight rollover jump in remaining consumption forecast (`none`)
- **STG-4.108** — Fix undefined values in PV Forecast 'Stunden im Detail' flex-table (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.110.0

**Datum:** 2026-08-06  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.300** — Dynamic Min-SOC: replace average-load JIT ramp with backward-integrated consumption ramp (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.109.1

**Datum:** 2026-08-05  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.107** — Fix ZS7 ApexCharts live rendering: token colors, dual-axis, PV hourly table (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.109.0

**Datum:** 2026-08-05  
**Items:** 4  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.97** — Home dashboard: new unified entry view (chips, hero, topic tiles, today) (`yaml_reload`)

## Bugfixes

- **STG-5.13** — CI fix: skip test_backtest_loadup_margin when private ha-pv-config submodule is not checked out (`none`)

## Technisch

- **STG-4.98** — Energy dashboard migration to ZS7 design system (`yaml_reload`)
- **STG-4.99** — PV forecast dashboard migration: remove markdown UI, unify charts (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.108.0

**Datum:** 2026-08-05  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.100** — DWD weather dashboard migration to ZS7 design system (`yaml_reload`)

## Technisch

- **STG-4.73** — PV-Forecast-Dashboards konsolidieren (3→1), Confidence-Score zentralisieren, unique_id-Mismatch fixen (`yaml_reload`)

## Dokumentation

- **STG-4.96** — Icon and terminology mapping as binding reference (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.107.1

**Datum:** 2026-08-05  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.299** — Night Min-SOC: SOC-referenced floor release + fix midnight PV-triggered re-anchor (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.107.0

**Datum:** 2026-08-04  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.298** — Load-up safety margin: backtest-based calibration (follow-up STG-2.296) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.106.1

**Datum:** 2026-08-04  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.297** — Night plan consumption revision: structural shrink of future-only forecast series triggers false mid-night re-anchors (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.106.0

**Datum:** 2026-08-03  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.15** — Wire kvv-cards Lovelace resource registration into deploy/verify flow (`yaml_reload`)
- **STG-12.16** — KVV cards polish: alternatives parity, S-Bahn color, notices off, short platform, remove camera monitor (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.105.0

**Datum:** 2026-08-03  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.14** — Mobilität dashboard: KVV-inspired rework of departure board and next connections (ZS7-DS compliant) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.104.0

**Datum:** 2026-08-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.296** — Load-up start (T2): crossover deadline + calibrated safety margin (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.103.1

**Datum:** 2026-08-03  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-12.13** — Mobilität view: reference implementation of Desktop Composition Rules (`yaml_reload`)

## Dokumentation

- **STG-4.104** — Desktop Composition Rules for sections views (ZS7-DS foundation) (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.103.0

**Datum:** 2026-08-02  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.101** — ÖPNV dashboard migration to ZS7 design system (`yaml_reload`)

## Technisch

- **STG-4.102** — Consolidate system info, circulation pump and ZS7 status into one admin view (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.102.0

**Datum:** 2026-08-02  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.95** — ApexCharts standard template with house palette as shared YAML anchor (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.101.0

**Datum:** 2026-08-02  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.94** — zs7 theme: central theme file with all design tokens (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.100.0

**Datum:** 2026-08-02  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-12.12** — Next reachable Hagsfeld Bahnhof → Karlsruhe Marktplatz connection with transfer info on the ÖPNV dashboard (`yaml_reload`)
- **STG-2.230** — Charge-Control: Separater T1-Override (Tagesstart-Fensterende) im Manual Override (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.99.5

**Datum:** 2026-08-02  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-1.10** — forecast_common open_meteo_client: inflight-dedupe waiter-timeout race fix (`core_restart`)
- **STG-1.11** — ThreadLocalDatabase: close untracked connection on non-sqlite3 init failure (`core_restart`)
- **STG-3.112** — PV-Forecast: weather archive DB into project deploy tree (mirror of STG-3.29) (`core_restart`)
- **STG-3.29** — PV-Forecast: History-DB in Deploy-Bereich verschieben und V2-Sensoren haerten (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.99.4

**Datum:** 2026-08-01  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-1.9** — ha-forecast-common: gemeinsame SQLite-Connection-Basisklasse (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.99.3

**Datum:** 2026-08-01  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-1.8** — ha-forecast-common: open_meteo_client.py zentralisieren (Divergenz aufloesen) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.99.2

**Datum:** 2026-08-01  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-8.15** — api_health: stale entity sensor.api_health_overall vs live _2 — registry cleanup (`none`)

## Technisch

- **STG-1.6** — ha-forecast-common: Subprojekt scaffolden + state_repository/startup migrieren (`core_restart`)
- **STG-1.7** — ha-forecast-common: recorder_utils.py migrieren (3 Diff-Zeilen aufloesen) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.99.1

**Datum:** 2026-08-01  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.295** — alphaess_evaluation renderers: 8 computed values never wired into output (suspected latent bugs) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.99.0

**Datum:** 2026-08-01  
**Items:** 2  
**Gesamt-Deployment:** none

## Neue Features

- **STG-7.29** — Release/Deploy guard: enforce merged and origin-synced main state (`none`)

## Bugfixes

- **STG-7.30** — Investigate frozen HA core log stream after core restarts (docker/journald pipeline) (`none`)


---

# Release v1.98.3

**Datum:** 2026-08-01  
**Items:** 2  
**Gesamt-Deployment:** none

## Technisch

- **STG-6.34** — Ruff-Rollout in Submodule: eigene [tool.ruff]-Config und Baseline pro Submodul (`none`)
- **STG-6.39** — Ruff rollout superproject cleanup: drop submodule excludes, optional per-submodule pre-commit configs (`none`)


---

# Release v1.98.2

**Datum:** 2026-08-01  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.111** — Intraday correction factor is dropped at midnight — extend to tomorrow with decay (`core_restart`)

## Technisch

- **STG-6.38** — Ruff rollout in submodule ha-pv-config: config and baseline fix (~216 findings) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.98.1

**Datum:** 2026-08-01  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-6.37** — Ruff rollout in submodule ha-dashboard-system-info: config, baseline fixes, PEP-695 type-alias decision (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.98.0

**Datum:** 2026-08-01  
**Items:** 2  
**Gesamt-Deployment:** none

## Neue Features

- **STG-6.35** — CI robustness: avoid silent coverage gaps (project scoping, tool versions) (`none`)

## Technisch

- **STG-6.36** — Ruff rollout in submodule ha-dashboard-zs7status: own [tool.ruff] config and baseline check (`none`)


---

# Release v1.97.0

**Datum:** 2026-08-01  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.11** — Alexa-triggerbares Script für ÖPNV-Abfahrtsansage (`yaml_reload`)
- **STG-6.28** — Minimal-CI: GitHub Action mit pytest und ruff (`none`)

## Dokumentation

- **STG-6.31** — Sync repo topology documentation with actual subproject set (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.96.0

**Datum:** 2026-08-01  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.10** — Morning TTS departure announcement on the kitchen speaker (`yaml_reload`)
- **STG-12.9** — Push notification on delays at the Hagsfeld stop (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.95.0

**Datum:** 2026-08-01  
**Items:** 2  
**Gesamt-Deployment:** none

## Neue Features

- **STG-12.5** — Configure walking time and line/destination filters for the Hagsfeld stop (`none`)


---

# Release v1.94.1

**Datum:** 2026-07-31  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-12.8** — Fix delay-banner list rendering and camera card cropping/overlay on the ÖPNV dashboard (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.94.0

**Datum:** 2026-07-31  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.3** — Enable departure board camera entity and add classic station display to the dashboard (`yaml_reload`)
- **STG-12.4** — Add disruption and punctuality information to the ÖPNV dashboard (`yaml_reload`)
- **STG-6.27** — Ruff konfigurieren und durchsetzen: [tool.ruff], Baseline-Fix, pre-commit-Framework (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.93.1

**Datum:** 2026-07-31  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-12.7** — Fix invalid Lovelace dashboard key 'oepnv' (HA requires a hyphen in YAML dashboard keys) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.93.0

**Datum:** 2026-07-31  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.1** — Scaffold ha-dashboard-oepnv subproject with departure board for Hagsfeld Bahnhof (`yaml_reload`)
- **STG-12.2** — Evaluate and install openpublictransport-card Lovelace card for the departure board (`yaml_reload`)

## Bugfixes

- **STG-7.28** — release_pipeline.py: git push fails from detached-HEAD worktrees (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.93.0

**Datum:** 2026-07-31  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-12.1** — Scaffold ha-dashboard-oepnv subproject with departure board for Hagsfeld Bahnhof (`yaml_reload`)
- **STG-12.2** — Evaluate and install openpublictransport-card Lovelace card for the departure board (`yaml_reload`)

## Bugfixes

- **STG-7.28** — release_pipeline.py: git push fails from detached-HEAD worktrees (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.92.0

**Datum:** 2026-07-31  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.53** — Energie-Dashboard V2: Gesamt-Abnahme (Checkliste, README, Sichtprüfung) (`yaml_reload`)

## Bugfixes

- **STG-4.81** — PV-Forecast Dashboard V2: freshness templates reference non-existent attribute generated_at (`core_restart`)

## Technisch

- **STG-2.236** — MIN-SOC-Helper-Leselogik in Sensoren zusammenführen (DRY) (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.92.0

**Datum:** 2026-07-31  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.53** — Energie-Dashboard V2: Gesamt-Abnahme (Checkliste, README, Sichtprüfung) (`yaml_reload`)

## Bugfixes

- **STG-4.81** — PV-Forecast Dashboard V2: freshness templates reference non-existent attribute generated_at (`core_restart`)

## Technisch

- **STG-2.236** — MIN-SOC-Helper-Leselogik in Sensoren zusammenführen (DRY) (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.91.0

**Datum:** 2026-07-31  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.109** — PV Forecast: publish period-band start/date metadata so consumers can validate freshness (`core_restart`)

## Bugfixes

- **STG-2.294** — Dynamic MIN-SOC: transient 15-min-forecast gaps write safety value 10 to hardware (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.90.0

**Datum:** 2026-07-31  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.282** — Battery Control: use period-level net (PV - Load) uncertainty band instead of summed P10/P90 (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.89.3

**Datum:** 2026-07-31  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.292** — Min-SOC: implausible far-future morning crossover strands controller in inactive (24h window cap gap) (`core_restart`)
- **STG-2.293** — Crossover-Forecast: morning-crossover Attribut rutscht nach Mitternacht auf ~now+18h (sliding evening timestamp) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.89.2

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.291** — Dynamic MIN-SOC: post-start publish grace against restart-transient mode flapping (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.89.1

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-4.88** — Consumption-Forecast-Dashboard V2: cutover — migrate/retire old dashboard consumption-forecast (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.89.0

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.93** — Consumption-Forecast-Dashboard V2: remove 'Feature-Einfluss heute' chart card (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.88.0

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-4.87** — Consumption-Forecast-Dashboard V2: overall acceptance (checklist, README, visual inspection) (`none`)


---

# Release v1.87.2

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.92** — PV-Forecast dashboards: scatter 'Forecast vs Ist' renders years on x-axis (plotly date-axis default) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.87.2

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.92** — PV-Forecast dashboards: scatter 'Forecast vs Ist' renders years on x-axis (plotly date-axis default) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.87.1

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.92** — PV-Forecast dashboards: scatter 'Forecast vs Ist' renders years on x-axis (plotly date-axis default) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.87.1

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** none


---

# Release v1.87.0

**Datum:** 2026-07-30  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.83** — Consumption-Forecast-Dashboard V2: view 'Heute' (KPI band and intraday chart) (`yaml_reload`)
- **STG-4.84** — Consumption-Forecast-Dashboard V2: view 'Ausblick' (tomorrow, day after tomorrow, next 24 h) (`yaml_reload`)
- **STG-4.85** — Consumption-Forecast-Dashboard V2: view 'Modell-Labor' (model health and quality) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.86.0

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.91** — PV-Forecast-Dashboard V2: use period-level P10/P90 attributes in summaries and score card (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.85.0

**Datum:** 2026-07-30  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-2.290** — Offline backtest: period bands and PV-minus-Load net band for battery reserve sizing (`none`)
- **STG-4.82** — Consumption-Forecast-Dashboard V2: scaffold and registration (consumption-forecast-v2) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.84.5

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.107** — Consumption forecast: minimum qualified neighbor days for interval period bands (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.84.4

**Datum:** 2026-07-30  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.289** — Min-SOC: 5,5h Dauer-inactive mit gesunden Inputs — inactive-Diagnostik recorden + Fenster-Fallback härten (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.84.3

**Datum:** 2026-07-29  
**Items:** 8  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.287** — Min-SOC: Evening-Crossover-Quelle zeigt auf falsche Entität — NightPlan-Anker seit 2026-07-24 inaktiv (`core_restart`)
- **STG-2.288** — Min-SOC: inactive-Zyklen vergiften die Dämpfungsreferenz (Fallback 10 % landet auf der Hardware) (`core_restart`)
- **STG-3.84** — HA Startzeit optimieren: Modbus-Integration verzoegert initialisieren (`core_restart`)

## Bugfixes

- **STG-4.58** — Energie-Dashboard V2: View Prognose — Layout verbessern (`yaml_reload`)
- **STG-4.59** — Energie-Dashboard V2: View Verlauf — Layout verbessern (`yaml_reload`)
- **STG-4.60** — Energie-Dashboard V2: View Details — Layout verbessern (`yaml_reload`)
- **STG-4.61** — Energie-Dashboard V2: View Einstellungen — Layout verbessern (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.84.2

**Datum:** 2026-07-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.106** — AC live status in consumption forecast dashboard is up to 30 min stale (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.84.0

**Datum:** 2026-07-29  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.285** — Battery Control: shadow-mode dashboard page to compare legacy and period-level net band strategies (`yaml_reload`)

## Bugfixes

- **STG-7.27** — Release pipeline: failed deploys record fallback projects and hide the real failure (`none`)

## Bugfixes

- **STG-4.57** — Energie-Dashboard V2: View Übersicht — Layout verbessern (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.84.1

**Datum:** 2026-07-27  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.286** — Dynamischer MIN-SOC: Nachtplan um Fensterstart und Netto-Verbrauch erweitern (Rest-Zackenmuster) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.84.0

**Datum:** 2026-07-26  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.103** — Forecast bands: rolling coverage evaluation for hourly and period P10/P90 (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.83.7

**Datum:** 2026-07-26  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.102** — Forecasts: prevent zero-width band on exact k-NN match (`core_restart`)
- **STG-3.105** — PV Forecast: period bands miscalibrated for partial-day windows (coverage scaling) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.83.6

**Datum:** 2026-07-26  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.100** — PV Forecast: compute window/day P10-P90 bands from neighbor period sums (`core_restart`)
- **STG-3.101** — Consumption Forecast: compute total and period bands from per-neighbor component sums (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.83.5

**Datum:** 2026-07-26  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.281** — Dynamischer MIN-SOC: Nachtprotokoll laeuft ueber 1,5 Tage (stale Evening-Crossover-Anker) (`core_restart`)
- **STG-2.283** — Dynamischer MIN-SOC: Finales Ziel im Nachtpfad am Nachtplan ankern (Zackenmuster) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.83.4

**Datum:** 2026-07-25  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.80** — ZS7 Energy Dashboard: apexcharts strict validation rejects column_span (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.83.3

**Datum:** 2026-07-25  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.79** — ZS7 Energy Dashboard: apexcharts cards reject top-level 'title' key (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.83.2

**Datum:** 2026-07-25  
**Items:** 5  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.74** — ZS7 Energy Dashboard: date picker does not update diagrams (`yaml_reload`)
- **STG-4.75** — ZS7 Energy Dashboard: technical statistic names in energy graph legend (`none`)
- **STG-4.76** — ZS7 Energy Dashboard: 'Configuration error' card on Verlauf view (`yaml_reload`)
- **STG-4.77** — ZS7 Energy Dashboard: PV production chart plots cumulative sensor, forecast flat (`yaml_reload`)
- **STG-4.78** — ZS7 Energy Dashboard: markdown tables on Details view not rendered (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.83.1

**Datum:** 2026-07-25  
**Items:** 5  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.279** — Untersuchung: Modbus-Sensor-Teilmenge (pvcontrol/local/dispatch) dauerhaft unavailable (`yaml_reload`)
- **STG-7.26** — Deploy: Dev-Artefakte (.venv, Symlinks) aus Projektquellen ausschließen und Fehlschlag sichtbar machen (`none`)

## Dokumentation

- **STG-6.30** — Enforce English for all new project documentation and communication (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.83.1

**Datum:** 2026-07-25  
**Items:** 5  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.279** — Untersuchung: Modbus-Sensor-Teilmenge (pvcontrol/local/dispatch) dauerhaft unavailable (`yaml_reload`)
- **STG-7.26** — Deploy: Dev-Artefakte (.venv, Symlinks) aus Projektquellen ausschließen und Fehlschlag sichtbar machen (`none`)

## Dokumentation

- **STG-6.30** — Enforce English for all new project documentation and communication (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.83.0

**Datum:** 2026-07-25  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.280** — Bias-Korrektur auch auf Stundenkurven der Verbrauchsprognose anwenden (`core_restart`)
- **STG-6.29** — Post-Deploy-Verifikation durch unabhängigen Agenten etablieren (Workflow + Verdict-Datei + Findings-Check bei Arbeitsaufnahme) (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.82.0

**Datum:** 2026-07-25  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.278** — alphaess_evaluation: auf bias-korrigierte Consumption-Forecast-Sensoren umstellen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.81.0

**Datum:** 2026-07-24  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.97** — Consumption Forecast: AC-Aktiv-Features aus Leistungsschwelle statt Switch-State ableiten (`core_restart`)
- **STG-3.98** — Consumption Forecast: gleitende 14d-Bias-Korrektur auf today/tomorrow-Prognosen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.80.1

**Datum:** 2026-07-24  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.272** — Exception-Handling: spezifische Exceptions fangen, available=False statt Scheinwerte (`core_restart`)
- **STG-2.274** — Stabile unique_id in alphaess_evaluation und intraday_solar_forecast (entkoppelt vom Anzeigenamen) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.80.0

**Datum:** 2026-07-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.96** — Consumption Forecast: training_days auf ~400 erhöhen und kNN-Performance auf Raspi verifizieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.79.0

**Datum:** 2026-07-24  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.94** — Consumption Forecast: Bootstrap-CSV aus Wechselrichter-Export befüllen (380 Tage Historie) (`core_restart`)
- **STG-3.95** — Consumption Forecast: History-Archiver (Recorder → Bootstrap-CSV, täglich, idempotent) (`core_restart`)

## Technisch

- **STG-2.271** — Thread-Safety: hass.states-Zugriffe aus Executor-Threads in AlphaESS-Sensoren entfernen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.78.2

**Datum:** 2026-07-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.276** — Charge-Control: Phase-1-Halte-Niedrig geht nach HA-Restart irreversibel verloren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.78.1

**Datum:** 2026-07-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.277** — Day-Start-Phase (Halte-Niedrig) in Plankurve und Phasen-Tabelle darstellen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.78.0

**Datum:** 2026-07-24  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.273** — Manifeste vervollständigen: iot_class, integration_type, requirements; Version an Release koppeln (`core_restart`)

## Bugfixes

- **STG-5.7** — Toten Dashboard-Duplikat-Test reparieren (Set eliminiert Duplikate vor der Prüfung) (`none`)
- **STG-6.26** — Dev-Dependencies vervollständigen: pytest, pytest-asyncio, PyYAML; Re-Exec-Hack entfernen (`none`)

## Technisch

- **STG-9.8** — Recorder-Hygiene AlphaESS-Sensoren: unrecorded Attribute, Write-Gating, Poll-Doppelpfad (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.77.2

**Datum:** 2026-07-23  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.275** — Min-SOC: Evening-Crossover persistent cachen (Anker unabhängig vom flüchtigen Attribut) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.77.1

**Datum:** 2026-07-23  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.92** — HCF: Open-Meteo-Datenkorrektheit-Fix aus PV-Client nachziehen (Preceding-Hour + Zeitzonen-Fix) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.77.0

**Datum:** 2026-07-23  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.90** — PV-Forecast: +1h-Zeitversatz Wetterseite (Archiv) beheben (`core_restart`)

## Bugfixes

- **STG-3.89** — PV-Forecast: Trainings-Samples mit winziger Baseline härtung (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.76.2

**Datum:** 2026-07-23  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.88** — PV-Forecast: Physikalische Stunden-Kappung nach Denormierung (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.76.1

**Datum:** 2026-07-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.270** — Min-SOC: Nachtprotokoll bricht ab, wenn Evening-Crossover-Attribut verschwindet (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.76.0

**Datum:** 2026-07-22  
**Items:** 3  
**Gesamt-Deployment:** none

## Neue Features

- **STG-5.1** — Live-Regression Tests: Konzept und erste Implementierung für Verfügbarkeits- und Plausibilitätsprüfung (`none`)
- **STG-7.1** — Release Pipeline: Semantische Releases, aggregierte Notes und System-Info-Dashboard (`none`)


---

# Release v1.75.1

**Datum:** 2026-07-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.269** — Min-SOC: Night-Plan-Anker und Nachtprotokoll bei Morgen-Restart schützen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.75.0

**Datum:** 2026-07-22  
**Items:** 5  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.262** — Min-SOC: Fenster-Persistenz (≥2 Zyklen) für Fenster- und Safety-Wechsel (`core_restart`)

## Bugfixes

- **STG-2.259** — Min-SOC: Write-Automation härten (Zahlenvergleich, State-Trigger, Modus-Gate) (`yaml_reload`)
- **STG-2.260** — Min-SOC: Register-2128-Konflikt beim HA-Start auflösen (`yaml_reload`)
- **STG-2.261** — Min-SOC: Sensor-Listener debouncen und Regelkreis durchbrechen (`core_restart`)
- **STG-2.263** — Min-SOC: Morning-Crossover stabilisieren (Plankurven-Horizont) (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.74.1

**Datum:** 2026-07-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.267** — Min-SOC: Gate-Review-Follow-ups zu Paket A/B (Härtung + Testausbau) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.74.0

**Datum:** 2026-07-22  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.87** — PV-Forecast: Deadband aus globalem Skalierungsfaktor entfernen (`core_restart`)

## Bugfixes

- **STG-2.268** — Min-SOC: Nachtprotokoll wird bei Tages-Modi nicht archiviert (`core_restart`)

## Dokumentation

- **STG-2.265** — Min-SOC: Strategie-Doku nach Zackenmuster-Fixes synchronisieren (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.73.1

**Datum:** 2026-07-21  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.266** — Min-SOC: Skalarer Consumption-Wert nutzt Fallback-Entity nicht (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.73.0

**Datum:** 2026-07-21  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.256** — Min-SOC: NightPlan-Anker — final_target und Halte-Zweig vom Ist-SOC entkoppeln (`core_restart`)
- **STG-2.257** — Min-SOC: Einheitliche Ausgangsdämpfung, Planrevision und Rate-Limit (`core_restart`)

## Bugfixes

- **STG-2.258** — Min-SOC: JIT↔Fallback-Kippe gegen Anker-Werte stabilisieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.72.7

**Datum:** 2026-07-21  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.252** — Min-SOC: UnboundLocalError im Debug-Log des Nacht-Hauptpfads beheben (`core_restart`)
- **STG-2.253** — Min-SOC: Evening-Crossover nach Mitternacht auf den Vorabend datieren (`core_restart`)
- **STG-2.254** — Min-SOC: Consumption-Fallback auch bei State unavailable/unknown (`core_restart`)
- **STG-2.255** — Min-SOC: Diagnose-Attribute temporär in Recorder-Historie aufnehmen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.72.6

**Datum:** 2026-07-20  
**Items:** 1  
**Gesamt-Deployment:** none


---

# Release v1.72.5

**Datum:** 2026-07-20  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.249** — Dynamische MIN-SOC: Debugging für Zackenmuster einbauen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.72.4

**Datum:** 2026-07-19  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.71** — Energie-Dashboard V2: PV-Erzeugung und PV-Prognose Chart zeigt keine Daten (`yaml_reload`)
- **STG-4.72** — Energie-Dashboard V2: energy-usage-graph zeigt negative Werte (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.72.3

**Datum:** 2026-07-19  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-4.70** — Batterie-Steuerung: Load-up Phase verwendet berechnetes Ziel statt Helper-Wert (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.72.2

**Datum:** 2026-07-19  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-4.69** — Batterie-Steuerung: Aktives Ziel zeigt Max statt berechnetes Ziel (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.72.1

**Datum:** 2026-07-19  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.66** — Energie-Dashboard V2: Verbrauchsprognose-Tabellen formatieren (`yaml_reload`)
- **STG-4.67** — Energie-Dashboard V2: PV-Erzeugung und PV-Prognose Chart korrigieren (`yaml_reload`)
- **STG-4.68** — Energie-Dashboard V2: Übersicht Gauges Configuration error (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.72.0

**Datum:** 2026-07-19  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.65** — Min-SoC-Verlauf im SoC-Verlauf-Dashboard ergänzen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.71.4

**Datum:** 2026-07-19  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.62** — Energie-Dashboard V2: Reihenfolge in der Sidebar (`yaml_reload`)
- **STG-4.63** — Energie-Dashboard V2: Details-Dashboard zeigt keine Daten (`yaml_reload`)
- **STG-4.64** — Energie-Dashboard V2: Batterie-Ausblick nicht mit Batterie-Steuerung synchronisiert (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.71.3

**Datum:** 2026-07-19  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.56** — Fix: power-flow-card-plus und energy-flow-card-plus Konfiguration (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.71.2

**Datum:** 2026-07-19  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.248** — Dynamische MIN-SOC: Hysterese gegen Zackenmuster (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.71.1

**Datum:** 2026-07-18  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.55** — Fix: YAML-Titel in Anführungszeichen in zs7_energy_v2.yaml (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.71.0

**Datum:** 2026-07-18  
**Items:** 5  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.47** — Energie-Dashboard V2: View Übersicht (Live-Fluss und Tages-Kennzahlen) (`yaml_reload`)
- **STG-4.48** — Energie-Dashboard V2: View Prognose (PV, Verbrauch, Batterie Tag/Nacht) (`yaml_reload`)
- **STG-4.49** — Energie-Dashboard V2: View Verlauf (Bilanz, PV vs. Prognose, Verbrauchskurve) (`yaml_reload`)
- **STG-4.50** — Energie-Dashboard V2: View Details (Tabellen-Auswertungen) (`yaml_reload`)
- **STG-4.51** — Energie-Dashboard V2: View Einstellungen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.70.0

**Datum:** 2026-07-18  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.46** — Energie-Dashboard V2: Gerüst und Registrierung (zs7-energy-v2) (`yaml_reload`)

## Dokumentation

- **STG-4.45** — Energie-Dashboard V2: Begriffs-Glossar als verbindliche Grundlage (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.69.1

**Datum:** 2026-07-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.246** — Fix: Geplanter SoC am Entladeende zeigt letzten Kurvenpunkt statt leer (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.69.0

**Datum:** 2026-07-18  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.42** — Batterie-Steuerung: Altes Dashboard abschalten und neues umbenennen (Migration) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.68.1

**Datum:** 2026-07-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.244** — Fix: Import DEFAULT_TARGET_DAY_START in sensor.py (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.68.0

**Datum:** 2026-07-18  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.241** — Dynamische MIN-SOC: Default-Min-SOC auf 10 % festlegen (`core_restart`)

## Bugfixes

- **STG-2.240** — Dynamische MIN-SOC: Just-in-time Rampe nur bei Knappheit aktivieren (`core_restart`)
- **STG-2.242** — Batterie-Steuerung: Halte-Niedrig-Regel bei Day-Phase greift nicht (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.67.2

**Datum:** 2026-07-18  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.239** — Dynamische MIN-SOC: Just-in-time Rampe mit Gesamtverbrauch korrigieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.67.1

**Datum:** 2026-07-17  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.238** — Dynamische MIN-SOC: Konkave Rampe für späte Entladung und Prognose-Unsicherheit (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.67.0

**Datum:** 2026-07-17  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.211** — SOC-Plan-Kurve nutzt konfigurierte dynamische MIN-SOC-Helper (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.66.4

**Datum:** 2026-07-17  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.235** — Dynamischer MIN-SOC: Prognose-Anzeige und Diagnostik auf einheitliches Fenster bis Morgen-Crossover begrenzen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.66.3

**Datum:** 2026-07-17  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.218** — Runtime verwendet Day-Start (P1) nicht aktiv für Steuerung (`core_restart`)
- **STG-4.44** — Batterie-Steuerung Dashboard V2: Conditional aus Karte „SoC-Plan für die kommende Nacht" entfernen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.66.2

**Datum:** 2026-07-17  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.234** — Crossover-Sensoren: PV>Verbrauch-Suche erst nach Sonnenuntergang verankern (`core_restart`)
- **STG-4.43** — Batterie-Steuerung Dashboard V2: Karte „SoC-Plan für die kommende Nacht" korrigieren (Benennung, Zeitstempel, Conditional) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.66.1

**Datum:** 2026-07-17  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.233** — Dynamischer Min-SoC: Nachtprotokoll bricht nach dem Abend-Crossover ab (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.66.0

**Datum:** 2026-07-16  
**Items:** 4  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.37** — Batterie-Steuerung Dashboard V2: View „Übersicht" aufbauen (`yaml_reload`)
- **STG-4.38** — Batterie-Steuerung Dashboard V2: View „Berechnung Batteriesteuerung" aufbauen (`yaml_reload`)
- **STG-4.39** — Batterie-Steuerung Dashboard V2: View „Berechnung Dynamischer Min-SoC" aufbauen (`yaml_reload`)
- **STG-4.40** — Batterie-Steuerung Dashboard V2: View „Log & Config" aufbauen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.65.0

**Datum:** 2026-07-16  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.225** — Charge-Control Runtime: Entscheidungsgrund und wirksame Schwellwerte als Attribute (`core_restart`)
- **STG-2.228** — Dynamischer Min-SoC: Letzten Register-Schreibzugriff (2128) als Entity sichtbar machen (`yaml_reload`)
- **STG-2.229** — Charge-Control: Auto-Sync der Ziel-Helfer protokollieren (letzte Ausführung/Blockierung) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.64.0

**Datum:** 2026-07-16  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.226** — Dynamischer Min-SoC: Zwischengrößen der Berechnung als Attribute exponieren (`core_restart`)
- **STG-2.227** — Charge-Control: Auflösungs-Grund der wirksamen Ziele als Enum-Attribut (`core_restart`)
- **STG-2.232** — Charge-Control: Konfigurations-Gesundheitssensor (Vollständigkeit/Plausibilität der Helfer) (`yaml_reload`)
- **STG-4.35** — Batterie-Steuerung Dashboard V2: Verbindliches Begriffsglossar als Doku anlegen (`none`)
- **STG-4.36** — Batterie-Steuerung Dashboard V2: Gerüst, Registrierung und Deploy-Vertrag (Parallelbetrieb) (`yaml_reload`)
- **STG-6.25** — Gate-Agent beschleunigen: Fix-Verifikations-Modus, Prompt-Disziplin, Diff-Verschlankung (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.63.1

**Datum:** 2026-07-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.224** — Nachtprotokoll: Evening-Crossover-Drift > 2 h spaltet die Nacht und kappt die Anzeige (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.63.0

**Datum:** 2026-07-15  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.223** — Mehrtages-Reserve: Day-after-tomorrow-Daten für echte 48 h und ehrlicher Gap-Verbrauch (`core_restart`)

## Bugfixes

- **STG-2.221** — Nachtprotokoll: Erwarteter Verbrauch bis Morgen aus 15-Min-Serie statt Tages-Skalar (`core_restart`)
- **STG-2.222** — MIN-SOC: Band-konsistente PV-/Last-Serien (Mean) über die Tagesgrenze (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.62.0

**Datum:** 2026-07-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.220** — PV-Fenster im MIN-SOC-Dashboard mit Tag/Datum kennzeichnen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.61.2

**Datum:** 2026-07-12  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.219** — Load-up-Ziel-Minimum von 80 % auf 75 % reduzieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.61.1

**Datum:** 2026-07-12  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.216** — Dynamischer MIN-SOC: Dashboard Nachtprotokoll toleriert alte Zeilen ohne neue Felder (`yaml_reload`)
- **STG-2.217** — Dashboard Day-Start/Window-Regel-Auflösung korrigieren (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.61.0

**Datum:** 2026-07-11  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.213** — Dynamischer MIN-SOC: Tagsueber-Modus setzt aktiven Wert direkt aus Prognose (`core_restart`)

## Bugfixes

- **STG-2.214** — Dynamischer MIN-SOC: Dashboard und Helpers fuer neuen Tagsueber-Modus anpassen (`yaml_reload`)

## Dokumentation

- **STG-2.215** — Dynamischer MIN-SOC: Dokumentation fuer neuen Tagsueber-Modus aktualisieren (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.60.1

**Datum:** 2026-07-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.212** — Dynamischer MIN-SOC: Tagsueber-Schutzwert respektiert max_min_soc_pct nicht (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.60.0

**Datum:** 2026-07-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.210** — Dynamischer MIN-SOC: Mehrtages-Reserve und Tagsueber-Vorschau (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.59.1

**Datum:** 2026-07-11  
**Items:** 1  
**Gesamt-Deployment:** none

## Technisch

- **STG-6.24** — Gate-Agent Checks beschleunigen und Wiederholungen reduzieren (`none`)


---

# Release v1.59.0

**Datum:** 2026-07-11  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.203** — Nachtsteuerung mit Vorlauf-Freigabe (`core_restart`)
- **STG-2.205** — Erweiterte Protokollierung und Dashboard für dynamischen Min-SOC (`core_restart`)

## Bugfixes

- **STG-2.209** — Fix: _build_upcoming_phases loadup_start Argument-Fehler (`core_restart`)

## Dokumentation

- **STG-2.208** — Dokumentation der überarbeiteten dynamischen Min-SOC-Strategie (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.58.0

**Datum:** 2026-07-11  
**Items:** 7  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.199** — Forecast-Zeitreihen-Extraktion für 15-Minuten-Auflösung (`core_restart`)
- **STG-2.200** — Erkennung des nächsten relevanten PV-Überschussfensters (`core_restart`)
- **STG-2.201** — Berechnung des finalen Ziel-Min-SOC (`core_restart`)
- **STG-2.202** — Konfigurierbare Grenzen und PV-Aufnahmepuffer (`core_restart`)
- **STG-2.204** — Sicherheitsmodi und Hysterese für dynamischen Min-SOC (`core_restart`)
- **STG-2.206** — Integration neuer Min-SOC-Logik mit Plan-Kurve und Modbus-Write (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.16

**Datum:** 2026-07-11  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.153b** — Interne Python-Terminologie der Batteriesteuerung auf Day/Loadup/Night umbenennen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.15

**Datum:** 2026-07-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.153a** — Legacy Entity-IDs der alten Phase-1/2/3-Steuerung aus YAML und Runtime entfernen (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.57.13

**Datum:** 2026-07-10  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-3.74** — PV-Forecast: Online-Updates batchen und Statistik-Refresh reduzieren (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.57.13

**Datum:** 2026-07-10  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.184** — Dynamisches MIN-SOC Nachtprotokoll: Retry bei Store-Fehlern und Sensor-Tests für Persistenz (`core_restart`)
- **STG-2.188** — Dynamischer MIN-SOC: Sicherheitspuffer im verzögerten Entlademodus reduzieren (`core_restart`)
- **STG-7.20** — Deploy-Prozess vermeidet mehrfache HA-Core-Restarts pro Release (`none`)
- **STG-7.24** — Release-Manager deploy verwendet vorherigen Deploy-Tag für --since-tag (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.12

**Datum:** 2026-07-10  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.198** — STG-2.197 Follow-up: Keine Protokollzeile für aus now abgeleiteten Abend-Crossover (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.11

**Datum:** 2026-07-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.197** — Dynamischer MIN-SOC: Sub-Minuten-Duplikate im Nachtprotokoll verhindern und bereinigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.10

**Datum:** 2026-07-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.196** — Dynamischer MIN-SOC: Nachtprotokoll-Zukunftszeilen auch bei fehlendem evening_crossover filtern (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.9

**Datum:** 2026-07-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.195** — Dynamischer MIN-SOC: Alte Zukunftszeilen aus Nachtprotokoll-Store bereinigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.8

**Datum:** 2026-07-09  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-7.23** — Release-Pipeline: Dashboard-Release-Deploys triggern mehrfache Restarts (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.57.7

**Datum:** 2026-07-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.194** — Dynamischer MIN-SOC: Nachtprotokoll pro Stunde korrekt persistieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.6

**Datum:** 2026-07-09  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-7.22** — AlphaESS Deploy-Verify ignoriert __pycache__ (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.57.5

**Datum:** 2026-07-09  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-7.21** — Deployment-Prozess: unnötige HA-Core-Restarts vermeiden (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.57.4

**Datum:** 2026-07-09  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.193** — Dynamischer MIN-SOC: letzte Nacht tagsüber im Nachtprotokoll anzeigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.3

**Datum:** 2026-07-08  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.192** — Fix PV Dynamic MIN-SOC Write automation max validation error (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.57.2

**Datum:** 2026-07-08  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.190** — Fix dynamic MIN-SOC night-log persistence (Store.async_save) (`core_restart`)
- **STG-2.191** — Fix PV Dynamic MIN-SOC Write automation overlap (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.57.1

**Datum:** 2026-07-08  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.189** — SOC Plan Curve Plot bleibt leer: robuste Fehlerbehandlung und Logging (`core_restart`)
- **STG-3.86** — House Consumption Forecast rolling_24h: state_class auf None setzen und ausrollen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.57.0

**Datum:** 2026-07-08  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.185** — Dynamisches MIN-SOC Nachtprotokoll: abgelaufene Nacht weiter sichtbar halten (`core_restart`)
- **STG-2.186** — Dynamische MIN-SOC Steuerung bis Morgen-Crossover statt Sonnenaufgang (`core_restart`)

## Bugfixes

- **STG-2.187** — Dynamischer MIN-SOC Zielwert darf Ist-SOC nie überschreiten (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.56.0

**Datum:** 2026-07-07  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.182** — Dynamisches MIN-SOC Nachtprotokoll: Werte pro Zeile zum Zeitpunkt der Uhrzeit persistieren (`core_restart`)

## Bugfixes

- **STG-3.85** — House Consumption Forecast Rolling-24h Sensor: state class 'measurement' mit device class 'energy' ist ungültig (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.55.0

**Datum:** 2026-07-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.83** — House Consumption Forecast: Latest Forecast immer 24h in die Zukunft nachfuehren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.54.0

**Datum:** 2026-07-07  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.73** — PV-Forecast: Batched k-NN Prediction für alle Forecast-Stunden (`core_restart`)

## Bugfixes

- **STG-3.72** — PV Forecast: Windgeschwindigkeits-Parameter auf offiziellen Open-Meteo Namen pruefen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.53.0

**Datum:** 2026-07-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.181** — Dynamische MIN-SOC Nacht-Protokoll-Tabelle für Nachvollziehbarkeit (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.52.0

**Datum:** 2026-07-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.181** — Dynamische MIN-SOC Nacht-Protokoll-Tabelle für Nachvollziehbarkeit (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.52.1

**Datum:** 2026-07-05  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.180** — Regression-Fix: dynamic_min_soc_sensor Event-Listener ignoriert Attribut-only-Updates (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.52.0

**Datum:** 2026-07-05  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.34** — Consumption Forecast Intraday-Chart auf 24h Vergangenheit/Zukunft und PV-Forecast-Farbschema anpassen (`yaml_reload`)

## Bugfixes

- **STG-2.179** — AlphaESS dynamic_min_soc_sensor: deprecated async_track_state_change durch async_track_state_change_event ersetzen (`core_restart`)
- **STG-3.82** — PV-Forecast Coordinator: _async_refresh_intraday_only Task beim HA-Stop-Event abbrechen (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.38.0

**Datum:** 2026-07-05  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.34** — Consumption Forecast Intraday-Chart auf 24h Vergangenheit/Zukunft und PV-Forecast-Farbschema anpassen (`yaml_reload`)

## Bugfixes

- **STG-2.179** — AlphaESS dynamic_min_soc_sensor: deprecated async_track_state_change durch async_track_state_change_event ersetzen (`core_restart`)
- **STG-3.82** — PV-Forecast Coordinator: _async_refresh_intraday_only Task beim HA-Stop-Event abbrechen (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.51.2

**Datum:** 2026-07-05  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.176** — Phase-3 Energiebilanz verwendet target_end_soc_pct als Untergrenze (`core_restart`)
- **STG-2.177** — Phase-3 Energiebilanz begrenzt PV-Überschuss bei voller Batterie (`core_restart`)

## Dokumentation

- **STG-2.178** — Phase-3 Dashboard-Texte präzisieren (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.51.1

**Datum:** 2026-07-04  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.175** — Phasen-Vorschau zeigt Load-up Phase nicht, wenn T2 auf Sunset fällt (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.51.0

**Datum:** 2026-07-04  
**Items:** 3  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.33** — PV-Ereignisanzeige: eigenes Dashboard, aussagekräftigere Einträge, 24h/10-Eintrag-Filter (`yaml_reload`)

## Bugfixes

- **STG-2.174** — PV Dynamic MIN-SOC Write Automation: Setup-Fehler 'max' >= 2 beheben (`yaml_reload`)
- **STG-7.19** — Deploy-Pipeline: Mehrfache core_restart-Ausführung verhindern (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.50.1

**Datum:** 2026-07-04  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.32** — Dashboard: Markdown-Tabellenformatierung nach v1.50.0 reparieren (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.50.0

**Datum:** 2026-07-04  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.164** — SOC-Plan-Kurve: Nacht-Verlauf an Verbrauchsprognose und Min-SOC-Stufen ausrichten (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.49.0

**Datum:** 2026-07-04  
**Items:** 5  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.172** — Backlog Claim/Unassign: exklusive Zuweisung von Backlog-Items (`none`)
- **STG-2.173** — Backlog Claim: vor Claim prüfen, ob Item auf origin/main bereits vergeben ist (`none`)

## Bugfixes

- **STG-2.171** — Fix: Automation 'PV Dynamic MIN-SOC Write' meldet 'Already running' (`yaml_reload`)

## Technisch

- **STG-9.4** — PV-Forecast: Recorder- und SQLite-Zugriffe robust und performant machen (`core_restart`)
- **STG-9.6** — PV-Forecast: Thread-lokale SQLite-Verbindungen beim Shutdown für alle Threads schließen (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.48.1

**Datum:** 2026-07-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.170** — Fix: SOC-Plan-Kurve springt vor Sonnenaufgang auf alten dynamischen MIN-SOC (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.48.0

**Datum:** 2026-07-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.169** — SOC-Plan-Kurve in der Nacht aus prognostiziertem Verbrauch und dynamischem MIN-SOC berechnen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.47.0

**Datum:** 2026-07-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.168** — Dynamischen MIN-SOC auf maximal 50% begrenzen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.46.1

**Datum:** 2026-07-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.167** — Regression-Fix: dynamische MIN-SOC-Steuerung bleibt nach Crossover aktiv (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.46.0

**Datum:** 2026-07-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.166** — Dynamische MIN-SOC-Steuerung ab Cross-Over-Termin abends starten (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.45.0

**Datum:** 2026-07-03  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.165** — Dynamischer MIN-SOC: verzögerter Abfall mit Reserve-Puffer (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.44.1

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.163** — SOC-Plan-Kurve in der Nacht aktiv zum dynamischen MIN-SOC abfallen lassen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.44.0

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.162** — Dynamischen MIN-SOC in SOC-Plan-Kurve für die Nacht verwenden (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.43.1

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.161** — Dynamischer MIN-SOC bei Änderung der Eingaben neu berechnen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.43.0

**Datum:** 2026-07-02  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.159** — Dynamischer MIN-SOC sofort neu berechnen bei Toggle (`yaml_reload`)

## Bugfixes

- **STG-2.160** — Dynamischer MIN-SOC direkt nach Sensor-Start berechnen (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.42.1

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.158** — MIN-SOC-Berechnung auch im disabled-Modus anzeigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.42.0

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.157** — Dynamische MIN-SOC Steuerung in Night-Phase und Randphasen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.41.2

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.156** — Phasen-Vorschau: Null-Längen-Phasen vermeiden und Darstellung verbessern (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.41.1

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.155** — Aktive Phase über HA-Neustart hinweg konsistent persistieren (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.41.0

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.152** — Batteriesteuerung auf Phasenmodell Day / Load-up / Night umbauen (Basisversion) (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.40.0

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.151** — Ziel-SOC Phase 3: Verfügbare Energie aus Batterie + PV mit Verbrauch vergleichen und erwarteten SOC zum Recovery zeigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.39.0

**Datum:** 2026-07-02  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.150** — Ziel-SOC Phase 3: Angenommenen Verbrauch zwischen Abend- und Recovery-Crossover anzeigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.38.4

**Datum:** 2026-07-01  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-8.13** — rpi_power: Workaround für NoneType-Fehler in binary_sensor update (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.38.3

**Datum:** 2026-07-01  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.81** — PV-Forecast: NumPy aus manifest.json requirements entfernen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.38.2

**Datum:** 2026-07-01  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.149** — AlphaESS Charge Control: SOC-Plan-Kurve wird im Dashboard nicht mehr angezeigt (`yaml_reload`)
- **STG-3.80** — PV-Forecast: NumPy-Requirement an HA-System mit NumPy 2.x anpassen (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.38.1

**Datum:** 2026-07-01  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-3.79** — PV-Forecast: AC-Entities im House Consumption Forecast Package konfigurieren (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.38.0

**Datum:** 2026-07-01  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.76** — PV-Forecast: Intraday-Refresh-Intervall konfigurierbar und Deep-Copy-Overhead eliminieren (`core_restart`)

## Bugfixes

- **STG-3.75** — PV-Forecast: NumPy als hartes Requirement deklarieren (`core_restart`)

## Technisch

- **STG-1.4** — Anwesenheits-Tracking aus Zirkulationspumpe und House Consumption Forecast entfernen (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.37.0

**Datum:** 2026-06-30  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.67** — House Consumption Forecast: Hartkodierte Entity-IDs aus Dashboard und Package entfernen (`core_restart`)
- **STG-3.70** — House Consumption Forecast: Wettercode als kategoriales Feature one-hot encoden (`core_restart`)

## Technisch

- **STG-3.71** — House Consumption Forecast: Permutation-Feature-Selektion performancetechnisch begrenzen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.36.0

**Datum:** 2026-06-30  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.59** — House Consumption Forecast: Feature-Skalierung korrigieren (Z-Score vs. MinMax) (`core_restart`)
- **STG-3.60** — House Consumption Forecast: Feature-Selektion einfuehren (`core_restart`)
- **STG-3.61** — House Consumption Forecast: Open-Meteo Wetterfeatures erweitern (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.35.0

**Datum:** 2026-06-29  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.37** — House Consumption Forecast: Cooling-Degree-Hours als wetterbasiertes Kühlfeature (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.34.1

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.58** — Bugfix: Feature-Einfluss-Tabelle zeigt falschen Gesamtforecast (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.34.0

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.57** — Feature-Einfluss-Tabelle für Temperatur und ACs im Consumption Forecast Dashboard (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.33.1

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.56** — SwitchBot AC Entity-IDs auf deutsche Namen korrigieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.33.0

**Datum:** 2026-06-28  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.54** — Dashboard: SwitchBot AC-Steckdosen anzeigen (`yaml_reload`)
- **STG-3.55** — Forecast: SwitchBot AC-Zustände und -Leistung als Modell-Features nutzen (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.32.8

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.52** — AC-Modus aus House Consumption Forecast entfernen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.28.3

**Datum:** 2026-06-28  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.52** — AC-Modus aus House Consumption Forecast entfernen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.32.7

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.51** — Forecast-Integrations: api_health Service-Call awaiten (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.32.6

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-8.12** — api_health: services.yaml hinzufügen um HA-Warnung zu vermeiden (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.32.5

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.49** — PV-Forecast: Training beschleunigen durch vektorisierte Distanz und Sunrise-Fenster-Filter (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.32.3

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.48** — PV-Forecast: _distance weiter robust machen und Exception-Typ diagnostizieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.32.2

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.47** — PV-Forecast: ForecastScheduler plant delayed Initial-Refresh nicht zuverlässig nach HA-Restart (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.32.1

**Datum:** 2026-06-28  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.46** — PV-Forecast: Mahalanobis-Distanz in model.py:_distance robust gegen fehlende/ungültige Features machen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.32.0

**Datum:** 2026-06-28  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.44** — PV-Forecast Confidence: Modell-Band durch historische Kalibrierung relativieren (`core_restart`)

## Bugfixes

- **STG-3.45** — PV-Forecast: Drift-Score um MAE- und Bias-Anteil ergänzen (STG-4.5a Nachhole) (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.31.0

**Datum:** 2026-06-27  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-4.29** — SOC-Kurven visuell glätten ohne Rampen (shape: hvh) (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.30.0

**Datum:** 2026-06-27  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.148** — SOC-Plan-Diagramm auf 24 + 12 Stunden Zeitfenster erweitern (`core_restart, yaml_reload`)

## Bugfixes

- **STG-2.147** — Min-SOC (Entladungsgrenze) in SOC-Plan-Kurve berücksichtigen (`core_restart`)
- **STG-4.28** — SOC-Ist- und SOC-Plan-Verlauf als Treppenfunktion darstellen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.29.0

**Datum:** 2026-06-27  
**Items:** 7  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-6.15** — API Status Dashboard: Phase B — Open-Meteo Echtzeit-Status via zentralem api_health-Service (`core_restart`)
- **STG-6.16** — API Status Dashboard: Phase C — AlphaESS Modbus, DWD und SwitchBot BLE Status (`yaml_reload, core_restart`)

## Bugfixes

- **STG-2.146** — AlphaESS Evaluation Sensoren: Update dauert wieder >10s (`core_restart`)
- **STG-3.36** — House Consumption Forecast: Coordinator-Methoden-Aufrufe in IntervalEvaluator reparieren (`core_restart`)
- **STG-3.42** — House Consumption Forecast: Weather Archive Fetch Failed analysieren (`core_restart`)
- **STG-8.11** — Zirkulationspumpe: ZS7 Switch mit Retry - Already running (`yaml_reload`)

## Technisch

- **STG-2.11** — Entity-Layer entflechten: Attributes-Pruning, Rendering und Formatierung in Domain/Service verschieben (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.28.2

**Datum:** 2026-06-24  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-11.8** — Release Pipeline: Änderungen an ha-pv-config/packages müssen auch ha-pv-config-package deployen (`none`)


---

# Release v1.28.1

**Datum:** 2026-06-23  
**Items:** 2  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-3.39** — House Consumption Forecast: Pre-existing Test-Failures beheben (`none`)


---

# Release v1.28.0

**Datum:** 2026-06-23  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.38** — House Consumption Forecast: AC-Modus-Schalter im Dashboard und als Modellfeature (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.27.6

**Datum:** 2026-06-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-11.7** — AlphaESS Batteriesteuerung: Min-SOC-Automation ID kleinschreiben und Bedingungen vereinfachen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.27.5

**Datum:** 2026-06-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-11.6** — AlphaESS Batteriesteuerung: Min-SOC-Automation in Automations-Paket verschieben (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.27.4

**Datum:** 2026-06-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-11.5** — AlphaESS Batteriesteuerung: Min-SOC-Anzeige zeigt korrekten Wert und broken Sensoren entfernt (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.27.3

**Datum:** 2026-06-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-11.4** — AlphaESS Batteriesteuerung: Min-SOC-Anzeige über UPS-Reserve-Sensor reparieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.27.2

**Datum:** 2026-06-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-11.3** — AlphaESS Batteriesteuerung: Min-SOC-Anzeige im Dashboard reparieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.27.1

**Datum:** 2026-06-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-11.2** — AlphaESS Batteriesteuerung: Min-SOC über number.batusescap steuern (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.27.0

**Datum:** 2026-06-22  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-11.1** — AlphaESS Batteriesteuerung: Min-SOC bei Max Battery automatisch anpassen und anzeigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.26.5

**Datum:** 2026-06-21  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-3.34** — House-Consumption-Forecast: ModelTrainingService aus Coordinator extrahieren (`core_restart`)
- **STG-3.35** — House-Consumption-Forecast: ForecastSnapshotBuilder aus Coordinator extrahieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.26.4

**Datum:** 2026-06-21  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-3.31** — House-Consumption-Forecast: StateReaderService aus Coordinator extrahieren (`core_restart`)
- **STG-3.32** — House-Consumption-Forecast: WeatherContextService aus Coordinator extrahieren (`core_restart`)
- **STG-3.33** — House-Consumption-Forecast: PresenceContextService aus Coordinator extrahieren (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.26.3

**Datum:** 2026-06-21  
**Items:** 4  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.144** — PV-Config: Modbus-Hausverbrauch-Tool von hartkodierten Verbindungsdaten befreien (`none`)
- **STG-2.145** — PV-Config: Modbus-Hausverbrauchs-Sensor mit Triple-Guard absichern (`yaml_reload`)
- **STG-3.28** — PV-Forecast: Deploy-Dependency fuer V2-Entities korrigieren (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.26.2

**Datum:** 2026-06-20  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-6.18** — API Status Dashboard: HA-spezifische Zeitformatierung in Template-Sensoren korrigieren (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.26.1

**Datum:** 2026-06-20  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-6.17** — API Status Dashboard Phase A: Template-Konfiguration korrigieren (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.26.0

**Datum:** 2026-06-20  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-6.14** — API Status Dashboard: Phase A — Dashboard-Seite + zentrale Template-Sensoren (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.25.3

**Datum:** 2026-06-20  
**Items:** 5  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-2.141** — DWD Dashboard: Forecast-Sensoren reparieren (weather.get_forecasts funktioniert nicht in Template-Trigger-Actions) (`yaml_reload, core_restart`)
- **STG-2.142** — DWD Dashboard: Wetterwarnungs-Entität optional machen oder ersetzen (`yaml_reload`)
- **STG-2.143** — DWD Dashboard: Robustere Fehleranzeige und ApexCharts-Optionalität (`yaml_reload`)

## Technisch

- **STG-2.138** — Batterie-Refactor Phase 4: Phase-3-Strategie in phase3_power_window.py auslagern (`core_restart`)
- **STG-2.139** — Batterie-Refactor Phase 5: Phase-1/Phase-2-Logik in phase1_phase2.py auslagern (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.25.2

**Datum:** 2026-06-20  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.140** — Batterie-Refactor Phase 6: Auflösungslogik konsolidieren, Defaults zentralisieren und Phase-3-Duplikate entfernen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.25.1

**Datum:** 2026-06-20  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.135** — Batterie-Refactor Phase 1: _build_snapshot() in sensor.py als Pipeline aufteilen (`core_restart`)
- **STG-2.136** — Batterie-Refactor Phase 2: Energy-Math und Capacity-Schätzung auslagern (`core_restart`)
- **STG-2.137** — Batterie-Refactor Phase 3: Forecast-Extraktion in forecast_parser.py auslagern (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.25.0

**Datum:** 2026-06-20  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.27** — PV-Forecast: Globaler Scale Factor lernt aus eigener Ausgabe (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.24.0

**Datum:** 2026-06-19  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.134** — Max-Battery Button fuer Batterie-Steuerung (`yaml_reload, core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.23.0

**Datum:** 2026-06-17  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.133** — Ziel-SOC Phase 3 nie unter 80 % begrenzen (`yaml_reload, core_restart`)
- **STG-3.25** — PV-Forecast: Globaler Tages-Skalierungsfaktor für strukturelle Drift-Korrektur (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.22.0

**Datum:** 2026-06-12  
**Items:** 6  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.26** — PV-Forecast Dashboard V2: Globaler Skalierungsfaktor in Modell-Erklärung anzeigen (`yaml_reload`)
- **STG-8.3** — Zirkulationspumpe: Dashboard-Toggle für Anwesenheitserkennung (`yaml_reload`)

## Bugfixes

- **STG-3.24** — PV-Forecast: Auto-Retrain-Status in model_status Attributen exponieren (`core_restart`)

## Bugfixes

- **STG-4.20** — PV-Forecast: Gate-Agent-Follow-up zu STG-4.19 (Test + Recorder-Pruning) (`none`)

## Technisch

- **STG-2.132** — Batterie-Steuerung Dashboard: Configuration-Seite Berechnungserklärung konsistent mit Runtime-Logik (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.22.1

**Datum:** 2026-06-11  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Technisch

- **STG-2.131** — Batterie-Steuerung Dashboard: Configuration-Seite Berechnungserklärung konsistent mit Runtime-Logik (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.22.0

**Datum:** 2026-06-08  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.23** — PV-Forecast: hourly_neighbor_matches auf eigenen Sensor auslagern (`core_restart`)

## Bugfixes

- **STG-2.130** — Phase-3 Renderer-Beschreibung korrigieren und no_evening_excess-Fallback prüfen (`core_restart`)
- **STG-3.21** — PV-Forecast: hourly_neighbor_matches verdrängt stündliche Daten auf Tomorrow-Sensoren (`core_restart`)
- **STG-3.22** — PV-Forecast: hourly_neighbor_matches verdrängt table_rows/hourly_forecast auf today (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.21.0

**Datum:** 2026-06-07  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.20** — PV-Forecast: Nachbar-Matches als natürlichsprachliche Wetter-Story (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.20.0

**Datum:** 2026-06-06  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.19** — PV-Forecast: Nachbar-Matches mit pro-Nachbar Top-Unterschieden (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.19.1

**Datum:** 2026-06-06  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.18** — PV-Forecast: Nachbar-Matches zeigen normalisierte statt absolute kWh-Werte (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.19.0

**Datum:** 2026-06-06  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.23** — System Info Dashboard: Default-Seite auf 'system-info' setzen (`yaml_reload`)

## Bugfixes

- **STG-3.17** — PV-Forecast: Nachbar-Matches verschwinden durch Payload-Pruning (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.18.4

**Datum:** 2026-06-04  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-5.6** — Kaputte Tests fixen: backlog_integrity + circulation_pump (`none`)


---

# Release v1.18.3

**Datum:** 2026-06-04  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.18.2

**Datum:** 2026-06-04  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-3.16** — PV-Forecast: Weather-Archive force_refresh lädt unnötig alles von API (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.18.1

**Datum:** 2026-05-24  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-8.5** — Zirkulationspumpe: BLE-Verbindungsfehler bei SwitchBot führt zu unzuverlässigem Schalten (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.18.0

**Datum:** 2026-05-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.15** — PV-Forecast Nachbar-Matches: Wetter-Features wieder in Dashboard-Tabelle anzeigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.17.0

**Datum:** 2026-05-24  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.13** — PV-Forecast Dashboard: Modell-Interpretation auf eigene Seite mit Amateur-Erklärungen (`core_restart`)
- **STG-3.14** — PV-Forecast: Nachbar-Matches mit echter Distanz, Uhrzeit und Feature-Delta anzeigen (`core_restart`)

## Bugfixes

- **BL-3.12** — PV-Forecast: Nachbar-Matches werden geprunt und sind im Dashboard nicht sichtbar (`core_restart`)
- **BL-3.13** — PV-Forecast Dashboard: Nachbar-Matches Tabelle wird nicht als Markdown-Tabelle gerendert (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.17.0

**Datum:** 2026-05-24  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.13** — PV-Forecast Dashboard: Modell-Interpretation auf eigene Seite mit Amateur-Erklärungen (`core_restart`)
- **STG-3.14** — PV-Forecast: Nachbar-Matches mit echter Distanz, Uhrzeit und Feature-Delta anzeigen (`core_restart`)

## Bugfixes

- **BL-3.12** — PV-Forecast: Nachbar-Matches werden geprunt und sind im Dashboard nicht sichtbar (`core_restart`)
- **BL-3.13** — PV-Forecast Dashboard: Nachbar-Matches Tabelle wird nicht als Markdown-Tabelle gerendert (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.16.2

**Datum:** 2026-05-24  
**Items:** 2  
**Gesamt-Deployment:** core_restart

## Technisch

- **STG-2.11a** — Entity-Layer entflechten Phase A: Recorder-Pruning und Template-Rendering extrahieren (`core_restart`)
- **STG-2.11b** — Entity-Layer entflechten Phase B: Intervall-Berechnung in Coordinator/Service verschieben (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.16.1

**Datum:** 2026-05-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **BL-3.10** — Weather-Archive: Incremental-Fetch funktioniert nicht nach HA-Neustart (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.16.0

**Datum:** 2026-05-24  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.5** — PV-Forecast: Permutation Importance für Feature-Einfluss berechnen und anzeigen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.15.0

**Datum:** 2026-05-24  
**Items:** 3  
**Gesamt-Deployment:** none

## Neue Features

- **STG-3.8** — Weather-Archive Diagnose-Metriken in Model Health Tabelle anzeigen (`none`)
- **STG-3.9** — Inkrementelles Weather-Archive-Fetching: nur fehlende/stale Ranges von API holen (`none`)

## Bugfixes

- **STG-10.9** — Release-Pipeline: Robustheit und Backlog-Validierung nach v1.15.0-Incident (`none`)


---

# Release v1.15.0

**Datum:** 2026-05-24  
**Items:** 6  
**Gesamt-Deployment:** none

## Neue Features

- **STG-10.4** — DWD-Wetterdashboard: Regenradar-Integration (`none`)
- **STG-10.5** — DWD-Wetterdashboard: 7-Tage-Ausblick (Karten + Trenddiagramm) (`none`)
- **STG-10.6** — DWD-Wetterdashboard: Warnungen + Layout-Finalisierung und Abnahme (`none`)
- **STG-9.2** — Gate-Agent: Standardisiertes Prompt-Template erstellen (`none`)
- **STG-9.3** — Gate-Agent: Komplettes Optimierungspaket (Pre-Flight + Trivial-Bypass + Diff-Optimierer) (`none`)

## Dokumentation

- **STG-10.8** — Release-Prozess in rules.md und eigenes Guide dokumentieren (`none`)


---

# Release v1.14.0

**Datum:** 2026-05-23  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.12** — pv_forecast: Lokales Wetter-Archiv mit abgestufter Refresh-Strategie (`core_restart`)

## Bugfixes

- **STG-3.11** — pv_forecast: Offline-Fallback wenn Open-Meteo Archive API nicht erreichbar (`core_restart`)
- **STG-7.18** — Release-Deploy: Timeout/SSH-Fehler analysieren und Ablauf korrigieren (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.13.0

**Datum:** 2026-05-23  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-3.8** — Anwesenheitserkennung im Consumption Forecast per Dashboard-Toggle steuerbar (`yaml_reload, core_restart`)

## Bugfixes

- **STG-4.22** — Bugfix: pv_alphaess_battery_fill_level liefert unknown (`yaml_reload`)

## Bugfixes

- **STG-3.10** — pv_forecast: Modell-Training liefert keine Daten — Diagnose und Logging verbessern (`core_restart`)
- **STG-3.9** — pv_forecast: NameError 'np' in Exception-Handler bei Model-Training-Fehler (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.12.1

**Datum:** 2026-05-22  
**Items:** 1  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-4.21** — Bugfix: Markdown-Tabellen-Rendering in PV Forecast V2 (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.12.0

**Datum:** 2026-05-21  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.19** — PV-Forecast: Mahalanobis Feature Weights im Modell-Status anzeigen (`core_restart`)

## Bugfixes

- **STG-7.17** — Release Pipeline: Deploy-Automatisierung und Drift-Handling stabilisieren (`none`)

## Bugfixes

- **STG-2.128** — SOC-Verlauf: IST-Kurve zeigt Anstieg vor dem realen Ereignis (15-Min-Bucket-Floor) (`core_restart`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.11.0

**Datum:** 2026-05-21  
**Items:** 7  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-4.17** — Energy-Dashboard: Erwarteter Morgen-Crossover in alphaess_integration berechnen (`core_restart`)
- **STG-6.13** — Konsolidiere Regel-Hierarchie: rules.md als Master, AGENTS.md als Spezialisierung (`none`)

## Bugfixes

- **STG-10.7** — DWD-Wetterdashboard: Bugfixes für Hero-Bereich und Stunden-Timeline (`yaml_reload`)
- **STG-2.86** — Zirkulationspumpe: Hardcoded Switch-Trigger auf dynamische Auswahl umstellen (`none`)

## Bugfixes

- **STG-2.50** — SOC-Regelung: Ursachen fuer fehlende Sensorwerte und robuste Degradationslogik ermitteln (`none`)
- **STG-4.16** — Energy-Dashboard: Crossover-Sensoren referenzieren falsche Quell-Entität (`yaml_reload`)
- **STG-8.2** — Zirkulationspumpe: SwitchBot IndexError bei turn_on abfangen (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.10.0

**Datum:** 2026-05-17  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-2.126** — Min-SOC Sensor: Modbus als Primärquelle, Cloud als Fallback (`none`)


---

# Release v1.9.0

**Datum:** 2026-05-17  
**Items:** 1  
**Gesamt-Deployment:** none

## Neue Features

- **STG-10.3** — DWD-Wetterdashboard: Heute im Verlauf (Stunden-Timeline + Diagramme) (`none`)


---

# Release v1.8.0

**Datum:** 2026-05-17  
**Items:** 3  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-10.1** — DWD-Wetterdashboard: Projektstruktur und Entitäten-Setup (`deploy_project: ha-dashboard-dwd-package`)
- **STG-10.2** — DWD-Wetterdashboard: Hero-Bereich Jetzt & heute + Regen-Nowcast-Text (`none`)

## Bugfixes

- **STG-2.125** — STG-2.123 nachziehen: SOC Plan Curve Startup-Warnings auf Server deployen (`core_restart`)

## Erforderliche Schritte

1. `core_restart`
1. `deploy_project: ha-dashboard-dwd-package`


---

# Release v1.7.0

**Datum:** 2026-05-17  
**Items:** 7  
**Gesamt-Deployment:** none

## Neue Features

- **STG-2.41** — Erreichbarkeitsprüfung P1→P2 im Fenster T1→T2 mit P90/P10-Betrachtung (`Deploy ha-pv-config package to HA`)
- **STG-6.9** — Backlog-Konflikte: UUID-basierte Auflösung bei konkurrierenden Änderungen (`none`)

## Bugfixes

- **STG-7.13** — Release-Pipeline: Atomarität und Submodule-Push-Resilienz (`none`)
- **STG-7.14** — Deploy-State-Drift: Reconciliation und Force-Override (`none`)
- **STG-7.15** — Backlog-Status: 'completed' vs 'done' normalisieren (`none`)
- **STG-7.16** — Release-Dashboard wird nicht aktualisiert — Dashboard-Release-Projekte bleiben zurück (`none`)

## Technisch

- **STG-2.39** — Tomorrow Reserve: Explizite morgige Recovery-Zeit statt heutiger Proxy (`Deploy ha-pv-config package to HA`)

## Erforderliche Schritte

1. `Deploy ha-pv-config package to HA`


---

# Release v1.6.0

**Datum:** 2026-05-17  
**Items:** 7  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.46** — Batterie-Steuerung: Dashboard-Beschreibungen klarer und verstaendlicher ueberarbeiten (`core_restart`)
- **STG-5.5** — Dashboard-YAML-Regression-Tests für ha-dashboard-energy einführen (`none`)

## Bugfixes

- **STG-2.123** — SOC Plan Curve: Startup-Warnings auf Debug-Level herunterstufen (`core_restart`)

## Bugfixes

- **STG-2.122** — Capacitaetsschaetzung: Update dauert >10s — DB-Query-Optimierung oder Caching (`core_restart`)
- **STG-7.12** — Release-Pipeline: Dashboard-Release-Projekte unabhaengig vom HA-Deploy-Status deployen (`none`)

## Technisch

- **STG-2.121** — AGENTS.md Konsistenz: Verbleibende 5 Subprojekte auf Template-Struktur bringen (`none`)
- **STG-2.24** — AGENTS.md Konsistenz: Template einführen und Subprojekte inkrementell aufräumen (`none`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.5.0

**Datum:** 2026-05-16  
**Items:** 4  
**Gesamt-Deployment:** none

## Neue Features

- **STG-7.8** — Deployment nur durch Release-Manager zulassen (`none`)

## Bugfixes

- **STG-2.120** — _check_enforced_dependencies wirft bei --all fälschlich Fehler (`none`)
- **STG-7.11** — Release-Pipeline: Submodule-Commit und -Push automatisieren (`none`)

## Technisch

- **STG-2.45** — T1-Dynamik verfeinern: Ladeleistungsmodell ueber Vorlauf-Fenster statt nur Best-Hour-Slot (`none`)


---

# Release v1.4.1

**Datum:** 2026-05-16  
**Items:** 2  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-7.10** — released_items.json aus Submodule in Superproject verschieben (`none`)


---

# Release v1.4.0

**Datum:** 2026-05-16  
**Items:** 3  
**Gesamt-Deployment:** none

## Neue Features

- **STG-7.9** — Release-Workflow: Dashboard und Release-Notes müssen immer mitdeployed werden (`none`)

## Technisch

- **STG-2.20** — Deploy-Refactoring Phase C: Manifest-Engine in deploy_manifest.py extrahieren (`none`)
- **STG-2.21** — Deploy-Refactoring Phase D: Transaction-Core in deploy_core.py extrahieren (`none`)


---

# Release v1.3.1

**Datum:** 2026-05-16  
**Items:** 1  
**Gesamt-Deployment:** none

## Bugfixes

- **STG-2.118** — Orange Linie: Steiler Initialabfall auf 80% im Dashboard untersuchen (`none`)


---

# Release v1.3.0

**Datum:** 2026-05-16  
**Items:** 4  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-7.7** — Release Notes als statische HTML-Seiten in www/releases/ (`core_restart`)

## Bugfixes

- **STG-7.7a** — Release Pipeline für STG-7.7 nachholen + Link fixen (`yaml_reload`)

## Technisch

- **STG-2.18** — Deploy-Refactoring Phase A: RemoteExecutor-Interface einführen (`none`)
- **STG-2.19** — Deploy-Refactoring Phase B: Verify und HA-Restart in deploy_verify.py extrahieren (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`


---

# Release v1.2.1

**Datum:** 2026-05-16  
**Items:** 1  
**Gesamt-Deployment:** core_restart

## Bugfixes

- **STG-7.1f** — Bugfix: releases.md Link führt auf Startseite (`core_restart`)

## Erforderliche Schritte

1. `core_restart`


---

# Release v1.2.0

**Datum:** 2026-05-16  
**Items:** 4  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-7.6** — Release Notes: Übersicht statt Wall-of-Text (`yaml_reload`)

## Bugfixes

- **STG-2.91** — SOC-Plan-Kurve: Forecast-Daten für nächsten Tag bei Über-Mitternacht-Forward (`none`)
- **STG-7.2** — Release Pipeline: YAML-Escaping in releases_card.yaml robuster machen (`none`)
- **STG-7.3** — Release Pipeline: !include Verhalten fuer einzelne Cards in HA validieren (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.1.0

**Datum:** 2026-05-16  
**Items:** 9  
**Gesamt-Deployment:** yaml_reload

## Neue Features

- **STG-5.4** — pytest-cov einführen und Coverage-Schwellen definieren (`none`)
- **STG-7.1d** — Release Pipeline Erstaktivierung: Test-Release v1.0.0 und Doku (`none`)
- **STG-7.4** — Release Pipeline: Automatisches Deployment auf HA-Server beim Release (`none`)
- **STG-7.6** — Release Notes: Übersicht statt Wall-of-Text (`yaml_reload`)

## Bugfixes

- **STG-2.117** — PV-Forecast Bootstrap-CSV aktualisieren — Lücken zwischen altem CSV und heute schließen (`none`)
- **STG-2.91** — SOC-Plan-Kurve: Forecast-Daten für nächsten Tag bei Über-Mitternacht-Forward (`none`)
- **STG-7.1e** — Bugfix: duplicate command_line blocks in sensors_system_info.yaml (`yaml_reload`)
- **STG-7.2** — Release Pipeline: YAML-Escaping in releases_card.yaml robuster machen (`none`)
- **STG-7.3** — Release Pipeline: !include Verhalten fuer einzelne Cards in HA validieren (`none`)

## Erforderliche Schritte

1. `yaml_reload`


---

# Release v1.1.0

**Datum:** 2026-05-16  
**Items:** 3  
**Gesamt-Deployment:** none

## Neue Features

- **STG-5.4** — pytest-cov einführen und Coverage-Schwellen definieren (`none`)
- **STG-7.1d** — Release Pipeline Erstaktivierung: Test-Release v1.0.0 und Doku (`none`)
- **STG-7.4** — Release Pipeline: Automatisches Deployment auf HA-Server beim Release (`none`)


---

# Release v1.0.1

**Datum:** 2026-05-16  
**Items:** 2  
**Gesamt-Deployment:** yaml_reload

## Bugfixes

- **STG-2.117** — PV-Forecast Bootstrap-CSV aktualisieren — Lücken zwischen altem CSV und heute schließen (`none`)
- **STG-7.1e** — Bugfix: duplicate command_line blocks in sensors_system_info.yaml (`yaml_reload`)

## Erforderliche Schritte

1. `yaml_reload`

---

# Release v1.0.0

**Datum:** 2026-05-16  
**Items:** 115  
**Gesamt-Deployment:** core_restart

## Neue Features

- **STG-2.100** — System Info Dashboard: View 'HA Config Projekt Overview' anlegen (`yaml_reload`)
- **STG-2.101** — Projekt Overview: echte Versionsnummern und lesbare Zeitstempel (`yaml_reload`)
- **STG-2.109** — Sensor-Fallback und Outlier-Filter im Session-Log sichtbar machen (`core_restart`)
- **STG-2.116** — PV-History-Cache: Eigene SQLite-DB mit stündlichen Daten, 366-Tage-Training, kein Purge (`core_restart`)
- **STG-2.32** — T1 dynamisch an aktuelles SOC und Ladegeschwindigkeit koppeln (`core_restart`)
- **STG-2.35** — Periodische Verifikation im Skip-Apply-Pfad bei stabilem Self-Use (`core_restart`)
- **STG-2.48** — PV-Forecast Dashboard V2: Delta IST/Latest vs. BoD Diagramm erweitern (`yaml_reload`)
- **STG-2.51** — SOC-Regelung: Degradationslogik fuer Sensor-Missing statt Hard-Reset (`core_restart`)
- **STG-2.52** — SOC-Regelung: Telemetry-Erweiterung fuer Sensor-Missing-Analyse (`core_restart`)
- **STG-2.62** — Phasen-Hysterese: Rückschritte nach Erreichen einer höheren Phase verhindern (`core_restart`)
- **STG-2.63** — Dashboard-Fixierung: Abgeschlossene Phasen-Werte einfrieren (`core_restart`)
- **STG-2.67** — SQLite-Optimierung Teil 1: Query-LIMIT und Connection-Reuse (`core_restart`)
- **STG-2.68** — SQLite-Optimierung Teil 2: Executor-Timeout für Evaluation-Sensoren (`core_restart`)
- **STG-2.70** — house_consumption_forecast: k-NN Performance-Optimierung bei gleicher Forecast-Qualitaet (`core_restart`)
- **STG-2.71** — house_consumption_forecast: SCAN_INTERVAL auf 30 Minuten erhoehen (`core_restart`)
- **STG-2.73** — house_consumption_forecast: Vorhersage cachen input-basiert (`core_restart`)
- **STG-2.88** — Zirkulationspumpe: Stuck-/Recovery-Erkennung für beliebige Plugs designen (`yaml_reload`)
- **STG-2.89** — Batterie-Steuerung: Leistungskommando-Dispatch-Chart aus Dashboard entfernen (`yaml_reload`)
- **STG-2.90** — Batterie-Steuerung: Soll-SOC-Plan-Kurve (grün, 6h Forward) im Dashboard (`core_restart`)
- **STG-2.93** — Charge-Control Warm-Start Teil 1: Snapshot erweitern und sofort bei Live persistieren (`core_restart`)
- **STG-2.94** — Charge-Control Warm-Start Teil 2: Runtime-Sensor sofortige Initialisierung (`core_restart`)
- **STG-2.95** — Charge-Control Warm-Start Teil 3: Konsistenzmarker und Tests (`core_restart`)
- **STG-2.98** — Deploy-Metadaten: Pro-Projekt JSON mit Version, Zeit und Branch persistieren (`none`)
- **STG-2.99** — HA-Sensoren: Projekt-Deploy-Metadaten aus Server-JSON lesen (`yaml_reload`)
- **STG-4.12** — PV-Forecast V2 Dashboard: Tages-Verlaufsdiagramme in View 'Tabelle' – Temperatur entfernen, Forecast/Band als Spline-Kurven (`yaml_reload`)
- **STG-4.14** — Dashboard Session-Log visuell aufwerten (Farben, Struktur, Limit-Anzeige) (`yaml_reload`)
- **STG-4.4** — Zirkulationspumpe: Anwesenheitssteuerung auf Zeitfenster umstellen, Steuerung nur manuell (`yaml_reload`)
- **STG-4.5a** — PV-Forecast Confidence: Python-Code für kontinuierlichen Drift-Score und Band-Relativierung vorbereiten (`core_restart`)
- **STG-4.5b** — PV-Forecast Confidence: Template-Sensor Formel überarbeiten – relative Band-Penalty + kontinuierlicher Drift (`yaml_reload`)
- **STG-4.6a** — PV-Forecast V2 Dashboard: Default-Seite auf 'Heute' setzen (`yaml_reload`)
- **STG-4.6b** — PV-Forecast V2 Dashboard: Diagramme zwischen Modell- und Historie-Tab verschieben (`yaml_reload`)
- **STG-4.7** — PV-Forecast V2 Dashboard: Overview-Seite aus V1 als neue Seite übernehmen (`yaml_reload`)
- **STG-4.8** — PV-Forecast V2 Dashboard: Zeitraum-Historien-Diagramme in View Modell von 10 auf 14 Tage erweitern (`core_restart`)
- **STG-5.2** — Testabdeckung über alle Projekte analysieren und Handlungsempfehlung erarbeiten (`none`)
- **STG-5.3** — Smoke-Tests für testlose Subprojekte: alexa-automation, circulation-pump, dashboard-system-info, dashboard-zs7status (`yaml_reload`)
- **STG-6.11** — runtime_decision.py: Null-Handling konsistent machen und Snapshot-Fallback robuster gestalten (`core_restart`)
- **STG-6.12** — Backlog-Epic-Struktur analysieren und sauber regeln (oder ersetzen) (`none`)
- **STG-6.7** — Dashboard-Logging überarbeiten — verständliche Ereignisanzeige statt Fachbegriffe (`core_restart`)
- **STG-6.8** — AGENTS.md vereinheitlichen: allgemeine Regeln zentralisieren, nur projektspezifische Infos lokal belassen (`none`)
- **STG-7.1b** — Release Pipeline Skript: scripts/release_pipeline.py erstellen (`none`)
- **STG-7.1c** — Release Pipeline Dashboard: Releases-Seite in System-Info-Dashboard (`yaml_reload`)

## Bugfixes

- **STG-2.110** — SOC-Plan-Kurve: Maximalwert auf 100% begrenzen statt Ziel-SOC 105% (`core_restart`)
- **STG-2.111** — pv_forecast entity.py: native_value und available mit isinstance-Prüfungen härten (`core_restart`)
- **STG-2.112** — house_consumption_forecast: Past-only intervals sollten Forecast-Quantile auf None setzen (`core_restart`)
- **STG-2.115** — Recorder-Purge auf 30 Tage erhöhen — Dashboard-Charts fixen (`none`)
- **STG-2.22** — Zirkulationspumpe: Guard-Klausel für switch.turn_on/turn_off gegen Switchbot-BLE-Race-Condition (`yaml_reload`)
- **STG-2.23** — PV-Forecast v2: Template-Sensoren mit unit_of_measurement dürfen nicht den String 'unavailable' zurückgeben (`yaml_reload`)
- **STG-2.25** — Zirkulationspumpe: Guard-Klausel vervollständigen und konsistent machen (Follow-up zu STG-2.22) (`yaml_reload`)
- **STG-2.26** — PV-Forecast V2 Template-Sensoren: Fehlerbehandlung vereinheitlichen und Edge Cases härten (`yaml_reload`)
- **STG-2.30** — ForecastScheduler: CancelledError-Handling in teardown(), Typ-Hints für Tasks, WeakRef-Callbacks (`core_restart`)
- **STG-2.54** — Zirkulationspumpe: Durchspülungstimer bleibt nach Abwesenheit im Zustand idle (`yaml_reload`)
- **STG-2.87** — Zirkulationspumpe: Track Last Run End und Flush Timer Reset auf dynamischen Switch umstellen (`yaml_reload`)
- **STG-2.92** — Bugfix: SOC Plan Curve Sensor schreibt nie einen Zustand (`core_restart`)
- **STG-4.9** — PV-Forecast V2 Dashboard: Delta IST vs BoD – letzter Punkt soll letzte abgeschlossene Stunde sein (`yaml_reload`)

## Technisch

- **STG-1.1** — Shared Component Library: open_meteo_client.py und Recorder-Attribute-Helpers deduplizieren (`core_restart`)
- **STG-1.2** — Hartcodierte Defaults aus sensor.py in const.py pro Component auslagern (`core_restart`)
- **STG-2.1** — sensor.py God Objects entflechten – Coordinator / Entities / Utilities trennen (`core_restart`)
- **STG-2.10** — Coordinator entflechten (3/3): MeteoAdapter für Open-Meteo-API-Calls extrahieren (`core_restart`)
- **STG-2.103** — sensor.py Phase 1: State-Helper und DB-Queries extrahieren (`core_restart`)
- **STG-2.104** — sensor.py Phase 2: Sunrise/Sunset, Renderers und Forecast-Source extrahieren (`core_restart`)
- **STG-2.105** — sensor.py Phase 3: Phase3-Strategy und Solar-History extrahieren (`core_restart`)
- **STG-2.106** — sensor.py Phase 4: Control-Targets und Runtime-Decision extrahieren (`core_restart`)
- **STG-2.107** — sensor.py Phase 5: Konkrete Sensor-Klassen extrahieren (`core_restart`)
- **STG-2.108** — MeteoAdapter: Retry-Backoff mit konfigurierbarem Maximum absichern (`core_restart`)
- **STG-2.113** — entity.py Return-Typen: extra_state_attributes auf dict[str, Any] | None alignieren (`none`)
- **STG-2.13** — entity.py Code-Robustheit – explizite Returns und Typprüfungen vereinheitlichen (`core_restart`)
- **STG-2.14** — entity.py Divergenz-Dokumentation – state_class und projektspezifische Keys (`core_restart`)
- **STG-2.2** — except Exception: durch spezifische Exceptions ersetzen (25+ Vorkommen) (`core_restart`)
- **STG-2.27** — ForecastScheduler Basisklasse: Initial-Refresh-Scheduling (async_call_later, HA-Start-Listener) extrahieren (`core_restart`)
- **STG-2.28** — PV-Forecast: Intraday-Minute-Tick, Entity-Lifecycle und Teardown in ForecastScheduler integrieren (`core_restart`)
- **STG-2.31** — pv_forecast entity.py – _prune_attributes_for_recorder O(n²) beheben (`core_restart`)
- **STG-2.33** — GenCounter: Abflachende Hysterese statt Hard-Reset bei Last ≥ Generation (`core_restart`)
- **STG-2.34** — P1-Berechnung: Fenster-bezogen statt globaler Tagesvergleich (`core_restart`)
- **STG-2.36** — T2-Berechnung mit nichtlinearer SOC-Kurve korrigieren (`core_restart`)
- **STG-2.4** — Ungenutzte Imports in coordinator.py, entity.py und sensor.py bereinigen (`core_restart`)
- **STG-2.40** — Phase-1-Entlade-Logik bedingt auf T1-Nähe einschränken (`core_restart`)
- **STG-2.42** — house_consumption_forecast entity.py – _prune_attributes_for_recorder O(n²) beheben (`core_restart`)
- **STG-2.43** — pv_forecast entity.py – PvForecastIntervalSensor Caching einführen (`core_restart`)
- **STG-2.44** — house_consumption_forecast entity.py – IntervalSensor Cache-Granularität auf Minute fixen (`core_restart`)
- **STG-2.59** — Solar-Forecast-History: DB-Query-Last reduzieren (`core_restart`)
- **STG-2.6** — Gemeinsame Patterns in pv_forecast/entity.py und house_consumption_forecast/entity.py analysieren und deduplizieren (`core_restart`)
- **STG-2.60** — Usable-Capacity-Estimate: DB-Query-Last reduzieren (`core_restart`)
- **STG-2.61** — Night-History (Control-Target-Source): DB-Query-Last reduzieren (`core_restart`)
- **STG-2.7** — entity.py Review-Follow-up: ValueError-Handling, Template-Exceptions, Performance und Divergenzen (`core_restart`)
- **STG-2.8** — Coordinator entflechten (1/3): StateRepository für Persistenz und Storage extrahieren (`core_restart`)
- **STG-2.85** — T2-Berechnung: 15-Minuten-Slot-Ansatz durch direkte Cross-Over-Funktion ersetzen (`core_restart`)
- **STG-3.1** — Domain-Logik (model.py, history.py, interval.py, backtest.py) von homeassistant-Imports entkoppeln (`core_restart`)
- **STG-4.10** — PV-Forecast V2 Dashboard: Delta IST vs BoD – Code-Review-Follow-up (Duplikation, Client-Zeit, Invalid-Date) (`yaml_reload`)
- **STG-4.11** — PV-Forecast V2 Dashboard: Neue View 'Tabelle' – Code-Review-Follow-up (Duplikation, sum-Filter, Layout-Konsistenz) (`yaml_reload`)
- **STG-6.1** — Backlog-System auf UUID-basierte interne Referenzen umstellen (`none`)
- **STG-6.2** — Backlog-Datenmodell: uuid Feld optional in Template und Parser einführen (`none`)
- **STG-6.3** — Migrationsskript: Allen bestehenden Backlog-Items UUIDs vergeben (`none`)
- **STG-6.4** — Backlog-Validierung: UUID-Einzigartigkeit und Konsistenz prüfen (`none`)
- **STG-6.5** — Backlog-Referenzen: depends_on und superseded_by auf UUID umstellen (`none`)
- **STG-6.6** — Backlog-Dokumentation und Tooling-Abschluss für UUID-Referenzen (`none`)

## Erforderliche Schritte

1. `yaml_reload`
1. `core_restart`
