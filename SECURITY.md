# Security Policy

Awesome Hermes Agent is a curated link list. It does not vendor or execute third-party project code, but linked resources may include plugins, MCP servers, skills, install scripts, memory backends, payment tools, browser automation, device control, or autonomous workflows.

## Reporting a Security Issue

Open a private security advisory if available, or contact the maintainers before filing a public issue when the report includes:

- Exposed credentials, tokens, wallet keys, private keys, or secrets
- Malicious install commands or dependency confusion risks
- Links to compromised repositories, domains, releases, or binaries
- Projects that silently exfiltrate data, browser state, memory, prompts, credentials, or files
- Tools that bypass expected approval flows for payments, publishing, deletion, infrastructure changes, or credential updates

For non-sensitive quality concerns, open a normal issue and include the affected link, risk, and suggested label change or removal.

## Maintainer Review Checklist

Before adding or promoting a resource, check:

- Uses HTTPS links and public source code
- Has a clear README and license
- Documents required permissions and network access
- Does not ask users to paste secrets into prompts, issues, README examples, or skill files
- Does not recommend unpinned `curl | sh` installs for high-trust components without a safer alternative
- Makes irreversible actions explicit and supports approval gates where relevant
- Is correctly labeled as `production`, `beta`, or `experimental` based on maintenance, documentation, and blast radius

## User Safety Guidance

Treat every third-party Hermes extension as code running near your agent, credentials, memory, and operating system. Start new tools in a sandboxed Hermes profile, container, VM, or non-production environment before connecting real accounts, wallets, browser profiles, or production systems.
