# Cross-check manifest — Spec-445 side

Full triad manifest (C1–C24) canonical in
`agent-profile-management/spec/annexes/cross-check-manifest.md`. Card-side joins enforced by
`conformance-kit/validators/card_validate.py` + `crosscheck.py` (C1–C20), with catalog-reference
resolution, lifecycle and pin checks (C21–C24) enforced by the I-1 gate
`validators/check_cross_catalog_refs.py` (rules XREF-001..005). Identifier shapes and `catalog_ref`
blocks are defined in `conformance-kit/validators/opendea_refs.py` (AO-ATP-004 I-0/I-2).

- C1–C6: `id`/`uuid`/`version`/`provider.organization`/`content_identifier_cid`/`integrity_wrapper` ≡ profile ≡ bootstrap.
- C7/C8: `skills[*].id` (OpenDEA entity ids + `catalog_ref`) and `bound_core_task` (`processes:*` ids) ≡ profile §4.2/§4.1 ≡ bootstrap `skill_bindings`.
- C9: `defaultDataContracts[*].integration_interface_ref` (IFI/ISS ids + `catalog_ref`) join to profile §5.2 and bootstrap `tool_bindings` keys.
- C10/C11: `coordination.coordinationProtocol` / `coordinationVariables` match profile §6.1/§6.2; C12: `coordination.topology_ref` points at profile §6.4.
- C13: `authentication.schemes` consistent with profile §8.3 and bootstrap `security_config.auth.provider`.
- C14/C15: `deonticConstraints` (`dea:guardrail-*` refs) ⊇ profile §8.1 guardrail refs; `impactRadius` = profile §8.4.
- C17: `autonomyCaseRef` present at L3+, matches profile §10.4 and bootstrap post_bootstrap artifact.
- C18: `spec443_profile_ref` / `spec444_bootstrap_ref` bidirectional.
- C19 [EXT]: `modelGovernance` models ≡ bootstrap `model_bindings` ≡ profile §3.1/§9.2.
- C20 [EXT]: `environment-instances` environment names ≡ bootstrap `environments[]` ≡ profile §10.1a; `status: planned` carries no instance claims, while `status: deployed` requires the runtime evidence fields defined in Spec-445 E1.
- C25: for each shared skill id, `catalog_ref` (`catalog`, `pinned_version`, `entity_id`, `lifecycle_status`, `role`) is identical across profile, bootstrap and card.
- C21–C24: every OpenDEA reference in the card (skill ids, bound core tasks, capability refs,
  component refs, interface refs, information-model refs, guardrail refs, `autonomy_assessment`,
  `catalog_ref` blocks) resolves in the pinned catalog clone set, with no retired/deprecated
  targets, no planned/candidate targets in production-bound artifacts (`--strict`), and no
  version-pin drift (`--expect-version`).

Classification joins: `autonomy_level` label equal across artifacts; `autonomy_assessment` (aocl)
and `component_relationship`/`executing_component_refs` resolved under C21–C24.
