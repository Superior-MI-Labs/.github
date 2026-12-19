# Superior MI Platform Architecture — ADR 001

Status: proposed design for cross-project review; product direction approved by the operator, implementation and individual API contracts not yet qualified. 2026-11-30.

The [Architectural Constitution](CONSTITUTION.md) establishes the enduring ecosystem principles. This ADR remains the implementation-specific platform design. The [first discovery pilot](ECOSYSTEM-DISCOVERY-PILOT.md) develops shared references through real integrations rather than a new universal runtime. The [federated resource persistence and Nexus discovery ADR](ADR-002-federated-resource-persistence.md) extends this design for eligible file workflows and later owner-reviewed discovery without changing existing access or release gates.

## Goals and non-goals

One Superior MI account, independently useful products, optional AI and optional local integration. An account holder can use the AI plugin with cloud-backed application capabilities without installing the Browser Extension. The extension adds access to live, locally authorized resources and local AI providers; it is not a prerequisite for cloud access. Normal browser onboarding installs only the main extension. The separate Gateway Companion is a developer fixture, not a product requirement. The optional Linux native host remains a separate OS-level dependency only for computer-level functions.

A shared platform is not a shared application runtime or universal domain database. Do not create a new repository/service for each abstraction. No arbitrary tool executor, universal CRUD, automatic local data upload, universal cross-device writable replica, centralized copy of application state, or requirement to migrate local-only projects to the cloud.

## Independent product access (binding release requirement)

Ordinary account creation, sign-in, account recovery, settings and authorized web application operations must work in a supported unmodified browser without the extension, AI plugin, ChatGPT account or native host. Each application may offer public or offline functionality without sign-in according to its owner policy. WorkOS is the shared identity provider; application-owned server authorization remains authoritative for account/cloud operations. Optional integrations independently authenticate and obtain scoped consent and grants; removing them must not remove the account, revoke unrelated sessions, or disable ordinary web/cloud functionality. Features intrinsically requiring live local device access may require the appropriate explicitly installed local adapter; state that dependency clearly, do not make it a prerequisite for unrelated features. AI adapters are interchangeable projections, not the authentication service or a required backend.

## Ownership and topology

```text
ChatGPT MCP / future AI adapters       Superior MI Hub / application UIs
             |                                       |
     reviewed AI tool projections           user-facing domain operations
             |                                       |
     verified account + scoped permission            |
             |                                       |
             +----------- application capability contracts ----------+
             |                                                       |
   cloud application service                             authenticated gateway
   owns resources, checks grant                          account / installation lease
   executes canonical commands                                     |
             |                                            main Browser Extension
   app-owned persistence                              internal gateway client + Bridge Core
                                                                    |
                                                       locally authorized app/provider/native
```

