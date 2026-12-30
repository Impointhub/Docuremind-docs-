# Scenario 1.1. Signin Authentication

## 1.1.F2. User tries to log in with an empty username or password.

- `GIVEN` user visit the sign in page `/signin`

![1.1.F2](./F2-1.jpg){.landscape-img}

- `WHEN` user click the "Sign In" button with empty "Username" and "Password" fields

![1.1.F2](./F2-2.jpg){.landscape-img}

- `THEN` user see the validation message "Please fill out this field."

![1.1.F2](./F2-3.jpg){.landscape-img}

- `AND` user stay on the sign in page

---

Source: Dev 3907. Mockup recorded on running application
