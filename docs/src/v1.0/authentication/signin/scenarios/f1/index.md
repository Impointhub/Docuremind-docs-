# Scenario 1.1. Signin Authentication

## 1.1.F1. Sign in fails when the password is wrong.

- `GIVEN` user visit the sign in page.

![1.1.F1](./AUT-F1-1.jpg){.landscape-img}

- `WHEN` user enter "admindemo" in the "Username" field.

![1.1.F1](./AUT-F1-2.jpg){.landscape-img}

- `AND` user enter a wrong password.

![1.1.F1](./AUT-F1-3.jpg){.landscape-img}

- `AND` user click the "Sign In" button.

![1.1.F1](./AUT-F1-4.jpg){.landscape-img}

- `THEN` user stay on the sign in page and see "Authentication credentials is invalid."

![1.1.F1](./AUT-F1-5.jpg){.landscape-img}


---

Recorded on running application
