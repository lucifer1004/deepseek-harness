---
description: "Records a persistence type transition and its compatibility acknowledgement."
kind: persistence-change
---

# 2026-10-04-architecture-consultation-threads

English | [中文](2026-10-04-architecture-consultation-threads.zh.md)

## Summary

Adds the architecture message source, qualified as attribution-only, and the log-only architecture/consultation event.

## Table of Contents

- [Declaration](#declaration)
- [Compatibility](#compatibility)
- [Verification](#verification)
- [Dev Note](#dev-note)

<a id="declaration"></a>
## Declaration

```yaml persistence-change
schemaVersion: 1
id: 2026-10-04-architecture-consultation-threads
baseline: false
changes:
  - root: "event:agent/inbox/spliced"
    previous: "2026-11-24-todo-reminder-source"
    after: "5cf793e24f347a8ccb06cfafb14741bcd2c1ea365e66a7a30cd5f8465d60c7fd"
    decision: same-version
  - root: "event:architecture/consultation"
    previous: null
    after: "1afc132ab7b633cddd8444195792cc157648aa8374052701c13d6cecd0ef9d84"
    decision: same-version
  - root: "event:developer/message"
    previous: "2026-11-24-todo-reminder-source"
    after: "c139e101a8a84d340b8bd33b6d8c637139ea52d1df138dc2f1bcc8dc9c7efdd7"
    decision: same-version
  - root: "event:session/title-llm-request"
    previous: "2026-11-24-todo-reminder-source"
    after: "d6a26b323015ec6ca6e78b6ab07950131f13f80a36fe0e60a5219f5c066ed59f"
    decision: same-version
  - root: "event:user/message"
    previous: "2026-11-24-todo-reminder-source"
    after: "a89c8ebc3a183e89e6631985527d668e5e7e30d7bf965b538f6a2be7e1da9d8d"
    decision: same-version
```

<a id="compatibility"></a>
## Compatibility

Both are additive at format 4. Readers preserve an architecture-sourced message and its metadata without the producer; only the architecture service reads the kind, to derive a consultation's pending Ruling id. architecture/consultation is written once at the start of a consultation's architect Session, carries no surfaceOp, and never enters model history. Logs written before this change contain neither.

<a id="verification"></a>
## Verification

pnpm exec vitest run packages/experimental/architecture packages/experimental/tool-architecture: all tests passed, including a consultation resumed after a timeout from its JSONL-persisted architect Session. pnpm run test:snapshot -t architecture: 4 tests passed.

<a id="dev-note"></a>
## Dev Note

None.
