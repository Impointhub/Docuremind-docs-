# Scenario 4.1. Create Vaults

## 4.1.F4. User without administrator role fails to create a vault.

- `GIVEN` user with role "user" open `/vaults/create` by URL

![4.1.F4](./4.1.F4-1.jpg){.landscape-img}

- `THEN` user see "Error 403" and "Forbidden Access"

![4.1.F4](./4.1.F4-2.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
