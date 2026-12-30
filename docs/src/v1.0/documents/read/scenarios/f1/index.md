# Scenario 5.2. Read Documents

## 5.2.F1. User fails to upload a document cover due to lack of camera permission.

- `GIVEN` user visit the `/documents/create` page

![5.2.F1](./5.2.F1-1.jpg){.landscape-img}

- `THEN` user see that "Cover" only accepts a chosen file, with no camera option

![5.2.F1](./5.2.F1-2.jpg){.landscape-img}


::: warning
The application has no camera feature. The cover is chosen as a file, so a camera permission error cannot occur.
:::

---

Source: Dev 3907. Mockup recorded on running application
