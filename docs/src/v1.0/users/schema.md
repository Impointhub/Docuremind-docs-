# Schema

::: warning
Data structure taken from the backend `main` branch (7331cc7), not yet validated by an engineer. The `dev` branch does not contain this module yet.
:::

## users

Account that can sign in to DocuRemind

- `_id`
- `name`
- `username`
- `trimmed_username (unique check, ignores spaces)`
- `email`
- `trimmed_email (unique check, ignores dot and +)`
- `password`
- `role (admin|user)`
- `is_email_verified`
- `email_verification_code`
- `email_verified_at`
- `reset_password_link`
- `created_at`
- `updated_at`

