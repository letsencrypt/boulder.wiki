A issue should have at least one of the following types of label and should try to use the minimal set that best describes the issue. In most cases an issue will need to have a `area/*`, `layer/*`, and `kind/*` label although a subset of these may best describe the issue.

`area/*` labels should be used to indicate what sections of the boulder system are affected by a issue.

```
area/wfe   # affects boulder-wfe
area/ra    # affects boulder-ra
area/sa    # affects boulder-sa
area/va    # affects boulder-va
area/ca    # affects boulder-ca
area/tools # affects various cmd/ tools
```

`layer/*` labels should be used for issues which are about a specific internal boulder layer.

```
layer/api     # affects the external HTTP API layer
layer/rpc     # affects the internal RPC layer
layer/storage # affects the storage layer
layer/config  # affects the configuration layer
```

`kind/*` labels should be used to indicate the type of a issue. different types are not mutually exclusive but a minimal set should be used (i.e. if multiple types are needed the issue can probably be split into multiple distinct issues).

```
kind/feature     # adds a completely new feature
kind/enhancement # enhances a already existing working feature
kind/cleanup     # simplifies a overly complex implementation
kind/performance # affects the performance of a component
kind/metrics     # affects the metrics of a component
kind/migration   # requires a SQL migration
kind/bug         # identifies an issue in existing code
kind/security    # identifies an security issue/vulnerability in 
                 # existing code
kind/tests       # identifies missing or flaky tests
kind/docs        # identifies missing or incorrect documentation
kind/question    # identifies design questions
kind/update      # identifies/requires a dependency update
```

`status/*` labels should be used to indicate the current status of a issue.

```
status/blocked/go   # blocked by a change in supported golang version
status/blocked/dep  # blocked by a change to a upstream dependency
status/blocked/spec # blocked by a change to the ACME specification
status/help-wanted  # issue which may be a good starting point for a 
                    # new contributor
```