# Scenario 5.2. Read Documents

## 5.2.F2. User fails to upload a PDF document due to exceeding file size limit.

- `GIVEN` user visit the `/documents/create` page

![5.2.F2](./5.2.F2-1.jpg){.landscape-img}

- `WHEN` user choose a 52 MB PDF file as "Cover"

![5.2.F2](./5.2.F2-2.jpg){.landscape-img}

- `AND` user enter "DOC-010" in the "Code" field

![5.2.F2](./5.2.F2-3.jpg){.landscape-img}

- `AND` user enter "File Besar" in the "Name" field

![5.2.F2](./5.2.F2-4.jpg){.landscape-img}

- `AND` user click the "Save" button

![5.2.F2](./5.2.F2-5.jpg){.landscape-img}

- `THEN` user see "Something went wrong"

![5.2.F2](./5.2.F2-6.jpg){.landscape-img}


::: warning
Defect. A 52 MB file gives a generic error. Expected: a file size limit message.
:::

---

Source: Dev 3907. Mockup recorded on running application
