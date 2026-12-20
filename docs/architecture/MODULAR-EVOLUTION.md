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

## Continuous design assessment and improvement

Operator-approved practice, recorded 2026-12-18. Superior MI should continuously learn where quality is lacking and make those gaps legible to the operator. An assessment is an evidence-backed engineering judgment and improvement aid, not a certification, a performance promise, authorization to expand access, or an additional task database. Record actual ratings in the relevant owner assessment, issue, PR, or qualification record; use issue #2 for shared dependencies. Do not invent a dashboard backend to store scores before a real need is demonstrated.

### Assessment dimensions

Start with a small consistent set; select applicable dimensions and add product-specific ones where necessary. Do not force a single numerical aggregate across different products or score an intentionally out-of-scope feature.

| Dimension | What to examine |
| --- | --- |
| Functional correctness and completeness | User journeys, intended capability, error states, data integrity and actual acceptance evidence. |
| Architecture and maintainability | Authority boundaries, stable contracts, reuse, dependency complexity, readability, duplication, migration and reversibility. |
| Ecosystem interoperability | Useful qualified shared operations and references, independent product access, identity consistency, explicit scope, compatible consumers, failure/recovery and honest connection states. More permissions or integrations alone never raise this score. |
| User experience and visual quality | Navigability, interaction friction, useful feedback, accessibility, layout at relevant viewports, coherent appearance and thoughtful details; inspect rendered surfaces and state changes, not just source. |
| Reliability and recovery | Interruption, unavailable dependencies, concurrency, cancellation, restart, recovery and truthful outcome under failure. |
| Security, privacy and trust | Applicable owner authorization, minimized data, isolation, user visibility, reviewed scope, safe defaults, revocation and independently verified negative tests. Critical failures block relevant release regardless of other scores. |
| Performance and resource stewardship | Measured response/load, capacity, storage, cost, maintainability and use of existing infrastructure; distinguish measurements from assumptions. |
| Qualification and release readiness | Test relevance and coverage, exact revisions, representative real environment, artifact integrity, release gates, deployment and operational evidence. |
| Documentation and continuity | Accurate onboarding, operator instructions, meaningful evidence, known limitations, owner handoffs and support/recovery information. |

Use domain-specific dimensions for actual requirements (e.g., accessibility, asset interoperability, data provenance, education, or financial reconciliation) only with adequate expertise/evidence and applicable owner gates. Preserve the constitution, owner authority and requirement provenance.

### Rating rubric and evidence

Use an ordinal 0-10 scale for a specifically scoped dimension, not percentages, marketing claims or a weighted compliance score. Half-points are optional only when a clear explanation distinguishes the evidence. Label **not assessed** rather than assigning zero to unknown or unverified work; label **not applicable** with rationale for intentionally absent dimensions.

| Score | Evidence anchor |
| --- | --- |
| 0-2 | Intended capability absent or demonstrably broken; no dependable usable path for assessed scope. |
| 3-4 | Partial/prototype behavior or limited independent/fixture evidence. Important integration, user-journey or quality gaps remain. |
| 5-6 | Working core with repeatable evidence, but meaningful scoped limitations, incomplete recovery, integration or UX qualification. |
| 7-8 | Professional, reliable in the assessed scope; representative real-use and negative/failure tests pass, correct ownership and recovery documented, material gaps resolved or explicitly bounded. |
| 9-10 | Sustained, measured maturity across supported scenarios with strong independent evidence, operational experience and ongoing maintenance. Exceptional, not an aspirational default. |

Record each assessment with: owner and dimension; exact scope, revision/date and environment; observed result and score; confidence (low/medium/high) and why; evidence links; material gaps; target criteria; recommended next action and any blockers. Separate observed implementation, synthetic fixture, actual installed usage, live deployment and unsupported assumptions. A visual review that could not render a surface is unassessed; an actual user report is evidence of that observed scenario, not a full independent test. Never average away a material security, operational or release blocker.

**Improvement requests:** The operator can say "raise Ecosystem interoperability from 4/10 to 8+" and the agent should reopen the relevant assessment, verify its current evidence, decompose the gap into owner-approved criteria, compare alternatives, select the highest-impact cohesive slices, implement and qualify within existing authorization, then reassess from new evidence. Do not assume older scores are current. Record before/after findings and unresolved items; do not increase a rating merely because work was performed or lower it because a proposed feature was appropriately rejected. Keep the operator informed of any material scope, cost, security or product tradeoff. A target is direction, not a promise of an exact numerical outcome.

### Proportionate reasoning and design review

Adjust depth to complexity, uncertainty, reversibility and impact, not the size of the prompt or the desire to appear productive. For a known routine change, use the existing contract, focused checks, review and batch. For cross-owner architecture, new product behavior, substantial UI, or ambiguous requirements, spend additional thought on the use case, existing owners, at least two reasonable approaches, edge cases, integration reuse and actual validation. For security, financial, private data, permissions, identity, operational or irreversible decisions, use the applicable stronger review, reliable evidence and explicit gates. Reconsider when tests contradict an assumption; stop or reduce scope when evidence is insufficient. Do not repeat onboarding/audits for unrelated systems, spend compute on unnecessary ceremony, or claim a particular model/reasoning setting was changed if it was not. Prefer local repeatable tests before costly or user-mediated tests, retain negative results, and use the appropriate independent release qualification. Conserve resources without skipping required checks.

### Integration review: capability parity with user sovereignty

