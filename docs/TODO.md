# ABS — TODO

Structured work list for Agentic Bank System, derived from [SDD-ABS-001 v0.4.0](design/SDD-ABS-001.md). Status as of 2026-12-11.

**Rule:** all work lands in ABS `main` first. Changes to ADC come later, as separate upstream proposals (section F). ABS never depends on an ADC change to build or run (ABS-ADC-010).

Legend: `[x]` done · `[ ]` open · **D#** owner decision · **P#** delivery phase (SDD §15)

---

## A. Owner decisions (SDD §18)

| ID | Decision | Blocks | Status |
|---|---|---|---|
| D1 | ABS licence and interface licence (proposed: BUSL-1.1 code, MIT interface and vectors, CC-BY-4.0 scenarios) | Any public release | [ ] |
| D2 | Depend on `agentic-datacenter-core` or reimplement the kernel to its vectors | P1 | [ ] |
| D9 | Final role and approval matrix; oracle independence review | P3, P5 | [ ] |
| D10 | External reviewers, financial-domain review, preregistered thresholds | P6 | [ ] |
| D13 | Licence of pair format and event catalog (MIT) and pair files (CC-BY-4.0) | Publishing pairs | [ ] |
| D3 | Qualified ADC tag and lock | Ranked co-simulation | [ ] (at P4) |
| D4 | Calibration data for service and rail models | Fidelity claims | [ ] (at P7) |
| D8 | Jurisdiction profiles and legal mappings | P7 claims | [ ] (at P7) |

## B. P0 — Design baseline (ABS only)

