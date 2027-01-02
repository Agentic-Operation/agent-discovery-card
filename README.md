# AI Agent Discovery Card: Spec-445

## The AI Agent Card

**Spec-445** is the *source/discover* contract of the agent triad: a machine-readable JSON **Agent Card**,
additive over the **A2A Agent Card v1.0** (every A2A-compliant card is a valid Spec-445 card), used for
registry lookup, WoA discovery at `/.well-known/woa.json`, A2A invocation, and integrity verification.

Spec-445 extensions (marked **[EXT]**, tracked against the AO-ATP-004 I-0 mapping rows):
`environment-instances` (per-environment instance registration), `modelGovernance` (bound model
id/version/CID/risk class), topology reference in `coordination`, and a single canonical skillDiscovery URI.

- **Status:** Draft — `spec/SPEC-445.md` v1.0.0-alpha merged on `main` (PRs #1–#3), re-based per
  AO-ATP-004 I-0 (2026-12-21): OpenDEA references only. Comms pack canonical in [agent-standard-docs](https://github.com/Agentic-Operation/agent-standard-docs);
  provenance note in `spec/annexes/MIGRATION-NOTE.md`. **License:** Apache-2.0

Canonical concept: [AI Agent](https://github.com/Enterprise-Semantics/ai-agent),
identifier `ES:CONCEPT:ai-agent`. Autonomy levels follow the [AI Agent Autonomy Model](https://github.com/Enterprise-Semantics/ai-agent/blob/main/docs/autonomy-model.md). AOCL is separate. The definition describes the agent entity;
this specification defines its artifact. AI involvement does not by itself
imply agentic behavior, autonomy, authorization, or permission to act.

## The triad (sibling repos)

| Verb | Spec | Repo |
|---|---|---|
| Define | Spec-443 | [`agent-profile-management`](https://github.com/Agentic-Operation/agent-profile-management) |
| Onboard | Spec-444 | [`agent-bootstrap-management`](https://github.com/Agentic-Operation/agent-bootstrap-management) |
| **Source** (this repo) | Spec-445 | `Agentic-Operation/agent-discovery-card` |

Join keys across the triad: identity fields (`id`, `uuid`, `version`, `provider`, CID, `integrity_wrapper`),
skill ids (OpenDEA entity ids + `catalog_ref` blocks), bidirectional companion pointers —
see the [triad overview](https://github.com/Agentic-Operation/agent-standard-docs/blob/main/communication/00-triad-overview.md) in agent-standard-docs.

## Repository map

| Directory | Purpose |
|---|---|
| `spec/` | Normative Spec-445 text + annexes (migration note, cross-check manifest C1–C24, self-check) |
| `schemas/agent-card.schema.json` | Normative card schema (additive over A2A) + valid/invalid test vectors |
| `examples/loyalty-agent/` | Worked example `card.json` incl. environment instances |
| `conformance-kit/` | Validators (I-0 re-based: `opendea_refs.py` + OpenDEA-only gates), test suites, CI templates, runtime integrity check |
| `api/openapi/` | **Agent Card Registry API** — register/get/search cards, WoA resolution, integrity verify, env-instance registration |
| `tools/cli/` | `spec445 validate/register/verify` CLI |
| `integrations/` | WoA/HAIDIP discovery, A2A JSON-RPC handler, registry backend, Sigstore verify |
| `user-tools/` | Client SDKs (python/ts), card examples, Postman collection |
| `docs/communication/` | Pointer to the canonical comms pack in [agent-standard-docs](https://github.com/Agentic-Operation/agent-standard-docs) |
| `docs/guides/` `docs/architecture/` `docs/references/` | Quickstarts, diagrams, related sources |

## Quickstart

See [docs/guides/quickstart-publish-a-card.md](docs/guides/quickstart-publish-a-card.md) and the
[03-source-and-discover](https://github.com/Agentic-Operation/agent-standard-docs/blob/main/communication/03-source-and-discover.md) one-pager in agent-standard-docs.

## Trust model alignment

Trust in Agentic Operations is a contextual, time-bounded, evidence-dependent and revocable decision — not a permanent property of an agent. This repository implements the **Identity and Provenance** aspect of the [Agentic Operations Trust Model](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md): the Agent Card is the verifiable identity surface — provider, version, CID, `integrity_wrapper`, `modelGovernance` — that makes discovery and integrity verification possible. A card establishes who an agent claims to be and what it declares; it is not an authorization grant. Binding invariant: **Explicit Accountability** — every claim is joinable and verifiable across the triad.

Org-level definition: the [trust model section of the organization profile](https://github.com/Agentic-Operation#the-agentic-operations-trust-model) · [AO-TM-001](https://github.com/Agentic-Operation/.github/blob/main/docs/assurance/AO-TM-001-agentic-operations-trust-model.md).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Branch convention `vibe/<slug>-5a1ad6`, draft PRs.

## Runtime services (this org)

| Service | Repo |
|---|---|
| Agent Card Registry (this repo's API) | [Agent-Registry](https://github.com/Agentic-Operation/Agent-Registry) |
| Model Management Authority | [model-authority](https://github.com/Agentic-Operation/model-authority) |
| Rollout controller | [agent-rollout-controller](https://github.com/Agentic-Operation/agent-rollout-controller) |
| Orchestrator (swarm/hierarchy) | [agent-orchestrator](https://github.com/Agentic-Operation/agent-orchestrator) |
| Tool & MCP manager | [tool-mcp-manager](https://github.com/Agentic-Operation/tool-mcp-manager) |
| Conformance kit (validators, cross-check C1–C24, stage-3 check) | [agent-conformance](https://github.com/Agentic-Operation/agent-conformance) |
| Published docs / comms pack (canonical) | [agent-standard-docs](https://github.com/Agentic-Operation/agent-standard-docs) |
