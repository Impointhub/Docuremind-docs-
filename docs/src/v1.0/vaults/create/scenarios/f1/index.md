# Scenario 4.1. Create Vaults

## 4.1.F1. Create vault fails when no rack is added.

- `GIVEN` user visit the create vault page.

![4.1.F1](./VLT-F1-1.jpg){.landscape-img}

- `WHEN` user enter "V00" in the "Code" field.

![4.1.F1](./VLT-F1-2.jpg){.landscape-img}

- `AND` user enter "Brankas Tanpa Rak" in the "Name" field.

![4.1.F1](./VLT-F1-3.jpg){.landscape-img}

- `AND` user click the "Save" button.

![4.1.F1](./VLT-F1-4.jpg){.landscape-img}

- `THEN` user see the error "Rack is required".

![4.1.F1](./VLT-F1-5.jpg){.landscape-img}


---

Recorded on running application
