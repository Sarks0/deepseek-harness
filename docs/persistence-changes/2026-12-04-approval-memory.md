---
description: "Records a persistence type transition and its compatibility acknowledgement."
kind: persistence-change
---

# 2026-12-04-approval-memory

English | [中文](2026-12-04-approval-memory.zh.md)

## Summary

The durable skill catalog records each entry's optional `use when:` routing hint, and a deterministic skill-trigger reminder adds a `skill-trigger` message source. Both reach persisted Session events through the existing message-source union, and no stored discriminator, header, or envelope changes.

## Table of Contents

- [Declaration](#declaration)
- [Compatibility](#compatibility)
- [Verification](#verification)
- [Dev Note](#dev-note)

<a id="declaration"></a>
## Declaration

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
## Compatibility

Readers of the same Session format see only additive fields and one new `skill-trigger` source variant inside message arrays. Older builds that do not know the variant treat the message as an unknown source; the format version stays unchanged because no existing discriminator changes meaning.

<a id="verification"></a>
## Verification

Keyless snapshot and unit suites cover catalog publishing, trigger reminders, and message-source projection. Persistence catalog generation and type-change verification pass on the final schema snapshot.

<a id="dev-note"></a>
## Dev Note

None.
