# Scenario 4.5. Read Vaults

## 4.5.F1. User without administrator role fails to view master vault details.

- `GIVEN` user with role "user" open `/vaults` by URL to view details

![4.5.F1](./4.5.F1-1.jpg){.landscape-img}

- `THEN` user see "Error 403" and "Forbidden Access"

![4.5.F1](./4.5.F1-2.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
