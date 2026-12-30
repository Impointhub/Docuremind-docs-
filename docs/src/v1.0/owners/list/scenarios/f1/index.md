# Scenario 3.4. List Owners

## 3.4.F1. User without permission fails to access the master owner list.

- `GIVEN` user with role "user" open `/owners` by URL

![3.4.F1](./3.4.F1-1.jpg){.landscape-img}

- `THEN` user see "Error 403" and "Forbidden Access"

![3.4.F1](./3.4.F1-2.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
