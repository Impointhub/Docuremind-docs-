# Scenario 3.2. Update Owners

## 3.2.F1. User fails to update a master owner due to missing required fields.

- `GIVEN` user visit the `/owners` page

![3.2.F1](./3.2.F1-1.jpg){.landscape-img}

- `WHEN` user open "PT Sewa Lahan" from the list

![3.2.F1](./3.2.F1-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![3.2.F1](./3.2.F1-3.jpg){.landscape-img}

- `AND` user clear the "Name" field

![3.2.F1](./3.2.F1-4.jpg){.landscape-img}

- `AND` user click the "Save" button

![3.2.F1](./3.2.F1-5.jpg){.landscape-img}

- `THEN` user see "The name is exists."

![3.2.F1](./3.2.F1-6.jpg){.landscape-img}


::: warning
Defect. An empty required field is reported as "is exists". Expected: a "required" message.
:::

---

Source: Dev 3907. Mockup recorded on running application
