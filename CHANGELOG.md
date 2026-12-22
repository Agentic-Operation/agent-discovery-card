# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow SemVer.

## [Unreleased]

### Changed

- **AO-ATP-004 I-0 re-base** (owner decision 2026-12-21; governing mapping `AO-ATP-004-I0-rebase-mapping.md` v0.2.0 *Decided*): spec text, JSON schema, worked example, conformance-kit validators and docs now reference **OpenDEA entity ids with `catalog_ref` blocks only**. Highlights: `skills[].id` as `dea:information-system-function-*` ids + `catalog_ref` (the `source_taxonomy` field is retired), `bound_core_task` as BP `processes:*` refs, `component_relationship` + `executing_component_refs` (OP-5), `autonomy_assessment` aocl block (OP-3), `defaultDataContracts` with `format: opendea-information-model` (OP-4) and `integration_interface_ref` (IFI/ISS ids), guardrail-ref deontic constraints (`dea:guardrail-*`), ratified extension namespace `https://github.com/Agentic-Operation/.github/extensions/` (OP-1); the TMF-branded `provider.tmForumMemberId` field is retired. The `delta-vs-TMF445.md` annex is retired into `spec/annexes/MIGRATION-NOTE.md`; the cross-check manifest is extended to C1–C24 (catalog-reference joins enforced by the I-1 gate). Conformance-kit validators replaced with the canonical re-based versions from agent-conformance (+ `opendea_refs.py`), with the OP-5 `component_relationship` rename applied to `card_validate.py` (the canonical copy still carried the legacy field name — flagged as a follow-up erratum). **OP-6:** core-task → BP process assignments in the worked example mirror the Spec-443/Spec-444 PRs and are proposals for owner confirmation.

### Added

- Trust-model alignment: README section mapping Spec-445 (Identity & Provenance) to the Agentic Operations Trust Model (CR-AO-ORG-003).
- Phase 0 communication package: triad overview, audience one-pagers, model management authority
  overview, glossary, FAQ, conformance cheat sheet, worked-example walkthrough, references index,
  architecture diagrams (mermaid).
- Repo scaffolding: `docs/`, `spec/`, `schemas/`, `examples/`, `conformance-kit/`, `api/`, `tools/`,
  `integrations/`, `user-tools/`, `tests/`, GitHub templates and docs-lint workflow, pre-commit config.

### Added (Phase 1)

- `spec/SPEC-445.md` normative draft v1.0.0-alpha (additive over A2A v1.0) with [EXT]:
  canonical skillDiscovery URI, `coordination.topology_ref`, `environment-instances` extension (E1),
  `modelGovernance` extension (E2); annexes: delta-vs-TMF445, cross-check-manifest, self-check.
- `schemas/agent-card.schema.json` (normative); worked example `examples/loyalty-agent/card.json`
  incl. environment instances + model governance.
- `conformance-kit/`: `card_validate.py`, `crosscheck.py`, pytest suite, CI gate; active
  `.github/workflows/ci-gate.yml`.
- `api/openapi/registry-api.yaml` (Agent Card Registry API: cards CRUD/search, verify, environments,
  WoA well-known).

### Added (Phase 2)

- `integrations/registry/registry.py`: reference Agent Card Registry implementing
  `api/openapi/registry-api.yaml` (register/search/versions/verify/environments/WoA well-known).
- `tools/cli/spec445.py`: validate / register / verify / search / environments CLI.
- `conformance-kit/runtime-check/verify_integrity.py`: stage-3 startup integrity check.
- CI: `cross-triad` job now runs `crosscheck.py` across the three sibling repos' worked examples.

### Changed (Phase 2 reshape)

- `integrations/registry/` moved to **Agent-Registry** repo (API contract stays canonical here in
  `api/openapi/registry-api.yaml`); `spec445` CLI now targets the registry service.
- Comms pack moved to **agent-standard-docs**; `docs/communication/` is now a pointer.
- `cross-triad` CI job uses **agent-conformance** validators; README/REFERENCES link all service repos.
