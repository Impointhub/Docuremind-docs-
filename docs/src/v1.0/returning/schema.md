# Schema

::: warning
Data structure taken from the backend `main` branch (7331cc7), not yet validated by an engineer. The `dev` branch does not contain this module yet. There is no separate collection for returns. A rejected return sets the status back to approved.
:::

## documents

Document status changes back to available after the return is approved

- `_id`
- `status (borrowed|available)`
- `borrows[]`

## documents.borrows[]

Return is recorded on the borrow entry

- `_id`
- `requested_by { _id, label, email }`
- `return_due_date`
- `status (approved|returning|returned)`
- `returning_at`

## activities

One record for each return action

- `_id`
- `notes`
- `user { _id, label, email }`
- `date`

