The code base generally follows the rules outlined in [Effective Go](https://golang.org/doc/effective_go.html) as well as a few other guidelines that are specific to Boulder internals.

## `metrics.Scope` usage

If a service needs to report metrics it should use a `metrics.Scope`. If a service has child services which also require their own specific `metrics.Scope` they should create a new one in their constructor from the parent using `scope.NewScope(...)` instead of blindly accepting and using the scope passed in by the caller.