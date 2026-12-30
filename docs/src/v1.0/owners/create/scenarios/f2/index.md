# Scenario 3.1. Create Owners

## 3.1.F2. User fails to create an owner due to missing required fields.

- `GIVEN` user visit the `/owners/create` page

![3.1.F2](./3.1.F2-1.jpg){.landscape-img}

- `WHEN` user click the "Save" button without filling the required field

![3.1.F2](./3.1.F2-2.jpg){.landscape-img}

- `THEN` user see "The name is exists." and "The request was well-formed but was unable to be followed due to semantic errors."

![3.1.F2](./3.1.F2-3.jpg){.landscape-img}


::: warning
Defect. An empty required field is reported as "is exists". Expected: a "required" message.
:::

---

Source: Dev 3907. Mockup recorded on running application
