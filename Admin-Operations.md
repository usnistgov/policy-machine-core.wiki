## Default Admin Operations
### Graph Operations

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


## Custom Admin Operations