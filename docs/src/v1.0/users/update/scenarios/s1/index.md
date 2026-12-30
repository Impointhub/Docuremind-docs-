# Scenario 2.2. Update Users

## 2.2.S1. Successful update of master user.

- `GIVEN` user is logged in as an administrator
- `AND` user is on the master user management page
- `WHEN` user edit the user "testuser"
- `AND` user change the Full Name to "Test User Updated"
- `AND` user change the Role to "Editor"
- `AND` user click the "Save" button
- `THEN` user should see a success message "User updated successfully"
- `AND` the user "testuser" should have the Full Name "Test User Updated"
- `AND` the user "testuser" should have the Role "Editor"

::: info
Screen reference only. It does not show this scenario’s result.
:::

![2.2.S1](./OV-users-1.jpg){.landscape-img}


---

Source: Dev 3907
