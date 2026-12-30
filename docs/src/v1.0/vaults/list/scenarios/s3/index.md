# Scenario 4.4. List Vaults

## 4.4.S3. Search master vaults by rak.

- `GIVEN` user visit the `/vaults` page

![4.4.S3](./4.4.S3-1.jpg){.landscape-img}

- `WHEN` user enter "R01" in the "Search..." field

![4.4.S3](./4.4.S3-2.jpg){.landscape-img}

- `THEN` user see the search result for rack keyword "R01"

![4.4.S3](./4.4.S3-3.jpg){.landscape-img}


::: warning
Defect. Searching by rack "R01" returns no vault, although vault V01 has that rack.
:::

---

Source: Dev 3907. Mockup recorded on running application
