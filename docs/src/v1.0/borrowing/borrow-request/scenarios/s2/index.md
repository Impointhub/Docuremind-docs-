# Scenario 7.1. Borrow Request Borrowing

## 7.1.S2. System successfully sends a reminder email before the due date.

- `GIVEN` an approved borrow of "DOC-003" has a return due date 7 days from today

![7.1.S2](./7.1.S2-1.jpg){.landscape-img}

- `THEN` the borrower receive the email "Your Document Return is Almost Due"

![7.1.S2](./7.1.S2-2.jpg){.landscape-img}


::: warning
The reminder was triggered by calling /v1/documents/reminder with a test due date. No scheduler was found.
:::

---

Source: Dev 3907. Mockup recorded on running application
