# Ecosystem self-description and relationship federation — first pilot

Status: proposed experimental design, not a wire schema, product release, or permission change. Operator approved the direction; detailed contracts must be qualified by owning projects.

## Objective

Make existing systems intelligible to an unfamiliar human or AI without creating another authority. Demonstrate Atlas resources in Nexus's existing provider explorer using exact public references, then use this evidence to refine ADR 001. This is a read-only pilot; no account, local, private, execution or mutation scope.

## Alternatives and selection

A. Centralize all nodes, resources, schemas and capabilities in a universal service. Reject: duplicates app truth, creates availability and privacy dependencies.
B. Have every app implement unrelated graph and discovery APIs. Reject as long-term direction: integration grows pairwise and loses provenance.
C. Federate owner-native read projections using a minimal shared reference and relationship envelope. Select: preserves specialized engines and lets Nexus provide a general explorer. Start with app-owned declarations in their repositories; no organization runtime registry. The organization documents standards, not live capability availability.

Do not create another construction engine. Superior MI Builder R1 already owns typed structural graphs, verification, GraphDelta mutation, deterministic execution and effect boundaries. Its system graph is not a universal knowledge graph. If workflow composition needs typed execution later, compare Builder's qualified contracts against requirements before inventing an orchestration runtime. AIR and Fabric remain separate execution/reuse authorities.

## Self-description: draft shape

A future app-owned descriptor should provide stable application identifier, descriptor revision, purpose, owner boundary, native resource kinds, location modes, capability contract references, required versus optional dependencies, qualification status and evidence. Capabilities require operation/version, input/output schemas, effect class, scope, limits, authorization/approval policy and lifecycle status. Generate from existing authoritative operation schemas where practical; never hand-maintain a second live operation catalog.

Do not list private instances, secret endpoints, credentials, subject identifiers, unreviewed operations or inferred permissions. A source descriptor is static evidence of a supported contract, not proof of a deployed capability or a grant. Resolve live availability separately through authorized app-owned discovery. A missing, invalid or unsupported descriptor is unavailable, not a reason to guess.

## Minimal relationship federation

Reuse ADR 001's draft resource reference (application, kind, opaque native ID, explicit location, app-owned revision). The illustrative envelope adds directed endpoints, asserting authority, namespaced native predicate, native evidence and origin, optional status/coverage, and source revision. Do not equate different relationship types just because their labels match. Preserve native payload and provenance; derived inverse navigation is not a new assertion. Opaque pins must not become URLs or execution commands.

For Atlas, archive SHA-256 identifies an exact asset/concept reference; catalog SHA-256 identifies the discovery snapshot and is distinct. Nexus can display external Atlas relationships without rewriting Atlas data or claiming scientific equivalence. Hidden/unresolved nodes may be described only within owner-permitted output; they are not inspectable targets. Scope is evaluated by the owner before disclosure and by the consuming projection; a cross-domain edge does not transfer authorization.

## Vertical slice and acceptance

1. Atlas owner supplies existing public search/inspect/compatibility/relationships and canonical parity evidence. Hosted Plugin #18 already exposes these fixed reviewed tools, using the canonical catalog adapter. Preserve the live service and auth boundary.
2. Nexus owner evaluates its existing provider architecture and chooses a thin Atlas read adapter using trusted, bounded source acquisition and the owner-native contract. For the first static browser pilot, compare direct verified public catalog + exact vendored browser core against the hosted tool path; do not introduce OAuth or an unauthenticated gateway merely to read already public data. Reuse existing provider policy, consent to send a search, cancellation, caps and provenance. No new generic executor or duplicated relationship inference.
3. Test real Royal Forge mana fill -> resource meter offer -> reverse ten compatible fills, plus seasonal fern selector -> concept -> four variants. Retain exact source revision, archive refs, predicate and evidence; distinguish declared compatibility from runtime activation. Compare with canonical fixture, reject stale/hidden/unresolved inspections and malformed refs, preserve private scope, reject arbitrary URLs, bound graph traversal and handle offline or missing revisions explicitly.
4. Expose results in the existing Nexus inspector and graph; app-specific Atlas UI still works independently. Compare actual browser graph/inspection output and owner evidence. Only then review common resource/edge envelope with both owners. Do not require all repositories to migrate.
5. Reuse Atlas #74 woodland/inn pilot for Worlds' existing binding admission and preview/apply/undo, then a Tabletop HUD candidate. No extra workflow service until a second qualified composition use case warrants it.

## Evidence and coordination

- Existing hosted Atlas/Nexus tools and negative cases were directly qualified after metadata refresh; Plugin #18 at b8cc763f96b9e652295023ccdca808e6a0467ebd is live on the existing Render service. This is read-only single-operator staging, not production multiuser authorization.
- [Atlas adapter](https://github.com/Superior-MI-Labs/Superior-MI-Icon-Atlas/blob/efa7b00ae8d9d6fc1bde999f09ee08e6ef3819c2/tools/public-catalog.cjs); [Nexus provider baseline](https://github.com/Superior-MI-Labs/Backyard-Theorists/blob/953021bde7ba6aaf817a8f0cb6c8f0dc05055db2/site/providers.mjs); [Builder R1](https://github.com/Superior-MI-Labs/Superior-MI-Builder/blob/ed20f2f485529bb13f0e0c6a68ba03507bca33ef/README.md).
- Coordinate in [organization issue #2](https://github.com/Superior-MI-Labs/.github/issues/2). App owners own implementation and exact qualification. No new runtime, paid infrastructure, private grants or production rollout is authorized by this document.
