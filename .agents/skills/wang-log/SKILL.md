---
name: wang-log
description: "Build structured in-memory logs with levels and contextual fields."
---

<!-- wang-library-agent-skill:v1 -->
# wang-log

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-log`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `eb69981f7acfca8ea86bd4f6f22f7c64046932e9` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `log = { git = "https://github.com/neko233-com/wang-log", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import log;`. Do not silently update an existing lock.

## Choose the API

`New`, `Field`, `WithField`, `FormatJson`, `SetLevel`, `Last`

- Attach explicit structured fields and filter levels; serialize only appropriate safe records.

## Boundaries

- In-memory logger, no durable collector guarantee; redact credentials, personal data and raw provider replies.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Log.test.wang`.
- Example from repo root: `wang test tests/Log.test.wang --strict -j 1` and `wang test tests/Log.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
