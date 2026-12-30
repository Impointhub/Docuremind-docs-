# Developer Resources

## Database Schema

Explains how data is organized and what kind of data can be stored in the system. It helps keep data clear, consistent, and easy to use.

- [Authentication](../authentication/schema)
- [Users](../users/schema)
- [Owners](../owners/schema)
- [Vaults](../vaults/schema)
- [Documents](../documents/schema)
- [Dashboard & Reminder](../dashboard-reminder/schema)
- [Borrowing](../borrowing/schema)
- [Returning](../returning/schema)
- [User Activities](../user-activities/schema)

## Entity Relationship Diagram

An Entity Relationship Diagram (ERD) is a visual representation of the database structure used in the DocuRemind application. It shows how data is organized and how different entities (tables) are related to each other.

Design source (Dev 3907), may differ from the code:

```mermaid
erDiagram
USERS ||--o{ BORROW_REQUESTS : borrows
USERS ||--o{ REMINDERS : receives
USERS ||--o{ MASTER_DOCUMENT : owns
MASTER_OWNER ||--o{ MASTER_DOCUMENT : assigned_to
MASTER_VAULT ||--o{ MASTER_DOCUMENT : stored_in
MASTER_VAULT ||--o{ RAK : contains
MASTER_DOCUMENT ||--o{ BORROW_REQUESTS : requested
BORROW_REQUESTS ||--o{ REMINDERS : triggers

USERS { Tujuan  Contoh Data 
int user_id PK
string username Unique* Untuk menambahkan username yang diinvite  Jhondoe 
string email Unique* Untuk menambahkan email user yang diinvite  Jhondoe@example.com 
string full_name* Untuk menambahkan nama lengkap user yang ditambahkan  Jhon Dhoe 
string password* Untuk menambahkan password user yang diinvite  123456789! 3.0
string role (Administrator/User)* Untuk menambahkan data role yang akan diassign ke user yang diinvite  Administrator  53.0
} 0.05660377358

MASTER_OWNER { Tujuan  Contoh Data 
int owner_id PK
string name Unique* Untuk menambahkan nama owner pemilik dokumen  PT. ABC 
}

MASTER_VAULT { Tujuan  Contoh Data 
int vault_id PK
string Code Unique * Untuk menambahkan kode dari master brankas  Vault001
string name Unique * Untuk menambahkan nama dari master brankas  C001
string rak_code Unique* Untuk menambahkan kode dari master rak  Rack001
string rak_name Unique * Untuk menambahkan nama dari master rak  Rack002 
}

MASTER_DOCUMENT { Tujuan  Contoh Data 
int document_id PK 1.0
string code_document Unique* Untuk menambahkan kode document  ab123
string name* Untuk menambahkan nama document  tanah bali
string document_cover Untuk menambahkan cover document  htps://xxxxx.png
string pdf_name* Untuk menambahkan nama pdf . dalam setiap dokumen bisa menyimpan lebih dari 1 softfile  file certificate 
int owner_id FK* Untuk menambahkan  nama pemilik dokumen  pak robby 
int vault_id FK* Untuk menambahkan brankas tempak dokumen disimpan  brankas 
int rak FK* Untuk menambahkan rak tempat dokumen disimpan  rak atas 
date issue_date Untuk menambahkan data dokumen diterbitkan  2024-01-19 00:00:00
string document_type (Copy/Asli/Pengganti)* Untuk menambahkan data dokumen yang dibutuhkan oleh user. user bisa upload lebih dari satu dokumen  Copy 
string status (Available/not available ) Untuk menambahkan status peminjaman dokumen  Not Available 
date tanggal_expired Untuk menambahkan tanggal expired dokumen  2024-01-10 00:00:00
Notes  Untuk menambahkan notes dokumen  Testing 

BORROW_REQUESTS { Tujuan  Contoh Data 
int borrow_id PK Untuk generate id dokumen user yang borrow  id01 
int document_id FK Untuk menambahkan data dokumen yang dipinjam oleh user  certificate 
int borrower_id FK Untuk menambahkan data dokumen yang dipinjam oleh user  aini 
date borrow_date Untuk menambahkan data tanggal user request dokumen  2024-01-01 00:00:00
date return_due_date* Untuk menambahkan data tanggal pengembalian oleh user  2024-02-01 00:00:00
date return_date* Untuk menambahkan tanggal pengembalian oleh user  03/02/0204
required_date * Untuk menambahkan tanggal dibutuhkan oleh user  2024-01-02 00:00:00
string status (Pending/Approved/Rejected/Overdue) Untuk memberikan informasi status peminjaman dokumen  Pending 
}

REMINDERS { Tujuan  Contoh Data 
int borrow_id FK Untuk memberikan informasi form yang diborrow 
int user_id FK Untuk memberikan informasi user yang menerima reminder  Aini 
date send_date untuk memberikan informasi tanggal reminder terkirim  2024-02-01 18:00:00
string status (Sent/Failed) untuk memberikan informasi apakah reminder terkirim atau tidak  Sent  pakai punya vendor 
}





































































































































































































































































































































































































































































































































































































































































































































































































































































































































































```

## API Documentation

API Documentation describes how the system’s backend services can be accessed and used. It provides clear instructions on how to interact with the application through HTTP requests and responses.

| Module | Method | Path |
| --- | --- | --- |
| activities | GET | <code>/v1/activities</code> |
| documents | POST | <code>/v1/documents</code> |
| documents | GET | <code>/v1/documents</code> |
| documents | GET | <code>/v1/documents/reminder</code> |
| documents | GET | <code>/v1/documents/:id</code> |
| documents | PATCH | <code>/v1/documents/:id</code> |
| documents | POST | <code>/v1/documents/:id/return</code> |
| documents | POST | <code>/v1/documents/:id/borrow</code> |
| documents | POST | <code>/v1/documents/:id/borrow-approve/:borrowId</code> |
| documents | POST | <code>/v1/documents/:id/borrow-reject/:borrowId</code> |
| documents | POST | <code>/v1/documents/:id/return-approve/:returnId</code> |
| documents | POST | <code>/v1/documents/:id/return-reject/:returnId</code> |
| documents | POST | <code>/v1/documents/:id/delete</code> |
| owners | POST | <code>/v1/owners</code> |
| owners | GET | <code>/v1/owners</code> |
| owners | GET | <code>/v1/owners/:id</code> |
| owners | PATCH | <code>/v1/owners/:id</code> |
| owners | POST | <code>/v1/owners/:id/delete</code> |
| users | POST | <code>/v1/users</code> |
| users | GET | <code>/v1/users</code> |
| users | GET | <code>/v1/users/:id</code> |
| users | PATCH | <code>/v1/users/:id</code> |
| users | POST | <code>/v1/users/:id/update-password</code> |
| users | DELETE | <code>/v1/users/:id</code> |
| vaults | POST | <code>/v1/vaults</code> |
| vaults | GET | <code>/v1/vaults</code> |
| vaults | GET | <code>/v1/vaults/:id</code> |
| vaults | PATCH | <code>/v1/vaults/:id</code> |
| vaults | POST | <code>/v1/vaults/:id/delete</code> |


## Source Code Repository

**The Backend Repository** contains the server-side logic of the DocuRemind application. It is responsible for processing data, applying accounting rules, generating reports, and managing communication between the database and the frontend.

- [Backend Repository](https://github.com/point-hub/docuremind-api)

**The Frontend Repository** contains the client-side application that users interact with through their browser. It focuses on user experience, interface design, and communication with the backend API.

- [Frontend Repository](https://github.com/point-hub/docuremind-app)
