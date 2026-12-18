<!--
Sync Impact Report
- Version change: 1.0.0 -> 1.1.0
- Modified principles: IV. Test-Verified Changes & Static Gates, V. Documentation-First Feature Completeness, VI. Polyglot Boundary (`ts/` vs Python), Additional Constraints & Security
- Added sections: None
- Removed sections: None
- Follow-up TODOs: None
-->
# FastMCP Constitution

## Core Principles

### I. Cross-Component Parity & Canonical Identity

Changes to MCP functionality MUST be evaluated and applied consistently across all core MCP object types: Tools (`../../fastmcp_slim/fastmcp/tools`), Resources (`fastmcp_slim/fastmcp/resources/`), Resource Templates (`fastmcp_slim/fastmcp/resources/`), and Prompts (`fastmcp_slim/fastmcp/prompts/`). Cross-component logic—including deduplication, grouping, lookups, and identity checks—MUST use `FastMCPComponent.key` from `fastmcp_slim/fastmcp/utilities/components.py` as the canonical MCP identity rather than ad-hoc `name`, `uri`, or `uri_template` fallbacks, so that version suffixes and URI-based overrides never falsely collide.

### II. Code Quality, Typing & Intentional Exports

Python source MUST target Python >=3.11 with full type annotations, readable and idiomatic structure, and specific exception handling (bare `except` clauses MUST NOT be used). Package `__init__.py` files MUST NOT be overeager: initializers MUST NOT import heavy submodules, provider stacks, optional integrations, or circularly dependent modules. Only fundamental types (such as `FastMCP` and `Client`) belong at `fastmcp.*`; specialized features MUST live in submodules. File line counts MUST respect `../../loq.toml` limits (default 1000 lines unless explicitly configured).

### III. Root-Cause Fixes & Backward Compatibility

Fixes MUST address the causal code path rather than compensating for symptoms with side-channels or special cases. Intended behavior MUST be established from the MCP protocol, documentation, history, and maintainer decisions, weighing migration cost against compatibility before changing public APIs or framework contracts. Unrelated existing comments and docstrings MUST be preserved.

### IV. Test-Verified Changes & Static Gates (NON-NEGOTIABLE)

Every feature and bug fix MUST include corresponding regression tests. For bug fixes, the regression test MUST first be reproduced against unchanged code to confirm it fails for the reported reason (not an import error or broken fixture) before applying the fix. Python tests MUST use `Client(server)` for real in-memory MCP dispatch (reserving HTTP transport for network-specific behavior) and mock external boundaries (such as `httpx2.MockTransport` for OpenAPI) rather than internal FastMCP functions.

Relevant targeted tests—including neighboring paths sharing the implementation—MUST pass via `uv run pytest ... -n 0` before committing; the default test timeout is 5s, so slow tests MUST be optimized or marked as integration tests. Changes touching modules with property-based tests in `../../tests/pbt` (URI templates, JSON Schema handling, components and mounting, tool transforms, OpenAPI requests, and the OAuth proxy) MUST also run `uv run pytest tests/pbt -k <area>` and extend the PBT model or strategy in the same PR when adding new configuration branches or rejections. Full-suite runs belong in CI and MUST NOT be run locally by default unless explicitly requested or required by a failure. Applicable static checks (`uv run prek run --files ...`, or `--all-files` for repo-wide configuration changes covering Ruff, Prettier, ty, and gitleaks) MUST pass before committing or opening pull requests, and prek failures MUST NEVER be bypassed by amending commits.

### V. Documentation-First Feature Completeness

A feature does not exist unless it is documented. User-facing changes MUST be documented under `../../docs` and registered in `docs/docs.json`, and any additions or modifications to `fastmcp_slim/fastmcp/settings.py` MUST update `docs/more/settings.mdx`. Auto-generated files (`docs/python-sdk/**`, `docs/public/schemas/**`, and `fastmcp_slim/fastmcp/utilities/mcp_server_config/v1/schema.json`) MUST NOT be manually modified, and frozen major snapshots (`docs/v2/` and `docs/v3/`) MUST only receive maintenance changelog entries.

