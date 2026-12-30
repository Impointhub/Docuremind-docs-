# Scenario 5.2. Read Documents

## 5.2.F3. User fails to borrow a document due to missing required fields.

- `GIVEN` a user is logged in
- `WHEN` the user requests to borrow a document
- `AND` does not specify a required "to user (lend)"
- `THEN` an error message "Lender information is required" should be displayed
- `AND` the borrow request should not be submitted

::: info
Screen reference only. It does not show this scenario’s result.
:::

![5.2.F3](./OV-documents-1.jpg){.landscape-img}


---

Source: Dev 3907
