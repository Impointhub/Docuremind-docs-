# Scenario 2.1. Create Users

## 2.1.F2. Administrator fails to invite a user due to missing required fields.

- `GIVEN` user visit the `/users/create` page

![2.1.F2](./2.1.F2-1.jpg){.landscape-img}

- `WHEN` user click the "Save" button with empty fields

![2.1.F2](./2.1.F2-2.jpg){.landscape-img}

- `THEN` user see "The username field is required." and "The email field is required." and "The password field is required."

![2.1.F2](./2.1.F2-3.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