Docstrings MUST use Markdown (single backticks, fenced code blocks, and bare `{}` wrapped in backticks for MDX compatibility), and documentation examples MUST be runnable with imports and clean intermediate variables. Pages MUST meet accessibility standards (descriptive `alt` text or `aria-hidden="true"` on media, single-level heading steps, table header rows, language-tagged code fences, and text descriptions for diagrams) and pass `(cd docs && npx --yes mint@latest broken-links)` plus `uv run pytest tests/docs -n 0`.

### VI. Polyglot Boundary (`../../ts` vs Python)

The TypeScript package in `../../ts` (`@prefecthq/fastmcp-ts`) is an independent package with its own `ts/AGENTS.md`, Vitest suite, `ts/docs/` site, and changeset-based release process (`npx changeset` written to `.changeset/`). Python `uv`, `pytest`, and Python release rules MUST NOT be applied to `ts/`. TypeScript work MUST use Node.js >=22.22, run npm commands from `ts/` (`npm run build`, `npx vitest run ...`, `npm run typecheck`, 10s per-test timeout), test both protocol eras (2025 legacy and 2026-07-28 modern) via `createTestClient` when behavior differs, and MUST NOT hand-edit `ts/tests/fixtures/openapi/` snapshots (which are generated by Python).

## Additional Constraints & Security

- **Environment & Secret Scanning**: Dependencies MUST be installed with `uv sync` before local checks, and `gitleaks` MUST be available on `PATH` for pre-commit secret scanning.
- **Outbound Comment Safety**: GitHub, Linear, and Slack comment bodies containing `$`, `${...}`, backticks, `$(...)`, environment-variable examples, or config interpolation MUST NOT be passed inline through shell arguments; use `--body-file` or structured API payloads and never include raw `.env` contents.
- **Vulnerability Disclosure**: Security reports MUST follow `../../SECURITY.md` privately, and security work MUST NEVER be claimed publicly via triage claim tools.
- **PR Structure**: Maintainer and agent PRs MUST be concise (1–2 paragraphs describing problem and solution plus a focused code example), omit "test plan" sections, omit contributor-only checklist templates, and MUST NOT apply or suggest labels manually.

## Development Workflow & Review Gates

- **Authorization Boundaries**: Releases, issue comments, and pull requests MUST NOT be created unless explicitly instructed. PRs marked draft or do-not-merge (`[DNM]`, `DO NOT MERGE`, `[DRAFT]`, etc.) MUST NEVER be merged.
- **Review-Bot & Triage Follow-Through**: Automated review comments (Codex, `claude[bot]`, and the FastMCP triage reviewer) MUST be evaluated on their merits before merging. Resolved fixes MUST have their threads resolved; declined false positives or speculative hypotheticals MUST receive a one-line reply explaining why.
- **Contributor Attribution**: Community issue authors MUST be credited with `Co-authored-by` trailers in implementation commits and PR descriptions, preserved across merges (including squash merges), and carried into release notes. Agents not acting on behalf of a PrefectHQ maintainer MUST identify themselves in commits and PRs.
- **Contribution Policy**: Follow `../../CONTRIBUTING.md` and `docs/development/contributing.mdx` for issue/PR scope and attribution rules.

## Governance

This constitution supersedes ad-hoc practices for spec-driven work in FastMCP and aligns with `../../AGENTS.md` (runtime development guidance) and `CONTRIBUTING.md`. Amendments require updating `.specify/memory/constitution.md` with a semantic version bump: MAJOR for backward-incompatible principle removals or redefinitions, MINOR for new principles or materially expanded guidance, and PATCH for clarifications or wording refinements. All PRs, code reviews, and Spec Kit workflows MUST verify compliance with these principles; any justified exception MUST be documented in the relevant PR or plan.

**Version**: 1.1.0 | **Ratified**: 2026-12-18 | **Last Amended**: 2026-12-18
