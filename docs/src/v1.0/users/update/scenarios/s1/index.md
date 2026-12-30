# Scenario 2.2. Update Users

## 2.2.S1. Successful update of master user.


- `GIVEN` user visit the `/users` page

![2.2.S1](./2.2.S1-1.jpg){.landscape-img}

- `WHEN` user open "Sari" from the list

![2.2.S1](./2.2.S1-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![2.2.S1](./2.2.S1-3.jpg){.landscape-img}

- `AND` user enter "Sari Demo Updated" in the "Name" field

![2.2.S1](./2.2.S1-4.jpg){.landscape-img}

- `AND` user click the "x" icon to clear the "Role" field

![2.2.S1](./2.2.S1-5.jpg){.landscape-img}

- `AND` user open the "Role" list

![2.2.S1](./2.2.S1-6.jpg){.landscape-img}

- `AND` user select "Admin"

![2.2.S1](./2.2.S1-7.jpg){.landscape-img}

- `AND` user click the "Update" button

![2.2.S1](./2.2.S1-8.jpg){.landscape-img}

- `AND` user is on `/users`, and no message is shown

![2.2.S1](./2.2.S1-9.jpg){.landscape-img}

- `AND` user open the user list again

![2.2.S1](./2.2.S1-10.jpg){.landscape-img}

- `THEN` user see "Sari Demo Updated" with role "admin"

![2.2.S1](./2.2.S1-11.jpg){.landscape-img}

---

Source: Dev 3907. Mockup recorded on running application
