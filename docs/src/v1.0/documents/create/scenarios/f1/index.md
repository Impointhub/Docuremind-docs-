# Scenario 5.1. Create Documents

## 5.1.F1. Create document fails when required fields are empty.

- `GIVEN` user visit the `/documents/create` page

![5.1.F1](./5.1.F1-1.jpg){.landscape-img}

- `WHEN` user click the "Save" button without filling the form

![5.1.F1](./5.1.F1-2.jpg){.landscape-img}

- `THEN` user see "Something went wrong"

![5.1.F1](./5.1.F1-3.jpg){.landscape-img}


::: warning
Defect. A generic error is shown instead of field messages.
:::

---

Recorded. Mockup recorded on running application
