---
code: null
id: MDU6SXNzdWU0ODEwNDExNDI=
databaseId: 481041142
number: 4
url: https://github.com/kamilsk/tracer/issues/4
title: "example with sla"
issueType: null
labels:
  - "type:docs"
  - "status:pending"
assignees:
  - kamilsk
milestone: "[[milestone-3]]"
parent: null
issueFields: {}
state: OPEN
stateReason: null
duplicateOf: null
createdAt: 2019-08-15T08:06:15Z
updatedAt: 2019-09-17T07:51:37Z
lastEditedAt: null
closedAt: null
---

# example with sla

```go
func Middleware(handler http.Handler) http.Handler {
  return http.HandlerFunc(func (...) {
    ctx := context.WithValue(req.Context(), key, tracer)
    http.ServeHTTP(rw, req.WithContex(ctx))
    if ctx.Err() != nil {
      // fetch tracer, write trace into Sentry
    }
  })
}
```
