# Schema

::: warning
Data structure taken from the backend `main` branch (7331cc7), not yet validated by an engineer. The `dev` branch does not contain this module yet.
:::

## owners

Party that owns a document

- `_id`
- `name (required, unique)`
- `code`
- `notes`
- `created_at`
- `updated_at`
- `created_by { _id, label, email }`
- `updated_by { _id, label, email }`

