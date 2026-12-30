---
name: wang-log
description: "In-memory structured logger with level filtering."
---

# wang-log

- Main development manifest 0.2.0, entry src/Log.wang, alias StructuredLog. Verify exact current commit and retain the lock; historical tags remain immutable.
- Read wang.toml, src/Log.wang, README and AGENTS before use.
- Consumer dependency: StructuredLog = { git = "https://github.com/neko233-com/wang-log", branch = "main" }; import StructuredLog;. No dependencies; no legacy aliases.

## API and boundaries

In-memory structured logger with level filtering. Derived loggers use an explicit checked Rc shared sink and copy contextual fields. Last returns an independent record snapshot; FormatJson preserves literal keys and escapes quotes/newlines. Unknown level names retain the INFO default. Not a durable logging service; redact sensitive fields and bound collection lifetime.

## Targeted local verification

```sh
wang check .
wang test tests/Log.test.wang --strict -j 1
wang test tests/Log.test.wang --strict --wbc -j 1
wang test tests/Log.test.wang --strict --native -j 1
```

Mac arm64, CWANG=0, exact strict Wang compiler SHA256 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55: 5/5 each on source VM, complete WBC (no fallback), and stock native AOT. Use bounded synthetic fixtures, reuse valid caches, remove owned scratch, avoid unrelated processes/network or GitHub Actions. No cross-platform/production claim beyond actual receipts.
