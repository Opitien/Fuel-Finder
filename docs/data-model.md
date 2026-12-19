# Fuel Finder: Data Model

**Status:** Draft v0.1 (2026-12-18), assembled from Lesson 5, your Exercise 5 answers and the mentor's review.
**Database:** PostgreSQL on Supabase. Sign-in details live in Supabase Auth, not in these tables.

---

## Diagram

```mermaid
erDiagram
    RIDERS ||--o{ REPORTS : "makes"
    STATIONS ||--o{ REPORTS : "has"
    REPORTS ||--o{ CONFIRMATIONS : "gets"
    RIDERS ||--o{ CONFIRMATIONS : "gives"

    STATIONS {
        uuid id PK
        text name
        text brand
        text area
        text landmark
        float latitude
        float longitude
        boolean is_active
        timestamptz created_at
    }
    RIDERS {
        uuid id PK "same id as Supabase Auth"
        text handle "Rider #482"
        text role "rider or admin"
        timestamptz created_at
    }
    REPORTS {
        uuid id PK
        uuid client_report_id UK "made by the phone"
        uuid station_id FK
        uuid rider_id FK
        text availability "fuel_dey or no_fuel"
        text queue "short, long or empty"
        numeric price "above 0, or empty"
        timestamptz reported_at "when the rider tapped"
        timestamptz created_at "when the server saved it"
        timestamptz hidden_at
        uuid hidden_by FK
        text hidden_reason
    }
    CONFIRMATIONS {
        uuid id PK
        uuid report_id FK
        uuid rider_id FK
        timestamptz created_at
    }
```

`PK` = primary key, `FK` = foreign key (points to another table), `UK` = must be unique.

---

## Tables

### stations

| Column | Type | Required | Notes |
|---|---|---|---|
| id | uuid | yes | Primary key, made by the database |
| name | text | yes | "Rainoil, Isoko Road" |
| brand | text | no | NNPC, Rainoil, independent… |
| area | text | yes | Junction or area, for riders without GPS (D4) |
| landmark | text | no | "After the second roundabout" |
| latitude, longitude | double precision | yes | GPS position |
| is_active | boolean | yes | Default true. Switch off a closed station instead of deleting it |
| created_at | timestamptz | yes | Default now() |

### riders

| Column | Type | Required | Notes |
|---|---|---|---|
| id | uuid | yes | Same id Supabase Auth gives the rider |
| handle | text | yes | "Rider #482", the only thing other riders see |
| role | text | yes | `rider` or `admin`; the database rejects anything else |
| created_at | timestamptz | yes | Default now() |

### reports

| Column | Type | Required | Notes |
|---|---|---|---|
| id | uuid | yes | Primary key |
| client_report_id | uuid | yes | Made by the phone; **unique**, so a report sent twice is saved once |
| station_id | uuid | yes | Points to `stations` |
| rider_id | uuid | yes | Points to `riders`; set by the server from the sign-in token, never sent by the app |
| availability | text | yes | `fuel_dey` or `no_fuel` (checked by the database) |
| queue | text | no | `short` or `long` |
| price | numeric | no | Must be above 0 |
| reported_at | timestamptz | yes | When the rider tapped. Server rejects future times or times more than 6 hours old |
| created_at | timestamptz | yes | When the server saved it. Default now() |
| hidden_at | timestamptz | no | When an admin hid it |
| hidden_by | uuid | no | The admin who hid it (points to `riders`) |
| hidden_reason | text | no | Why it was hidden |

### confirmations

| Column | Type | Required | Notes |
|---|---|---|---|
| id | uuid | yes | Primary key |
| report_id | uuid | yes | Points to `reports` |
| rider_id | uuid | yes | Points to `riders` |
| created_at | timestamptz | yes | Default now() |

**Unique rule:** one confirmation per rider per report, on (report_id, rider_id).

---

## Rules worked out from the data (not stored)

| What | How it's worked out |
|---|---|
| A station's current status | The newest **visible** report (not hidden). If it's older than 3 hours (D1), the status is "No recent info". |
| Disagreeing reports | If two opposite reports are less than 30 minutes apart, the status is "Conflicting reports" (D5). Otherwise the newer one wins. |
| Number of confirmations | Count the rows in `confirmations` for that report. |
| A rider's report count | Count the rows in `reports` for that rider. |

All times are stored in UTC and shown in Nigerian time (WAT, UTC+1).
