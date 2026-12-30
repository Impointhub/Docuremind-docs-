# Scenario 5.1. Create Documents

## 5.1.F2. User fails to create a master document due to missing required fields.

- `GIVEN` user visit the `/documents/create` page

![5.1.F2](./5.1.F2-1.jpg){.landscape-img}

- `WHEN` user enter "DOC-009" in the "Code" field

![5.1.F2](./5.1.F2-2.jpg){.landscape-img}

- `AND` user click the "Save" button with the other required fields empty

![5.1.F2](./5.1.F2-3.jpg){.landscape-img}

- `THEN` user see "The name field is required." and "The type field is required." and "The owner field is required."

![5.1.F2](./5.1.F2-4.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
