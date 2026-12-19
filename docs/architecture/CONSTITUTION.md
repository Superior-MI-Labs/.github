# Superior MI — Architectural Constitution

Status: operator-approved long-term direction, recorded 2026-11-30. The principles govern architecture; proposals and individual implementations still require evidence and applicable authorization. This is not a claim of superintelligence, product maturity, legal policy, or a delivery commitment.

## Purpose

Develop an open-ended, interoperable and continuously evolving technological ecosystem in which people, intelligence, software, hardware and organizations can discover, understand, combine and extend capabilities while preserving autonomy, ownership and accountability.

We do not assume that today's software categories, models, operating systems, industries or company departments define the final form of Superior MI. Build for present usefulness and future intelligibility, not an imagined final architecture.

## Governing principles

1. **Distributed authority.** Every responsibility has an identifiable owner. The owner defines its domain semantics, canonical identity, state, revisions, invariants, access decisions, mutation path and evidence. A shared interface or index is not another source of truth.
2. **Independence and interoperability.** Independently useful systems cooperate through small, versioned, typed contracts. Failure or absence of an optional integration must not unnecessarily disable an application. Explicitly declare required dependencies.
3. **Discoverability and intelligibility.** Resources, capabilities, relationships, provenance, limitations and available operations should be machine-readable where useful. Human-facing interfaces remain first-class. Descriptions are evidence about capabilities, not executable instructions or grants.
4. **Composability and evolution.** Prefer combining existing qualified capabilities to reproducing them. Introduce new domains, repositories and services when they have genuine independent ownership, lifecycle, workload, security or reuse needs. Do not impose a fixed product taxonomy or universal runtime.
5. **Selective synchronization.** Share identity, revision, references, authorized relationships and change evidence rather than copying all state. Separate immutable pins from current revisions. A consumer controls updates to its own projects; no silent replacement, implicit cloud upload or cross-device fallback.
6. **Semantic pluralism.** Standardize reference and relationship envelopes before domain semantics. Preserve native predicates, direction, provenance, evidence, uncertainty and access scope. Compatibility, containment, scientific support, dependency and ownership are different assertions. An edge is not permission, truth or an executable action.
7. **Intelligence independence.** Humans and interchangeable AI systems operate through the same governed domain contracts. Models may discover, reason, propose and invoke explicitly authorized operations; they do not own application truth, grant themselves authority or redefine objectives. Missing capabilities are reported, not fabricated.
8. **Human sovereignty and organizational governance.** Account identity, resource ownership, access, local device consent and action authority remain distinct. Least privilege, isolation, revocation, cancellation, bounded execution, privacy and auditability apply even in a single-operator pilot. Capability discovery must not expose inaccessible resources.
9. **Verifiable improvement.** Prefer small falsifiable experiments, exact revisions, regression/negative tests, bounded simulation, observable outcomes, explicit receipts and recovery. Preserve failures and uncertainty. Separate proposal, validation and authorized commit. Never allow self-improvement to bypass independent policy, budget, deployment or safety controls.
10. **Simplicity and stewardship.** Complexity must earn its place through demonstrated needs. Consolidate duplication, remove obsolete systems, measure performance, preserve compatibility or explicitly migrate it, and consider ongoing maintenance and resource costs. Avoid tying architecture to any one provider.

## Product trust and professional stewardship

Operator-approved direction, 2026-12-12 UTC. Security before convenience; reliability before expansion; privacy before unnecessary collection; interoperability without surrendering control; simplicity without sacrificing capability; evidence before claims. Treat public trust as an engineering outcome, not a marketing claim.

- Make important account, connection, permission, recovery and failure states intelligible to ordinary users. Secure defaults, accessible controls, truthful unavailable/unknown states and scoped revocation are product requirements. No production controls that promise unqualified operations. Do not expose internal credentials, grants, security administration or domain data through a convenience projection.
- Keep Hub as the account/service management experience, Nexus as an interactive resource workspace, specialized applications as their domain owners, and Platform as the shared contract/security foundation. Common design language is not a common domain database or forced UI framework. Reuse stable components only where actual consumers demonstrate need.
- Separate private identity and authentication from optional product display identity and preferences. Default profile visibility to private. Introduce cross-product profile ownership only with demonstrated consumption, access, lifecycle and moderation requirements; never infer ownership from names, handles, avatars or email.
- Keep financial authority with qualified providers and owner-specific commercial records. Introduce billing for real products only after verified entitlement, reconciliation, privacy and support contracts. No custom payment processor, internal stored-value wallet, speculative payout infrastructure or separate PIN authentication authority. Creator payouts and social/community features require independent use cases, legal/operational readiness and explicit scope decisions.
- Publish security, privacy, support, accessibility and operational information only when its claims and destinations are verified. A future public Trust Center should project actual evidence and owner-approved policies from the existing Web authority, not imply certification, service levels, compliance, retention, or disclosure channels that are not established. Production identity origins and recovery must be deliberately qualified before production passkeys.

This direction does not authorize production onboarding, sensitive account operations, public policy publication, paid infrastructure, financial connections or changes to the existing release gates.

## Organizational governance and authorization

Operator-approved direction, 2026-12-12 UTC. One stable verified personal identity by default, with separately scoped memberships and resource ownership. Support personal and multiple organizational contexts without combining authorities. A context selector is navigation, never a privilege grant. Protected operations require explicit verified context, membership, resource owner and action; use qualified provider organization-context mechanisms rather than inventing token issuance or implicit fallback. Roles group permissions within the applicable context; use minimal single-role membership initially and support multiple roles only when actual requirements justify it. Resource authorization, organizational restrictions, authentication policy, entitlement and delegated access remain distinct checks. Deny by default, revalidate at protected operation boundaries and isolate tenants even during failure, context change and revocation.

