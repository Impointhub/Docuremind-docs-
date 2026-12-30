# Scenario 5.2. Read Documents

## 5.2.S1. User successfully borrows a document.

- `GIVEN` user visit the `/documents` page

![5.2.S1](./5.2.S1-1.jpg){.landscape-img}

- `WHEN` user click the "Borrow" action on "DOC-003"

![5.2.S1](./5.2.S1-2.jpg){.landscape-img}

- `AND` user enter "2026-12-30" in the "Required Date" field

![5.2.S1](./5.2.S1-3.jpg){.landscape-img}

- `AND` user enter "2027-01-03" in the "Return Due Date" field

![5.2.S1](./5.2.S1-4.jpg){.landscape-img}

- `AND` user enter "Audit" in the "Reason for Borrowing" field

![5.2.S1](./5.2.S1-5.jpg){.landscape-img}

- `AND` user click the "(Save|Borrow|Submit)" button

![5.2.S1](./5.2.S1-6.jpg){.landscape-img}

- `THEN` user is redirected to the document list, and the document stays "available" until an admin approves

![5.2.S1](./5.2.S1-7.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
