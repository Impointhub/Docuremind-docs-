# Scenario 1.2. Reset Password Authentication

## 1.2.S1. User successfully reset password.

- `GIVEN` user on the sign in page, with the registered email "staff@example.com"
- `WHEN` user click "Forgot Password"

![1.2.S1](./RP-1.jpg){.landscape-img}

- `AND` user enter "staff@example.com" in the "Email" field

![1.2.S1](./RP-2.jpg){.landscape-img}

- `AND` user click the "Request Reset Password" button

![1.2.S1](./RP-3.jpg){.landscape-img}

- `THEN` user see "Success request password, please check your email"

![1.2.S1](./RP-4.jpg){.landscape-img}

- `WHEN` user open the reset password link from the email

![1.2.S1](./RP-5.jpg){.landscape-img}

- `AND` user enter "Demo@67890" in the "New Password" field

![1.2.S1](./RP-6.jpg){.landscape-img}

- `AND` user enter "Demo@67890" in the "Confirm Password" field

![1.2.S1](./RP-7.jpg){.landscape-img}

- `AND` user click the "Reset Password" button

![1.2.S1](./RP-8.jpg){.landscape-img}

- `THEN` user redirected to the sign in page and see "Reset password success"

![1.2.S1](./RP-9.jpg){.landscape-img}


---

Recorded on running application
