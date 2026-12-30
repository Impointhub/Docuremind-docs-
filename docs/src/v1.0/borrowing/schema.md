# Schema

Explains how data is organized and what kind of data can be stored in the system. It helps keep data clear, consistent, and easy to use.

## borrow-requests

```ts
import type { IBorrowRequestEntity } from './interface'

export type TypeFieldDate = 'created_at' | 'updated_at' | 'borrow_date' | 'return_date'

export const collectionName = 'borrow-requests'

export class BorrowRequestEntity {
  constructor(public data: IBorrowRequestEntity) {}

  public generateDate(field: TypeFieldDate) {
    this.data[field] = new Date()
  }
}

```

## documents

```ts
import type { IDocumentEntity } from './interface'

export type TypeFieldDate = 'created_at' | 'updated_at'

export const collectionName = 'documents'

export class DocumentEntity {
  constructor(public data: IDocumentEntity) {}

  public generateDate(field: TypeFieldDate) {
    this.data[field] = new Date()
  }
}

```

