# System 3 (The Guardian / AMS) — Consolidated Architecture Overview

> Date: 2026-07-04. Supersedes stale assumptions in `README.md` /
> `00-dependencies-and-prerequisites.md` where noted. Written to be the single
> "what / with what / connected how" reference before the build starts.
>
> **Key new constraint ratified here: System 1 (Computer 1, the Brain) is NOT an
> always-on host — it has intermittent power/internet. System 3 must have zero
> runtime dependency on System 1 or on any database hosted on Computer 1.**

---

## 1. What System 3 is

System 3 is a small, always-on **risk middleware** ("the Guardian") that sits between
Layer 3's scored signals and System 2's order execution. Its one job: **no order
reaches the broker without passing a deterministic, auditable risk gate.** It does
math, not ML. It is the simplest, most reliable component in the platform.

- **Host:** Computer 3 — small always-on box (1–2 vCPU / 1–2 GB; VPS, Pi 4/5, or old
  laptop). No GPU. Must run 24/7 independent of Computers 1 and 2.
- **Latency budget:** < 100 ms median per gate decision on H1.
- **Failure posture:** default-safe. Missing data, stale input, DB error, or any
  internal exception ⇒ **REJECT**, never approve. If System 3 is down, System 2
  pauses (EXEC-008) rather than trading unguarded.

The five inviolable principles (unchanged from the AMS design): preservation over
profit; dynamic sizing; regime-aware risk; layered circuit breakers; full
transparency (every decision logged with reasons, forever).

## 2. Placement and connectivity

All inter-system traffic goes through **cloud services (GCS + Pub/Sub)**, never
host-to-host. This is what makes an intermittent System 1 harmless: nothing
downstream ever connects to Computer 1.

```
┌──────────────────────────┐
│ SYSTEM 1 — Brain (Comp 1)│  INTERMITTENT (power/internet not guaranteed)
│ Layers 0–3: qualify,     │
│ regime, signals, train   │
└─────────┬────────────────┘
          │ when online: upload artifacts + pull journals
          ▼
┌──────────────────────────────────────────────────────────────┐
│ CLOUD (always available)                                     │
│  GCS bucket                     Google Cloud Pub/Sub (D-002) │
│  ├─ models/…  latest.json       ├─ Scored_Signal_Queue       │
│  ├─ risk/strategy_stats.json    ├─ AMS_Outbound_Queue        │
│  └─ ams/journal-exports/…       ├─ AMS_Inbound_Queue         │
│     (S3 → S1 write-back)        └─ DLQs per topic            │
└──────┬──────────────────────────────┬────────────────────────┘
       │ pull + verify + cache        │ publish/subscribe (HTTPS)
       ▼                              ▼
┌──────────────────────┐    ┌───────────────────────────────┐
│ SYSTEM 2 — Hand      │    │ SYSTEM 3 — Guardian (Comp 3)  │
│ (Comp 2, always on   │    │ ALWAYS ON                     │
│  in market hours)    │    │  Decision Gate A–J            │
│  scores signals →    │───▶│  Risk engine (Quarter-Kelly)  │
│  Scored_Signal_Queue │    │  Circuit breakers             │
│  executes orders ←   │◀───│  Account state machine        │
│  AMS_Outbound_Queue  │    │  Post-trade processor         │
│  fills/closes →      │───▶│  Performance + decay tracking │
│  AMS_Inbound_Queue   │    │  Local PostgreSQL (own DB)    │
│  OANDA (only S2      │    │  Telegram/SMTP notifications  │
│  touches broker)     │    │  Health + override API        │
└──────────────────────┘    └───────────────────────────────┘
```

Data flows:

1. **In — signals:** System 2 (Layer 3/4 side) publishes scored signals to
   `Scored_Signal_Queue`. Contract: signal id, pair, direction, strategy, regime,
   model score, proposed entry/SL/TP, timeframe, produced-at timestamp.
2. **Out — approved orders:** System 3 publishes fully-sized, approved orders to
   `AMS_Outbound_Queue`. System 2 executes them verbatim (sanity check only, never
   resizes — see `system-2-execution-engine/docs/SYSTEM_BOUNDARY.md`).
3. **In — fills:** System 2 publishes fill/close confirmations (broker order id,
   fill price/time, realized P&L, slippage, status) plus periodic account snapshots
   (balance/equity/margin/open positions from OANDA — System 2 owns the OANDA key)
   to `AMS_Inbound_Queue`.
4. **In — slow-moving reference data:** System 3 pulls from **GCS** (not from
   System 1 directly): per-strategy backtest stats, regime→strategy maps, holiday
   calendar, macro-event windows. Cached locally; last-known-good used when GCS is
   unreachable; **stale reference data degrades risk conservatively** (e.g. no
   strategy stats ⇒ floor sizing 0.1%, or reject).
