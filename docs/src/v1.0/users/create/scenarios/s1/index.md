# Scenario 2.1. Create Users

## 2.1.S1. Administrator creates a new user.


- `GIVEN` user visit the `/users` page

![2.1.S1](./2.1.S1-1.jpg){.landscape-img}

- `WHEN` user click the "Create" button

![2.1.S1](./2.1.S1-2.jpg){.landscape-img}

- `AND` user enter "nadiademo" in the "Username" field

![2.1.S1](./2.1.S1-3.jpg){.landscape-img}

- `AND` user enter "nadia@example.com" in the "Email" field

![2.1.S1](./2.1.S1-4.jpg){.landscape-img}

- `AND` user enter "Demo@12345" in the "Password" field

![2.1.S1](./2.1.S1-5.jpg){.landscape-img}

- `AND` user enter "Nadia Demo" in the "Name" field

![2.1.S1](./2.1.S1-6.jpg){.landscape-img}

- `AND` user see that "Role" is prefilled with "User"

![2.1.S1](./2.1.S1-7.jpg){.landscape-img}

- `AND` user click the "Save" button

![2.1.S1](./2.1.S1-8.jpg){.landscape-img}

- `AND` user is on `/users`, and no message is shown

![2.1.S1](./2.1.S1-9.jpg){.landscape-img}

- `AND` user enter "nadiademo" in the "Search..." field

![2.1.S1](./2.1.S1-10.jpg){.landscape-img}

- `THEN` user see "nadiademo" in the user list

![2.1.S1](./2.1.S1-11.jpg){.landscape-img}

---

Source: Dev 3907. Mockup recorded on running application
