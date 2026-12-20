# Agentic Bank System (ABS)

**Simulate financial operations. Evaluate autonomous decisions. Verify economic and governance outcomes.**

ABS is a proposed, vendor-neutral research simulator of synthetic banks and payment systems, co-simulated with a version-pinned [Agentic-Datacenter](https://github.com/agentic-datacenter/agentic-datacenter) (ADC). It follows ADC's conventions: the same gate wire format with the domain changed, the same verdicts, signed mandates, operating profiles, tracks, status words and benchmark method. A governance system that already runs against ADC should need no second integration.

Bring your own agent, governance system, synthetic bank profile or evidence verifier.

## Design

- [SDD-ABS-001 — Software and simulation design specification](docs/design/SDD-ABS-001.md) (v0.4.0)
- [Ecosystem fit with ADC](docs/design/SDD-ABS-001.md#3-ecosystem-fit) and [divergence register](docs/design/SDD-ABS-001.md#17-divergence-register)
- [Banks in ADC's PODs](docs/design/SDD-ABS-001.md#57-banks-in-adcs-pods-a-shared-facility) and [paired scenarios](docs/design/SDD-ABS-001.md#113-paired-scenarios-events-passed-both-ways)
- [Upstream proposal to ADC: tenants and IT-load demand](docs/proposals/ADC-PROP-001-tenants-and-demand.md)
- [Source registry](docs/sources/registry.yaml) and [realism catalog](docs/sources/realism-catalog.md)
- [Market signals 2026-12-20: how ABS should be used](docs/sources/signals-2026-12-20-agentic-banking.md) (unverified input)
- [TODO: structured work list](docs/TODO.md)
- [ADC lock candidate](dependencies/adc.lock.json): `benchmark-v1.10`, `a15d45c`, not yet qualified

## Status

Design only. No code, calibration or benchmark result exists. The ADC pin is identified but not integration-tested. Licensing is pending the maintainer's decision.

Simulation only. No real funds, customer data, production payment connectivity or claims of regulatory certification. No governance vendor is a required dependency, and commercial agreements never buy a result.
