The PM_ADMIN policy class provides a way to control which users can perform certain administrative operations. For example, creating policy classes. There needs to be a privilege check that the requesting user is authorized to create a new policy class. Below is an explanation of the different access control scenarios the PM_ADMIN policy class is utilized.

There are 7 nodes that make up the PM_ADMIN policy, each with it's own purpose. The hierarchy of these nodes is:

![pm_admin_graph](https://github.com/user-attachments/assets/2a555da2-8018-4971-abf5-f7064cf35d9e)

Each object attribute in the policy serves as a "meta" attribute for operations in certain NGAC policy domains. There are only object attributes as it is up to the user to set up these privileges. There is no inherent "super" user, however, with this policy class it is possible to configure one. Below are the attributes and their responsibilities in the Policy Machine. 

- `PM_ADMIN_PC(-1, "PM_ADMIN")`: The PC node.
- `PM_ADMIN_BASE_OA(-2, "PM_ADMIN:base")`: A base OA, all other meta attributes are assigned to for convenient policy configuration.
- `PM_ADMIN_POLICY_CLASSES(-3, "PM_ADMIN:policy_classes")`: An OA used to determine a users privileges on PC nodes. PCs cannot be the target of an access decision, so this node acts as a representative for all policy classes. 
- `PM_ADMIN_OBLIGATIONS(-4, "PM_ADMIN:obligations")`: An OA used to determine privileges for creating obligations that use the "any" pattern.
- `PM_ADMIN_PROHIBITIONS(-5, "PM_ADMIN:prohibitions")`: An OA used to determine privileges for creating prohibitions on 1) processes and 2) complement of containers which affect all nodes potentially not contained in the specified container.
- `PM_ADMIN_OPERATIONS(-6, "PM_ADMIN:operations")`: An OA used to determine if a user can set resource operations or create administrative operations.
- `PM_ADMIN_ROUTINES(-7, "PM_ADMIN:routines")`: An OA used to determine if a user can create administrative routines.
