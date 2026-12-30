# Schema

Explains how data is organized and what kind of data can be stored in the system. It helps keep data clear, consistent, and easy to use.

## activities

```ts
import type { IActivityEntity } from './interface'

export type TypeFieldDate = 'created_at' | 'updated_at'

export const collectionName = 'activities'

export class ActivityEntity {
  constructor(public data: IActivityEntity) {}

  public generateDate(field: TypeFieldDate) {
    this.data[field] = new Date()
  }
}

```

