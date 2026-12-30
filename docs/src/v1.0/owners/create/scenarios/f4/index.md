# Scenario 3.1. Create Owners

## 3.1.F4. User without administrator role fails to create an owner.

- `GIVEN` user with role "user" open `/owners/create` by URL

![3.1.F4](./3.1.F4-1.jpg){.landscape-img}

- `THEN` user see "Error 403" and "Forbidden Access"

![3.1.F4](./3.1.F4-2.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
