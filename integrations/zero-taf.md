# Integration: Agent Discovery Card ↔ Zero-TAF

**Status:** Proposed integration note ( lodged by the Zero-TAF programme, 2026-11-29; adoption is the owner's call)
**Provenance:** Zero-TAF Wave 6 binding programme — record: CR-ZTAF-007 in [`Zero-TAF/ztaf-governance`](https://github.com/Zero-TAF/ztaf-governance); binding assertions: [`Zero-TAF/ztaf-bindings/mappings/agentic-operation.md`](https://github.com/Zero-TAF/ztaf-bindings/blob/main/mappings/agentic-operation.md)

## What this integration is

The discovery card describes what an agent **can do and under which constraints**. Zero-TAF — the sibling trust framework — realises exactly those declarations as **runtime-enforced decision classes**: the card becomes the authoritative capability declaration a deterministic decision point enforces before every agent action, fail-closed.

Direction of authority is one-way from each side: Spec-445 owns the card; Zero-TAF owns the trust semantics. Neither side copies the other.

## The mapping (implemented and demonstrated)

| Card concept | Zero-TAF realisation | Reference |
|---|---|---|
| Declared skills/operations | Decision classes evaluated per action, deny-by-default | ZT-NM-CON-1, ZT-NM-ENF-2 |
| Card constraints (parameter bounds) | Mandate-constraint bounds checked before execution; violations deny | ZT-NM-MAN-3, ZT-NM-ENF-2 |
| Card escalation thresholds | Escalation to a human with a complete evidence bundle | ZT-NM-OVR-1..3 |
| Agent identity in the card | Subject binding of a per-task mandate chain | ZT-NM-IDE-1 |

Reference implementation: [`Zero-TAF/ztaf-reference-harness`](https://github.com/Zero-TAF/ztaf-reference-harness) — `ztaf_harness/ao.py` (`card_to_policy_fragment`, `bootstrap`); worked demonstrations: [`Zero-TAF/ztaf-examples`](https://github.com/Zero-TAF/ztaf-examples) (`aop-ran-anomaly`, `payments-safr` — each runs card → bootstrap → enforced decisions → grade card, byte-reproducibly).

## What a trust-aware card would add (future, via the Extension-proposal process)

Zero-TAF's grade model suggests two additive card fields — a `trust` block carrying the agent's **mandate reference** (the signed statement of decision rights it operates under) and its **required/evidenced assurance grade**. These are *not* proposed as spec text here; per this repository's process, a normative extension goes through an Extension-proposal issue with rationale. This note records the integration semantics only.

## Why it matters

A card that is enforced at runtime is stronger than a card that is published: constraints become fail-closed behaviour, and "under which constraints" acquires an auditor-visible evidence trail (append-only decision records bound to the mandate hash).
