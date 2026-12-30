# wang-log

English | [简体中文](README-CN.md)

In-memory structured logger with level filtering. Derived loggers use an explicit checked Rc shared sink and copy contextual fields. Last returns an independent record snapshot; FormatJson preserves literal keys and escapes quotes/newlines. Unknown level names retain the INFO default. Not a durable logging service; redact sensitive fields and bound collection lifetime.

## Canonical Wang main

Module alias StructuredLog, source entry src/Log.wang, manifest 0.2.0 development source. Historical v0.1.0 tags remain immutable; use a canonical Wang compiler. This main update does not create a new release tag.

```toml
[dependencies]
StructuredLog = { git = "https://github.com/neko233-com/wang-log", branch = "main" }
```

```wang
import StructuredLog;
```

Resolve an exact commit and retain its lock; do not silently update existing consumer locks.

```sh
wang check .
wang test tests/Log.test.wang --strict -j 1
wang test tests/Log.test.wang --strict --wbc -j 1
wang test tests/Log.test.wang --strict --native -j 1
```

Mac arm64, CWANG=0, exact strict Wang compiler SHA256 19f2689062bb47d7bda30414ebe1b4c352696c47faf16c166d863b6e27d1cc55: 5/5 each on source VM, complete WBC (no fallback), and stock native AOT.
