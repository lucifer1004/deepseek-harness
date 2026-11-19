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
    previous: "2026-11-05-timeline-priority-notice"
    after: "d870eb804593e3c51699de7578fee581e9e7baf1153d4d269afef5d091922013"
    decision: same-version
  - root: "event:architecture/consultation"
    previous: null
    after: "1afc132ab7b633cddd8444195792cc157648aa8374052701c13d6cecd0ef9d84"
    decision: same-version
  - root: "event:developer/message"
    previous: "2026-11-05-timeline-priority-notice"
    after: "2003b4e68309f5f059fa58c0a7844a4f90e4c57d4414ffacf7d46ea7c909b663"
    decision: same-version
  - root: "event:session/title-llm-request"
    previous: "2026-11-05-timeline-priority-notice"
    after: "e7ae635addbf90747ac63900bc6f462788e77c1c1efae25af64212c184091248"
    decision: same-version
  - root: "event:user/message"
    previous: "2026-11-05-timeline-priority-notice"
    after: "942df4ed32a54edd6816e0a87217c5bad2c850dc356011d30497f1a29f3f0864"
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
