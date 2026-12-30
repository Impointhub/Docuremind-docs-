# Scenario 3.2. Update Owners

## 3.2.F3. User fails to update a master owner because it is used in a master document.

- `GIVEN` user visit the `/owners` page

![3.2.F3](./3.2.F3-1.jpg){.landscape-img}

- `WHEN` user open "PT Contoh" from the list

![3.2.F3](./3.2.F3-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![3.2.F3](./3.2.F3-3.jpg){.landscape-img}

- `AND` user enter "PT Contoh Properti Baru" in the "Name" field

![3.2.F3](./3.2.F3-4.jpg){.landscape-img}

- `AND` user click the "Save" button for an owner used by a document

![3.2.F3](./3.2.F3-5.jpg){.landscape-img}

- `THEN` user is redirected to the owner list, and the owner name is changed

![3.2.F3](./3.2.F3-6.jpg){.landscape-img}


::: warning
Defect. An owner used by a document can be renamed. Expected: the update is rejected.
:::

---

Source: Dev 3907. Mockup recorded on running application
