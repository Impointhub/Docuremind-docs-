# Scenario 5.3. Update Documents

## 5.3.F5. User fails to update a document due to duplicate unique fields.

- `GIVEN` user visit the `/documents` page

![5.3.F5](./5.3.F5-1.jpg){.landscape-img}

- `WHEN` user open "DOC-004" from the list

![5.3.F5](./5.3.F5-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![5.3.F5](./5.3.F5-3.jpg){.landscape-img}

- `AND` user enter "DOC-001" in the "Code" field

![5.3.F5](./5.3.F5-4.jpg){.landscape-img}

- `AND` user click the "Save" button

![5.3.F5](./5.3.F5-5.jpg){.landscape-img}

- `THEN` user see "The code is exists."

![5.3.F5](./5.3.F5-6.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
