# Scenario 4.2. Update Vaults

## 4.2.S1. Administrator successfully updates a vault.

- `GIVEN` the administrator is logged in
- `AND` a vault with code "TESTVAULT" exists
- `WHEN` the administrator navigates to the master vault page
- `AND` clicks the "Edit" button for vault "TESTVAULT"
- `AND` changes the name to "Updated Vault Name"
- `AND` changes the rak to "New Rak"
- `AND` changes the rak kode to "NEWRAKKODE"
- `AND` changes the rak name to "New Rak Name"
- `AND` clicks the "Save" button
- `THEN` the vault "TESTVAULT" should be updated successfully
- `AND` the vault "TESTVAULT" should have the name "Updated Vault Name"
- `AND` the vault "TESTVAULT" should have the rak "New Rak"
- `AND` the vault "TESTVAULT" should have the rak kode "NEWRAKKODE"
- `AND` the vault "TESTVAULT" should have the rak name "New Rak Name"

::: info
Screen reference only. It does not show this scenario’s result.
:::

![4.2.S1](./OV-vaults-1.jpg){.landscape-img}


---

Source: Dev 3907
