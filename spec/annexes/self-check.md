# Pre-submission self-check (Spec-445 card)

- [ ] All [M] fields present: id, name, description, version, uuid, url, provider (organization/url/contactEmail), classification (autonomy_level, agency_class, automation_role, component_relationship), capabilities.streaming/pushNotifications, authentication.schemes/credentials, defaultInputModes/OutputModes, skills (id, name, description, catalog_ref, bound_core_task), impactRadius, deploymentStatus, lastUpdated, spec443_profile_ref.
- [ ] Conditional: defaultDataContracts (component_relationship ≠ standalone, non-empty), spec444_bootstrap_ref (bootstrap exists), autonomyCaseRef (L3+), extensions[].uri (non-empty extensions), discoveryEndpoint (skillDiscovery: true).
- [ ] Skill ids are OpenDEA entity ids with `catalog_ref` blocks; every skill bound to a profile core task (`processes:*` ref).
- [ ] skillDiscovery URI is the canonical one (ratified OP-1 namespace); discoveryEndpoint paired.
- [ ] [EXT] environment-instances present when mobility ≠ Static; environment names match bootstrap environments[] (C20).
- [ ] [EXT] modelGovernance present when any skill uses a model adapter; matches bootstrap model_bindings (C19).
- [ ] deonticConstraints non-empty at L3+ (guardrail refs, `dea:guardrail-*`); impactRadius matches profile §8.4.
- [ ] Companion refs bidirectional (C18).
- [ ] `card_validate.py` + schema + `crosscheck.py` pass; A2A base validation also passes (additive rule).
