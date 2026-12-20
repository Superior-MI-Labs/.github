# Organization engineering documentation

This repository owns organization-facing architecture guidance, not application implementation or private coordination state. Read [Constitution](docs/architecture/CONSTITUTION.md) and [Modular evolution](docs/architecture/MODULAR-EVOLUTION.md) before materially changing shared engineering guidance. Check organization issue #2 for cross-owner coordination, and keep public documents free of private project state or credentials. Qualify documentation by reviewing the exact diff and references; changes do not qualify product code or authorize deployment.

## Shared agent-assisted development

Follow the [Superior MI agent-assisted engineering standard](https://github.com/Superior-MI-Labs/.github/blob/main/docs/architecture/AGENT-CODING.md) for coding tasks, within this repository's existing owner, scope and release gates.

- Start from live branch/revision, applicable instructions and relevant source/tests; check ongoing PRs. Clarify the outcome and acceptance evidence; isolate independent changes and keep one owner per responsibility.
- Reproduce or characterize behavior first when feasible; make a focused patch, then run the existing applicable checks. For UI changes, inspect actual local/fixture behavior. Never weaken tests or invent verification.
- Review the exact diff; report revision, checks and actual outcomes, limitations and remaining gates. No new privileges, paid usage, external effects or release authority are granted by these instructions.
