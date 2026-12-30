# Scenario 4.3. Delete Vaults

## 4.3.F1. User fails to delete a vault due to insufficient privileges.

- `GIVEN` user with role "user" open `/vaults` by URL to delete a vault

![4.3.F1](./4.3.F1-1.jpg){.landscape-img}

- `THEN` user see "Error 403" and "Forbidden Access"

![4.3.F1](./4.3.F1-2.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
