# Scenario 4.2. Update Vaults

## 4.2.F4. User fails to update a vault due to missing required fields.

- `GIVEN` user visit the `/vaults` page

![4.2.F4](./4.2.F4-1.jpg){.landscape-img}

- `WHEN` user open "V02" from the list

![4.2.F4](./4.2.F4-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![4.2.F4](./4.2.F4-3.jpg){.landscape-img}

- `AND` user clear the "Code" field

![4.2.F4](./4.2.F4-4.jpg){.landscape-img}

- `AND` user clear the "Name" field

![4.2.F4](./4.2.F4-5.jpg){.landscape-img}

- `AND` user click the "Save" button with empty "Code" and "Name"

![4.2.F4](./4.2.F4-6.jpg){.landscape-img}

- `THEN` user see "The code is exists."

![4.2.F4](./4.2.F4-7.jpg){.landscape-img}


::: warning
Defect. An empty required field is reported as "is exists". Expected: a "required" message.
:::

---

Source: Dev 3907. Mockup recorded on running application
