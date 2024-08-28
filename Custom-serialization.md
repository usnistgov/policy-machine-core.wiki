To implement a custom policy serialization format, implement the [`PolicySerializer`](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/pap/serialization/PolicySerializer.java) and [`PolicyDeserializer`](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/pap/serialization/PolicyDeserializer.java) interfaces and provide the implementations to the below methods of a [`PolicyPoint`](https://github.com/usnistgov/policy-machine-core/blob/master/src/main/java/gov/nist/csd/pm/pap/PolicyPoint.java).

```java
String serialize(PolicySerializer serializer) throws PMException;

void deserialize(UserContext author, String input, PolicyDeserializer policyDeserializer) throws PMException;
```