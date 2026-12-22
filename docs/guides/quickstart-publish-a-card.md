# Quickstart: publish your first Spec-445 card

1. Start from `examples/loyalty-agent/card.json` (Phase 1) — its identity fields join to the Spec-443
   profile and Spec-444 bootstrap of the same agent.
2. Populate required fields: `id`, `name`, `description`, `version`, `uuid`, `url`, `provider`
   (organization/url/contactEmail), `classification`, `capabilities`, `authentication`,
   `defaultInputModes`/`defaultOutputModes`, `skills[]` (OpenDEA entity `id` + `catalog_ref`,
   `bound_core_task` as a `processes:*` ref), `impactRadius`, `deploymentStatus`, `lastUpdated`,
   `spec443_profile_ref` (+ `spec444_bootstrap_ref`).
3. Conditional fields: `defaultDataContracts` (unless `component_relationship: standalone`),
   `autonomyCaseRef` (L3+), `extensions[].uri` + `discoveryEndpoint` (if skillDiscovery).
4. Spec-445 extensions: add `environment-instances` and `modelGovernance` via the A2A `extensions` array
   with URIs under the ratified namespace `https://github.com/Agentic-Operation/.github/extensions/` (OP-1).
5. Validate: `spec445 validate` against `schemas/agent-card.schema.json` + cross-check manifest
   (identity/skills/tools/auth joins vs the sibling artifacts); `pre-commit run --all-files`.
6. Register: `spec445 register` → discoverable at `/.well-known/woa.json`; verify at runtime via the
   stage-3 integrity check.
