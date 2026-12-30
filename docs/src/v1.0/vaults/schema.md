# Schema

::: warning
Data structure taken from the backend `main` branch (7331cc7), not yet validated by an engineer. The `dev` branch does not contain this module yet.
:::

## vaults

Storage place for physical documents

- `_id`
- `code (required, unique)`
- `name (required, unique)`
- `racks[] (required)`
- `created_at`
- `updated_at`
- `created_by { _id, label, email }`
- `updated_by { _id, label, email }`

## vaults.racks[]

Rack inside a vault

- `code`
- `name`

