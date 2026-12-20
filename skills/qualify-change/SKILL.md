---
name: qualify-change
description: Review and verify a candidate code change against its repository's acceptance criteria before handoff.
---

# Qualify a change

Use this recipe for an existing candidate patch. It does not authorize new features, merges, deployment, credentials or external mutations.

1. Read the repository's applicable AGENTS.md, current owner docs and the specific issue/brief. Determine base/candidate revisions, intended behavior, boundaries and required gates.
2. Inspect the diff and characterization tests. Check that the change fixes the canonical owner, preserves unrelated behavior and doesn't duplicate authority or weaken tests.
3. Run the smallest meaningful test first. Where a regression was reproducible, establish that the old behavior fails for the intended reason and the candidate passes. Run the applicable full existing test/build/format/typecheck gates; record actual exit status and skipped cases.
4. For UI work, exercise representative real local/fixture interactions, error states and applicable viewports with the existing browser test tooling. For sensitive, cross-owner or physical/financial work, follow the stronger owner-specific qualification and approval gates. Do not infer live acceptance from fixtures.
5. Review the exact candidate diff, dependencies, failure/recovery paths and evidence. Independent review is appropriate for consequential changes; do not invent sign-off or suppress critical findings.
6. Record in the existing owner PR/issue/evidence file:

   - Base SHA, candidate SHA, scope and acceptance criteria.
   - Commands/environments and PASS/FAIL/SKIP/NOT RUN with observations.
   - Findings, limitations, unresolved blockers, and distinct CI/staging/live status.
   - Next justified action and rollback considerations.

Stop if the required evidence or authority is unavailable. Never replace an owner gate with this checklist.

## Use with coding clients

Open this file on demand from the organization repository, or copy its containing folder into a client-supported local skill directory after source review. This recipe has no scripts, network calls or dependencies; no plugin or installation is necessary to use it as a manual checklist.
