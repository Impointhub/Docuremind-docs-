# Scenario 4.2. Update Vaults

## 4.2.S1. Administrator successfully updates a vault.


- `GIVEN` user visit the `/vaults` page

![4.2.S1](./4.2.S1-1.jpg){.landscape-img}

- `WHEN` user open "V02" from the list

![4.2.S1](./4.2.S1-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![4.2.S1](./4.2.S1-3.jpg){.landscape-img}

- `AND` user enter "Brankas Arsip Baru" in the "Name" field

![4.2.S1](./4.2.S1-4.jpg){.landscape-img}

- `AND` user click the "Edit" button on "R01"

![4.2.S1](./4.2.S1-5.jpg){.landscape-img}

- `AND` user change the rack "Name" to "Rak Arsip"

![4.2.S1](./4.2.S1-6.jpg){.landscape-img}

- `AND` user click the "Update" button in the rack dialog

![4.2.S1](./4.2.S1-7.jpg){.landscape-img}

- `AND` user click the "Update" button to save the vault

![4.2.S1](./4.2.S1-8.jpg){.landscape-img}

- `AND` user is on `/vaults`, and no message is shown

![4.2.S1](./4.2.S1-9.jpg){.landscape-img}

- `AND` user open the vault list again

![4.2.S1](./4.2.S1-10.jpg){.landscape-img}

- `AND` user open "V02" from the list

![4.2.S1](./4.2.S1-11.jpg){.landscape-img}

- `THEN` user see the vault name "Brankas Arsip Baru" and rack "R01" named "Rak Arsip"

![4.2.S1](./4.2.S1-12.jpg){.landscape-img}

---

Source: Dev 3907. Mockup recorded on running application
