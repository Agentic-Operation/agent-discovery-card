# Migration note — Spec-445 provenance and I-0 re-base (AO-ATP-004)

**Provenance (historical, non-normative):** Spec-445 descends from the TMF445 v1.0.0 alpha
(AI Agent Card Specification), itself additive over the A2A Agent Card v1.0. That lineage is recorded
here for traceability only; since the AO-ATP-004 I-0 re-base (owner decision 2026-12-21) no normative
reference to it — or to any other TMF asset (GB1033, OASF-prefixed ids, eTOM, SID, IG1412, TMF Open
APIs, ODA, ODP-EL) — remains in this repository's normative content. The A2A base (non-TMF) is
retained unchanged.

**What changed in the re-base** (governing document: `AO-ATP-004-I0-rebase-mapping.md` v0.2.0,
status *Decided*, in `Agentic-Operation/agent-conformance`):

- `skills[].id` is an OpenDEA entity id (`dea:information-system-function-*` &c.) carrying a
  `catalog_ref` block; the former `source_taxonomy` enum and legacy-prefixed ids are retired (new
  entities go through the owning catalog's CR process).
- `skills[].bound_core_task` references `dea-catalog-business-processes` (`processes:*` ids);
  `bound_business_capability` references `capabilities:capability-*` ids; the legacy
  `etom_process_ref` is renamed `business_process_ref` (`processes:*` id).
- `classification.oda_relationship` is renamed `component_relationship` ∈ `standalone` |
  `component-hosted` | `component-adjacent` + `executing_component_refs` (OP-5); an
  `autonomy_assessment` block assessed with `aocl` is added (OP-3); the L1–L5 label is retained.
- `defaultDataContracts[].format: tmforum-sid` becomes `format: opendea-information-model` (OP-4)
  with information-model entity refs; `tmForumApiRef` is renamed `integration_interface_ref`
  (IFI/ISS id + `catalog_ref`, C9).
- `deonticConstraints.embargoes/burdens` values are `dea:guardrail-*` refs to
  `dea-catalog-guardrails` (the L3+ ≥1-each rule is retained).
- Extension URIs use the ratified namespace `https://github.com/Agentic-Operation/.github/extensions/`
  (OP-1). Spec names and `SPEC44X_SCHEMAS` env vars are unchanged (OP-2). The TMF-branded
  `provider.tmForumMemberId` field is retired (provider identity = organization + url +
  contactEmail + signingAuthority).
- The former `delta-vs-TMF445.md` annex is retired into this note; extensions **[EXT]** remain
  marked in `SPEC-445.md` (E1 `environment-instances`, E2 `modelGovernance`, `coordination.topology_ref`)
  and are tracked against the mapping rows instead.

**Cross-checks:** C1–C20 (triad joins) plus C21–C24 (catalog-reference resolution, lifecycle and
pin checks) — see `annexes/cross-check-manifest.md`; enforced by `conformance-kit/validators/`
and the I-1 gate `check_cross_catalog_refs.py`.
