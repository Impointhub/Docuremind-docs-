# Scenario 4.4. List Vaults

## 4.4.F1. User without administrator role fails to view the list of master vaults.

- `GIVEN` user with role "user" open `/vaults` by URL

![4.4.F1](./4.4.F1-1.jpg){.landscape-img}

- `THEN` user see "Error 403" and "Forbidden Access"

![4.4.F1](./4.4.F1-2.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
