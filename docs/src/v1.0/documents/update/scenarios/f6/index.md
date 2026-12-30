# Scenario 5.3. Update Documents

## 5.3.F6. User fails to update a document because an attachment exceeds the 50MB limit.

- `GIVEN` user visit the `/documents` page

![5.3.F6](./5.3.F6-1.jpg){.landscape-img}

- `WHEN` user open "DOC-004" from the list

![5.3.F6](./5.3.F6-2.jpg){.landscape-img}

- `AND` user click the "Edit" button

![5.3.F6](./5.3.F6-3.jpg){.landscape-img}

- `AND` user attach a 52 MB PDF file

![5.3.F6](./5.3.F6-4.jpg){.landscape-img}

- `AND` user click the "Save" button

![5.3.F6](./5.3.F6-5.jpg){.landscape-img}

- `THEN` user stay on the edit page, and no message is shown

![5.3.F6](./5.3.F6-6.jpg){.landscape-img}


::: warning
Defect. A 52 MB attachment fails without any message.
:::

---

Source: Dev 3907. Mockup recorded on running application
