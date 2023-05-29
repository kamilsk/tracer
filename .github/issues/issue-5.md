---
code: null
id: MDU6SXNzdWU0OTE1NzY0ODQ=
databaseId: 491576484
number: 5
url: https://github.com/kamilsk/tracer/issues/5
title: "add possibility to preallocate checkpoints"
issueType: null
labels:
  - "type:feature"
  - "status:pending"
assignees:
  - kamilsk
milestone: "[[milestone-3]]"
parent: null
issueFields: {}
state: OPEN
stateReason: null
duplicateOf: null
createdAt: 2019-09-10T10:06:35Z
updatedAt: 2019-09-17T07:51:46Z
lastEditedAt: null
closedAt: null
---

# add possibility to preallocate checkpoints

```go
call := tracer.Fetch(ctx).With(make([]Checkpoint, 0, 10)).Start()
defer call.Stop()
...
call.Checkpoint()
...
call.Checkpoint("id", "labelX", "labelY")
...
```
