# Scenario 5.3. Update Documents

## 5.3.F3. User fails to update password due to missing required fields.

- `GIVEN` user visit the account profile page

![5.3.F3](./5.3.F3-1.jpg){.landscape-img}

- `WHEN` user click the password button with empty password fields

![5.3.F3](./5.3.F3-2.jpg){.landscape-img}

- `THEN` user see "The password field is required." and "The request was well-formed but was unable to be followed due to semantic errors."

![5.3.F3](./5.3.F3-3.jpg){.landscape-img}


::: warning
This is an account profile scenario (/users/profile), not a document scenario.
:::

---

Source: Dev 3907. Mockup recorded on running application
