# Scenario 2.4. Delete Users

## 2.4.F2. Cannot delete the currently logged-in administrator user.

- `GIVEN` user is logged in as an administrator "adminuser"
- `AND` user is on the master user management page
- `WHEN` user try to delete the user "adminuser" (myself)
- `THEN` user should see an error message "You cannot delete the currently logged-in administrator user"
- `AND` the user "adminuser" should still be in the list

::: info
Screen reference only. It does not show this scenario’s result.
:::

![2.4.F2](./OV-users-1.jpg){.landscape-img}


---

Source: Dev 3907
