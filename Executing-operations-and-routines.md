## Resource operation
```java
ResourceAdjudicationResponse resp = pdp.adjudicateResourceOperation(new UserContext("u1"), "o1", "read");
```

## Admin Operation
```java
AdminAdjudicationResponse resp = pdp.adjudicateAdminOperations(
    new UserContext("u1"),
    List.of(
        new OperationRequest("assign", Map.of(ASCENDANT_OPERAND, "o1", DESCENDANTS_OPERAND, List.of("oa2")))
    )
);
```

## Admin Routine
```java
AdminAdjudicationResponse response = pdp.adjudicateAdminRoutine(new UserContext("u1"), new RoutineRequest("routine1", Map.of("a", "test")));
```