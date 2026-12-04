---
description: "记录持久化类型更改及其兼容性确认。"
kind: persistence-change
---

# 2026-12-04-approval-memory

[English](2026-12-04-approval-memory.md) | 中文

## 概述

持久化 skill 目录记录每个条目的可选 `use when:` 路由提示，确定性的 skill 触发提醒新增 `skill-trigger` 消息来源。二者都通过既有消息来源联合类型进入持久化 Session 事件，存储的判别字段、header 与 envelope 均未改变。

## 目录

- [声明](#declaration)
- [兼容性](#compatibility)
- [验证](#verification)
- [开发备注](#dev-note)

<a id="declaration"></a>
## 声明

```yaml persistence-change
schemaVersion: 1
id: 2026-12-04-approval-memory
baseline: false
changes:
  - root: "event:agent/inbox/spliced"
    previous: "2026-11-24-todo-reminder-source"
    after: "6f8bc5fb0b7d83d646d3b8977faab88fd50088033e166a2293f5d69752560fc4"
    decision: same-version
  - root: "event:developer/message"
    previous: "2026-11-24-todo-reminder-source"
    after: "41ae77f3c7b397ba44deaaf5f87007d74237dffecf89743a0c345c623b3b7ae8"
    decision: same-version
  - root: "event:session/title-llm-request"
    previous: "2026-11-24-todo-reminder-source"
    after: "fbd01da58385e3f8c352da7957381e0eadf1c5198c47109b4827420d149f2b19"
    decision: same-version
  - root: "event:user/message"
    previous: "2026-11-24-todo-reminder-source"
    after: "bb1170a4b819ea4ed0ecd99396bcf5638b10e5538581610fdb562079433ae2fb"
    decision: same-version
```

<a id="compatibility"></a>
## 兼容性

同一 Session 格式的读取方只会看到新增字段以及消息数组中的一种新 `skill-trigger` 来源变体。不理解该变体的旧构建会把消息视为未知来源；由于既有判别字段含义未变，格式版本保持不变。

<a id="verification"></a>
## 验证

无密钥快照与单元测试覆盖目录发布、触发提醒和消息来源投影。持久化目录生成与类型变更校验在最终 schema 快照上通过。

<a id="dev-note"></a>
## 开发备注

无。
