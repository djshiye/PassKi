# Security policy

## Reporting a vulnerability

Please report it privately through GitHub: **Security → Report a vulnerability** on this repository.
Do not open a public issue for security problems.

## What must never be committed

This repository is public. None of the following may ever be committed, even temporarily:

- Apple push (APNs) or App Store Connect keys (`.p8`)
- Signing certificates and identities (`.p12`, `.cer`, `.pem`, `.key`)
- Provisioning profiles (`.mobileprovision`)
- Apple Developer Team IDs, relay URLs with tokens, or any API token
- Pairing keys or any data from a real device

Local build settings go in `Local.xcconfig` (gitignored), created from the committed template.
CI secrets live only in GitHub Actions encrypted secrets.

## Guardrails

- `.gitignore` blocks key, certificate and profile file types.
- [gitleaks](https://github.com/gitleaks/gitleaks) runs in CI on every push and pull request, over full history,
  with a checksum-verified binary.
- The same check runs before each commit once you install the hook: `pre-commit install`.

If a secret is ever committed, treat it as leaked: revoke and rotate it first, then clean history.