5. **Out — write-back for the Brain:** System 3 periodically exports its trade
   journal, decision log, and per-strategy live performance to
   `gs://…/ams/journal-exports/`. System 1 ingests these **whenever it happens to
   be online** — this is how live-vs-backtest feedback reaches retraining without
   any live link.

## 3. Consequences of "System 1 is not always on" (design rules)

1. **System 3 owns its own datastore on Computer 3.** The earlier plan to create
   AMS tables inside `ForexBrainDB` is void — `ForexBrainDB` lives on Computer 1's
   host PostgreSQL and can vanish at any time. System 3 runs a **local PostgreSQL 16**
   (same engine as FND-004 for skill/tooling reuse; SQLite acceptable fallback for
   a Pi) holding all AMS tables. This mirrors System 2's logged decision D-001
   (local datastore per always-on host).
2. **No synchronous call to any System-1 resource, ever.** Everything System 3
   needs from the Brain arrives as versioned, checksummed **artifacts in GCS**.
3. **The live loop is only S2 ↔ Pub/Sub ↔ S3.** Both are always-on hosts; the
   queue is cloud-hosted; System 1 being dark for days must not delay or degrade a
   single gate decision.
4. **Feedback to training is asynchronous.** Journal exports to GCS, consumed by
   System 1 opportunistically. Retraining cadence therefore tolerates gaps.
5. **No VPN requirement.** With Pub/Sub + GCS over HTTPS (matching System 2's
   D-002 isolation story), the earlier Tailscale/WireGuard prerequisite becomes
   optional (useful for SSH administration only). NTP on Computer 3 remains
   mandatory (UTC-day loss budgets).

## 4. What System 3 must contain (components)

The 14-task roadmap (AMS-001…014) stands; this is the component view:

| # | Component | Task | What it does |
|---|-----------|------|--------------|
| 1 | **Core service skeleton** | AMS-002 | Long-running Python service under systemd; queue consumers/producers; config loader (`risk_config.json` = single source of every threshold); structured JSON logs; `/health` endpoint. |
| 2 | **Decision Gate A–J** | AMS-003, 008 | Sequential 10-layer checklist per signal: account state → daily budget → drawdown → consecutive losses → concurrency → pair exposure → correlated exposure → volatility adjust → Kelly sizing → duration/weekend/macro windows. Every outcome (approve/reduce/reject + reasons) → `ams_decision_log`. |
| 3 | **Account state machine** | AMS-004 | DEMO / ACTIVE / CAUTION / PAUSED / CIRCUIT_BROKEN / RECOVERY, persisted, reconstructed from DB + fills on restart. |
| 4 | **Risk engine** | AMS-005 | Quarter-Kelly (cap 2%/trade, floor 0.1%) × drawdown, consecutive-loss, regime-compat, deployment-stage multipliers. ATR-based stop distance → units. **Must fix by construction the defects in the FIX-S3 register** (see §7). |
| 5 | **Circuit breakers** | AMS-006 | Eight layered breakers (soft-stop 2%/day, hard 3%/day, 6%/week, 20% max DD, 5 consecutive losses, margin, correlation shock, volatility spike). Fire on math; log to `ams_circuit_breaker_log`; drive state machine; emit flatten/halt commands to System 2. |
| 6 | **Post-trade processor** | AMS-007 | Consumes fills idempotently (keyed on broker order id); updates balance/equity/drawdown/counters; reconciles against System-2-relayed OANDA snapshots; alerts on divergence. |
| 7 | **Performance tracker** | AMS-009 | Equity curve, rolling Sharpe/Calmar, expectancy, per-strategy × per-regime live win rates (the table Gate layer F reads, O(1) lookup). |
| 8 | **Strategy-decay auditor** | AMS-010 | Live vs backtest divergence; quarantines strategies (>20% divergence ⇒ pause strategy) — result exported to GCS for System 1. |
| 9 | **Notification service** | AMS-011 | Telegram (primary) + SMTP email (fallback/digests); urgency routing; CRITICAL → all channels; queued retry. |
| 10 | **Graduated deployment manager** | AMS-012 | Paper → Micro → Small → Full stages with advance/demote criteria and stage risk multipliers (0.5/0.5/0.75/1.0). |
| 11 | **Weekend/holiday manager** | AMS-013 | Friday-close protocol, Sunday-open gap window, holiday calendar, macro-event windows → feeds Gate layer I. |
| 12 | **Human overrides** | AMS-014 | Pause / flat-all / breaker-reset via authenticated Telegram commands + local CLI; every override audited. |

## 5. Data System 3 owns (local PostgreSQL on Computer 3)

`ams_account_state` (current, single row per account) · `ams_decision_log` (every
gate outcome + reasons, forever) · `ams_circuit_breaker_log` (forever) ·
`trade_journal` (full per-trade metadata, forever) · `equity_curve` ·
`daily_summary` · `strategy_performance` (per strategy × regime live stats) ·
`regime_exposure` · `risk_state` · `override_audit`. Portable DDL, UTC everywhere,
`INSERT … ON CONFLICT` idempotent writes (same conventions as the main repo).
Backups: nightly `pg_dump` → GCS (doubles as the journal export transport).

