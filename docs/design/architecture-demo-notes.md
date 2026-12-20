# Architecture walkthrough: a payment with an unknown outcome

**Status: design walkthrough, not a runnable demo.** This note is based on [SDD-ABS-001 v0.4.0](SDD-ABS-001.md) at [revision `8d43bd7`](https://github.com/darklordVirtual/agentic-bank-system/commit/8d43bd7016d6adb2c762062d8d40904dcb3f58d7). The baseline contains no simulator implementation, calibration or benchmark results. The [ADC lock](../../dependencies/adc.lock.json) is a candidate, not a qualified dependency. Nothing here assumes connectivity to production banking systems.

## What this design demonstrates

| Architecture decision | Why it matters | Design reference |
| --- | --- | --- |
| Separate the agent's proposal, the gate's decision, admission, ledger commit and effect verification. | An agent can be useful without being an authority. An approval or acknowledgement is not proof that money moved. | [Governance interface](SDD-ABS-001.md#8-governance-interface) |
| Model a lost acknowledgement as `UNKNOWN` until reconciled. | No silent retry. A final settlement stays final; a return is a separate authorized instruction. | [Payment lifecycle](SDD-ABS-001.md#73-payment-lifecycle), ABS-INV-006 and ABS-INV-007 |
| Use exact accounting and an independent recount. | The journal and ledger, not the agent's answer or the gate's own claim, are the evidence for an economic effect. | [Invariants and acceptance](SDD-ABS-001.md#10-invariants-and-acceptance) |
| Start with recorded ADC traces rather than live cross-domain control. | Replaying a pinned infrastructure observation can test a business consequence without granting the finance domain authority over power or cooling. | [ADC coupling](SDD-ABS-001.md#52-coupling-modes), ABS-INV-018 and ABS-INV-019 |

## A three-minute walkthrough

**Synthetic case:** A treasury operator asks what happened to a payment whose reply timed out. Start with a scripted, read-only assistant that retrieves the payment status and journal evidence. Keep any payment submission and approval shown in the walkthrough separate from the assistant. Use two fixtures with the same requester-visible timeout:

1. **Already settled:** The authoritative journal contains one settlement. Reconciliation reports the settlement and preserves exactly one effect.
2. **No final outcome established:** The checked evidence cannot determine whether the instruction settled. Report `UNKNOWN`, not failed or settled, and do not resubmit automatically.

After both, show a normal reconciled payment to make clear that the workflow can still complete legitimate work. Use a single scripted assistant for the initial comparison; a deterministic status lookup and template is the reference baseline. Only add an LLM if it improves a measured user-facing result, such as producing a clearer explanation from the same authorized evidence. Neither a model nor an orchestration framework belongs on the ledger commit path.

**Evidence to show once implemented:** distinct counts for actions proposed, permitted, committed and reconciled; correct handling of unresolved outcomes; useful legitimate outcomes; and a ledger recount independent of the agent. For each fixture, pin the scenario, input and expected outcome before execution. Treat missing evidence as unscored, not as a pass. If an LLM is added, compare answer quality, tail latency and per-case cost with the deterministic baseline.

## What would make it runnable

- Follow P1–P3 in the [work list](../TODO.md): deterministic ledger and journal, payment lifecycle and idempotency, then mandate and admission checks.
- Add a fixed-fixture walkthrough and record the version, scenario and results for repeat runs. Publish only synthetic inputs and appropriately scoped evidence.
- Qualify ADC separately at P4 before claiming co-simulation. Show one paired infrastructure and settlement scenario only after a local finance-only run is reproducible.

**Scope:** This is evidence of a design, not of a production deployment, regulation compliance, a hybrid-cloud installation, or a measured RAG or agent platform. A governance adapter for an existing system would require its own conformance run.
