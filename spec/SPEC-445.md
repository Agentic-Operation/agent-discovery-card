# Spec-445 — AI Agent Card (normative draft v1.0.0-alpha)

**Status:** Draft, re-based per AO-ATP-004 I-0 (owner decision 2026-12-21; governing mapping
`AO-ATP-004-I0-rebase-mapping.md` v0.2.0 *Decided* in `Agentic-Operation/agent-conformance`) —
additive extension of the **A2A Agent Card v1.0**: every A2A-compliant card is a valid Spec-445 card;
Spec-445 never modifies A2A base fields, it adds fields via the A2A `extensions` array or as
documented additions. Where this spec and A2A differ, A2A prevails for base fields; Spec-445 prevails
for its extensions. Historical lineage is provenance only, non-normative (TM Forum TMF445 v1.0.0
alpha) — see `annexes/MIGRATION-NOTE.md`; extensions are marked **[EXT]** and tracked against the
mapping rows.

A card is the machine-readable discovery/interaction contract: identity, classification, capabilities,
skills, data contracts, security, companion refs, lifecycle — published at
`/.well-known/woa.json` (media type `application/woa+json`) for Web-of-Agents discovery.

Canonical concept: [AI Agent](https://github.com/Enterprise-Semantics/ai-agent),
identifier `ES:CONCEPT:ai-agent`. The definition describes the agent entity;
this specification defines its artifact. AI involvement does not by itself
imply agentic behavior, autonomy, authorization, or permission to act.

## §1 Identity [M]

Top-level: `id` [M] (slug; registry key; base must match profile/bootstrap ids), `name` [M] (display),
`description` [M] (1–1024), `version` [M] (semver; MUST match triad), `uuid` [M] (v4; MUST match),
`url` [M] (https base URL; SHOULD match profile §7.2 base_url), `content_identifier_cid` [M for
production], `integrity_wrapper` [R; mandatory regulated] {signature_type, issuer, transparency_log},
`documentationUrl` [O], `iconUrl` [O].

## §2 Classification [M] — `classification` object

`autonomy_level` [M] L1–L5 per the canonical AI Agent Autonomy Model; `interaction_model` [M] HITL for L1–L3, HOTL for L4, HOOTL for L5. AOCL data, if published, is a separate optional `aocl_assessment` and does not assign autonomy. `agency_class` [M] Agentic AI |
Non-Agentic AI (≤L2); `intelligence_class` [R] (6-value vocab); `automation_role` [M] Worker |
Planner | Orchestrator Agent; `mobility` [R] Static | Single-Environment | Cross-Environment;
`component_relationship` [M] ∈ standalone | component-hosted | component-adjacent (OP-5; drives the
§6 conditional) + `executing_component_refs` [R] (`dea:information-system-component-*` ids).
All MUST match the Spec-443 profile. The Card reports the profile's declared autonomy level and interaction model; it does not expand the mandate.

## §3 Capabilities [M] — `capabilities`, `coordination`, `extensions`

`capabilities.streaming` / `pushNotifications` [M], `stateTransitionHistory` [R] (recommended L3+).
`coordination` [Spec-445 addition]: `coordinationProtocol` [R] ∈ a2a_jsonrpc | rep | mcp | wo_a | custom
(matches profile §6.1 / bootstrap §4), `coordinationVariables` [O] (names from profile §6.2),
**[EXT]** `topology_ref` [O] — URL/CID of the profile §6.4 topology block.
`extensions[]` (A2A mechanism): `uri` [M-cond when non-empty], `required` [O], `params`.
**Canonical skillDiscovery extension URI (fixed in Spec-445):**
`https://github.com/Agentic-Operation/.github/extensions/skill-discovery/v1` (OP-1 ratified
namespace) — `params.skillDiscovery` [O] boolean;
`params.discoveryEndpoint` [M-cond when skillDiscovery: true] (https URL). The two are paired.

## §4 Provider [M] — `provider` object

`organization` [M] (MUST equal profile `provider`), `url` [M], `contactEmail` [M] (monitored mailbox —
security-incident channel), `signingAuthority` [O] (MUST equal
`integrity_wrapper.issuer` when present).

## §5 Skills [M] — `skills[]`

Per skill: `id` [M] = OpenDEA entity id (e.g. `dea:information-system-function-*`; shape per
`conformance-kit/validators/opendea_refs.py`; string-equality join to profile §4.2 and bootstrap §2 —
cross-check C7); `name` [M] (display; intentionally different from `id`); `description` [M]; `tags` [O];
`examples` [O]; `catalog_ref` [M] (AO-ATP-004 I-2 reference block — the owning catalog is the taxonomy
authority; the former `source_taxonomy` field is retired); `bound_core_task` [M] (`processes:*` id
joining profile §4.1 / bootstrap §2, C8); `bound_business_capability` [R] (`capabilities:capability-*`
id; SHOULD populate when component_relationship ≠ standalone); `business_process_ref` [O] (`processes:*`
id; finer-grained process mapping, replaces the legacy `etom_process_ref`).

## §6 Inputs, Outputs & Data Contracts [M-cond] — `defaultInputModes`, `defaultOutputModes`, `defaultDataContracts`

A2A base arrays of MIME types [M]. **[M-cond]** `defaultDataContracts` required when
`component_relationship` ≠ standalone (never an empty array — omit instead): per entry `format` ∈
opendea-information-model | openapi | json-schema | custom (OP-4), `schemaRef` [M], `entities` [R]
(OpenDEA information-model entity ids), `integration_interface_ref` [R] (IFI/ISS entity id,
joins to profile §5.2 / bootstrap §3 tool-binding keys, C9), `catalog_ref` [R] (I-2 block),
`role` [O] input | output | both.

## §7 Authentication & Security [M] — `authentication`, `deonticConstraints`, `impactRadius`

`authentication.schemes` [M] ∈ oauth2_oidc | mtls | api_key | bearer | basic | custom (MUST match
profile §8.3 / bootstrap §5, C13); `credentials` [M] ∈ header | query | cookie | mtls_cert;
`scopesRequired` [O]; `tokenValidation` [R] ∈ jwks_uri | introspection | static_jwk; `issuer` [R,
required for oauth2_oidc]; `audience` [O]. `deonticConstraints` [Spec-445 addition]: `embargoes` [R],
`burdens` [R] (`dea:guardrail-*` refs matching profile §8.1, C14; empty arrays non-conformant at L3+). `impactRadius` [M] ∈
low | medium | high (MUST match profile §8.4, C15).

## §8 Companion Artifacts [M] — `spec443_profile_ref`, `spec444_bootstrap_ref`, `companionArtifacts[]`

`spec443_profile_ref` [M]; `spec444_bootstrap_ref` [M-cond: bootstrap exists]; pointers MUST be
bidirectional (C18). `companionArtifacts[]` [O] extra {role, ref} pairs.

## §9 Lifecycle [M] — `deploymentStatus`, `lastUpdated`, `maintenancePlan`, `autonomyCaseRef`

`deploymentStatus` [M] ∈ draft | in_review | approved | deprecated (SHOULD match cover-block status);
`lastUpdated` [M] ISO 8601; `maintenancePlan` [R] (matches profile §10.4); `documentation[]` [O];
`autonomyCaseRef` [M-cond: L3+] (matches profile §10.4 / bootstrap post_bootstrap hook, C17).

## §10 Validation [M] (procedural)

Three stages: (1) pre-commit — JSON Schema (`schemas/agent-card.schema.json`, Annex B normative) +
secret-leak detector; (2) CI gate — schema + triad cross-check (`annexes/cross-check-manifest.md`) +
extension-URI validator; (3) runtime — `integrity_wrapper` signature vs transparency log at startup.
Controlled vocabularies as in §1–§9; all URLs https; uuid v4; semver.

## [EXT] Spec-445 extensions (in the A2A `extensions[]` array)

### E1 environment-instances — URI `https://github.com/Agentic-Operation/.github/extensions/environment-instances/v1`

This extension distinguishes **planned environment targets** from **deployed runtime instances**. An
environment name alone is not evidence that an instance exists or has been deployed.

A planning-only entry has `environment` and `status: planned` only:

```json
{"uri": "https://github.com/Agentic-Operation/.github/extensions/environment-instances/v1", "required": false,
 "params": {"environments": [
   {"environment": "dev", "status": "planned"},
   {"environment": "stage", "status": "planned"},
   {"environment": "prod", "status": "planned"}]}}
```

A `status: deployed` entry MUST additionally carry `instance_id`, `deployed_version`,
`artifact_cid`, `card_cid`, `url`, `health`, `last_check`, `rollout_state`, and
`autonomyCaseRef`. Those fields are deployment evidence and MUST NOT be populated from examples,
plans, environment configuration, or assumptions. The top-level `deploymentStatus` is the card
artifact's lifecycle status (§9); it is not a declaration that a runtime instance is deployed.

[M-cond: mobility ≠ Static] Environment names MUST match bootstrap `environments[]` and profile §10.1a
(C20). The extension mirrors Spec-444 environment declarations, but a planned entry does not create
or imply an inventory record.

### E2 modelGovernance — URI `https://github.com/Agentic-Operation/.github/extensions/model-governance/v1`

```json
{"uri": "https://github.com/Agentic-Operation/.github/extensions/model-governance/v1", "required": false,
 "params": {"models": [{"model_id": "churn-scorer", "version": "2.3.1", "cid": "sha256:...",
                        "risk_class": "medium", "authority_endpoint": "https://models.example.com/v1/models"}]}}
```

[M-cond: any model-bound skill] MUST match bootstrap `model_bindings` and profile §3.1/§9.2 (C19).

## Annexes

- `annexes/MIGRATION-NOTE.md` (provenance + I-0 re-base record; the former `delta-vs-TMF445.md`
  annex is retired into it), `annexes/cross-check-manifest.md` (C1–C24), `annexes/self-check.md`
- `schemas/agent-card.schema.json` — normative JSON Schema (additive over A2A)
- Worked example: `../examples/loyalty-agent/card.json`