**Organization Owner** is the protected governance role (displayed as Owner). It is not a global administrator, a legal equity record, an arbitrary custom role or permission to bypass security. Owners govern organization settings, delegation and ownership lifecycle within provider/owner policy. Operational access is separately scoped; ownership never exposes another person's private account, unrelated tenant resources, protected audit records or Superior MI infrastructure. Distinguish governance role, operational roles, organizational assignments and display/job titles. Customer administration is separate from Superior MI operational administration. No title, email, group label or user-supplied context grants access.

Future organization lifecycle must protect the last authorized owner, support qualified ownership succession/transfer with explicit acceptance and strong verification, and require scoped confirmation and reviewable records for sensitive changes. Multiple owners, separation of duties, approval by multiple authorized people and time-bounded privileged access are future governance capabilities requiring demonstrated need and qualified failure/recovery paths, not automatic privileges. Do not treat ownership transfer as legal ownership transfer. Service/automation identities are distinct from human identities; AI never grants itself access. Membership departure removes only appropriate organizational access and reconciles associated grants, not personal resources.

Plan for departments, teams, classes, workspaces, scoped administration, enterprise SSO/directory provisioning, access reviews, audit exports, quotas and organization-specific policies as actual use cases emerge. Evaluate provider-managed memberships/RBAC and existing owner authorization before adding any new authority, custom engine or persistent schema. No global maximum-permission union, wildcard owner bypass, speculative role catalog or duplicated resource ACL. Cross-context sharing/transfer requires explicit authorization by relevant resource owners. Education involving minors requires separately approved privacy, safeguarding and enrollment procedures. These principles constrain future product design; no change to current release prerequisites, provider settings, memberships, roles or credential operations is authorized by this record.

## Authority map is intentionally open-ended

The following are examples of current system boundaries, not a fixed list of departments or a new registry:

- Visual Atlas: reusable content definitions, exact representations, compatibility and authored content relationships.
- Nexus: exploration, investigation, source provenance and its own knowledge collections; external domain graphs are projections, not transferred authority.
- Atlas Worlds: spatial composition, terrain, scene revisions and instance state.
- Interactive Tabletop: character, encounter, gameplay and rules execution state.
- Studio: source-backed editing and language-specific development workflows; source authority is preserved.
- Superior MI Builder: typed system structure, canonical GraphDelta mutation, verification/lowering, reference execution and explicit effect boundary. Reuse frozen R1 contracts where appropriate; no second universal structural graph or runtime.
- AIR: inference execution, scheduling, backend state and observability within its qualified scope.
- Inference Fabric: scoped inference reuse and continuity; backend execution and native KV remain backend-owned.
- Hub: account-facing identity/integration experience; authoritative authorization remains with its appropriate provider/owner.
- Plugins, gateway and Browser Extension: reviewed projections, transport and locally authorized capability discovery/routing as defined in ADR 001. None owns domain state.

Future systems (e.g. EPDM, CAD, manufacturing, workflows, simulation, scientific instrumentation, enterprise management or compute infrastructure) must earn their own boundaries. An EPDM owner could govern file lifecycle, approvals and revisions without becoming the authority for CAD geometry, executable code or gameplay.

## Design review and repository decisions

For each significant change ask: What underlying need is being solved? Who owns the relevant resource or operation? Does a qualified capability already solve it? Can an existing contract evolve? What happens when a dependency is unavailable or revoked? What proves success, isolation and reversibility? What is the operational cost?

Compare evolution of an existing owner with a separate system. Use a separate repository if that boundary improves ownership and independent maintenance; deployment boundaries need not match repository boundaries. Avoid premature shared packages and central registries. Extract common code after multiple real consumers demonstrate stable shared requirements. Breaking changes require explicit version/migration plans.

Review architecture periodically, including decisions not to build, negative results and opportunities to simplify. Record decisions in ADRs; app-specific architecture remains with app owners. No constitution clause authorizes a deployment, spending, expansion of access or changes to legal/company policy.

## Governing documents and evidence

- [ADR 001: platform capabilities](ADR-001-platform-capabilities.md) governs current access modes, identity, authorization, capability projections and synchronization; its implementation-specific decisions can evolve without replacing this constitution.
- [First self-description and federation pilot](ECOSYSTEM-DISCOVERY-PILOT.md) is an experimental design, not a runtime contract.
- [ADR 002: federated resource persistence and Nexus discovery](ADR-002-federated-resource-persistence.md) develops selective persistence, hybrid storage, change coordination and authorized discovery; implementation remains owner-specific and gated.
- [Modular ecosystem evolution program](MODULAR-EVOLUTION.md) defines incremental ownership review, qualification and continuation.
- [Builder R1](https://github.com/Superior-MI-Labs/Superior-MI-Builder/blob/ed20f2f485529bb13f0e0c6a68ba03507bca33ef/README.md), [AIR](https://github.com/Superior-MI-Labs/AIR/blob/d056caa77ad87e62e1e7420a9067e6090ca1f74e/README.md) and [Inference Fabric](https://github.com/Superior-MI-Labs/inference-fabric/blob/929660b8cb7587511339f04328d6a83096e94d8f/README.md) are existing engineering foundations, not proposed replacement systems.
