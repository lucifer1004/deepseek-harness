---
description: "记录持久化类型更改及其兼容性确认。"
kind: persistence-change
---

# 2026-10-04-architecture-consultation-threads

[English](2026-10-04-architecture-consultation-threads.md) | 中文

## 概述

新增按仅归属来源限定的 architecture 消息来源，以及仅写入日志的 architecture/consultation 事件。

## 目录

- [声明](#declaration)
- [兼容性](#compatibility)
- [验证](#verification)
- [开发备注](#dev-note)

<a id="declaration"></a>
## 声明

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
## 兼容性

两者都是格式 4 下的增量变更。读取方在没有生产者时也会保留 architecture 来源的消息及其元数据；只有架构服务读取该种类，用于推导咨询的待定 Ruling id。architecture/consultation 在咨询的架构师会话开始时写入一次，不带 surfaceOp，也从不进入模型历史。此变更之前写入的日志两者都不包含。

<a id="verification"></a>
## 验证

pnpm exec vitest run packages/experimental/architecture packages/experimental/tool-architecture：全部测试通过，其中包括从 JSONL 持久化的架构师会话在超时后恢复咨询。pnpm run test:snapshot -t architecture：4 个测试通过。

<a id="dev-note"></a>
## 开发备注

无。
