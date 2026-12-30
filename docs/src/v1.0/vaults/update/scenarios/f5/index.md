# Scenario 4.2. Update Vaults

## 4.2.F5. User fails to update a vault due to duplicate code or rak kode.

- `GIVEN` user visit the `/vaults` page

![4.2.F5](./4.2.F5-1.jpg){.landscape-img}

- `WHEN` user open "V03" from the list

![4.2.F5](./4.2.F5-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![4.2.F5](./4.2.F5-3.jpg){.landscape-img}

- `AND` user enter "V01" in the "Code" field

![4.2.F5](./4.2.F5-4.jpg){.landscape-img}

- `AND` user click the "Add" button

![4.2.F5](./4.2.F5-5.jpg){.landscape-img}

- `AND` user enter "R01" in the rack "Code" field

![4.2.F5](./4.2.F5-6.jpg){.landscape-img}

- `AND` user enter "Rak A" in the rack "Name" field

![4.2.F5](./4.2.F5-7.jpg){.landscape-img}

- `AND` user click the "Add" button in the rack dialog

![4.2.F5](./4.2.F5-8.jpg){.landscape-img}

- `THEN` user see "Code must be unique" and "Name must be unique" in the rack dialog

![4.2.F5](./4.2.F5-10.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
