- Operations modify the policy state. For example, creating nodes or assignments. 
- Each operation has a set of operands and a subset of those operands are `node operands`. Node operands
denote which operands of an operation are intended to be nodes in the graph. The operands are the only ones accessible to obligation event patterns.
- Each operation implements a `canExecute` method which throws an `UnauthorizedException` if 
the given user does not have privileges to execute the operation. 

## Default Admin Operations

#### Graph Operations

| Name                    | Operands                    | Node Operands           | Class                   |
| ----------------------- | --------------------------- | ----------------------- | ----------------------- |
| assign                  | ascendant<br>descendants    | ascendant<br>decendants | AssignOp                |
| associate               | ua<br>target<br>arset       | ua<br>target            | AssociateOp             |
| create_object_attribute | name<br>descendants         | descendants             | CreateObjectAttributeOp |
| create_object           | name<br>descendants         | descendants             | CreateObjectOp          |
| create_policy_class     | name<br>descendants         | descendants             | CreatePolicyClassOp     |
| create_user_attribute   | name<br>descendants         | descendants             | CreateUserAttributeOp   |
| create_user             | name<br>descendants         | descendants             | CreateUserOp            |
| deassign                | ascendant<br>descendants    | descendants             | DeassignOp              |
| delete_object_attribute | name<br>type<br>decsendants | name<br>descendants     | DeleteObjectAttributeOp |
| delete_object           | name<br>type<br>decsendants | name<br>descendants     | DeleteObjectOp          |
| delete_policy_class     | name<br>type<br>decsendants | name<br>descendants     | DeletePolicyClassOp     |
| delete_user_attribute   | name<br>type<br>decsendants | name<br>descendants     | DeleteUserAttributeOp   |
| delete_user             | name<br>type<br>decsendants | name<br>descendants     | DeleteUserOp            |
| dissociate              | ua<br>target                | ua<br>target            | DissociateOp            |
| set_node_properties     | name<br>properties          | name                    | SetNodePrtopertiesOp    |
#### Prohibition Operations

| Name               | Operands                                               | Node Operands | Class               |
| ------------------ | ------------------------------------------------------ | ------------- | ------------------- |
| create_prohibition | name<br>subject<br>arset<br>intersection<br>containers |               | CreateProhibitionOp |
| delete_prohibition | name<br>subject<br>arset<br>intersection<br>containers |               | DeleteProhibitionOp |

#### Obligation Operations

| Name              | Operands                | Node Operands | Class              |
| ----------------- | ----------------------- | ------------- | ------------------ |
| create_obligation | author<br>name<br>rules |               | CreateObligationOp |
| delete_obligation | author<br>name<br>rules |               | DeleteObligationOp |
|                   |                         |               |                    |

#### Custom Admin Operation Operations

| Name                    | Operands   | Node Operands | Class                   |
| ----------------------- | ---------- | ------------- | ----------------------- |
| create_admin_operation  | operation  |               | CreateAdminOperationOp  |
| delete_admin_operation  | name       |               | DeleteAdminOperationOp  |
| set_resource_operations | operations |               | SetResourceOperationsOp |

#### Custom Admin Routine Operations

| Name                 | Operands | Node Operands | Class           |
| -------------------- | -------- | ------------- | --------------- |
| create_admin_routine | routine  |               | CreateRoutineOp |
| delete_admin_routine | name     |               | DeleteRoutineOp |

## Custom Admin Operations
Custom admin operations can be added to the policy using the `OperationsModification` interface or with PML.

```java
// create an oepration called "test" with a single operand that is also a node operand 
Operation<?> testOp = new Operation<>("test", List.of("a"), Lsit.of("a")) {  
    @Override  
    public void canExecute(PAP pap, UserContext userCtx, Map<String, Object> operands) throws PMException {  
	    // need the "assign" access right on the operand "a"
		PrivilegeChecker.check(pap, userCtx, (String) operands.get("a"), ASSIGN);
    }  
  
    @Override  
    public Object execute(PAP pap, Map<String, Object> operands) throws PMException {  
        // create two objects in the operand "a"
        String a = (String)operands.get("a");
        pap.modify().graph().createObject("o1", List.of(a));
        pap.modify().graph().createObject("o2", List.of(a));
    }  
};
pap.modify().operations().createAdminOperation(testOp);

String pml = """
operation test(nodeop string a) {
	check "assign" on a
} {
	create o "o1" in [a]
	create o "o2" in [a]
}
""";
pap.executePML(new UserContext("u1"), pml);

```

In the above examples, the operand `a` is a node operands and will be available for pattern matching in obligations.