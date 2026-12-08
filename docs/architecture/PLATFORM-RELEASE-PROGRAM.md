# Platform interoperability and release program

Status: operator-approved architectural direction, 2026-12-01. This program orders work and sets acceptance criteria; it does not certify implementations or authorize new grants, spending or destructive actions.

Read [Constitution](CONSTITUTION.md), [ADR 001](ADR-001-platform-capabilities.md), [Discovery pilot](ECOSYSTEM-DISCOVERY-PILOT.md), and [Modular evolution](MODULAR-EVOLUTION.md). This is the platform release track of the existing modular program, not a replacement architecture or another task registry. Live coordination: [organization issue #2](https://github.com/Superior-MI-Labs/.github/issues/2). Implementation and evidence live in owning repositories.

## Objective and topology

Ship an independently useful, professional plugin and extension that participate in the same federated application interoperability system. Humans, AI adapters and applications consume owner-defined capabilities through shared resource resolution and invocation contracts. Public catalog operations can run in a trusted local/hosted resolver, cloud operations at the owning service, local operations at the selected installation. Remote-to-local requests traverse an authenticated hosted gateway and the extension's local Bridge Core. No forced cloud detour, implicit location fallback, separate browser add-on requirement, universal CRUD or duplicate domain authority.

- Organization owns language-neutral platform conventions and compatibility policy.
- Applications own native identities, descriptors, domain schemas, state, revisions, authorization and mutation semantics.
- Shared SDK/validators implement only proven common envelopes and transport interfaces; no live registry or grants. Start from existing SDK/owner adapters; extract after two real consumers, not by renaming domain-specific code.
- Superior-MI-Platform owns extracted shared security/gateway infrastructure and versioned contracts, subject to this program and exact migration evidence. Existing hosted service remains in place; no provider-specific AI dependency in shared modules.
- Hosted gateway owns verified account/installation association, admission, correlation, bounded transport, quotas and lifecycle. Separate its module boundary from OpenAI-specific MCP; use current deployment initially, not a new paid service. Cloud domain authorization remains with app owners.
- Browser Extension Bridge Core owns local registry, instance-bound grants, selection, routing and revocation. The extension is both a client of hosted/public services and local gateway. Native host remains optional and narrowly scoped.
- OpenAI Plugin is a fixed reviewed MCP projection of owner operations. It must not become a platform backend, generic executor or second catalog. Other AI adapters can use the same qualified contracts later.
- Superior MI Web/Hub owns user-facing account/connection/workspace-reference experience, not identity provider, app data or grants. WorkOS owns identity/token lifecycle. Nexus explores federated resources, not a universal state graph.
- Builder R1, AIR, MEF and Inference Fabric retain distinct construction, execution, provider qualification and reuse/continuity responsibilities. Compare existing Builder contracts before any new workflow runtime.

## Release tracks and dependency order

Task labels below are stable milestone labels, not a second issue tracker. Owners use existing issues/PRs, post evidence to issue #2, and claim non-overlapping slices before changes. Advance independent work while dependencies are blocked.

| ID | Owner / prerequisite | Scope and exit evidence |
| --- | --- | --- |
| P0 | Organization + Plugin + Extension; start now | Reconcile current docs, pending PRs, release baselines, and paired CI pins. Make real browser qualification a publication prerequisite for exact release revisions. Keep routine local utility releases independently shippable. Record actual tested versus live state. |
| P1 | Atlas + Nexus + Plugin; existing public catalog pilot | Characterize exact owner search/inspect/relationship contracts, native revision and digest distinctions, and two consuming surfaces. Qualify minimal resource/relationship/capability envelopes and parity with actual owner handlers; test stale, hidden, malformed and unavailable refs, offline verification and bounded results. Keep native identifiers/predicates; no new API server required for public data. Extension can consume the same qualified read contract without MCP credentials. |
| P2 | Platform + Plugin + Extension; P1 envelope evidence for shared portions | Isolate reusable resolution/invocation and gateway admission/session modules from provider projections. Keep existing behavior and deployment; prove dependency direction, no second router or grant store, fixed MCP schemas, canonical owner parity and exact cross-repo integration. Compare embedded library vs network service; extract repository only for demonstrable independent lifecycle/reuse. |
| P3a | Platform + Hub + Plugin + Extension; parallel with P1/P2 where independent | Complete separate OAuth clients and verified stable subject mapping, account/tenant membership, enrollment key proof, explicit pairing, scoped grants and revocation. Real provider tests with two authorized staging accounts; test wrong issuer/audience/client/subject, cross-account substitution, expired/revoked consent. Do not relax current staging allowlist without isolation evidence. Keep credentials out of logs, chat, source and tool input. |
| P3b | Platform + Plugin + Extension; P3a and P2 gateway boundary | Authenticated outbound transport using existing tickets, admission and session cores. Compare WSS vs bounded polling under MV3 and host constraints; qualify real browser connection, actual ChatGPT echo, one-use ticket replay denial, exact device/session, approval/unlink, expiry, cancellation, worker/host restart and disconnect. No silent reconnect grants or replay. Echo only until separately reviewed operations. |
| P4 | Worlds + Plugin + Extension; P1 + P3b | First useful live application workflow: scoped Worlds planning document exchange via existing request/edit contracts, exact selected session/revision/asset allowlist, explicit disclosure, proposal preview, local owner-approved commit and receipt. Test wrong session, stale revision, malformed/oversized reply, cancellation, duplicate request and unknown commit outcome. Do not fragment into echo or generic text calls. Atlas public lookup remains independent. Nexus federation continues separately. |
| P5 | Plugin + Extension + Hub; P0–P4 | Release candidates: signed/managed distribution and supported browser updates, ordinary account onboarding without terminal or tunnel, privacy/support/permission disclosures, live consent/device revocation, cross-account adversarial tests, hosting capacity/cost/recovery, exact build/CI provenance, rollback and fresh installation on Chrome and Vivaldi. Validate current store policies and reviewer access; public approval/publication is distinct from submission. |
| P6 | Domain owners; after qualified contracts | Gradual Tabletop/Studio and other app integrations, scoped cloud persistence and cross-app proposals. Apply modular program; no requirement for universal sync, terminal, full ad blocker, all providers, OS-wide access or new orchestration before v1.0. |

P0/P1/P2/P3a are immediate engineering priorities, with P3b the first live bridge milestone. P4 is a proposed release acceptance workflow, not authorization to expose private data or mutation prematurely. App owners may finish already qualified independent releases and perform safe owner-local characterization. Do not stall all projects on the platform program.

## Contract design and verification

Start with ADR 001's discriminated public/cloud/local resource reference. Keep native IDs opaque; separate exact immutable artifact identity from catalog discovery digest and mutable revision. Resolve only within an explicit location and currently authenticated scope, using trusted endpoint configuration. Never infer another device, URL or revision. Descriptors declare operation/version, input/output schemas, effect, resource kind/location, required grant, limits and lifecycle. Distinguish declared, qualified, deployed, available, authorized; none implies the next. A reviewed MCP projection is not a generic dispatch surface.

Use request correlation, bounded input/output, typed errors, authenticated context outside caller payload, and owner receipts. Proposals and commits are separate; bind approval to target, operation, exact revision and proposal content; revalidate at commit. Cancellation/revocation stops future access but cannot undo a durable commit. On lost reply, report unknown outcome and reconcile via owner receipt; no blind replay. Explicit authorized idempotency only where owner implements it. No universal transaction, global event bus or multi-writer sync. Add owner-emitted invalidation notifications only when real consumers need them. Preserve local offline state; no implicit uploads.

Design review scenarios (required evidence, not claims of executed tests):
- Public Atlas lookup from MCP, Nexus or extension with extension absent and host offline (verified cache only); stale catalog/archive pins reject appropriately.
- Same account, two devices; selected device unavailable, no implicit switch; wrong account cannot discover or invoke another's local or cloud resources.
- Authenticated connection with no local link; denied; unlink/revoke/expire during request; late results discarded.
- Owner proposal races local edit or permission change; stale approval rejected. Lost commit reply reconciles to receipt or unknown, not false success.
- Unsupported contract version; explicit incompatibility, no guessed translation. Provider change never silently changes disclosure, authority or cost.
- Process/worker restart; ephemeral leases/tickets invalidated or safely recovered with documented authority. Multi-instance deployment requires transactional admission/consumption or explicit authoritative shard.
- Cross-owner workflow partial failure; retain honest per-step receipts, no implied distributed atomicity. Untrusted content, descriptors and AI output never grant access.

For significant decisions, review alternatives and perform three successive critique passes (ownership/contracts, security/lifecycle, operational simplicity/availability); revise and repeat when issues appear. Record actual scenario, expected/observed result, exact model/test source and revision. Do not report simulation counts or qualification without reproducible evidence. Real network/identity/browser tests remain mandatory for release.

## Agent onboarding and continuation

Start at [Agent Continuity START-HERE](https://github.com/Superior-MI-Labs/Agent-Continuity/blob/main/START-HERE.md), reconcile the existing onboarding checklist with live sources, read organization architecture and this program, then issue #2 and the owning project's AGENTS/roadmap/PRs. Fresh initialization remains read-only; agents with an implementation assignment use the aligned report to select their next authorized slice. Inherited chat and dated checkpoints are orientation, not current truth.

For each task, write in the existing owner issue or PR: milestone ID, owner, exact base and upstream pins, current status and dependency, preserved authorities, bounded scope, acceptance/negative cases, next action. Report qualified head, CI run, deployment evidence and remaining limits; mark proposed, in progress, qualified, deployed or blocked accurately. Read concurrent agent updates; do not take over another in-flight change without coordination. If blocked, choose another independent approved task or critique, not scope expansion. Routine reversible development may be independently qualified and merged under existing operator delegation; security scope expansion, new expenses and destructive changes remain separate.

## Orientation baseline (2026-12-01; refresh before work)

| Repository | Observed main | Evidence / limit |
| --- | --- | --- |
| OpenAI-Plugin | b8cc763f96b9e652295023ccdca808e6a0467ebd | #18 merged and hosted semantic/public tools qualified in issue #2; live diagnostic reports browser disconnected. Staging single-operator, not production multi-user. |
| Browser-Extension | 0939c7364b8fc9b5fe9936200c1adf4a088d93f1 | Manifest 0.4.13; #34 pending at audit, refresh. Local gateway integrated, synthetic-auth qualification, no live pairing/transport. |
| Superior-MI-Icon-Atlas | 5f15b183092918ea59a9e4302696cbd14b49b0bd | #74 catalog/consumer fixture publication evidence recorded; #75/#76 in progress in issue #2. Do not duplicate owner seam work. |
| Backyard-Theorists (Nexus) | 953021bde7ba6aaf817a8f0cb6c8f0dc05055db2 | Owner public commands/provider boundary, refresh actual PRs and reconcile any conflicting issue checkpoints. |
| Atlas-Worlds | 4888643a735b8697aca8fc66e36b8ecceaf2e6fc | Existing revision-bound offline proposal path; live document exchange gated. |
| Superior-MI-Web | c553c87a387a79609c557b75055b6f1edf3c59d9 | Web R0 architecture, future account Hub; inspect live implementation before claiming account capability. |
| Agent-Continuity | 91a745b685d22e2d7af45598005473e5ab6c9360 | #1 aligned onboarding to organization documents; no second onboarding system. |

## Release definition

Plugin and extension can each operate independently. Connected users can install, authenticate, pair, approve and revoke a selected device, use the reviewed public capabilities and a meaningful scoped local application workflow, and recover predictably from interruptions. Exact release artifacts pass actual owner, cross-repository, real browser and live auth/transport tests. All critical security gates pass; known limitations and reversible noncritical defects are documented. Public release additionally requires applicable provider/store approvals and verified distribution. Do not label staging, private plugin installation, successful CI, simulated transport or a proposed descriptor as public readiness.

Update architecture when evidence changes; avoid updating this static baseline as a substitute for owner records and issue #2.

## Platform implementation subtrack

Platform #1 is merged at 8baad0eb8157fbc6dabb7061c1a97bb0fa8ae810; exact source and regression-test blob parity and 33 original tests passed. P2 first extracts the gateway package boundary and pins real plugin consumer integration before removing the legacy copy. P3a uses the managed WorkOS principal normalization in ADR 001; compare two real accounts across Hub/Connect clients with safe match-only evidence, then qualify delegated grants and revocation. Keep staging subject allowlist, no enrollment before authority and device proofs qualify. Existing milestones and owner coordination issue #2 remain the task authority.