## 6. Technology choices (with what to build it)

| Concern | Choice | Why |
|---|---|---|
| Language/runtime | **Python 3.12** | Same as Systems 1–2; pure math logic, no heavy deps. |
| Service framework | Plain asyncio service + **FastAPI** for `/health` + override/read API | Matches Layer 5 stack; tiny footprint. |
| Queue | **Google Cloud Pub/Sub** (reuse System 2's `QueueBackend` abstraction with `local` file backend for dev) | Logged decision D-002 — **supersedes the older "Redis recommended" note** in the dependencies doc. HTTPS, no VPN, ack/redelivery/DLQ built in, decouples from System 1 entirely. |
| Artifacts/reference data | **GCS** with `latest.json` pointer + SHA256 verify, last-known-good cache | Same pattern System 2 already implements. |
| Datastore | **Local PostgreSQL 16 on Computer 3** (SQLite fallback if Pi is too small) | §3 rule 1; keeps SQL dialect identical to the rest of the platform. |
| Notifications | **python-telegram-bot** + SMTP (stdlib `smtplib`/`aiosmtplib`) | Mobile-first alerts + email fallback per AMS-011. |
| Secrets | SOPS+age (FND-003 pattern), env-injected; System 3 holds Telegram/SMTP/DB/GCP creds, **never the OANDA key** | Least privilege; broker access stays in System 2 only. |
| Process management | **systemd** unit with restart=always + watchdog | Simplest reliable always-on supervision; state reconstruction on restart is a hard requirement. |
| Observability | Structured JSON logs (rotating, 10MB×14), p95 decision-latency metric, heartbeat file/queue message System 2 checks for EXEC-008 | FND-005 SLO: <100 ms; S3-down must both page the operator and pause S2. |
| Testing | pytest fixture suite: sizing-to-the-cent fixtures, breaker scenario tests (incl. March-2020 gap replay), gate golden files | Success criteria in README. |

## 7. Correctness requirements inherited from the FIX-S3 register

The risk logic currently scattered in Layer 4/7 is **known-buggy**; System 3 is the
rewrite venue. Non-negotiable build requirements from `docs/proposed-fixes/system-3/`:

- **FIX-S3-001:** exposure/correlation gates must evaluate against the *real* open
  book (from fills + broker snapshots persisted in `ams_account_state`), never an
  in-process list that resets each run.
- **FIX-S3-002/004:** all exposure caps and risk amounts in **one unit system**
  (account currency, % of equity), with explicit pip-value/quote-currency
  conversion — unit tests to the cent.
- **FIX-S3-003:** Kelly inputs (win rate, payoff) must come from *measured live
  stats* per strategy×regime (AMS-009 table), refreshed continuously — no frozen
  constants like `FIXED_WIN_RATE=0.45`.
- **FIX-S3-005:** any outcome/audit computation must use only information available
  at decision time (no entry-bar leakage; no float-equality matching).

## 8. Build order

Prereqs first: Computer 3 provisioned (NTP, systemd, Python 3.12, local Postgres),
GCP service accounts (Pub/Sub + GCS scopes), Telegram bot + SMTP creds in SOPS.

1. **AMS-001** schema — on local Computer-3 Postgres (FND-004 engine decision is
   done: PostgreSQL; the blocker in the old docs is cleared).
2. **AMS-002** service skeleton + `risk_config.json` + health/heartbeat.
3. **AMS-004** state machine → **AMS-005** risk engine ∥ **AMS-006** breakers.
4. **AMS-003** gate A–C (needs System 2 publishing scored signals) and **AMS-007**
   post-trade (needs System 2 fill events) → **AMS-008** gate H–J + outbound queue.
   *Gate is end-to-end here; run in DEMO/shadow mode logging everything.*
5. **AMS-011** notifications + **AMS-014** overrides (safety before scale).
6. **AMS-009** performance → **AMS-010** decay auditor, **AMS-012** deployment
   manager, **AMS-013** weekend/holiday.

Every increment leaves the system default-safe: a gate layer that doesn't exist yet
rejects (or the whole gate runs shadow-only in DEMO).

## 9. Open decisions still to record

1. **Computer 3 form factor** — VPS vs Pi vs old laptop (affects Postgres-vs-SQLite
   and the <100 ms budget headroom).
2. **Pub/Sub project/topic naming + service-account split** with System 2 (joint
   contract task; System 2's `QueueBackend` code should be extracted/shared).
3. **Journal-export cadence & format** to GCS for System 1 ingestion (daily parquet
   vs per-trade JSON).
4. **Where the strategy×regime stats table is materialized** for O(1) gate reads
   (plain table + covering index is the default answer).
