# Fuel Finder: API Contract

**Status:** Draft v0.1 (2026-12-18), assembled from Lesson 6, your Exercise 6 answers and the mentor's review.
**Style:** REST over HTTPS, JSON in and out. Data model: [data-model.md](data-model.md). Spec: [mvp-spec.md](mvp-spec.md).

---

## Who can call what

| Level | How the server knows | If it fails |
|---|---|---|
| **Anyone** | No sign-in needed | — |
| **Signed-in rider** | A valid sign-in token in `Authorization: Bearer <token>` | `401 Unauthorized` |
| **Admin** | Signed in, and `riders.role = 'admin'` | `403 Forbidden` |

The app **never** sends who the rider is or the official saved time. The server takes the rider from the token and the time from its own clock.

---

## Endpoints

| Method + address | What it does | Who | Spec |
|---|---|---|---|
| `GET /api/stations?area=…` | List stations with their current status | Anyone | S1, F1, F4 |
| `GET /api/stations/:id` | One station with its recent report history | Anyone | F4 |
| `POST /api/reports` | Send a report ("fuel dey" or "no fuel") | Signed-in rider | S2, S3, F2 |
| `POST /api/reports/:id/confirmations` | Confirm someone else's report | Signed-in rider | F3 |
| `PATCH /api/admin/reports/:id/hide` | Hide a bad report | Admin | F5 |
| `POST /api/admin/stations` | Add a station | Admin | F5 |
| `PATCH /api/admin/stations/:id` | Edit a station | Admin | F5 |

There is no "dispute" endpoint: a dispute is a new report with the opposite answer (S3, D5).

---

## `POST /api/reports`

**Who:** signed-in rider.

**Request body:**

```json
{
  "clientReportId": "9b1c7e2a-5d4f-4a8e-b3f1-2c6d8e0a1f3b",
  "stationId": "st_12",
  "availability": "no_fuel",
  "queue": null,
  "price": null,
  "reportedAt": "2026-12-12T10:42:00Z"
}
```

| Field | Required | Rules |
|---|---|---|
| clientReportId | yes | Unique id made by the phone when the rider taps |
| stationId | yes | An existing, active station |
| availability | yes | `fuel_dey` or `no_fuel` |
| queue | no | `short`, `long` or null |
| price | no | A number above 0, or null |
| reportedAt | yes | Not in the future; not more than 6 hours ago |

**Responses:**

| Code | When |
|---|---|
| `201 Created` | Saved. Body: the new report |
| `200 OK` | **Same `clientReportId` already saved.** Nothing new is created; body: the saved report (send it twice, save it once) |
| `400 Bad Request` | A field breaks a rule |
| `401 Unauthorized` | Not signed in, or sign-in expired |
| `404 Not Found` | Station doesn't exist or isn't active |

---

## `POST /api/reports/:id/confirmations`

**Who:** signed-in rider. **Request body:** empty. The report comes from the address and the rider from the token.

| Code | When |
|---|---|
| `201 Created` | Confirmation saved |
| `401 Unauthorized` | Not signed in |
| `403 Forbidden` | The rider is trying to confirm **his own** report (to be confirmed as a decision) |
| `404 Not Found` | Report doesn't exist, or is hidden |
| `409 Conflict` | This rider already confirmed this report |

---

## `PATCH /api/admin/reports/:id/hide`

**Who:** admin. **Request body:** `{ "reason": "Fake report, station was closed" }` (required).

| Code | When |
|---|---|
| `200 OK` | Hidden. The server records `hidden_at`, `hidden_by` and `hidden_reason` |
| `401 Unauthorized` | Not signed in |
| `403 Forbidden` | Signed in, but not an admin |
| `404 Not Found` | Report doesn't exist |

---

## Errors

Every error uses the same shape:

```json
{
  "error": {
    "code": "invalid_input",
    "message": "Some fields are not valid.",
    "fields": { "availability": "Must be fuel_dey or no_fuel." }
  }
}
```

| Code | Meaning |
|---|---|
| `400` | Your input is wrong |
| `401` | We don't know who you are |
| `403` | We know who you are, and the answer is no |
| `404` | That thing doesn't exist |
| `409` | It clashes with what's already saved |
| `500` | Our fault |

The station endpoints (`GET /api/stations…`) and the station admin endpoints will be written out in full as we build them in Phase 3.
