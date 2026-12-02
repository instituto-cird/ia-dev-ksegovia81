<!--
Sync Impact Report:
- Version change: unset -> 1.0.0
- Modified principles: none (initial concrete constitution)
- Added sections: Core Principles; Technical Constraints; Development Workflow; Governance
- Removed sections: none
- Follow-up TODOs: none
-->
# ia-dev-ksegovia81 Constitution

## Core Principles

### I. Test-Driven Implementation (NON-NEGOTIABLE)
Every behavior change MUST begin with a reproducible test that expresses the required
behavior. The test MUST fail before implementation and pass after implementation; the
Red-Green-Refactor cycle MUST be documented in the pull request when test-first evidence is
requested. Unit and asynchronous API tests MUST use the pytest and pytest-asyncio conventions
configured by the repository.

This protects learning and delivery by making intent explicit before code generation and
preventing regressions in FastAPI endpoints and agent behavior.

### II. Typed, Validated Interfaces
FastAPI routes, Pydantic models, agent tool inputs, and agent tool outputs MUST use explicit
Python type annotations. External and user-controlled input MUST be validated before
processing. Public functions SHOULD remain small and typed enough for mypy to validate them
without broad casts or `Any` escape hatches.

Typed boundaries reduce runtime ambiguity and Ghost Dependency failures while making
contracts clear for tests and AI-assisted implementation.

### III. Deterministic and Reproducible Dependencies
Python 3.14, uv, and dependency versions MUST follow the repository manifests and lockfile.
Every dependency change MUST update `pyproject.toml` and `uv.lock` together, and CI MUST use
`uv sync --frozen`. New packages require a maintenance and vulnerability check before adoption;
new packages MUST NOT be added without a direct implementation need.

This prevents unreviewed dependency drift and protects builds from compromised or unavailable
package versions.

### IV. Security and Safe Error Handling
Secrets MUST come from environment variables or approved secret storage and MUST NOT appear in
source, logs, tests, or version control. Payment or merchant data MUST not be logged in fields
such as card numbers or CVVs. HTTP and tool failures MUST be handled with specific exceptions,
timeouts, and actionable errors; blanket `except Exception` or `except:` pass-through handling
is prohibited. Security-sensitive code MUST pass Bandit and dependency-audit checks.

These rules implement Security by Obscurity avoidance, prevent sensitive-data exposure, and
ensure generated code remains usable under failure conditions.

### V. Simplicity, Observability, and AI-Safe Review
Implementations MUST favor the smallest maintainable design that satisfies the requirement.
Functions SHOULD have one responsibility, avoid nested control flow when a small helper is
clearer, and remove comments that only narrate obvious code. New behavior MUST emit sufficient
structured logs or response context to diagnose failures without exposing sensitive data.
Generated changes MUST be reviewed against the repository AI Code Smells guide before merge.

Simplicity lowers debugging cost and keeps human review effective in a repository designed for
AI-assisted development.

## Technical Constraints

- The supported runtime is Python 3.14 within the range declared in `pyproject.toml`.
- FastAPI and Pydantic v2 are the required backend and validation stack.
- Streamlit is the optional UI stack, and Docker Compose is the supported local integration
  environment.
- Dependencies MUST use uv with the locked versions and exclude-newer policy in the repository.
- Ruff, mypy, Bandit, pip-audit, pytest, and coverage MUST pass before merge.
- Coverage for `app/` MUST remain at or above 60 percent.
- Destructive data operations, credential handling, and security-policy changes require explicit
  review and a migration or rollback plan.

## Development Workflow

- Work MUST be performed in a branch or pull request and MUST contain a concise description of
  scope and rationale.
- Pull requests MUST include relevant tests, documentation updates, and evidence that CI quality
  gates pass.
- Ruff MUST report no lint violations, mypy MUST pass for `app/`, Bandit MUST pass at the
  configured threshold, pip-audit MUST find no disallowed known vulnerabilities, and pytest
  MUST pass with at least 60 percent app coverage.
- Behavioral changes MUST update or add tests in `tests/`; infrastructure or dependency changes
  MUST update the relevant lockfile or configuration and CI when applicable.
- Code reviewers MUST verify test-first intent, typed boundaries, dependency necessity,
  sensitive-data handling, error behavior, simplicity, and AI code-smell risks.
- Ambiguous requirements MUST be resolved in the specification or implementation plan before
  application code is written.

## Governance

This constitution supersedes informal practices for every contribution to this repository.
Amendments require a documented pull request, a recorded rationale, and review by repository
maintainers. Each amendment MUST identify whether it is major, minor, or patch according to
semantic versioning: major for incompatible governance or principle removal/redefinition,
minor for a new principle or materially expanded rule, and patch for clarification or
non-semantic wording changes.

The constitution is ratified by acceptance of a pull request that amends it. Maintainers MUST
review pull requests for compliance with every active principle and quality gate. Runtime
guidance in `README.md`, `docs/`, and Spec Kit templates may add detail but MUST NOT weaken
an active constitutional rule.

**Version**: 1.0.0 | **Ratified**: 2026-12-02 | **Last Amended**: 2026-12-02
