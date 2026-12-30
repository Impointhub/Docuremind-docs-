# Scenario 5.3. Update Documents

## 5.3.F1. User fails to update account due to duplicate username.

- `GIVEN` user visit the account profile page

![5.3.F1](./5.3.F1-1.jpg){.landscape-img}

- `WHEN` user enter "admindemo" in the "Username" field

![5.3.F1](./5.3.F1-2.jpg){.landscape-img}

- `AND` user click the button to save the account

![5.3.F1](./5.3.F1-3.jpg){.landscape-img}

- `THEN` user see "The username is exists."

![5.3.F1](./5.3.F1-4.jpg){.landscape-img}


::: warning
This is an account profile scenario (/users/profile), not a document scenario.
:::

---

Source: Dev 3907. Mockup recorded on running application
