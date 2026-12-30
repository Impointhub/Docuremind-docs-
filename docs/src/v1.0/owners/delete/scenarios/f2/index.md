# Scenario 3.3. Delete Owners

## 3.3.F2. User fails to delete a master owner because it is used in a master document.

- `GIVEN` user visit the `/owners` page

![3.3.F2](./3.3.F2-1.jpg){.landscape-img}

- `WHEN` user open the row menu of "PT Contoh"

![3.3.F2](./3.3.F2-2.jpg){.landscape-img}

- `AND` user click the "Delete" button

![3.3.F2](./3.3.F2-3.jpg){.landscape-img}

- `AND` user click the "(Confirm|Delete)" button

![3.3.F2](./3.3.F2-4.jpg){.landscape-img}

- `THEN` user see "Cannot delete this data because it is referenced in another document"

![3.3.F2](./3.3.F2-5.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
