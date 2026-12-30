# Scenario 2.1. Create Users

## 2.1.F4. Administrator fails to invite a user due to weak password.

- `GIVEN` user visit the `/users/create` page

![2.1.F4](./2.1.F4-1.jpg){.landscape-img}

- `WHEN` user enter "rinademo" in the "Username" field

![2.1.F4](./2.1.F4-2.jpg){.landscape-img}

- `AND` user enter "rina@example.com" in the "Email" field

![2.1.F4](./2.1.F4-3.jpg){.landscape-img}

- `AND` user enter "123" in the "Password" field

![2.1.F4](./2.1.F4-4.jpg){.landscape-img}

- `AND` user enter "Rina Demo" in the "Name" field

![2.1.F4](./2.1.F4-5.jpg){.landscape-img}

- `AND` user click the "Save" button

![2.1.F4](./2.1.F4-6.jpg){.landscape-img}

- `THEN` user is redirected to the user list, and the account is created

![2.1.F4](./2.1.F4-7.jpg){.landscape-img}


::: warning
Defect. A 3-character password is accepted. Expected: the account is rejected.
:::

---

Source: Dev 3907. Mockup recorded on running application