- [Superior MI Platform](https://github.com/Superior-MI-Labs/Superior-MI-Platform): shared security and gateway implementation owner, including reviewed delegated-grant lifecycle and provider-neutral contracts. WorkOS and application/local authorities remain separate. Hub manages owner projections; no parallel grant store or new token issuer. During extraction the current plugin stays authoritative until exact consumer migration and removal of obsolete code. Repository ownership does not require new hosting.
- WorkOS: identity and OAuth consent/token lifecycle. Stable internal account mapping is derived from verified issuer and subject, including explicit verification of cross-client/pairwise subject mapping. No email-based joins. Authentication alone confers no product or device access.
- Existing Superior-MI-Web Hub: signup/signin, account settings, installation and integration visibility, account-wide revocation UI, user-owned workspace references. Its SiteRegistry remains the authority for public website structure, not domain data or grants. Static Pages remains public and anonymous.
- Application: canonical resource IDs, types, state, revision, permissions, command semantics, validation, event provenance, retention/deletion. Each application owns its existing resolver/editor/rules engine. A hosting service may host several app APIs in one deployment initially but must maintain domain boundaries.
- Plugin/MCP server: fixed individually reviewed tool projections, verified caller, tool-specific authorization and bounded inputs/outputs, result provenance. No generic discovery-to-execution tool. Cloud-only tools work with no installation or gateway. Do not route cloud operations through the browser.
- Gateway: independent verified account/device proof and binding, short-lived admission, transport correlation/expiry, rate limits, revocation. No application grants or execution logic.
- Main Browser Extension: integrated account/gateway-client UI and local Bridge Core registry, approvals, links, routing, cancellation. Internal gateway client is request-only for initial echo pilot; same registry and lifecycle, no self-grant. Main extension identity/redirect migration must be reviewed; never silently change existing unpacked extension ID/storage or reuse test-companion credentials. Dedicated session page inside main extension can own interactive sign-in and transport. MV3 worker lifetime, disconnect/restart behavior, tab lifecycle and browser support must qualify. Separate fixture can keep testing external SDK compatibility.
- Native host: user-installed optional OS transport; exact locally granted capabilities, no unrestricted remote shell. Existing local file grants remain local only; do not expose them to plugin by virtue of account connection.

## Three access modes

| Mode | Source of authority | Authentication and permission | Examples |
|---|---|---|---|
| Public | Published immutable application catalog/revision | public read rules; no private overlays | Nexus public research, Atlas asset catalog |
| Account/cloud | Owning application's server-side store and domain engine | verified account + application/resource operation grant | account-owned collections, saved projects, campaign notes |
| Live/local | Explicit selected installation and locally authorized application resource | verified remote account/client/device binding **and** local grant/approval | current world session, browser selection, approved local model |

No fallback from cloud to local when unavailable, no implicit switch between device instances, no search across all local resources. A resource's owner/location is explicit; a disconnected local device is unavailable, not a reason to run against another copy. Cloud and local copies may have related lineage but are not automatically equivalent resources.

## Small shared contract (design draft, not yet a wire schema)

Reuse application-owned identifiers and schemas. Standardize the envelope around them, not the domain payload. Start with read operations and one proposal workflow; extract shared code only after a second real consumer validates the design.

Resource reference:
```json
{
  "schema": "smi.resource-ref/1",
  "application": "atlas",
  "kind": "asset",
  "id": "icons.candidate.programming.r04i19",
  "location": { "type": "public" },
  "revision": "app-owned-opaque-revision"
}
```
Location is discriminated: public; cloud (server-resolved account/tenant context, not a caller-supplied principal); local (opaque installation and app session references scoped to the authenticated caller). Revision required when reading an exact snapshot or proposing a change. Resource IDs are opaque, never filesystem paths or arbitrary URLs. No global ID remapping for existing Nexus version#local IDs or Atlas immutable asset IDs. Mutable resource revision is an app-issued opaque concurrency token; immutable versions identify their exact state. References do not grant access.

Capability descriptors (app-authored, versioned and reviewed) identify a stable operation, input/output JSON schema, supported location modes, resource kinds, read/proposal/commit effect, required grant, size/time limits, approval behavior and lifecycle. The application owns the actual handler. One authoritative descriptor per operation, projections generated or contract-tested. Internal discovery may be dynamic and scoped; MCP surface is a pinned reviewed list with explicit argument schemas, not an arbitrary operation name supplied by the model. Only advertise what is implemented and available. Local echo remains echo-only until reviewed pilot gates pass.

Invocation envelope concept: request ID, exact operation/version, target reference, expected revision for proposals/commits, bounded domain input. Actor, tenant, trusted installation binding and effective permissions are supplied by verified server/bridge context, never by model parameters. Results: correlation ID, status, resource reference/revision, validated domain output and provenance. Stable error categories: unauthenticated, forbidden, unavailable, invalid, conflict, cancelled, timeout. Avoid revealing whether an inaccessible resource exists. No raw tokens, private URLs or paths in diagnostics.

## Authorization and lifecycle

1. Verify caller credential for the exact resource audience and allowed client; validate issuer, subject, expiry, revocation and applicable consent. MCP and companion credentials are separate, never forwarded interchangeably.
2. Resolve the authenticated account and tenant membership using server-owned records. Every cloud operation enforces ownership/membership plus resource-level grant and capability scope on server side. Do not rely on UI filtering or opaque IDs.
3. For local access, additionally verify installation association/device possession and current gateway lease; check local registry generation, explicit link and capability grant before dispatch. OAuth does not grant local access.
4. Read only scoped resource data. Proposal creation must be separate from commit. Commit requires canonical application validation, current revision, specific approved proposal and authorization at execution time. Approval UI shows actual target, summary, effect and disclosure; no approval claims supplied by the AI. The owning application commits atomically or rejects conflict. Revalidate after delay/reconnect. No partial success represented as full success.
5. Revocation/expiry cancels outstanding operations and prevents subsequent disclosure/commit; drop late replies. Cancellation cannot undo an already committed transaction; return authoritative receipt or unknown outcome and reconcile, never replay blindly. Idempotency keys for deliberate retriable mutations are scoped to account/resource/operation and validated by the owner; initial local pilot no automatic retry. Account logout, OAuth consent revocation, application grant revocation, installation removal and local link revocation are different operations with explicit effects.
6. Metadata-only auditing by default: operation ID, outcome, time, bounded correlation and authorization event. No request payloads or secrets in central logs. Private content goes only to intended approved recipient; untrusted content is data, never authority or instructions to invoke tools.

## Synchronization without a second authority

Start with immutable public references and cloud-owned resource snapshots; explicitly opt in to upload/import or account saving. Keep current local persistence and offline editing. A workspace may store a collection of references and user preferences, not copies of app state. Reference graph edges are typed and provenance-bearing; a relationship is not a permission.

For mutable cloud-backed resources, application commits atomically at expected revision, returns new revision and optionally a small change notification after durable commit. Event draft: schema smi.resource-changed/1, event ID, application, scoped resource reference, previous/new revision, change category, timestamp; no full resource content by default. Subscribers are authenticated and permission-filtered. Treat notifications as invalidation hints; re-read authorized current snapshot. At-least-once deliveries can duplicate, be delayed or arrive out of order; deduplicate event IDs, compare opaque revisions only for equality, refresh on gaps. Use polling/manual refresh initially; add durable event outbox/subscriptions only when real consumers require them. No global event bus infrastructure in the first slice.

When a local working copy is explicitly connected to a cloud project, save against a known base revision. On conflict retain both local changes and authoritative cloud state, show review/merge using app-specific rules, never silently overwrite. No blanket CRDT/event sourcing. Offline local resources stay local; account sign-in is not consent to upload. Deletion/takedown and permission changes invalidate references without leaking content; cached offline copies already disclosed cannot be retroactively erased. Cross-app multi-operation workflows have individual authorized steps and explicit partial outcomes; no distributed transaction assumption.

## App integration targets (not claims of implemented cloud APIs)

| App | Preserve | First candidate |
|---|---|---|
| Nexus (Backyard-Theorists) | Immutable version IDs, version-scoped claims, public command registry, provenance | Existing public search/inspect/connections/compare independent of extension; later account-owned saved research collection |
| Visual Atlas | Authored manifests, immutable asset IDs, resolver-generated catalog | Public search/inspect; later account-owned collection of exact asset references |
| Atlas Worlds | TerrainWorld commands, scene/session revision, exact asset allowlist, preview/apply | Existing atlas-worlds-study-ai-request/1 and atlas-worlds-study-edits/1 as application-owned proposal payload; first handoff remains local until reviewed document transport |
| Interactive Tabletop | Local vault, character/encounter state, rules and explicit player/DM review | Selected character snapshot and reviewed proposal only; later opt-in cloud vault/campaign membership |
| Studio | Source authority, language adapter, qualified operations and revision checks | Inspect selected project and propose source-backed edit; native local access explicitly granted, never automatic shell |
| Web Hub | SiteRegistry + verified WorkOS account boundary | Account page, visible integrations, workspace reference collection only after actual server-backed persistence |

## Deployment and migration choices

Compared A: plugin always routes via extension (reject; breaks no-extension users, duplicates cloud network traffic and fails offline). B: all app data/commands copied into central gateway (reject; duplicates authority and expands blast radius). C: app-owned operations with explicit cloud and local delivery paths (select). Keep one existing hosted MCP staging service and existing Hub server staging plan. Start public catalog and one bounded account-owned resource on an existing reviewed service; choose persistence/provider only after requirements, budget, backup and tenant isolation review. Do not add a paid service or public enrollment from this ADR. A shared runtime can initially be deployed as a modular monolith; separate deployments only when ownership, security, workload or cost warrants. No central message bus, duplicate database or speculative SDK package.

## Qualification sequence and ownership

0. Coordination: this ADR is reviewed by Hub, plugin, extension and app owners; they link to it rather than copy it. Existing diagnostic/Nexus and local extension releases continue independently. Keep Shield and local filesystem policies isolated.
1. Plugin/Hub: live hosted OAuth positive and negative tests, actual consent revocation, two-account isolation, verified cross-client identity mapping. Existing staging allowlist remains. Hub account login/registration and logout qualified separately.
2. Cloud-only vertical slice: use existing public Nexus command registry in a reviewed hosted catalog projection, no browser dependency; qualification of availability and provenance. Then one explicitly scoped private account resource (candidate: saved Nexus research collection, subject to owner review) with persisted revisions, per-account authorization, read/proposal/approved commit, revoke/delete, without extension. No assumption that hosted plugin currently exposes Nexus.
3. Extension/Plugin parallel: integrate gateway client into main extension, settle stable production/dev ID and exact redirect/installation migration without breaking user's existing installation. Coordinate WorkOS public-client dedicated resource and independent device possession/pairing, one-use WSS admission. Real authenticated echo first; positive, cross-account/install denial, cancellation, expiry, revocation, restart and no replay. Keep main extension usable without account/plugin. Separate companion is test only.
4. Share the minimal envelope, with app-specific schemas and contract tests, through first real local app workflow (Worlds planning proposal candidate). Explicit disclosure and review, no auto-apply. Do not fragment through text echo. Test cross-revision rejection, asset pins, cancellation and no hidden local fallback.
5. Add reviewed cloud app resources and opt-in local/cloud sync one vertical slice at a time. Introduce resource events only when needed and qualify isolation, duplicate/out-of-order handling, revision conflicts, offline/reconnect and deletion. Add other AI provider adapters through reviewed capability projections, not a new authority.
6. Public distribution/account production only after privacy, security, support, deletion, browser-store/signing and provider/plugin review; no claims of approval from private testing.

Acceptance test matrix: plugin-only cloud path with extension absent; extension-only local use with no account; same account on two devices but distinct local grants; two separate users denied each other's resource IDs/events; no token reuse across audiences; revoke during read/proposal; stale proposal conflict; duplicate mutation request/unknown outcome; offline local edits retained; explicit opt-in sync; no implicit upload; app owner validation identical for UI and AI; existing public catalogs and application tests unaffected.

## Identity normalization — managed WorkOS pilot

Provider evidence: [AuthKit sessions](https://workos.com/docs/authkit/sessions) defines the session subject as the WorkOS user ID and the environment default application issuer may differ from the Hub client. [Connect access token claims](https://workos.com/docs/authkit/connect/token-claims) defines the user token subject as the WorkOS user ID unless Standalone Connect external identity is configured. The staging environment's current AuthKit settings were checked through its management connector: AuthKit enabled, externalLoginUri unset. The Hub and Connect configuration belong to the same staging environment. These are configuration and documentation evidence, not a completed live cross-client subject comparison.

Selected design: the normalized principal is the tuple (trusted WorkOS environment ID, verified WorkOS user ID), resolved internally by the respective issuer-specific verifier. The environment ID comes from trusted deployment policy, never from a request claim or user input. Hub validates exact AuthKit issuer, dedicated client, signature, expiry and session user binding; Connect validates exact Connect issuer, MCP resource audience, permitted client, signature, expiry, consent introspection and permitted subject. Only after those independent checks may their native user IDs be compared within the same environment. Do not accept one token in the other's verifier, compare issuer strings across token families, join by email, treat consent/session IDs as account IDs, or turn the tuple into a credential. If external login or subject semantics change, fail closed and require authoritative identity mapping. Organization-specific authorization must separately verify membership and context.

Qualification: demonstrate a live match using the actual verified Hub user and Connect subject through a bounded server-side comparison; report only pass/fail and non-sensitive revision evidence. Keep the hosted single-subject allowlist until broader authorization is separately qualified. Synthetic cases must deny wrong environment, distinct user, wrong token type/client/audience, revoked consent and untrusted mapping inputs. No token/subject values in client-facing diagnostics or shared issue logs. Device ownership, possession, current lease, local approval and revocation are still independent. Do not implement a Hub-side copy of the gateway's registry or read private status until an authenticated account-scoped owner projection exists.

## Verified rollout checkpoint

Hub: Google login, two independent browser profiles and controlled single-session revocation/re-login passed. Public catalog path: existing hosted Plugin deployment at e7e206bb1e53205a2e2604d3f220c009fd5828e8 is live; authenticated hosted Atlas search/inspect and Nexus search/inspect/connections/compare were qualified by the owning agent. Hosted diagnostic independently rechecked with both catalogs available and browser bridge not connected. No local tunnel needed for these reviewed public operations. This does not establish device connectivity, cross-client account mapping, private catalog access or production onboarding.

## Reviewed baselines and coordination

- [Plugin architecture](https://github.com/Superior-MI-Labs/OpenAI-Plugin/blob/c65b7c7d8a98eb4e78036623ef7d28d5ca09c8a0/docs/ARCHITECTURE.md), [hosted qualification](https://github.com/Superior-MI-Labs/OpenAI-Plugin/blob/c65b7c7d8a98eb4e78036623ef7d28d5ca09c8a0/docs/HOSTED-QUALIFICATION.md), [identity/gateway coordination](https://github.com/Superior-MI-Labs/OpenAI-Plugin/issues/2).
- [Hub account plan](https://github.com/Superior-MI-Labs/Superior-MI-Web/issues/10), [staging runtime](https://github.com/Superior-MI-Labs/Superior-MI-Web/issues/11).
- [Extension architecture](https://github.com/Superior-MI-Labs/Browser-Extension/blob/b0ca7750d1aadab679510adc65fb0dab4f8882cc/docs/ARCHITECTURE.md), [parallel roadmap](https://github.com/Superior-MI-Labs/Browser-Extension/issues/29), [Worlds exchange](https://github.com/Superior-MI-Labs/Browser-Extension/issues/22).
- [Nexus architecture](https://github.com/Superior-MI-Labs/Backyard-Theorists/blob/f097090bba9d7438cb93330b40fa46d6c2034798/docs/ARCHITECTURE.md).
- [Atlas architecture](https://github.com/Superior-MI-Labs/Superior-MI-Icon-Atlas/blob/12f7a26c21847bf8f3c5ce008d741a757d2b1666/docs/ARCHITECTURE.md).
- [Worlds AI boundary](https://github.com/Superior-MI-Labs/Atlas-Worlds/blob/2719ceaf984d2ade5266831a7a6961255d8cc16b/docs/AI-INTEGRATION.md).
- [Tabletop local-first baseline](https://github.com/Superior-MI-Labs/Interactive-Tabletop/blob/37b5904c8a3591981368660b3606283440875db1/README.md).
- [Studio source authoring contract](https://github.com/Superior-MI-Labs/Superior-MI-Studio/blob/dbbfee2b5e725bea099a81ba7516ac6fd63a3f29/docs/V252-FUNCTION-CALL-AUTHORING-CONTRACT.md).

## Platform ownership refinement (operator-approved direction, 2026-12-07)

The new Platform repository implements shared infrastructure incrementally. See its [identity and security design](https://github.com/Superior-MI-Labs/Superior-MI-Platform/blob/main/docs/IDENTITY-SECURITY.md) and [migration gates](https://github.com/Superior-MI-Labs/Superior-MI-Platform/blob/main/docs/MIGRATION.md). The managed WorkOS normalization decision above remains authoritative; do not introduce account tables or subject mapping without evidence. Independent OAuth authorization, application-owned permissions, platform-level delegation expiry/revocation, and device/local grant lifecycle are distinct. Explicitly qualify provider consent granularity before durable schema or API design. No new service, production change or broader grant implied.
