# Scenario 5.5. List Documents

## 5.5.S1. List document with filter by owner, vault, document status, expired date, and due date.

- `GIVEN` user visit the `/documents` page

![5.5.S1](./5.5.S1-1.jpg){.landscape-img}

- `WHEN` user enter "Contoh" in the "Owner" column search

![5.5.S1](./5.5.S1-2.jpg){.landscape-img}

- `AND` user enter "Brankas" in the "Vault" column search

![5.5.S1](./5.5.S1-3.jpg){.landscape-img}

- `THEN` user see only documents that match the "Owner" and "Vault" filters

![5.5.S1](./5.5.S1-4.jpg){.landscape-img}


::: warning
The list offers search by owner and vault. No filter for status, expired date, or due date was used in this recording.
:::

---

Source: Dev 3907. Mockup recorded on running application
