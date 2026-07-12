# Changelog

All notable changes to this project are documented in this file. The format is
based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
once the first tagged release is cut.

## [Unreleased]

### Added

- Deno backend (BFF) with `/generate`, `/import/openapi`, and `/ai/*` endpoints.
- React + Tailwind frontend SPA with spec editor, OpenAPI import, and AI mode.
- GenAI module: OpenAI-compatible client, structured-output OpenAPI generation,
  and SSE streaming.
- Docker / docker-compose one-command deployment.
- GitHub Actions CI: fmt → lint → type-check → test → build.

### Notes

- No tagged release yet. APIs may change until `v1.0.0`.
