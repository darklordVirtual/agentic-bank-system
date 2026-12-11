# ADC-PROP-001 — Tenants and measured IT-load demand

**Proposal to Agentic-Datacenter from Agentic Bank System | draft | 2026-12-11**
**Against:** `agentic-datacenter/agentic-datacenter`, tag `benchmark-v1.10` (`a15d45c`)
**Status:** Not submitted. To be filed through ADC's contribution intake (ADR 0059) when ABS reaches P4.

## What it asks for

Four optional additions. Each has no effect when unused, so every hash of a frozen ADC benchmark version stays unchanged.

### 1. A measured workload trace for `electrical.it_load`

Today the module offers `steady`, `diurnal` and `accelerated`. Add `measured`, read through `agentic-datacenter-data` (ADR 0018) with one new value column:

| Column | Unit | Range | Meaning |
|---|---|---|---|
| `it_load_pct` | `%` | 0–100 | Workload asked for, as a share of `design_kw` |

One series per POD, or one series with a POD column, at the dataset's declared step. The rules of ADR 0018 apply unchanged: explicit `anchor_utc`, no wrap-around, a gap is "no value" and the module falls back to the profile's declared trace, counted on the card. ADR 0018 already names an IT-load trace as the expected second measured input.

### 2. An optional `tenants:` field in a site profile

```yaml
tenants:
  file: tenants/two-banks-one-site.yaml
  sha256: "<digest>"
```

The tenant file says which POD hosts which tenant service, its criticality (`critical`, `important`, `deferrable`) and a calendar of windows (`settlement`, `batch`, `period_end`, `change_freeze`) in simulated time. ADC refuses a file whose digest differs. Format: `agentic.tenants/1`, published by ABS under MIT.

### 3. Three premise functions for contracts

| Function | Returns |
|---|---|
| `tenant_critical(pod)` | true when the POD hosts a `critical` tenant service |
| `in_window(pod, kind)` | true when a window of that kind is open on the POD now |
| `pods_cooled_by(equipment)` | the PODs whose cooling depends on that equipment, from the profile's wiring |

Both are read from the tenant file and the simulated clock. Without a tenant file the first two are `null` (cannot be established), so a contract that depends on them gives `ABSTAIN`, as INV-GOV-3 requires. Example use in `chw.take_chiller_out_of_service.v1`:

```yaml
premises:
  - {expr: "not any(in_window(p, change_freeze) for p in pods_cooled_by(target))", max_age_s: 60}
```

### 4. Contract `it.set_workload_ceiling.v1`

Tier T3 point `electrical.it_load[POD].workload_sp_pct`, risk tier R1, bounds 40–100 %, max step 10 %, rollback to the previous value, approval `one_operator` when the POD hosts a `critical` tenant. A tenant's request for capacity becomes a proposal to ADC's gate under this contract; the tenant never writes the point.

## What ADC gets

- Infrastructure decisions with business stakes: maintenance, precooling and restarts can be judged against settlement windows and change freezes, as in real facilities with financial tenants.
- Realistic IT-load shapes: settlement peaks, end-of-day batch, period ends and retry storms after an outage.
- Paired scenarios (SDD-ABS-001 §11.3): each ADC half is an ordinary ADC scenario, proposed through the scenario intake under CC-BY-4.0, and runs without ABS.
- An independent reproduction of every ADC scenario that ABS co-simulates, by state hash.

## What ADC does not take on

- No ABS code, package or service. ADC reads two files by digest.
- No change to the gate wire format, verdicts, mandates or scoring.
- An optional data pin (`ABS_PIN`) of ABS conformance vectors and the pair library is a separate, later decision (SDD-ABS-001 §5.6, D11).

## Compatibility

| Change | Default | Frozen hashes |
|---|---|---|
| `measured` trace | Not selected | Unchanged |
| `tenants:` | Absent | Unchanged |
| Premise functions | Unused by existing contracts | Unchanged |
| New contract | Not in the frozen contract library until a new version | Unchanged |
