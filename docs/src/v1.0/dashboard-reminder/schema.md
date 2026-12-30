# Schema

::: warning
Data structure taken from the backend `main` branch (7331cc7), not yet validated by an engineer. The `dev` branch does not contain this module yet. A `reminders` collection is defined in the code, but the reminder flow does not write to it.
:::

## documents (Expired Document card)

Shows documents with expired_date within 7 days or earlier, or due_date_reminder equal to today

- `_id`
- `code`
- `name`
- `expired_date`
- `due_date_reminder`

## documents (return reminder email)

Selects borrowed documents whose return_due_date is 7 days from today

- `_id`
- `code`
- `name`
- `status (borrowed)`
- `borrows[].return_due_date`
- `borrows[].requested_by { _id, label, email }`

