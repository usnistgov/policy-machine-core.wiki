[Explain](https://github.com/usnistgov/policy-machine-core/blob/04fdd91558918403199bdb18efa0fd660f3529f5/src/main/java/gov/nist/csd/pm/pap/query/AccessQuery.java#L84) can be enabled in the PDP to provide context to why a user received a DENY decision when adjudicating an operation or routine.

To enable explain in the PDP:
```java
pdp.setExplain(true);
```

Response objects will populate the explain field if an UnauthorizedException is thrown:
```
AdminAdjudicationResponse response = pdp.adjudicateAdminRoutine(new UserContext("u1"), new RoutineRequest("routine1", Map.of("a", "test")));
Explain explain = response.getExplain();
```

- If explain is not enabled, `response.getExplain()` will return null.
