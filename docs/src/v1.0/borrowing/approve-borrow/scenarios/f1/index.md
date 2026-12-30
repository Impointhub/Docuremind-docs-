# Scenario 7.2. Approve Borrow Borrowing

## 7.2.F1. Administrator fails to approve a borrow request because the document is not available.

- `GIVEN` user visit the `/documents` page

![7.2.F1](./7.2.F1-1.jpg){.landscape-img}

- `THEN` user see "DOC-003" with status "borrowed" and no pending approval request

![7.2.F1](./7.2.F1-2.jpg){.landscape-img}


::: warning
Defect. A "borrowed" document still shows the "Borrow" action.
:::

---

Source: Dev 3907. Mockup recorded on running application
