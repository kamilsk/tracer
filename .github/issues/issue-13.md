---
code: null
id: MDU6SXNzdWU3NzcwNDMzOTQ=
databaseId: 777043394
number: 13
url: https://github.com/kamilsk/tracer/issues/13
title: "bucket to store debug info"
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
createdAt: 2020-12-31T14:20:04Z
updatedAt: 2020-12-31T14:20:11Z
lastEditedAt: 2020-12-31T14:20:11Z
closedAt: null
---

# bucket to store debug info

```go
call.Store(Request{
  Type: HTTP
  ...
})

call.Store(Request{
  Type: SQL
  ...
})
```
