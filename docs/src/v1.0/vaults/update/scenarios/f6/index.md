# Scenario 4.2. Update Vaults

## 4.2.F6. User fails to update a vault due to duplicate vault code.

- `GIVEN` user visit the `/vaults` page

![4.2.F6](./4.2.F6-1.jpg){.landscape-img}

- `WHEN` user open "V02" from the list

![4.2.F6](./4.2.F6-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![4.2.F6](./4.2.F6-3.jpg){.landscape-img}

- `AND` user enter "V01" in the "Code" field

![4.2.F6](./4.2.F6-4.jpg){.landscape-img}

- `AND` user click the "Save" button

![4.2.F6](./4.2.F6-5.jpg){.landscape-img}

- `THEN` user see "The code is exists."

![4.2.F6](./4.2.F6-6.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
