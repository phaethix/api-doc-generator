# Security Policy

## Supported Versions

This project is under active development on the `main` branch. Only the latest
`main` is supported with security fixes.

## Reporting a Vulnerability

If you discover a security vulnerability, please **do not open a public issue**.

Instead, report it privately by opening a
[GitHub security advisory](https://github.com/phaethix/api-doc-generator/security/advisories/new)
or by emailing the maintainer.

Please include:

- A description of the vulnerability and its impact
- Steps to reproduce
- Any relevant logs or proof-of-concept

We aim to acknowledge reports within **7 days** and to provide a remediation
timeline shortly after.

## Scope Notes

- API Doc Generator is a local-first tool: specs you paste or import never leave
  your machine.
- AI features send only your natural-language description to the LLM endpoint
  configured via `OPENAI_BASE_URL`. Treat that endpoint as a trust boundary.
- The default `OPENAI_API_KEY` and other secrets must come from your own `.env`
  file, which is git-ignored. Never commit secrets.
