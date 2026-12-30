# Scenario 5.3. Update Documents

## 5.3.F4. User fails to update password due to password mismatch.

- `GIVEN` user visit the account profile page

![5.3.F4](./5.3.F4-1.jpg){.landscape-img}

- `WHEN` user enter "Demo@11111" in the "Password" field

![5.3.F4](./5.3.F4-2.jpg){.landscape-img}

- `AND` user enter "Demo@22222" in the "Password Confirmation" field

![5.3.F4](./5.3.F4-3.jpg){.landscape-img}

- `AND` user click the password button

![5.3.F4](./5.3.F4-4.jpg){.landscape-img}

- `THEN` user see "Password do not match" and "Password confirmation not match"

![5.3.F4](./5.3.F4-5.jpg){.landscape-img}


::: warning
This is an account profile scenario (/users/profile), not a document scenario.
:::

---

Source: Dev 3907. Mockup recorded on running application
