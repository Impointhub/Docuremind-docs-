# Schema

Explains how data is organized and what kind of data can be stored in the system. It helps keep data clear, consistent, and easy to use.

## reminders

```ts
import type { IReminderEntity } from './interface'

export type TypeFieldDate = 'created_at' | 'updated_at' | 'send_date'

export const collectionName = 'reminders'

export class ReminderEntity {
  constructor(public data: IReminderEntity) {}

  public generateDate(field: TypeFieldDate) {
    this.data[field] = new Date()
  }
}

```

