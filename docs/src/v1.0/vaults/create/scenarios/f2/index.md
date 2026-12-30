# Scenario 4.1. Create Vaults

## 4.1.F2. User fails to create a vault due to missing required fields.

- `GIVEN` user visit the `/vaults/create` page

![4.1.F2](./4.1.F2-1.jpg){.landscape-img}

- `WHEN` user click the "Save" button without filling the required fields

![4.1.F2](./4.1.F2-2.jpg){.landscape-img}

- `THEN` user see "The code is exists." and "Rack is required" and "The request was well-formed but was unable to be followed due to semantic errors."

![4.1.F2](./4.1.F2-3.jpg){.landscape-img}


::: warning
Defect. An empty required field is reported as "is exists". Expected: a "required" message.
:::

---

Source: Dev 3907. Mockup recorded on running application
