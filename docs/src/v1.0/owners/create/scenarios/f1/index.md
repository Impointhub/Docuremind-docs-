# Scenario 3.1. Create Owners

## 3.1.F1. Create owner fails when the name is empty.

- `GIVEN` user visit the `/owners/create` page

![3.1.F1](./3.1.F1-1.jpg){.landscape-img}

- `WHEN` user clear the "Name" field

![3.1.F1](./3.1.F1-2.jpg){.landscape-img}

- `AND` user click the "Save" button with an empty "Name" field

![3.1.F1](./3.1.F1-3.jpg){.landscape-img}

- `THEN` user see "The name is exists." and "The request was well-formed but was unable to be followed due to semantic errors."

![3.1.F1](./3.1.F1-4.jpg){.landscape-img}


::: warning
Defect. An empty required field is reported as "is exists". Expected: a "required" message.
:::

---

Recorded. Mockup recorded on running application