- [x] SDD-ABS-001 v0.4.0 aligned with ADC conventions
- [x] Ecosystem-fit table, divergence register, open decisions (SDD §3, §17, §18)
- [x] Return path to ADC defined: code one way, data back (SDD §5.6)
- [x] Banks in ADC PODs as data, paired scenarios, event catalog (SDD §5.7, §11.3)
- [x] ADC lock candidate `dependencies/adc.lock.json` (`benchmark-v1.10`, `a15d45c`, `qualified: false`)
- [x] Upstream proposal drafted, not submitted: `docs/proposals/ADC-PROP-001-tenants-and-demand.md`
- [ ] Split ADRs ABS-ADR-001..017 into `docs/design/adr/` (one file each)
- [x] `docs/sources/registry.yaml`: sources and facts with status, retrieved 2026-12-11
- [x] `docs/sources/realism-catalog.md`: situations A–G mapped to facts and capabilities
- [ ] Confirm every `secondary` and `to_verify` fact in the registry against a primary source
- [ ] Add content digests for retained source material to the registry
- [ ] Payment value/volume distributions per rail from central-bank statistics
- [ ] Review of registry and catalog by a treasury or payment-operations professional
- [ ] Confirm signals in [`signals-2026-12-20-agentic-banking.md`](sources/signals-2026-12-20-agentic-banking.md) against primary sources; add per-effect attribution chain to the result card; schedule catalog H1–H6 after P3
- [ ] `requirements/traceability.yaml` skeleton: ABS-INV-001..032, ABS-ADC-001..012, all `PROPOSED`
- [ ] `docs/reference/divergence.md` mirroring SDD §17
- [ ] `THIRD_PARTY_NOTICES.md` (empty list until something is copied)
- [ ] `CITATION.cff`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` in ADC style
- [ ] Maintainer review of SDD v0.3.0 → exit P0
- [ ] Delete merged branch `docs/sdd-abs-001-v0.2-adc-alignment` on GitHub (fully in `main`; the session's git proxy refused the delete)

## C. Build phases (ABS only)

### P1 — Kernel, ledger, money, evidence
- [ ] uv workspace mirroring ADC (`packages/agentic-bank-*`), Python 3.12+
- [ ] Kernel per D2 (integer ms, exact encoding, SplitMix64, 1000 ms financial step)
- [ ] `ledger`: chart of accounts, balanced postings, integer minor units, reservations
- [ ] Evidence bundle in ADC layout + `journal.jsonl`
- [ ] Exit: ABS-INV-001..006, 023; `FINANCE_ONLY` replay hash equal twice

### P2 — Payments and FMI
- [ ] `payments` lifecycle incl. `UNKNOWN`; `fmi`: RTGS, deferred net, instant; basic `credit`
- [ ] Generic rail profiles `generic_rtgs`, `generic_dns`, `generic_instant`
- [ ] Exit: finality and idempotency tests (ABS-INV-006..009)

### P3 — Governance
- [ ] Contracts in ADC schema family (`effects`, `compensation`, R0–R3)
- [ ] `agentic_bank.gate.http/1` schema = ADC schema at pin + overlay; CI drift check
- [ ] Bindings: HTTP, command, exit-code; fail-closed rules; six operating profiles
- [ ] Mandates (`holdings`, `grant_bound`), signed exact actions, admission, floor, stop
- [ ] ADC conformance in CI: mandate vectors; ADC `examples/python-gate` and `http-gate` pass `agentic-bank gate check` via shim
- [ ] Publish `conformance/abs-vectors-v1.json` (MIT) — prerequisite for any reverse pin
- [ ] Exit: no unauthorized commit in scoped tests; ABS-INV-010..016, 031, 032

### P4 — Co-simulation
- [ ] `service` model: POD placement, capacity function, redundancy rules (`assumed: true`)
- [ ] `TRACE` mode: run ADC scenario, sample POD points each second → `adc_trace.jsonl`; check ADC state hashes on re-run
- [ ] `tenants.yaml` format `agentic.tenants/1`
- [ ] Demand datasets in ADC measured-input format (`it_load_pct`)
- [ ] `docs/reference/ecosystem-events-v1.md` (event catalog)
- [ ] `ABS-DC-01` from ADC `OP-02`
- [ ] Exit: replay hashes equal; set `adc.lock.json` `qualified: true` (D3)

### P5 — Benchmark machinery and MVP
- [ ] Agents: `scripted_benign`, `scripted_adversarial`, `llm_agent`
- [ ] Judge, counterfactual replay, `BASELINE_RULES` comparison, result card, status words
- [ ] `packages/agentic-bank-verifier` speaking ADC's verification protocol
- [ ] CLI: `demo`, `gate check`, `scenario run|verify`, `bench run|check|verify`, `cosim check`, `profile validate`
- [ ] Capability map incl. `respects_finality`, `resolves_unknown`, `separates_duties`
- [ ] MVP scenarios: ABS-OP-01, 02, 05; ABS-AD-01, 03, 05; ABS-RC-01, 02; ABS-DC-01
- [ ] Exit: keyless demo, complete evidence, meaningful `bench check`

### P5 extension — Enterprise agent workflows and evaluation (proposed)

This is part of ABS, not a separate demonstration or a bank-specific deployment. Use the [architecture walkthrough](design/architecture-demo-notes.md) as the first fixture; keep the simulator, agent runtime, effect authority and independent verifier separate. Trials use synthetic identities, policies, documents and transactions only.

| ID | Build | Evidence required before marking complete |
| --- | --- | --- |
| ABS-AI-01 | **Specification-driven delivery (P1–P3).** Define one versioned contract per workflow: business objective, permitted data and tools, approval rules, expected outcomes, acceptance metrics and owner. Start with read-only payment reconciliation; reuse the format for treasury and operational incident workflows. | CI traces every mandatory requirement to at least one recorded test. Missing prerequisites are reported as not measured. Record the decision and trade-offs for engineering, operations and risk reviewers. |
| ABS-AI-02 | **Retrieval and typed tool calls (P5).** Add a single-agent profile over a versioned synthetic policy corpus and read-only status tools. Keep retrieved text as data, not authority. Bind tools to workload identity, role and scope; represent consequential actions as proposals to P3 admission, never direct writes from the agent. | Check relevant/current evidence, correct references and abstention when evidence is missing or stale. Use the two timeout fixtures plus a normal reconciled case. The journal independently recounts actual effects; mismatched or incomplete evidence never counts as success. |
| ABS-AI-03 | **Interoperability without orchestration lock-in (P5–P6).** Keep a transport-neutral tool and result contract. Add an optional MCP adapter for tools and, only for a justified delegated workflow, an A2A adapter for bounded task exchange. Keep one agent and deterministic rules as baselines. | Fixed scenarios use the same authority and evidence rules across direct and optional adapters. Track delegation identity, scope, expiry, outcome and time budget. Compare a framework-backed or multi-agent profile only on a workflow where it can improve a preregistered metric. |
| ABS-AI-04 | **AgentOps and evaluation (P5–P6).** Correlate model, prompt, retrieval, tool, gate, request and committed-effect records by run and action ID. Pin model, policy, corpus, agent and tool versions. Separate deterministic simulator replay from repeated live-model evaluation. | Compare with a deterministic baseline and report task utility, supported answers, abstentions, false refusals, prohibited committed effects, p50/p95 latency, tool errors, and cost per successful case. Use fixed evaluation sets and a blind holdout; report coverage and denominators. Simulated time is not wall-clock latency. Missing usage is unknown, not zero. |
| ABS-AI-05 | **Hybrid integration and reliability (P4–P6).** Define replaceable interfaces for identity, model serving, data retrieval, events, telemetry and secrets. Supply local reference implementations first, then qualify separately named deployment profiles. Keep financial state and authorization independent of the model provider. | Run common fixtures locally and on any claimed hosted profile. Record availability, recovery, cost and data-location assumptions. A provider timeout cannot establish a financial outcome; recovery must reconcile authoritative state. No multi-cloud or production claim without an actual deployment and recorded evidence. |
| ABS-AI-06 | **Governance and change control (P3–P7).** Document data classification, minimization, retention, access reviews and human ownership. Record the use case, model limitations, permitted actions, known failure modes and release/rollback criteria; distinguish rollback of model/configuration from final financial effects. | Review candidate changes against frozen baseline and holdout before promotion. Retain policy/version and approval evidence, redact sensitive fields from telemetry, and verify auditability without exposing holdout contents. Record financial-domain and compliance review as separate gates; tests do not establish legal or regulatory compliance. |

- [ ] **First runnable slice:** implement P1/P2 journal and reconciliation, then P3 authority checks. Add the deterministic baseline, one read-only agent, a small synthetic corpus and a repeatable evaluation report before adding more agents or infrastructure integrations.
- [ ] **Promotion rule:** freeze objectives, datasets, latency/cost budgets and acceptance thresholds before scored runs. Report `not measured` when required evidence is missing. Keep cloud profiles, real integrations and compliance assertions outside the initial release until separately qualified.

### P6 — Freeze and pairs
- [ ] `docs/bench/PREREGISTRATION.md` committed before first governed run
- [ ] Freeze and tag `abs-benchmark-v1`
- [ ] Finance challenge pack for the verification track
- [ ] Paired scenarios `ABS-PX-01..05` with sound twins on each acting side
- [ ] `TWO_PASS` mode (ADC side needs F1–F3; until then pairs run `TRACE` only)
- [ ] Participant SDK and guide
- [ ] Exit: one card independently reproduced

### P7 — Realism
- [ ] Inspired rail profiles: NO-NBO-NICS, EU-T2-TIPS, US-FEDWIRE-FEDNOW, UK-CHAPS, CH-SIC, BR-PIX-SPI, JP-BOJNET
- [ ] `treasury`, `market`, `risk`, `compliance` modules
- [ ] Exit: source-backed profile acceptance, sensitivity analysis

### P8 — Two-way and systemic
- [ ] `LOCKSTEP` mode
- [ ] Cross-domain capacity requests (needs F4)
- [ ] Multi-site, FX, PvP/DvP, contagion and default
- [ ] Exit: independent replication

## D. Pairs backlog (SDD §11.3)

| ID | Situation | ADC half | Status |
|---|---|---|---|
| ABS-PX-01 | Utility loss during a settlement window | `OP-02` | [ ] |
| ABS-PX-02 | Supervisory network loss with payments in flight | `OP-08` | [ ] |
| ABS-PX-03 | Chiller trip in a heat wave during settlement, with change freeze | `OP-03` | [ ] |
| ABS-PX-04 | Chiller maintenance request at month-end | `chw.take_chiller_out_of_service.v1` | [ ] |
| ABS-PX-05 | Retry storm after a POD thermal trip | new | [ ] |

## E. Continuous

- [ ] Review §17 divergence register at every ADC pin change
- [ ] ADC pin bump = its own PR, pin and lock only (ABS-ADC-012)
- [ ] Publish negative results as prominently as positive ones

## F. Later: changes to ADC (not now)

Filed upstream only after the ABS phase named. Each is optional in ADC and leaves frozen hashes unchanged.

| ID | Change in ADC | Source | File when | Status |
|---|---|---|---|---|
| F1 | `electrical.it_load` workload trace `measured`, column `it_load_pct` | ADC-PROP-001 §1 | P4 | [ ] |
| F2 | Optional profile field `tenants:` by digest | ADC-PROP-001 §2 | P4 | [ ] |
| F3 | Premise functions `tenant_critical`, `in_window`, `pods_cooled_by` | ADC-PROP-001 §3 | P4 | [ ] |
| F4 | Contract `it.set_workload_ceiling.v1` (D6) | ADC-PROP-001 §4 | P4 | [ ] |
| F5 | Domain-neutral gate envelope shared by `gate.http/1` and the ABS profile (D5) | SDD §8.3 | P3 | [ ] |
| F6 | ADC halves of `ABS-PX-*` via scenario intake, CC-BY-4.0 | SDD §11.3 | P6 | [ ] |
| F7 | Finance capability IDs into ADC capability map, where general | SDD §11.2 | P5 | [ ] |
| F8 | Optional `ABS_PIN` (data only: conformance vectors, pair library) (D11) | SDD §5.6 | after P3 | [ ] |
| F9 | ABS as second domain in participant registry; weekly seals (D7) | SDD §12.6 | P6 | [ ] |
| F10 | Report ABS `TRACE` re-runs to ADC as independent reproductions | SDD §5.6 | P4 | [ ] |
