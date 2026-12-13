# Contributing to GrandForge

Thanks for considering a contribution. We value focused changes, clear technical reasoning, reproducible reports, and respectful collaboration.

## Before you start

1. Choose the repository that owns the code or documentation you want to change.
2. Read that repository's `README.md`, `CONTRIBUTING.md`, development guide, and `CODE_OF_CONDUCT.md` if present. Repository-specific instructions take precedence over this organization-wide baseline.
3. Search existing issues and pull requests before opening a new one.
4. For substantial changes, open an issue first so maintainers can discuss scope and direction before implementation.

## Issues

Use the issue forms where available. A useful report includes the project version or commit, operating system, runtime versions, exact reproduction steps, expected behavior, actual behavior, and relevant sanitized logs.

Do not include API keys, access tokens, passwords, private customer data, or other secrets in an issue. Report security vulnerabilities privately using the process in `SECURITY.md`.

## Pull requests

- Keep each pull request focused on one change.
- Explain the problem, the chosen approach, and any meaningful alternatives or trade-offs.
- Add or update tests when behavior changes.
- Update documentation and examples when user-facing behavior changes.
- Run the checks documented by the target repository and include their results in the pull request.
- Avoid unrelated formatting, generated-file churn, or drive-by refactors.
- Make sure new dependencies are necessary, maintained, and appropriately licensed.

## Commit messages

Use clear, imperative commit messages. Conventional Commit prefixes are welcome, for example:

- `feat: add provider selection`
- `fix: handle router timeout`
- `docs: clarify local setup`
- `refactor: simplify tool registration`
- `test: cover retry behavior`

A target repository may define a stricter commit or branch convention; follow that convention when it exists.

## Design and implementation expectations

- Prefer readable, maintainable code over cleverness.
- Preserve existing public interfaces unless a breaking change is intentional and documented.
- Handle errors explicitly and avoid silently swallowing failures.
- Treat credentials and user data as sensitive.
- Make network access, telemetry, persistence, and external-provider behavior explicit in documentation.
- Respect upstream provider terms, quotas, authentication requirements, and rate limits. Do not add features intended to bypass access controls or usage restrictions.

## Review process

Maintainers may request changes, ask for tests, narrow scope, or close contributions that do not align with a project's direction or maintenance capacity. Review timelines are best-effort and are not guaranteed.

By submitting a contribution, you confirm that you have the right to submit it under the license and contribution terms of the target repository. Check that repository's license before contributing.

Thank you for helping make GrandForge better.
