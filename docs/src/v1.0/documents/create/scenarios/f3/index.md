# Scenario 5.1. Create Documents

## 5.1.F3. User fails to create a master document due to duplicate unique fields.

- `GIVEN` user visit the `/documents/create` page

![5.1.F3](./5.1.F3-1.jpg){.landscape-img}

- `WHEN` user enter "DOC-001" in the "Code" field

![5.1.F3](./5.1.F3-2.jpg){.landscape-img}

- `AND` user enter "Duplikat" in the "Name" field

![5.1.F3](./5.1.F3-3.jpg){.landscape-img}

- `AND` user open the "Type" list

![5.1.F3](./5.1.F3-4.jpg){.landscape-img}

- `AND` user select ""

![5.1.F3](./5.1.F3-5.jpg){.landscape-img}

- `AND` user open the "Owner" list

![5.1.F3](./5.1.F3-6.jpg){.landscape-img}

- `AND` user select "PT Contoh Properti"

![5.1.F3](./5.1.F3-7.jpg){.landscape-img}

- `AND` user open the "Vault" list

![5.1.F3](./5.1.F3-8.jpg){.landscape-img}

- `AND` user select "Brankas Utama"

![5.1.F3](./5.1.F3-9.jpg){.landscape-img}

- `AND` user open the "Rack" list

![5.1.F3](./5.1.F3-10.jpg){.landscape-img}

- `AND` user select "Rak A"

![5.1.F3](./5.1.F3-11.jpg){.landscape-img}

- `AND` user click the "Save" button

![5.1.F3](./5.1.F3-12.jpg){.landscape-img}

- `THEN` user see "The code is exists." and "The request was well-formed but was unable to be followed due to semantic errors."

![5.1.F3](./5.1.F3-13.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
