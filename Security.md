# Security

Settings under Settings → Advanced Security. Configured in [#2](https://github.com/lorenzotricaricoo/Trama/issues/2).

## Enabled

| Feature | What it does |
|---------|--------------|
| Dependabot alerts | Warns when a dependency has a known vulnerability |
| Dependabot security updates | Opens pull requests that update vulnerable dependencies |
| Secret scanning | Detects tokens and keys from known providers committed to the repository |
| Push protection | Blocks a push that contains a detected secret |
| Private vulnerability reporting | Lets anyone report a vulnerability privately |

## Not available

| Feature | Why |
|---------|-----|
| Non-provider patterns (generic passwords, private keys) | Requires GitHub Secret Protection (paid) |
| Validity checks on detected secrets | Requires GitHub Secret Protection (paid) |

Both were requested through the API: GitHub accepted the request but left them disabled.

## Reporting a vulnerability

Do **not** open a public issue. Use
[Report a vulnerability](https://github.com/lorenzotricaricoo/Trama/security/advisories/new),
as described in [SECURITY.md](https://github.com/lorenzotricaricoo/Trama/blob/main/SECURITY.md).

## Secrets in the repository

Secrets never go into the repository. `.gitignore` excludes `.env`, `.env.*`
(except `.env.example`), `*.pem` and `*.key`.
