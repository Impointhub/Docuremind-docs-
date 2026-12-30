# Scenario 4.1. Create Vaults

## 4.1.F3. User fails to create a vault due to duplicate code or rak kode.

- `GIVEN` user visit the `/vaults/create` page

![4.1.F3](./4.1.F3-1.jpg){.landscape-img}

- `WHEN` user enter "V01" in the "Code" field

![4.1.F3](./4.1.F3-2.jpg){.landscape-img}

- `AND` user enter "Brankas Duplikat" in the "Name" field

![4.1.F3](./4.1.F3-3.jpg){.landscape-img}

- `AND` user click the "Add" button

![4.1.F3](./4.1.F3-4.jpg){.landscape-img}

- `AND` user enter "R01" in the rack "Code" field

![4.1.F3](./4.1.F3-5.jpg){.landscape-img}

- `AND` user enter "Rak A" in the rack "Name" field

![4.1.F3](./4.1.F3-6.jpg){.landscape-img}

- `AND` user click the "Add" button in the rack dialog

![4.1.F3](./4.1.F3-7.jpg){.landscape-img}

- `AND` user click the "Save" button

![4.1.F3](./4.1.F3-8.jpg){.landscape-img}

- `THEN` user see "The code is exists." and "The request was well-formed but was unable to be followed due to semantic errors."

![4.1.F3](./4.1.F3-9.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
