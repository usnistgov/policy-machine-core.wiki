There main PAP interfaces are:

- [PolicyModification](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/modification/PolicyModification.java): Modify policy elements and relations.
  - [GraphModification](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/modification/GraphModification.java): Modify NGAC graph nodes and edges.
  - [ProhibitionsModification](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/modification/ProhibitionsModification.java): Modify NGAC prohibitions.
  - [ObligationsModification](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/modification/ObligationsModification.java): Modify NGAC obligations.
  - [OperationsModification](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/modification/OperationsModification.java): Set resource operations and modify custom administrative operations.
  - [RoutinesModification](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/modification/RoutinesModification.java): Modify custom administrative routines.

- [PolicyQuery](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/query/PolicyQuery.java): Query the state of the NGAC policy.
  - [AccessQuery](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/query/AccessQuery.java): Query the access state of the policy.
  - [GraphQuery](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/query/GraphQuery.java): Query the NGAC graph.
  - [ProhibitionsQuery](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/query/ProhibitionsQuery.java): Query prohibitions.
  - [ObligationsQuery](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/query/ObligationsQuery.java): Query obligations.
  - [OperationsQuery](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/query/OperationsQuery.java): Query resource and custom administrative operations.
  - [RoutinesQuery](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/core/pap/query/RoutinesQuery.java): Query custom administrative routines.