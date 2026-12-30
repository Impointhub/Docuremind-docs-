# Scenario 3.1. Create Owners

## 3.1.F3. User fails to create an owner due to duplicate owner name.

- `GIVEN` user visit the `/owners/create` page

![3.1.F3](./3.1.F3-1.jpg){.landscape-img}

- `WHEN` user enter "PT Contoh Properti" in the "Name" field

![3.1.F3](./3.1.F3-2.jpg){.landscape-img}

- `AND` user click the "Save" button

![3.1.F3](./3.1.F3-3.jpg){.landscape-img}

- `THEN` user see "The name is exists." and "The request was well-formed but was unable to be followed due to semantic errors."

![3.1.F3](./3.1.F3-4.jpg){.landscape-img}


---

Source: Dev 3907. Mockup recorded on running application
