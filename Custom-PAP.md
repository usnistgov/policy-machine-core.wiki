An in memory implementation of the PAP is provided [here](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/impl/memory/pap).

To implement a custom PAP
- extend the `PAP` abstract class
- implement the PolicyStore and related interfaces to support your custom backend for policy entities
- extend the `PolicyQuerier` abstract class
- supply the custom `PolicyQuerier` with an `AccessQuerier` via the `access()` method