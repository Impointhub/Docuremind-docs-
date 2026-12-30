# Schema

::: warning
Data structure taken from the backend `main` branch (7331cc7), not yet validated by an engineer. The `dev` branch does not contain this module yet.
:::

## documents

Archived document and its current position

- `_id`
- `code`
- `name`
- `type`
- `status (available|borrowed)`
- `owner { _id, label }`
- `vault { _id, label }`
- `rack { _id, label }`
- `issued_date`
- `due_date_reminder`
- `expired_date`
- `notes`
- `cover`
- `cover_mime`
- `document_files[] { document, document_mime }`
- `borrows[]`
- `created_at`
- `updated_at`
- `created_by { _id, label, email }`
- `updated_by { _id, label, email }`

## documents.borrows[]

Borrowing history stored inside the document

- `_id`
- `reason_for_borrowing`
- `required_date`
- `return_due_date`
- `requested_by { _id, label, email }`
- `requested_at`
- `status (pending|approved|rejected|returning|returned)`
- `returning_at`