When working on any product, ask whether existing qualified owners expose useful purpose-specific operations that could improve another product. Explore integration where the user benefit is real; prefer shared semantic contracts, references and validated first-party application operations over duplicated logic, forced synchronization, or automation that imitates every UI interaction. Human and AI interfaces should use appropriate owner-defined operations with truthful results and clearly scoped access, preserving independent use. A useful integration must earn its place by evidence of value, necessary and minimal data, stable ownership, lifecycle/failure handling, support cost and verified safety; a technically possible connection is not automatically a product requirement. Sign-in, membership, discovery, connection, permission and action authority are different.

A future convenience preset such as **Enable recommended features** can preview and enable reversible, non-sensitive preferences or explicitly local utilities that require no new permissions. It must list changes and support review, undo and individual controls. Do not provide a blanket "enable all access" control, combine distinct consent decisions behind a warning, silently add browser/OS permissions, expose account credentials or grant AI administrative, unrestricted computer, shell, screen, browser or connected-account authority. A disclaimer is not a security boundary, consent cannot substitute for appropriate scope, and disabled/unqualified capabilities remain unavailable. Retain user-controlled normal navigation and narrow purpose-specific first-party functions. No access, deployment, credential, infrastructure or cost changes are authorized by this practice.

### Experience craftsmanship and self-review

Treat the operator's requested outcome as the baseline for thoughtful completion, not a limit on ordinary design judgment and not blanket permission to add scope. Aim for a product that feels deliberately made. Walk through the actual task in the user's place before implementation and again at qualification: what are they trying to achieve, what context do they already have, what can they reasonably discover, how many steps or interruptions are necessary, and what happens when they make a mistake? Evaluate the first-use, repeat-use, recovery and exit experiences, not just the successful path. Adapt the questions to the product, audience and task.

For a meaningful customer-facing change, examine the rendered or installed experience at relevant screen sizes and input methods; test the normal journey and representative adverse states. Consider clarity of language and status, sensible defaults, predictable navigation, accessibility, responsiveness, helpful feedback, empty/error states, preservation of user work, and consistency with existing Superior MI patterns. For a non-visual capability, review its inputs, results, error messages, discovery, activation and lifecycle from both the human consumer's and the legitimate AI integration's perspectives. Do not claim a visual or real-use pass based solely on code or fixtures.

Take ownership of proportionate refinements that have clear user benefit and remain within existing authority, budget, architecture and acceptance criteria. Remove unnecessary complexity and friction before adding knobs, decoration, infrastructure or plugins. A useful small touch may be a clearer explanation, better focus placement, graceful recovery, or removal of an unnecessary step. Compare reasonable alternatives, perform a self-critique, fix consequential issues, rerun applicable checks and rate applicable dimensions using the rubric above. Record why a refinement helps and what was not assessed. An attractive interface is not a substitute for correctness, accessibility, security or independent verification.

Use the evidence in the existing owner work record rather than creating a mandatory second checklist or task database. Stop when the agreed outcome is qualified and meaningful issues have been resolved or explicitly bounded; preserve material limitations. Separately propose ideas that change product purpose, have security/privacy or cost consequences, introduce dependencies, or require other owners. Avoid speculative feature growth and endless polishing.

### Adoption and sequencing

Operator-approved development sequence, 2026-12-18:

1. Finish the Extension, Plugin and Hub integration milestones within the existing [platform release program](PLATFORM-RELEASE-PROGRAM.md); maintain independent product use and existing qualification gates.
2. Qualify persistent identity and supported application interoperability with actual representative evidence; distinguish identity, session, integration availability and authorization.
3. After the applicable flagship acceptance gates, conduct the first comprehensive system-wide baseline assessment across the current ownership map. Record unknowns, application-specific scopes and shared bottlenecks; do not claim qualification for untested features.
4. Invite the operator to prioritize improvements by category and target rating, using the evidence and improvement-request practice above.
5. Continuously reassess and refine Superior MI as evidence materially changes, applying the assessment and craftsmanship practice during routine owner reviews now.

Other independent approved projects may continue. This is a sequence of outcome gates, not a requirement to stop unrelated delivery or launch a global score service. Work in cohesive owner batches. The operator's prioritization remains authoritative; agents should independently recommend meaningful refinements and continue qualified in-scope work without unnecessary check-ins. No new access, public policy, budget, or deployment authorization follows from this sequence.

## First owner packets

- Atlas: characterize the three large controllers/resolver and their contracts; compare targeted extraction with leaving code intact. Preserve the current integrated Builder, public catalog and local My Bag. Use existing tests and public consumer evidence; no UI redesign, schema migration or new repository required.
- Nexus: implement the read-only Atlas provider experiment in the existing provider architecture, coordinated with Atlas owner; retain provenance, exact digest and bounded policy. Community publishing separation is a later design review, not a migration.
- Worlds / Tabletop: consume exact pinned Atlas data through their existing app-owned adapters and proposal/preview paths; report real visual/runtime acceptance independently.
- Platform: align supported/deployed metadata and existing public docs with actual release evidence; continue ADR 001 security gates; no generic tool dispatcher.
- Other owners: map authority and dependency overlaps incrementally; report frozen baselines accurately; no forced rewrite.

This plan evolves through evidence. Changes in direction belong in a scoped ADR or owner roadmap, with the reasons and rejected alternatives retained.

## Platform release track

The [Platform interoperability and release program](PLATFORM-RELEASE-PROGRAM.md) defines the operator-approved Plugin/Extension release milestones, common gateway and contract direction, owner assignments and agent continuation procedure. It supplements this modular program; live status and implementation evidence remain in owner repositories and coordination issue #2.

## Agent-assisted engineering

Follow the [agent-assisted engineering standard](AGENT-CODING.md) for cross-tool coding context, verification and tool selection. It supplements existing ownership, coordination and release gates; it is not a new authorization or task tracker.
