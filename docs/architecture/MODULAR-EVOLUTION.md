# Modular ecosystem evolution program

Status: operator-approved direction; staged engineering plan, not a blanket refactor or migration. Each owning project qualifies its own changes. Read the [constitution](CONSTITUTION.md), [ADR 001](ADR-001-platform-capabilities.md) and [discovery pilot](ECOSYSTEM-DISCOVERY-PILOT.md) first. Coordination: [issue #2](https://github.com/Superior-MI-Labs/.github/issues/2).

## Product continuity is a requirement

Preserve integrated user experiences. Visual Atlas remains the creative workspace for browsing, composing, animating, inspecting, relating and publishing reusable content. Nexus remains a general information workspace. Studio remains a source-backed visual and text IDE. Worlds remains a spatial creation environment. Tabletop remains a gameplay application. Splitting ownership does not require splitting interfaces, installation or repositories.

Prefer separation at the lowest adequate level: cohesive function, internal module, reusable library/SDK, independent repository, then independently operated service. Advance only when a measurable dependency, lifecycle, ownership, security, deployment or maintenance requirement warrants it. No target repository count.

## Authority and boundary review (initial working map)

These roles identify existing boundaries to preserve or test, not proof that every internal dependency is clean. Repository owners retain implementation authority. Repository names refer to current public source locations; not a capability registry.

| System | Owns | Examine / do not absorb |
| --- | --- | --- |
| Visual Atlas | Reusable content identity, manifests, licensing, exact archives, representations, composition and compatibility | Separate domain operations from controllers; no game/session/world runtime or second catalog |
| Nexus (Backyard-Theorists) | Knowledge exploration, evidence, investigation and user-authored knowledge organization | Federate external owner graphs; keep community publishing as a distinct domain; preserve citations/URLs before any split |
| Atlas Worlds | Terrain, scene instances, spatial authoring, placement and scene transactions | Consume exact Atlas references; no second asset authority or tabletop rules engine |
| Interactive Tabletop | Gameplay transactions, character/campaign state, action economy, dice and rules | Consume Atlas presentation and Worlds scenes through explicit contracts; no duplicate world editor |
| Superior MI Studio | Source-backed editing, language analysis, project and code graph views | Explore Builder-backed editing only with explicit representation/authority mapping; do not replace source truth |
| Superior MI Builder | Typed SystemGraph, GraphDelta, verification, lowering, reference runtime and effect boundary | Reuse qualified R1; no universal knowledge graph or implicit external authority |
| Model Execution Fabric | Evidence-bound provider qualification and deployment planning | Reuse frozen R0; no duplicate Builder IR or inference scheduler |
| AIR | Inference execution and resource scheduling | Preserve canonical runtime and qualified public distribution boundary |
| Inference Fabric | Scoped safe inference reuse, coalescing and continuity | Backend owns native cache/execution; no competing runtime |
| ComfyUI Workstation | Local workflow preparation, model setup, creation UX | ComfyUI remains execution authority; Atlas can consume explicitly exported qualified outputs |
| Web / Hub | Public site structure and account-facing integration | No universal domain database or gateway registry |
| Browser Extension | Local connection registry, approval, routing, lifecycle and isolated utilities | Keep Shield and local capabilities isolated; never infer permissions from discovery |
| AI Plugin | Reviewed AI-facing capability projections | No duplicated domain engines or generic executor |
| Hex World | Existing hex-specific research and legacy saves | Decide with owner: independently justified engine or historical baseline; no automatic archive/delete/migration |
| Operator Atlas, Modular AI, Affective Conditioning | Distinct experimental research questions, evidence and prototypes | Avoid converting experiments into competing production infrastructure; preserve negative results |

Other or future repositories participate under the same rules; the private continuity source manifest tracks accessible engineering sources. Do not publish private project inventory or operational state merely for discovery.

## Waves and exit evidence

Work proceeds in independent, small vertical slices, not an organization-wide freeze. Labels below describe prerequisites rather than dates.

| Wave | Work | Exit evidence |
| --- | --- | --- |
| 0: baseline | Adopt this map, reconcile repository/branch heads, assign one owning project per work item, record existing contracts and dependencies | Fresh-agent handoff can locate owner, current work, exact revision, limitations and next action |
| 1: characterize Atlas | Read current sources/tests; map app.js, builder.js, collection-core.js and dependencies; identify actual duplication or mixed state ownership | Owner-local dependency/authority map and regression baseline; measured seam selected, not line-count refactoring |
| 2: modularize one seam | Choose one cohesive boundary; add characterization tests before extracting; keep existing API/UX, IDs, formats and persistence | Exact-head full CI, visual/ZIP round trips, old links/saves, public catalog equivalence unless intentionally changed; one authoritative implementation |
| 3: federate | Atlas-to-Nexus public provider pilot; Worlds material/placement binding and Tabletop HUD candidate | Real consuming-app tests, canonical provenance/parity, revision and offline negatives; no private scope or duplicate engine |
| 4: describe | Derive minimal app-owned self-description from proven existing operation schemas, source and qualification records | Two distinct consumers validate useful common reference/relationship/capability fields; distinguish declared, qualified, deployed, available and authorized |
| 5: share | Evaluate pinned SDK distribution and graph/UI utility reuse based on real consumers | Stable versioned compatibility surface, dependency direction and migration/rollback; no new repo unless independently justified |
| 6: compose | Explore bounded cross-owner workflows, compare Builder R1 and existing owner commands before introducing new workflow execution | Explicit inputs, effects, grants, proposals, revisions, failures and receipts; owner-validated state changes; isolation and recovery tests |
| 7: expand | Consider EPDM, engineering, research, infrastructure or other new domains as actual requirements arise | Independent authority/lifecycle and demonstrable need; no hypothetical universal schema or forced migration |

Waves 1-3 may proceed in parallel when owners and dependency pins are clear. Continue existing product features and qualified releases; do not stop work to perform speculative rewrites.

## Work item and handoff discipline

Use owning repository issues/roadmaps and existing architecture records; use the organization coordination thread for cross-owner dependencies. Do not create a second task database. Every substantial work item has an owner repository, objective, preserved boundaries, exact base/relevant pins, alternatives, scope, acceptance criteria, dependency/blocker, next action, and links to PR/CI/release evidence when available. Label proposal, in progress, qualified, deployed or blocked accurately.

Before work, read owner onboarding and live head, open work and upstream contracts; check for overlapping edits; choose a non-overlapping slice. Before merge, compare expected head/base and review applicable tests. Before handoff, record owner-side evidence first, then refresh the existing continuity capsule only when material. A fresh agent must reconcile live sources and complete alignment before independent external changes. Do not require repeated user approval for already delegated routine work; new grants, destructive or irreversible actions, budget and major scope changes remain separately governed.

If a workstream is blocked, examine another independent approved slice or perform architecture/quality critique; do not invent features to stay busy. Record the next useful action, including when the best decision is to do nothing.

## First owner packets

- Atlas: characterize the three large controllers/resolver and their contracts; compare targeted extraction with leaving code intact. Preserve the current integrated Builder, public catalog and local My Bag. Use existing tests and public consumer evidence; no UI redesign, schema migration or new repository required.
- Nexus: implement the read-only Atlas provider experiment in the existing provider architecture, coordinated with Atlas owner; retain provenance, exact digest and bounded policy. Community publishing separation is a later design review, not a migration.
- Worlds / Tabletop: consume exact pinned Atlas data through their existing app-owned adapters and proposal/preview paths; report real visual/runtime acceptance independently.
- Platform: align supported/deployed metadata and existing public docs with actual release evidence; continue ADR 001 security gates; no generic tool dispatcher.
- Other owners: map authority and dependency overlaps incrementally; report frozen baselines accurately; no forced rewrite.

This plan evolves through evidence. Changes in direction belong in a scoped ADR or owner roadmap, with the reasons and rejected alternatives retained.

## Platform release track

The [Platform interoperability and release program](PLATFORM-RELEASE-PROGRAM.md) defines the operator-approved Plugin/Extension release milestones, common gateway and contract direction, owner assignments and agent continuation procedure. It supplements this modular program; live status and implementation evidence remain in owner repositories and coordination issue #2.
