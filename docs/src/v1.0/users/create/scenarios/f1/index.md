# Scenario 2.1. Create Users

## 2.1.F1. Administrator fails to invite a user due to duplicate username or email.

- `GIVEN` user visit the `/users/create` page

![2.1.F1](./2.1.F1-1.jpg){.landscape-img}

- `WHEN` user enter "staffdemo" in the "Username" field

![2.1.F1](./2.1.F1-2.jpg){.landscape-img}

- `AND` user enter "staff@example.com" in the "Email" field

![2.1.F1](./2.1.F1-3.jpg){.landscape-img}

- `AND` user enter "Demo@12345" in the "Password" field

![2.1.F1](./2.1.F1-4.jpg){.landscape-img}

- `AND` user enter "Nama Unik" in the "Name" field

![2.1.F1](./2.1.F1-5.jpg){.landscape-img}

- `AND` user click the "Save" button

![2.1.F1](./2.1.F1-6.jpg){.landscape-img}

- `THEN` user is redirected to the user list, and a second account with the same username and email is created

![2.1.F1](./2.1.F1-7.jpg){.landscape-img}


::: warning
Critical defect. An account with an existing username and email is accepted. Expected: the invitation is rejected.
:::

---

Source: Dev 3907. Mockup recorded on running application
