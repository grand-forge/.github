# Security Policy

Security reports help protect GrandForge users and maintainers. Please report suspected vulnerabilities privately and give maintainers a reasonable opportunity to investigate and address them before public disclosure.

## Reporting a vulnerability

**Do not report security vulnerabilities through public GitHub issues, discussions, pull requests, or commits.**

For a repository that has GitHub private vulnerability reporting enabled:

1. Open the affected repository on GitHub.
2. Select **Security**.
3. Use **Report a vulnerability** to create a private security advisory draft.
4. Include the information listed below.

If private vulnerability reporting is not available, use a private security contact explicitly listed by that repository. If no contact is listed, contact a GrandForge organization owner privately through GitHub and ask for a secure reporting channel. Do not publish exploit details while arranging contact.

## What to include

- The affected repository, component, and version or commit.
- A concise description of the vulnerability and its potential impact.
- Reproduction steps or a proof of concept that does not expose real user data.
- Any relevant configuration, platform, and dependency information.
- Whether the issue is known to be actively exploited, if you have evidence.

Please redact tokens, credentials, personal data, and production secrets from all reports.

## Scope and supported versions

Each project repository should document its supported versions and security scope. If it does not, report the issue anyway; maintainers will determine affected versions and appropriate remediation based on the project's maintenance status.

## Response expectations

Reports are reviewed on a best-effort basis. We will try to acknowledge valid reports, assess impact, coordinate a fix, and communicate next steps. We do not promise a fixed response or remediation time.

Please avoid accessing, modifying, or deleting data that does not belong to you; service disruption; social engineering; and any testing that could harm users or systems. Stop testing once you have enough information to demonstrate the issue safely.
