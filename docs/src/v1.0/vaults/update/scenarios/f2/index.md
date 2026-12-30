# Scenario 4.2. Update Vaults

## 4.2.F2. User fails to update a vault due to duplicate rak kode.

- `GIVEN` user visit the `/vaults` page

![4.2.F2](./4.2.F2-1.jpg){.landscape-img}

- `WHEN` user open "V02" from the list

![4.2.F2](./4.2.F2-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![4.2.F2](./4.2.F2-3.jpg){.landscape-img}

- `AND` user click the "Add" button

![4.2.F2](./4.2.F2-4.jpg){.landscape-img}

- `AND` user enter "R01" in the rack "Code" field

![4.2.F2](./4.2.F2-5.jpg){.landscape-img}

- `AND` user enter "Rak Ganda" in the rack "Name" field

![4.2.F2](./4.2.F2-6.jpg){.landscape-img}

- `AND` user click the "Add" button in the rack dialog

![4.2.F2](./4.2.F2-7.jpg){.landscape-img}

- `THEN` user see "Code must be unique" in the rack dialog

![4.2.F2](./4.2.F2-9.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
