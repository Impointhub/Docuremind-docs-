# Schema

Explains how data is organized and what kind of data can be stored in the system. It helps keep data clear, consistent, and easy to use.

## owners

```ts
import type { IOwnerEntity } from './interface'

export type TypeFieldDate = 'created_at' | 'updated_at'

export const collectionName = 'owners'

export class OwnerEntity {
  constructor(public data: IOwnerEntity) {}

  public generateDate(field: TypeFieldDate) {
    this.data[field] = new Date()
  }
}

```

