The PM_ADMIN policy class provides a way to control which users can perform certain administrative operations. For example, creating policy classes. There is the PM_ADMIN policy class node and the PM_ADMIN_OBJECT which is an object attribute that can be used to grant or restrict administrative access rights on the policy. Some examples:

- A user must have the `create_policy_class` access right on PM_ADMIN_OBJECT to create a new policy class.
- A user must have the `delete_policy_class` access right on PM_ADMIN_OBJECT to delete a new policy class.
- A user must have the `create_obligation` access right on PM_ADMIN_OBJECT to create an obligation that uses an 'any' pattern.
- A user must have the `create_prohibition` access right on PM_ADMIN_OBJECT to create a prohibition that uses a complement (!) of a container.

When creating the policy, the PM_ADMIN_OBJECT can be assigned to other policy classes/attributes to further customize the policy.