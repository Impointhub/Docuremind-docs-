# Scenario 2.1. Create Users

## 2.1.F3. Administrator fails to invite a user due to invalid role selection.

- `GIVEN` user visit the `/users/create` page

![2.1.F3](./2.1.F3-1.jpg){.landscape-img}

- `WHEN` user enter "rinademo" in the "Username" field

![2.1.F3](./2.1.F3-2.jpg){.landscape-img}

- `AND` user enter "rina@example.com" in the "Email" field

![2.1.F3](./2.1.F3-3.jpg){.landscape-img}

- `AND` user enter "Demo@12345" in the "Password" field

![2.1.F3](./2.1.F3-4.jpg){.landscape-img}

- `AND` user enter "Rina Demo" in the "Name" field

![2.1.F3](./2.1.F3-5.jpg){.landscape-img}

- `AND` user see that "Role" only offers predefined options

![2.1.F3](./2.1.F3-6.jpg){.landscape-img}

- `THEN` user cannot enter an invalid role

![2.1.F3](./2.1.F3-7.jpg){.landscape-img}


::: warning
The "Role" field only offers predefined options, so an invalid role cannot be submitted from the UI.
:::

---

Source: Dev 3907. Mockup recorded on running application
