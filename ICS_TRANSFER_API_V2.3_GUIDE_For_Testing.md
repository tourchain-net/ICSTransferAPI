# ICS Transfer API V2 - Detailed Usage Guide (rev. 2.3)

> Same endpoints as [ICS_TRANSFER_API_V2_GUIDE_For_Testing.md](ICS_TRANSFER_API_V2_GUIDE_For_Testing.md), [rev. 2.1](ICS_TRANSFER_API_V2.1_GUIDE_For_Testing.md) and [rev. 2.2](ICS_TRANSFER_API_V2.2_GUIDE_For_Testing.md). This revision adds three fields: `legs[].icsNotes`, `legs[].pickUpDate` and `transfer_information.internalNotes`.

## What changed in rev. 2.3

ICS staff can now set three more fields on a booking, in the Reservations dashboard (Edit Service) and in the OPE supplier dashboard. Tourchain pushes them to LE together with the existing `legs[].notes` ([LE_APP_PUSH_DATA_API.md](LE_APP_PUSH_DATA_API.md)).

| Field | Level | Who sees it | Description |
|-------|-------|-------------|-------------|
| `legs[].icsNotes` | Per leg (car) | Customer | ICS information for the customer about that car, e.g. `"Exit B, Gate 4"` |
| `legs[].pickUpDate` | Per leg (car) | Customer | Date ICS sends the car to pick the customer up, `"YYYY-MM-DD"` |
| `transfer_information.internalNotes` | Whole booking | LE CS only | ICS remarks for LE customer service |

They can also be sent in `booking-complete`, with the same rule as `pickUpTime`:

- **Key omitted** (or `null`): the stored value is kept, including a value ICS staff entered on the dashboards.
- **`""` or `"N/A"`**: the stored value is cleared.
- **Any other value**: it replaces the stored value. `pickUpDate` must be `"YYYY-MM-DD"` or an ISO datetime, otherwise the request gets `422`.

Each change is recorded in the booking's edit history. `legs[].notes` is unchanged: it holds LE's special requests for the leg, and it is separate from `legs[].icsNotes`.

#### Where the new fields sit

They use the same `transfer_information` / `legs[]` structure as `booking-complete`. LE receives them in the booking-update push (`POST https://<LE API host>/api/experiences/webhook/ics`). For example, after ICS sets them on a booking with one arrival and one departure leg:

```json
{
  "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
  "number": "B2024-VN-9988",
  "voucherCode": "7SNWFY9S,CFQSAPP3",
  "transfer_information": {
    "internalNotes": "VIP guest, please call before pick-up",
    "legs": [
      {
        "id": "11111111-2222-3333-4444-555555555555",
        "voucherCode": "7SNWFY9S",
        "pickUpDate": "2024-12-20",
        "icsNotes": "Driver waits at Exit B, Gate 4 with a name sign"
      },
      {
        "id": "66666666-7777-8888-9999-000000000000",
        "voucherCode": "CFQSAPP3",
        "pickUpDate": "2024-12-27",
        "icsNotes": "Driver waits at the hotel lobby"
      }
    ]
  }
}
```

- Only the fields that changed are sent, plus `id` and `voucherCode` to identify each leg.
- A cleared value is sent as `""`, for example `"icsNotes": ""`.
- Changes to `legs[].notes`, `pickUpTime` and the other fields go in the same push ([LE_APP_PUSH_DATA_API.md](LE_APP_PUSH_DATA_API.md)).

A full leg in the push, with the existing fields and the rev. 2.3 fields together:

```json
{
  "id": "11111111-2222-3333-4444-555555555555",
  "voucherCode": "7SNWFY9S",
  "date": "2024-12-20",
  "time": "10:00",
  "flightNumber": "VN7201",
  "pickUpTime": "10:30",
  "pickUpDate": "2024-12-20",
  "adults": 2,
  "children": 1,
  "pickUpDescription": "Danang International Airport (DAD)",
  "dropOffDescription": "InterContinental Danang Sun Peninsula",
  "notes": "Guest has an 18-month-old baby",
  "icsNotes": "Driver waits at Exit B, Gate 4 with a name sign"
}
```

### Changes in rev. 2.2 (unchanged in 2.3)

`number` is not unique: two different customers can have the same booking number. Rev. 2.2 adds **`orderId`**, LE's id for the order, which is unique per booking.

| Area | Rev. 2.1 | Rev. 2.2 |
|------|----------|----------|
| `orderId` (booking-complete) | — | New, optional root field. When sent, it identifies the booking together with `number` ([Booking matching](#booking-matching)) |
| Booking matching | `number` + customer name + phone | 1. Booking already stored with this `orderId` and `number`. 2. Otherwise the 2.1 rules, skipping bookings that already belong to another `orderId` |
| Cancel endpoint | `number` (+ `voucherCode`) | Keys are used in this order: `orderId` > `number` > `voucherCode` > `customer_email`. `orderId` alone is enough: if it is found, `number` / `voucherCode` / `customer_email` are ignored. If not found, the 2.1 flow runs on `number` ([4.1](#41-request-body-json)) |
| Bookings created before 2.2 | — | Have no `orderId`. They keep matching by `number` as before, and get the `orderId` the next time `booking-complete` is sent with one |
| Push to LE ([LE_APP_PUSH_DATA_API.md](LE_APP_PUSH_DATA_API.md)) | `number` + `voucherCode` | `orderId` when the booking has one; otherwise `number` + `voucherCode` |
| Push delivery to LE | Retried with backoff (1 min → hourly, up to 28 attempts) | A failed push (timeout, connection error, `429`, `5xx`) is retried **10 seconds** later, at most **twice** (3 attempts in total); `4xx` is not retried. Tourchain sends at most **30 updates per minute**, in order per booking. An update still failing is flagged on the ICS dashboards, and ICS staff press **Retry** to resend the **full current booking data** ([LE_APP_PUSH_DATA_API.md](LE_APP_PUSH_DATA_API.md#update-semantics-and-value-formats)) |

**Send `orderId` on every `booking-complete` and `cancel` from now on**, and keep it unchanged for the life of the order.

### Changes in rev. 2.1 (unchanged in 2.2 and 2.3)

| Area | Before | Now |
|------|--------|-----|
| `customer_email` (booking-complete) | Required, used to match a booking | Optional, never used for matching ([Booking matching](#booking-matching)) |
| Booking matching | Same `number` + same customer name updated the booking | Same `number` + same name **+ same phone**. Same name with a different phone creates a separate booking |
| `legs[].pickUpTime` | Used as pick-up time for departure legs only | Used for arrival and departure legs; `time` stays the flight time |
| `legs[].isInterHotel` | — | New optional flag for hotel-to-hotel legs ([7.1](#71-inter-hotel-legs)) |
| Leg absent from `legs[]` | Moved to `transferInformation.cancelledLegs[]` | Stays in `legs[]` with a cancelled status; resending the `id` reactivates it |
| Cancel endpoint | `number` + `customer_email` | `number`, plus `voucherCode` (leg voucher codes) when the number is shared by 2+ bookings; new `409` response. The old `number` + `customer_email` payload is still accepted — `customer_email` is deprecated ([4.1](#41-request-body-json)) |
| Authentication (doc correction) | Described as a login JWT (HS256, claims, expiry) | Fixed ICS API token: no claims, no expiry, `Bearer ` prefix optional ([1](#1-authentication)) |

> **Base URL:** `https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer`
> **Content-Type:** `application/json`
> **Authentication:** Bearer ICS API token (required for all endpoints)
> **Relationship to V1:** V2 is a completely independent endpoint from `api/IcsTransfer` (see [ICS_TRANSFER_API_GUIDE_For_Testing.md](ICS_TRANSFER_API_GUIDE_For_Testing.md)). It replaces the separate `arrival` / `departure` objects with a single unified `legs[]` array. A booking should be integrated through **one** version only — do not mix V1 and V2 calls for the same booking `number`.

---

## 1. Authentication

All endpoints require the **ICS API token** in the `Authorization` header. It is a fixed token issued by TourChain for the ICS/LE integration, not a login JWT: it carries no claims and does not expire. Contact TourChain if the token needs to be rotated.

### Required Headers

| Header          | Value                            | Description                  |
|-----------------|----------------------------------|------------------------------|
| `Authorization` | `Bearer <ics_api_token>`         | The ICS API token. The `Bearer ` prefix is recommended; the raw token without it is also accepted |
| `Content-Type`  | `application/json`               | Request content type         |

### Example Header

```http
Authorization: Bearer <ics_api_token>
Content-Type: application/json
```

### Authentication Errors

Authentication errors use a short body, not the `status` / `error` / `messages` shape used by other errors:

| HTTP Status | When                              | Body                                           |
|-------------|-----------------------------------|------------------------------------------------|
| `401`       | `Authorization` header missing    | `{ "error": "Missing Authorization header" }`  |
| `401`       | Token does not match              | `{ "error": "Invalid ICS API token" }`         |

---

## 2. API: Create or Update Transfer Booking

### `POST /api/v2/IcsTransfer/webhook/booking-complete`

Creates a new or updates an existing ICS transfer booking, using the unified `legs[]` payload shape.

### Core differences vs. V1

- `transfer_information.arrival` / `transfer_information.departure` are **replaced** by `transfer_information.legs[]` — a single array.
- Each leg has a permanent `id` (a stable string, typically a UUID) — this is the **matching key** used on updates.
- **Every update must carry the complete set of legs** for the booking (full authoritative state, not a diff).
- A leg that existed on a previous update but is **absent** from the current update is automatically treated as **cancelled** — its `status` becomes `"cancelled"` or `"cancelled with charge"` depending on the configurable cancel time-limit rule (see Update Semantics), it stays in `transferInformation.legs[]` with that status, and its downstream service/vehicle records are deactivated.
- Legs do **not** carry a `status` field in the request. Every active leg is stored with `status: "confirmed"`; cancellation status is derived by the system (absence from `legs[]` or the whole-order cancel endpoint).
- Leg count is variable: one leg, a matched pair, or multiple legs per direction (e.g. 2 arrival cars + 2 departure cars). **Do not assume 1:1 pairing between arrival and departure.**
- There is no top-level `transfer_information.type` or `transfer_information.notes` field in V2 — every leg is independently required, and notes are per-leg.

### 2.1 Request Body (single arrival + single departure)

```json
{
  "number": "B2024-VN-9988",
  "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
  "stopFollowUpButton": true,
  "customer_email": "nguyen.van.a@gmail.com",
  "customer_given_name": "Van A",
  "customer_surname": "Nguyen",
  "customer_phone": "+84912345678",
  "transfer_information": {
    "checkInDate": "2024-12-20",
    "checkOutDate": "2024-12-27",
    "fullname": "Nguyen Van A",
    "countryCodePhone": "+84",
    "phone": "0912345678",
    "luggage": 3,
    "oversizeLuggage": 0,
    "babyCarSeat": 1,
    "boosterSeat": 1,
    "pickUpDescription": "Hotel lobby, ground floor",
    "dropOffDescription": "International Terminal T1",
    "internalNotes": "VIP guest, please call before pick-up",
    "legs": [
      {
        "id": "11111111-2222-3333-4444-555555555555",
        "type": "arrival",
        "date": "2024-12-20",
        "time": "10:00",
        "flightNumber": "VN7201",
        "channelFareType": "DAD-AR-Z1SED",
        "adults": 2,
        "children": 1,
        "voucherCode": "7SNWFY9S",
        "pickUpTime": "10:30",
        "isInterHotel": false,
        "pickUpDescription": "Danang International Airport (DAD)",
        "dropOffDescription": "InterContinental Danang Sun Peninsula",
        "notes": "Guest has an 18-month-old baby",
        "icsNotes": "Driver waits at Exit B, Gate 4 with a name sign",
        "pickUpDate": "2024-12-20"
      },
      {
        "id": "66666666-7777-8888-9999-000000000000",
        "type": "departure",
        "date": "2024-12-27",
        "time": "08:30",
        "flightNumber": "VN7202",
        "channelFareType": "DAD-DE-Z1SED",
        "adults": 2,
        "children": 1,
        "voucherCode": "CFQSAPP3",
        "pickUpTime": "05:30",
        "isInterHotel": false,
        "pickUpDescription": "InterContinental Danang Sun Peninsula",
        "dropOffDescription": "Danang International Airport (DAD)",
        "notes": "",
        "icsNotes": "Driver waits at the hotel lobby",
        "pickUpDate": "2024-12-27"
      }
    ]
  },
  "accommodation_items": [
    {
      "id": "acc-danang-2024",
      "reservation": {
        "check_in": "2024-12-20",
        "check_out": "2024-12-27",
        "hotel_info": {
          "id": "hotel-intercontinental-dn",
          "name": "InterContinental Danang Sun Peninsula",
          "geo_data": {
            "country": "Vietnam",
            "administrative_area_level_1": "Da Nang",
            "place_id": "ChIJrTLr-GyuEmsRBfy61i59si0"
          }
        }
      }
    }
  ]
}
```

---

### 2.2 Request Parameters

#### Root fields

| Field                | Type       | Required | Description                                                  |
|----------------------|------------|----------|----------------------------------------------------------------|
| `number`             | `string`   | ✅ Yes   | Booking number. e.g. `"B2024-VN-9988"`. Matches the whole order. Not unique on its own: two customers can share a number |
| `orderId`            | `string`   | ❌ No (strongly recommended) | **Rev. 2.2.** LE's id for this order, unique per booking, e.g. `"3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90"`. Keep it the same on every re-send and on cancel. Max 100 characters, no spaces. Omit it (or send `null` / `""`) only for clients not yet on 2.2 |
| `stopFollowUpButton` | `boolean`  | ✅ Yes   | **Must be `true`**. Confirms the booking is complete            |
| `customer_email`     | `string`   | ❌ No    | Customer email. Stored on the booking but **not** used to match an existing booking (the cancel endpoint only uses it as a deprecated fallback, see [4.1](#41-request-body-json)). Omit it, or send `null` / `""`, when there is no email. If it has a value, it must be a valid email address (one `@` with text on both sides) — `"N/A"` is rejected with `422` |
| `customer_given_name`| `string`   | ✅ Yes   | Customer's first name                                            |
| `customer_surname`   | `string`   | ✅ Yes   | Customer's last name                                             |
| `customer_phone`     | `string`   | ✅ Yes   | Customer's phone number. Used with `number` and the customer name to match an existing booking — must stay the same across re-sends of a booking |
| `transfer_information`| `object`  | ✅ Yes   | Detailed transfer information. See table below                  |
| `accommodation_items`| `array`    | ✅ Yes   | List of accommodation items. At least 1 item required            |

---

#### `transfer_information` object

| Field                | Type      | Required | Description                                                                      |
|----------------------|-----------|----------|------------------------------------------------------------------------------------|
| `checkInDate`        | `string`  | ❌ No    | Check-in date. Accepts `"YYYY-MM-DD"` or ISO datetime                              |
| `checkOutDate`       | `string`  | ❌ No    | Check-out date. Accepts `"YYYY-MM-DD"` or ISO datetime                             |
| `fullname`           | `string`  | ✅ Yes   | Full name of the lead passenger                                                    |
| `countryCodePhone`   | `string`  | ❌ No    | Country phone code. Accepts `"+84"` or `"84"`                                     |
| `phone`              | `string`  | ❌ No    | Phone number (without country code)                                                |
| `legs`               | `array`   | ✅ Yes   | **The complete set of transfer legs for this booking.** Must contain at least 1 item. See `legs[]` table below |
| `luggage`            | `integer` | ❌ No (default: `0`)   | Number of luggage pieces. Must be >= 0                              |
| `oversizeLuggage`    | `integer` | ❌ No (default: `0`)   | Oversize luggage. Accepts only `0` or `1`                           |
| `babyCarSeat`        | `integer` | ❌ No (default: `0`)   | Baby car seat required. Accepts only `0` or `1`                      |
| `boosterSeat`        | `integer` | ❌ No (default: `0`)   | Booster seat count. Accepts any non-negative integer                 |
| `pickUpDescription`  | `string`  | ❌ No    | Booking-level pick-up point. Fallback when a leg has no `pickUpDescription` |
| `dropOffDescription` | `string`  | ❌ No    | Booking-level drop-off point. Fallback when a leg has no `dropOffDescription` |
| `internalNotes`      | `string`  | ❌ No    | **Rev. 2.3.** Remarks for customer service, whole booking; not shown to the customer. Omit (or `null`) to keep the stored value; `""` / `"N/A"` clears it |

> Note: there is no `type` field. Whether the booking is arrival-only, departure-only, or both is now implied entirely by which leg `type` values appear in `legs[]`.

---

#### `legs[]` (Transfer Leg) object

| Field          | Type      | Required               | Description                                               |
|----------------|-----------|-------------------------|-------------------------------------------------------------|
| `id`           | `string`  | ✅ Yes                  | **Permanent, stable identifier for this leg** (recommend a UUID). This is the matching key on updates — reuse the same `id` for the same physical car/leg across calls. It is an opaque string; it is not required to be a formatted GUID. |
| `type`         | `string`  | ✅ Yes                  | Leg direction: `"arrival"` or `"departure"` (case-insensitive)  |
| `date`         | `string`  | ❌ No                   | Flight date. Accepts `"YYYY-MM-DD"` or ISO datetime. Can be empty, `null`, or `N/A` |
| `time`         | `string`  | ❌ No                   | Flight time. Accepts `"HH:mm"`, empty, `null`, or `N/A`         |
| `flightNumber` | `string`  | ❌ No                   | IATA flight number or empty, `null`, `N/A`                      |
| `channelFareType` | `string` | ❌ No                  | Transfer fare/service code used for downstream service sync. Can be empty, `null`, or `N/A`. Legs without a `channelFareType` are accepted but no downstream service is synced for them |
| `adults`       | `integer` | ✅ Yes                  | Number of adults for this leg. Must be >= 1                     |
| `children`     | `integer` | ❌ No (default: `0`)    | Number of children for this leg. Must be >= 0                   |
| `voucherCode`  | `string`  | ❌ No                   | LE voucher code for **this specific leg** (distinct from the root `number`). Reference only — not the matching key. Persisted as `legVoucherCode` on the downstream vehicle |
| `pickUpDescription` | `string` | ❌ No                | Pick-up point for this leg. Falls back to the top-level `transfer_information.pickUpDescription` if omitted |
| `dropOffDescription` | `string` | ❌ No               | Drop-off point for this leg. Falls back to the top-level `transfer_information.dropOffDescription` if omitted |
| `pickUpTime`   | `string`  | ❌ No                   | Pick-up time for this leg, `"HH:mm"`. Applies to **both** arrival and departure legs: when present it is the vehicle pick-up time, otherwise `time` is used. `time` always remains the flight time. Omit the field (or send `null`) to keep a pick-up time already stored, e.g. one entered by OPE. Send `""` or `"N/A"` to clear it — the vehicle then uses `time`. The value is not format-checked, so always send `HH:mm`. Also accepted as `pickupTime` (field names are case-insensitive) |
| `isInterHotel` | `boolean` | ❌ No                   | `true` for a hotel-to-hotel transfer (no flight). Stored on the leg for reference; it does not change pricing or service mapping. Omit the field (or send `null`) to keep the value already stored |
| `notes`        | `string`  | ❌ No                   | Per-leg special requests. Replaces the old top-level `transfer_information.notes` |
| `icsNotes`     | `string`  | ❌ No                   | **Rev. 2.3.** Notes shown to the customer for this car, e.g. `"Exit B, Gate 4"`. Omit (or `null`) to keep the stored value; `""` / `"N/A"` clears it |
| `pickUpDate`   | `string`  | ❌ No                   | **Rev. 2.3.** Date the car picks the customer up, `"YYYY-MM-DD"` (ISO datetime also accepted). Omit (or `null`) to keep the stored value; `""` / `"N/A"` clears it. Any other value that is not a date → `422` |

---

#### Booking matching

An incoming `booking-complete` is matched to an existing booking as follows. `customer_email` is **not** part of the match:

0. **Rev. 2.2:** when `orderId` is sent, a booking already stored with the same `orderId` **and** the same `number` is updated. Name and phone are not checked. If no booking has this `orderId` (for example a booking created before 2.2), the rules below apply, and the matched or created booking stores the `orderId`.
   A booking that already holds a **different** `orderId` is never matched, even with the same `number`, name and phone: it is another order, and this request creates a separate booking.
1. A booking already stored with the same `number`, the same customer name (`customer_given_name` + `customer_surname`) **and** the same phone is updated. The phone matches when `customer_phone` (or `transfer_information.countryCodePhone` + `phone`) equals the phone stored for that customer or the phone previously sent for this booking. Only digits are compared, so `"+62 812-3456"` equals `"628123456"`.
2. Otherwise, if the same customer — same name **and** exactly the same `customer_phone` string (compared as sent, not digits only) — already has a booking whose `checkInDate` is on or before this `checkInDate` and at most 30 days earlier, this `number` is added to that customer as an additional booking.
3. Otherwise a new booking is created.

The same `number` sent with a different customer name, or with the same name but a different phone, is treated as a different customer's booking. Keep the customer's phone unchanged across re-sends of the same booking — a changed phone creates a second booking.

---

#### `accommodation_items[]`, `reservation`, `hotel_info`, `geo_data`

Identical to V1 — see the [V1 guide](ICS_TRANSFER_API_GUIDE_For_Testing.md#accommodation_items-array) for field tables. Unchanged in V2.

---

### 2.3 Validation Rules

| Field                                  | Rule                                                                       |
|-----------------------------------------|-----------------------------------------------------------------------------|
| `number`                                | Must not be empty                                                           |
| `stopFollowUpButton`                    | Must be `true`                                                              |
| `customer_email`                        | Optional. Omitted, `null`, `""` or spaces are not checked. Any other value must be a valid email address — `"N/A"` is rejected. Error: `"customer_email must be a valid email address"` |
| `customer_given_name`                   | Must not be empty                                                           |
| `customer_surname`                      | Must not be empty                                                           |
| `customer_phone`                        | Must not be empty                                                           |
| `transfer_information`                  | Must not be null                                                            |
| `transfer_information.fullname`         | Must not be empty                                                           |
| `transfer_information.legs`             | Must not be empty — at least 1 leg is required                             |
| `transfer_information.legs`             | Every leg `id` must be unique within the payload (case-insensitive)         |
| `legs[].id`                             | Must not be empty                                                           |
| `legs[].type`                           | Must be `"arrival"` or `"departure"` (case-insensitive)                     |
| `legs[].date`                           | Optional. If provided, must be `YYYY-MM-DD` or a valid ISO datetime (or `N/A`) |
| `legs[].adults`                         | Must be >= 1                                                                |
| `legs[].children`                       | Must be >= 0                                                                |
| `luggage`                               | Must be >= 0                                                                |
| `oversizeLuggage`                       | Must be `0` or `1` only                                                    |
| `babyCarSeat`                           | Must be `0` or `1` only                                                    |
| `boosterSeat`                           | Must be >= 0                                                                |
| `accommodation_items`                   | Must not be empty. At least 1 item required                                |
| `accommodation_items[].id`              | Optional. Empty, `null`, and `N/A` are accepted                            |
| `reservation.check_in` / `check_out`    | Must not be empty                                                          |
| `hotel_info.id`                         | Optional. Empty, `null`, and `N/A` are accepted                            |
| `hotel_info.name`                       | Must not be empty                                                          |

---

### 2.4 Success Response

**HTTP Status: `200 OK`**

```json
{
  "status": 200,
  "message": "Booking accepted for processing"
}
```

The booking is validated synchronously and then queued for background processing (same asynchronous processing model as V1) — a `200` means the payload was accepted, not that every downstream service/vehicle sync has completed yet.

- **`202 Accepted`** with the same body is returned when the processing queue is momentarily full. The booking is saved and is processed automatically within about a minute — do not resend it.
- Sending the **exact same payload** again while the first one is still queued or processing returns `200` and is ignored, so it is not processed twice. Once processing has finished, a resend is processed again as a normal update.

---

### 2.5 Error Response (Validation - 422)

**HTTP Status: `422 Unprocessable Entity`**

```json
{
  "status": 422,
  "error": 1,
  "messages": {
    "type": "error",
    "message": {
      "transfer_information.legs": "Each leg id must be unique within legs",
      "transfer_information.legs[0].adults": "At least 1 adult required for each leg",
      "transfer_information.legs[1].type": "Leg type must be 'arrival' or 'departure'"
    }
  }
}
```

| Field                | Type             | Description                                                         |
|----------------------|------------------|-----------------------------------------------------------------------|
| `status`             | `integer`        | HTTP status code                                                     |
| `error`              | `integer`        | Always `1` when an error occurs                                      |
| `messages.type`      | `string`         | Error type, always `"error"`                                         |
| `messages.message`   | `string\|object` | A plain error string, or an object with field names as keys           |

Other errors returned by `booking-complete`:

| Status | When | `messages.message` |
|--------|------|--------------------|
| `422`  | `number` starts with `MANUAL-` (reserved for bookings created inside TourChain) | `"Manual bookings are not accepted via ICS webhook. Use SaveLeads endpoint instead."` |
| `400`  | The body is not valid JSON, or a field has the wrong type (e.g. `"adults": "two"`, `"isInterHotel": "yes"`) | Standard ASP.NET Core validation body — not the shape above |
| `500`  | The booking could not be saved | `"Failed to save booking."` — the booking was not stored; resend it |

---

### 2.6 cURL Example

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/booking-complete \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "B2024-VN-9988",
    "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
    "stopFollowUpButton": true,
    "customer_email": "nguyen.van.a@gmail.com",
    "customer_given_name": "Van A",
    "customer_surname": "Nguyen",
    "customer_phone": "+84912345678",
    "transfer_information": {
      "fullname": "Nguyen Van A",
      "luggage": 2,
      "oversizeLuggage": 0,
      "babyCarSeat": 0,
      "boosterSeat": 0,
      "legs": [
        {
          "id": "11111111-2222-3333-4444-555555555555",
          "type": "arrival",
          "date": "2024-12-20",
          "time": "10:00",
          "flightNumber": "VN7201",
          "channelFareType": "DAD-AR-Z1SED",
          "adults": 2,
          "children": 0,
          "voucherCode": "7SNWFY9S",
          "pickUpTime": "10:30",
          "isInterHotel": false
        }
      ]
    },
    "accommodation_items": [
      {
        "id": "hotel-item-001",
        "reservation": {
          "check_in": "2024-12-20",
          "check_out": "2024-12-27",
          "hotel_info": {
            "id": "hotel-intercontinental-dn",
            "name": "InterContinental Danang Sun Peninsula"
          }
        }
      }
    ]
  }'
```

---

## 3. Update Semantics (V2-specific)

Unlike V1, where the arrival/departure objects were merged field-by-field, V2 treats every update's `legs[]` as the **complete, authoritative state** of the booking's legs. On each `booking-complete` call:

1. **Matched by `id`** — a leg in the payload whose `id` matches a leg already stored on the booking is updated in place. Any downstream service linkage already resolved for that leg (`serviceAdded`, matched supplier service, assigned vehicle) is preserved across the update — you do not need to re-send those derived fields. `pickUpTime` and `isInterHotel` are kept when the field is omitted, and overwritten when it is sent.
2. **New `id`** — a leg whose `id` was never seen before is treated as a brand-new leg: a new downstream service/vehicle is created for it (if it has a `channelFareType`).
3. **Missing `id`** — a leg that existed on a previous call but is **not present** in the current call's `legs[]` is automatically cancelled:
   - Its `status` is set by the **cancel time-limit rule** (default 24 hours, configurable via the admin cancel-policy config): if the leg's `date` + `time` (in the booking country's local time, per-country UTC offset from config, default +8) is **more than the limit** away from the current time, the status is `"cancelled"`; if it is **within the limit** (or already in the past), the status is `"cancelled with charge"`. A leg with a missing/unparseable `date` gets `"cancelled"`; a missing `time` is treated as `00:00`.
   - The leg stays in `transferInformation.legs[]` with that status, a `cancelledDate` and a `cancelPolicy` snapshot of the values used for the decision: `{ "cancelLimitHours": 24, "utcOffset": 7, "nation": "Vietnam" }`. Resending the same `id` later reactivates it.
   - Its downstream service/vehicle records are deactivated.
   - This happens automatically — you do not call a separate "remove leg" endpoint. To cancel a single car/leg, simply resend the booking without that leg's `id`.

**Resending a cancelled booking.** If `booking-complete` is sent for a booking that was cancelled (by the cancel endpoint or by OPE), the booking status goes back to `"Confirmed"`. Legs present in the payload become `"confirmed"` again and their services/vehicles are reactivated; legs absent from the payload stay cancelled. Only resend a cancelled booking when it has really been rebooked.

**Leg count is not fixed.** A booking may have 1 leg, a matched arrival/departure pair, or multiple legs per direction (e.g. two arrival cars and one departure car, or vice versa). Do not assume any pairing between arrival and departure legs.

---

## 4. API: Cancel Transfer Booking (whole order)

### `POST /api/v2/IcsTransfer/webhook/cancel`

Cancels an entire ICS transfer order by `orderId` (rev. 2.2) or by booking `number`. To cancel a single leg/car, resend `booking-complete` without that leg instead (see Update Semantics above).

**Key priority: `orderId` > `number` > `voucherCode` > `customer_email`.** Each key is only used when the keys before it cannot identify exactly one booking:

| Step | Key | Used when | Result |
|------|-----|-----------|--------|
| 1 | `orderId` | Sent | A booking has it → that booking is cancelled, the other keys are ignored. No booking has it → step 2 (or `404` if `number` is missing) |
| 2 | `number` | Step 1 did not decide | Bookings with this `number`, minus bookings that hold a different `orderId`. One booking and no `voucherCode` → cancelled. None → `404` |
| 3 | `voucherCode` | Sent | Must match a leg of the booking, even when `number` gives one booking. Picks the booking among those sharing the `number`. No match → `404`, still 2+ → `409`. `customer_email` is then ignored |
| 4 | `customer_email` (deprecated) | No `voucherCode` and `number` gives 2+ bookings | Kept for bookings created before 2.2 and clients still on the old payload. Exactly one booking with this email → cancelled, otherwise `409` |

**Rev. 2.2: `orderId` first.** When `orderId` is sent and a booking has it, that booking is cancelled; `number`, `voucherCode` and `customer_email` are not used. When no booking has the `orderId` (a booking created before 2.2 that never received it), the flow below runs on `number`, skipping bookings that already belong to a different `orderId`. `orderId` without `number` that matches nothing returns `404`.

`voucherCode` carries one or more of the leg voucher codes you sent in `legs[].voucherCode` (each leg has one code). It is needed when the same `number` exists on more than one booking (different customers), and when it is sent it is always checked: at least one code must belong to a leg of the booking, even if `number` matches a single booking. This protects against cancelling the wrong booking when a wrong `number` is sent.

> **Old payload still accepted.** Clients that still send `{ "number", "customer_email" }` keep working: a `number` that belongs to one booking is cancelled as before. `customer_email` is now **deprecated** and only used as a fallback when `voucherCode` is not sent and `number` matches 2+ bookings — the booking whose customer email matches is cancelled if exactly one matches, otherwise `409`. Please move to `voucherCode`.

### 4.1 Request Body (JSON)

```json
{
  "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
  "number": "TC-DPS-000011",
  "voucherCode": "7SNWFY9S,CFQSAPP3"
}
```

| Field         | Type     | Required | Description |
|---------------|----------|----------|-------------|
| `orderId`     | `string` | `orderId` or `number` | **Rev. 2.2.** Same value as `orderId` in `booking-complete`. When a booking has it, that booking is cancelled and the other fields are ignored |
| `number`      | `string` | `orderId` or `number` | LE booking code, same value as `number` in `booking-complete`. e.g. `"TC-DPS-000011"`. Used when `orderId` is not sent or matches no booking (bookings created before 2.2). Recommended always, as the fallback |
| `voucherCode` | `string` | Only if `number` matches 2+ bookings (recommended always) | One or more leg voucher codes from `legs[].voucherCode`, separated by commas (spaces allowed), e.g. `"7SNWFY9S, CFQSAPP3"`. One matching code is enough. Case-insensitive. If sent, it must match a leg of the booking even when `number` matches a single booking |
| `customer_email` | `string` | ❌ No — **deprecated** | Kept for the old `number + customer_email` payload. Used only when `voucherCode` is not sent and `number` matches 2+ bookings: cancels the one booking whose customer email matches (case-insensitive); none or several match → `409`. Not validated, and ignored when `voucherCode` is sent or `number` matches a single booking |

### 4.2 Processing Flow

```
orderId sent?
 ├─ yes, a booking has it
 │    ├─ 1 booking ─────────────────► cancel ✅  (number / voucherCode / customer_email ignored)
 │    └─ 2+ bookings ───────────────► 409
 ├─ yes, no booking has it
 │    ├─ no number ─────────────────► 404
 │    └─ number sent ───────────────► number flow below (bookings with another orderId skipped)
 └─ no ─────────────────────────────► number flow below

number
 ├─ not found ──────────────────────► 404
 ├─ no voucherCode
 │    ├─ 1 booking ─────────────────► cancel ✅
 │    └─ 2+ bookings
 │         ├─ customer_email matches exactly 1 ► cancel ✅  (deprecated fallback)
 │         └─ otherwise ────────────► 409
 └─ voucherCode sent (1 or 2+ bookings)
      └─ match voucherCode with legs
           ├─ 0 booking ────────────► 404
           ├─ 1 booking ────────────► cancel ✅
           └─ 2+ bookings ──────────► 409
```

- Bookings that are already cancelled are not counted while another booking with the same `number` is still active. A cancelled duplicate therefore never forces a `409`.
- Each code in `voucherCode` is compared with the `voucherCode` of every leg of each candidate booking, including legs that were already cancelled.
- While another booking with the same `number` is still active, a `voucherCode` that belongs only to an already-cancelled booking returns `404` — cancelled bookings are not candidates in that case.
- Cancelling a booking that is already cancelled (and is the only booking with this `number`) returns `200` again. Leg statuses and `cancelledDate` are recalculated at that moment, so a leg can change from `"cancelled"` to `"cancelled with charge"` if it is now within the limit.

When one booking is identified:

1. The booking status becomes `"Cancelled"`, or `"Cancelled with charge"` if any leg is charged.
2. Every leg in `transferInformation.legs[]` gets its status from the same **cancel time-limit rule** as booking-complete (cancel-policy config, default 24h): a leg further than the limit gets `"cancelled"`, a leg within the limit (or in the past) gets `"cancelled with charge"`. Each leg also gets `cancelledDate` and a `cancelPolicy` snapshot: `{ "cancelLimitHours": 24, "utcOffset": 8, "nation": "Indonesia" }`. Other leg data (OPE state, `pickUpTime`) is left unchanged.
3. Only the identified booking is changed. Other bookings that share the `number` are untouched.
4. Downstream services: services **without** a supplier assignment are deactivated. For services **with** a supplier assignment, each vehicle's status is set to `"cancelled"` / `"cancelled with charge"` to match its leg, and the supplier portal record is synced.

### 4.3 Success Response

**HTTP Status: `200 OK`**

```json
{
  "status": 200,
  "message": "Booking cancelled successfully"
}
```

### 4.4 Error Responses

| Status | When |
|--------|------|
| `401`  | Token invalid or missing |
| `404`  | No booking with this `orderId` (and no `number` sent), no booking with this `number`, or `voucherCode` was sent and no leg matches it |
| `409`  | Cannot identify one booking — send `orderId`, or `voucherCode` / a more specific one (the deprecated `customer_email` did not match exactly one booking). Also when the same `orderId` is stored on 2+ active bookings (`"orderId '…' matches 2 bookings"`) |
| `422`  | Both `orderId` and `number` missing |

**`422 Unprocessable Entity`** — both `orderId` and `number` missing:

```json
{
  "status": 422,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking number or orderId is required"
  }
}
```

**`404 Not Found`** — `orderId` sent without `number`, and no booking has it:

```json
{
  "status": 404,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking with orderId '3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90' not found"
  }
}
```

**`404 Not Found`** — `number` does not exist:

```json
{
  "status": 404,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking 'TC-DPS-000011' not found"
  }
}
```

**`404 Not Found`** — `voucherCode` was sent but no leg of the booking(s) with this `number` matches it (also when `number` matches a single booking):

```json
{
  "status": 404,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "No leg of booking 'TC-DPS-000011' matches voucherCode 'WRONGCODE'"
  }
}
```

**`409 Conflict`** — `number` matches 2+ bookings and no `voucherCode` was sent:

```json
{
  "status": 409,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking 'TC-DPS-000011' matches 2 bookings. Provide voucherCode to identify which one to cancel."
  }
}
```

**`409 Conflict`** — `voucherCode` matches legs on 2+ bookings:

```json
{
  "status": 409,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking 'TC-DPS-000011' matches 2 bookings for voucherCode '7SNWFY9S'. Provide a more specific voucherCode."
  }
}
```

### 4.5 cURL Example

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
    "number": "TC-DPS-000011",
    "voucherCode": "7SNWFY9S"
  }'
```

---

## 5. HTTP Status Codes Summary

| Status Code | Scenario                                             |
|-------------|--------------------------------------------------------|
| `200`       | Success                                                |
| `202`       | booking-complete: accepted, processing delayed because the queue is full — do not resend |
| `400`       | Body is not valid JSON, or a field has the wrong type  |
| `401`       | ICS API token missing or invalid                       |
| `404`       | Booking not found (cancel: `orderId` matches nothing and no `number` sent, `number` doesn't exist, or no leg matches `voucherCode`) |
| `409`       | Cancel: `orderId` matches 2+ bookings, or `number` matches 2+ bookings and neither `voucherCode` nor the deprecated `customer_email` identifies one booking |
| `422`       | Input validation failed (missing number — cancel: both `orderId` and `number` missing —, invalid email format, `orderId` with spaces or over 100 characters, etc.), or booking-complete `number` starts with `MANUAL-` |
| `500`       | booking-complete: the booking could not be saved — resend it |

---

## 6. Full Example: arrival-and-departure (1 car each way)

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/booking-complete \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "B2024-VN-9988",
    "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
    "stopFollowUpButton": true,
    "customer_email": "nguyen.van.a@gmail.com",
    "customer_given_name": "Van A",
    "customer_surname": "Nguyen",
    "customer_phone": "+84912345678",
    "transfer_information": {
      "checkInDate": "2024-12-20",
      "checkOutDate": "2024-12-27",
      "fullname": "Nguyen Van A",
      "countryCodePhone": "+84",
      "phone": "0912345678",
      "luggage": 3,
      "oversizeLuggage": 0,
      "babyCarSeat": 1,
      "boosterSeat": 1,
      "pickUpDescription": "Hotel lobby, ground floor",
      "dropOffDescription": "International Terminal T1",
      "legs": [
        {
          "id": "11111111-2222-3333-4444-555555555555",
          "type": "arrival",
          "date": "2024-12-20",
          "time": "10:00",
          "flightNumber": "VN7201",
          "channelFareType": "DAD-AR-Z1SED",
          "adults": 2,
          "children": 1,
          "voucherCode": "7SNWFY9S",
          "pickUpTime": "10:30",
          "isInterHotel": false,
          "notes": "Guest has an 18-month-old baby"
        },
        {
          "id": "66666666-7777-8888-9999-000000000000",
          "type": "departure",
          "date": "2024-12-27",
          "time": "08:30",
          "flightNumber": "VN7202",
          "channelFareType": "DAD-DE-Z1SED",
          "adults": 2,
          "children": 1,
          "voucherCode": "CFQSAPP3",
          "pickUpTime": "05:30",
          "isInterHotel": false,
          "notes": ""
        }
      ]
    },
    "accommodation_items": [
      {
        "id": "acc-danang-2024",
        "reservation": {
          "check_in": "2024-12-20",
          "check_out": "2024-12-27",
          "hotel_info": {
            "id": "hotel-intercontinental-dn",
            "name": "InterContinental Danang Sun Peninsula",
            "geo_data": {
              "country": "Vietnam",
              "administrative_area_level_1": "Da Nang",
              "place_id": "ChIJrTLr-GyuEmsRBfy61i59si0"
            }
          }
        }
      }
    ]
  }'
```

**Response:**

```json
{
  "status": 200,
  "message": "Booking accepted for processing"
}
```

---

## 7. Example: Multiple Cars in the Same Direction

Leg count is not fixed and there is no 1:1 pairing requirement — a booking can have several legs of the same `type`. Each car is its own leg with its own `id`; only legs with a `channelFareType` get a downstream service synced.

```json
{
  "number": "7F4DA7",
  "orderId": "7c1d9e4b-2a6f-4b8d-8e3c-5f7a9b1d3e26",
  "stopFollowUpButton": true,
  "customer_email": "group@example.com",
  "customer_given_name": "Group",
  "customer_surname": "Lead",
  "customer_phone": "61400000000",
  "transfer_information": {
    "checkInDate": "2026-09-04T16:20:00",
    "checkOutDate": "2026-09-10T11:00:00",
    "fullname": "Group Lead",
    "countryCodePhone": "61",
    "phone": "400000000",
    "luggage": 6,
    "oversizeLuggage": 0,
    "babyCarSeat": 0,
    "boosterSeat": 0,
    "pickUpDescription": "Bali Denpasar",
    "dropOffDescription": "Nusa Dua Hotel",
    "legs": [
      {
        "id": "aaaaaaaa-0000-0000-0000-000000000001",
        "type": "arrival",
        "date": "2026-09-04T16:20:00",
        "time": "16:20",
        "pickUpTime": "16:50",
        "isInterHotel": false,
        "flightNumber": "NZ290",
        "adults": 3,
        "children": 0,
        "voucherCode": "K3M9XQ2A",
        "channelFareType": "DPS-AR-Z1SED",
        "pickUpDescription": "Bali Denpasar",
        "dropOffDescription": "Nusa Dua Hotel"
      },
      {
        "id": "aaaaaaaa-0000-0000-0000-000000000002",
        "type": "arrival",
        "date": "2026-09-04T16:20:00",
        "time": "16:20",
        "pickUpTime": "16:50",
        "isInterHotel": false,
        "flightNumber": "NZ290",
        "adults": 3,
        "children": 0,
        "voucherCode": "P7RT4LWB",
        "channelFareType": "DPS-AR-Z1SED",
        "pickUpDescription": "Bali Denpasar",
        "dropOffDescription": "Nusa Dua Hotel"
      },
      {
        "id": "bbbbbbbb-0000-0000-0000-000000000001",
        "type": "departure",
        "date": "2026-09-10T11:00:00",
        "time": "11:00",
        "pickUpTime": "08:00",
        "isInterHotel": false,
        "flightNumber": "NZ291",
        "adults": 3,
        "children": 0,
        "voucherCode": "D2HV8NZE",
        "channelFareType": "DPS-DE-Z1SED",
        "pickUpDescription": "Nusa Dua Hotel",
        "dropOffDescription": "Bali Denpasar"
      },
      {
        "id": "bbbbbbbb-0000-0000-0000-000000000002",
        "type": "departure",
        "date": "2026-09-10T11:00:00",
        "time": "11:00",
        "pickUpTime": "08:00",
        "isInterHotel": false,
        "flightNumber": "NZ291",
        "adults": 3,
        "children": 0,
        "voucherCode": "Q5JC6YTF",
        "channelFareType": "DPS-DE-Z1SED",
        "pickUpDescription": "Nusa Dua Hotel",
        "dropOffDescription": "Bali Denpasar"
      }
    ]
  },
  "accommodation_items": [
    {
      "id": "cccccccc-0000-0000-0000-000000000001",
      "reservation": {
        "check_in": "2026-09-04T16:20:00",
        "check_out": "2026-09-10T11:00:00",
        "hotel_info": {
          "id": "HTL-EXAMPLE-002",
          "name": "Nusa Dua Hotel",
          "geo_data": {
            "administrative_area_level_1": "Bali",
            "country": "Indonesia",
            "place_id": "ChIJexample001"
          }
        }
      }
    }
  ]
}
```

A follow-up call that cancels only the second arrival car (`aaaaaaaa-0000-0000-0000-000000000002`) simply omits that leg from `legs[]` while resending the other three — no separate cancel call is needed for a single leg.

### 7.1 Inter-hotel legs

A hotel-to-hotel transfer is sent as a normal leg with `isInterHotel: true`, per-leg `pickUpDescription` / `dropOffDescription`, and `pickupTime` as the pick-up time. `flightNumber` can be `"N/A"`.

```json
"legs": [
  {
    "id": "aaaaaaaa-0000-0000-0000-000000000002",
    "type": "arrival",
    "isInterHotel": true,
    "date": "2026-09-04T14:00:00",
    "time": "14:00",
    "flightNumber": "N/A",
    "pickupTime": "14:00",
    "adults": 3,
    "children": 0,
    "channelFareType": "DPS-AR-Z1SED",
    "voucherCode": "ICS-ABC125",
    "pickUpDescription": "Seminyak Resort",
    "dropOffDescription": "Nusa Dua Hotel",
    "notes": ""
  },
  {
    "id": "bbbbbbbb-0000-0000-0000-000000000002",
    "type": "departure",
    "isInterHotel": true,
    "date": "2026-09-10T09:00:00",
    "time": "09:00",
    "flightNumber": "N/A",
    "pickupTime": "09:00",
    "adults": 3,
    "children": 0,
    "channelFareType": "DPS-DE-Z1SED",
    "voucherCode": "ICS-ABC126",
    "pickUpDescription": "Nusa Dua Hotel",
    "dropOffDescription": "Seminyak Resort",
    "notes": ""
  }
]
```

---

## 8. Cancel Booking Example

Cancel by `orderId` (rev. 2.2, recommended). `number` + `voucherCode` are the fallback for a booking that was created before 2.2 and never received the `orderId`:

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90", "number": "B2024-VN-9988", "voucherCode": "7SNWFY9S" }'
```

Bookings created before 2.2 without an `orderId`: cancel by `number` only (works when the number belongs to one booking):

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "B2024-VN-9988" }'
```

Old payload (deprecated, still accepted) — `customer_email` only helps when the number is shared by several bookings:

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "B2024-VN-9988", "customer_email": "nguyen.van.a@gmail.com" }'
```

Cancel when the number is shared by several bookings — add a leg voucher code:

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "B2024-VN-9988", "voucherCode": "7SNWFY9S" }'
```

**Response:**

```json
{
  "status": 200,
  "message": "Booking cancelled successfully"
}
```

---

## 9. Important Notes

- **`stopFollowUpButton` must always be `true`** — the server will reject the request if the value is `false`.
- There is no `transfer_information.type` field in V2. Every leg present in `legs[]` is validated and processed independently; the booking's overall direction mix is simply whatever `type` values appear across the legs.
- **`oversizeLuggage` and `babyCarSeat`** only accept integer values `0` or `1` (not boolean `true`/`false`). `boosterSeat` accepts any non-negative integer. Same as V1.
- Send the ICS API token as `Authorization: Bearer <ics_api_token>` (see [1](#1-authentication)).
- **Every `booking-complete` call must resend the full, current set of legs.** Do not send only the legs that changed — any leg id omitted from the payload is treated as cancelled.
- Booking matching uses `number` + customer name + `customer_phone`. `customer_email` is optional and never used for matching (see [Booking matching](#booking-matching)).
- Send `legs[].voucherCode` on every leg — it is what the cancel endpoint uses to tell bookings with the same `number` apart.
- Leg `id` should be **stable and reused** across calls for the same physical leg/car — this is how the system tells "update this leg" apart from "add a new leg" and "cancel a leg by omission".
- For backward compatibility with older dashboard views and downstream sync, the system internally derives a legacy-shaped `arrival` / `departure` sub-document from the first leg of each direction. This is an internal storage detail — LE does not need to produce or consume it — but note that if a booking has multiple legs in the same direction, older dashboard views built for V1 will only display the first leg of that direction.
- V1 (`/api/IcsTransfer`) and V2 (`/api/v2/IcsTransfer`) are independent endpoints with independent processing pipelines. Choose one version per booking `number` and do not send the same booking through both.

### Vehicle Data Saved from ICS Transfer V2

When a booking is processed, the following fields from the request are persisted to each vehicle record in the downstream booking:

| Request Field                          | Vehicle Field          | Source                          |
|------------------------------------------|--------------------------|------------------------------------|
| `transfer_information.luggage`         | `luggage`              | `transferInformation`            |
| `transfer_information.oversizeLuggage` | `oversizeLuggage`      | `transferInformation`            |
| `transfer_information.babyCarSeat`     | `babyCarSeat`          | `transferInformation`            |
| `transfer_information.boosterSeat`     | `boosterSeat`          | `transferInformation`            |
| `legs[].adults`                        | `adultsCount`          | Leg document                     |
| `legs[].children`                      | `childrenCount`        | Leg document                     |
| `legs[].voucherCode`                   | `legVoucherCode`       | Leg document (per-leg voucher; root `number` still maps to `voucherCode`) |
| (resolved from leg services)           | `packageName`          | Resolved from leg services       |
| (resolved from leg services)           | `packageInternalName`  | Resolved from leg services       |
| `legs[].pickUpTime` (fallback `legs[].time`) | `pickupTime`     | Leg document — same rule for arrival and departure |
| `legs[].time`                          | `pickupTimeFlight`     | Leg document (flight time)       |
| (resolved from leg)                    | `flightInfo`           | Built from flight number + time  |
| (resolved from transfer)               | `hotelName`            | Resolved from accommodation items|
| `legs[].pickUpDescription` / `dropOffDescription` | `pickupPoint` / `dropOffPoint` | Per-leg route when present; otherwise the top-level `pickUpDescription`/`dropOffDescription` (swapped for departure legs) |
| `legs[].notes`                          | `note`                  | Leg document                     |
| `legs[].icsNotes` (rev. 2.3)           | `icsNotes`             | Leg document                     |
| `legs[].pickUpDate` (rev. 2.3)         | `pickUpDate`           | Leg document, `YYYY-MM-DD`       |
| `transfer_information.internalNotes` (rev. 2.3) | `internalNotes` | `transferInformation`            |

---

## 10. Recommended Test Scenarios

Run the scenarios in order — later scenarios depend on the state created by earlier ones. Scenarios 1–8, 13–14, 16–18 and 21–22 use booking `TEST-V21-001`; scenarios 9–10 and 15 use `TEST-V21-002`; scenario 19 uses `TEST-V21-003`.

Scenarios 1–22 omit `orderId` on purpose: they check that bookings created before 2.2 keep the 2.1 behaviour. Scenario 26 relies on the Scenario 1 booking having no `orderId`. The `orderId` scenarios are in [section 11](#11-rev-22-scenarios-orderid).

| # | Scenario | How to Test | Expected Result |
|---|----------|-------------|-----------------|
| 1 | **Create new booking** | `POST /booking-complete` with a new `number`, 1 arrival + 1 departure leg, each with a `voucherCode` | `200`. Both legs stored with `status: "confirmed"` |
| 2 | **Update a single leg** | Resend with the same `number`, name and phone, same leg `id`s; change the arrival `flightNumber` | `200`. Same booking updated, no new booking created |
| 3 | **Cancel a leg by omission** | Resend without the departure leg | `200`. Departure leg stays in `legs[]` with `"cancelled"` / `"cancelled with charge"` |
| 4 | **Reactivate a leg** | Resend both legs again (same `id`s as scenario 1) | `200`. Departure leg back to `"confirmed"` |
| 5 | **Same number, different phone** | Same `number` and name, different `customer_phone`, new leg `id`s and voucher codes | `200`. A **second** booking is created with this `number` |
| 6 | **Cancel by number only (shared number)** | `POST /webhook/cancel` with `number` only | `409` — the number now matches 2 bookings |
| 7 | **Cancel by number + voucherCode** | `POST /webhook/cancel` with `number` + a voucher code from scenario 1 | `200`. Only the scenario 1 booking is cancelled; the scenario 5 booking is untouched |
| 8 | **Cancel with wrong voucherCode** | `POST /webhook/cancel` with `number` + a code that is on no leg | `404` |
| 9 | **Inter-hotel legs** | `POST /booking-complete` with a new `number`, legs with `isInterHotel: true`, `flightNumber: "N/A"`, `pickupTime` | `200`. `isInterHotel` and `pickUpTime` stored on each leg |
| 10 | **Cancel by number only (single booking)** | `POST /webhook/cancel` with `number` of scenario 9 only | `200` |
| 11 | **Missing booking number** | `POST /webhook/cancel` with empty `number` | `422` `"Booking number is required"` |
| 12 | **Booking number does not exist** | `POST /webhook/cancel` with an unknown `number` | `404` `"Booking '<number>' not found"` |
| 13 | **customer_email optional — invalid format** | `POST /booking-complete` with `customer_email: "not-an-email"` (13a) and `"N/A"` (13b). Omitted / `null` / `""` is accepted (covered by scenario 5) | `422`, `messages.message.customer_email` = `"customer_email must be a valid email address"`. Booking unchanged |
| 14 | **Cancel with voucherCode of a cancelled booking** | `POST /webhook/cancel` with `TEST-V21-001` + `TV21AR01` (scenario 1 booking, cancelled in scenario 7) | `404` — while the scenario 5 booking is active, the cancelled booking is not a candidate |
| 15 | **Cancel an already-cancelled booking again** | `POST /webhook/cancel` with `TEST-V21-002` only (cancelled in scenario 10) | `200`. Leg statuses and `cancelledDate` recalculated |
| 16 | **Resend a cancelled booking** | Resend the Scenario 2 payload | `200`. Scenario 1 booking back to `"Confirmed"`, both legs `"confirmed"`, vehicles reactivated. Scenario 5 booking untouched |
| 17 | **Omit pickUpTime keeps the stored value** | Resend the Scenario 2 payload without `pickUpTime` on the departure leg | `200`. Departure vehicle pick-up time stays `08:00` |
| 18 | **Empty pickUpTime clears it** | Resend the Scenario 2 payload with `"pickUpTime": ""` on the departure leg | `200`. Departure vehicle pick-up time becomes `11:00` (flight time) |
| 19 | **Same customer, new number** | New `number` `TEST-V21-003`, same name and `customer_phone` as scenario 1, `checkInDate` 3 days later | `200`. Added to the scenario 1 customer as an additional booking — no new customer |
| 20 | **`MANUAL-` number rejected** | Scenario 1 payload with `number: "MANUAL-TEST-V21"` | `422` `"Manual bookings are not accepted via ICS webhook. Use SaveLeads endpoint instead."` |
| 21 | **Old payload, email matches no booking (shared number)** | `POST /webhook/cancel` with `TEST-V21-001` + `customer_email: "nobody@example.com"`, no `voucherCode` | `409` — both bookings stay active |
| 22 | **Old payload, email picks one booking (shared number)** | `POST /webhook/cancel` with `TEST-V21-001` + `customer_email: "john.smith@example.com"` (scenario 1), no `voucherCode` | `200`. Only the scenario 1 booking is cancelled; the scenario 5 booking (no email) is untouched |

---

## 10.1 Test Payloads and cURL Examples

### Scenario 1: Create New Booking

**Payload:**
```json
{
  "number": "TEST-V21-001",
  "stopFollowUpButton": true,
  "customer_email": "john.smith@example.com",
  "customer_given_name": "John",
  "customer_surname": "Smith",
  "customer_phone": "+61412345678",
  "transfer_information": {
    "checkInDate": "2026-12-15",
    "checkOutDate": "2026-12-20",
    "fullname": "John Smith",
    "countryCodePhone": "+61",
    "phone": "412345678",
    "luggage": 2,
    "oversizeLuggage": 0,
    "babyCarSeat": 0,
    "boosterSeat": 0,
    "legs": [
      {
        "id": "test-v21-001-arr-1",
        "type": "arrival",
        "date": "2026-12-15",
        "time": "14:30",
        "pickUpTime": "15:00",
        "isInterHotel": false,
        "flightNumber": "QF43",
        "channelFareType": "DPS-AR-Z1SED",
        "adults": 2,
        "children": 0,
        "voucherCode": "TV21AR01",
        "pickUpDescription": "Bali Denpasar Airport (DPS)",
        "dropOffDescription": "Nusa Dua Hotel",
        "notes": ""
      },
      {
        "id": "test-v21-001-dep-1",
        "type": "departure",
        "date": "2026-12-20",
        "time": "11:00",
        "isInterHotel": false,
        "pickUpTime": "08:00",
        "isInterHotel": false,
        "flightNumber": "QF44",
        "channelFareType": "DPS-DE-Z1SED",
        "adults": 2,
        "children": 0,
        "voucherCode": "TV21DE01",
        "pickUpDescription": "Nusa Dua Hotel",
        "dropOffDescription": "Bali Denpasar Airport (DPS)",
        "notes": ""
      }
    ]
  },
  "accommodation_items": [
    {
      "id": "test-v21-acc-1",
      "reservation": {
        "check_in": "2026-12-15",
        "check_out": "2026-12-20",
        "hotel_info": {
          "id": "HTL-TEST-001",
          "name": "Nusa Dua Hotel",
          "geo_data": {
            "country": "Indonesia",
            "administrative_area_level_1": "Bali",
            "place_id": "ChIJexample001"
          }
        }
      }
    }
  ]
}
```

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/booking-complete \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d @scenario1.json
```

> Save the payload above as `scenario1.json`. Scenarios 2–5, 9, 13 and 16–20 use the same approach with their own payload file.

**Expected Response:**
```json
{
  "status": 200,
  "message": "Booking accepted for processing"
}
```

**Expected State Change:** One booking `TEST-V21-001` with 2 legs, both `"confirmed"`. Vehicle pick-up times come from `pickUpTime`: arrival `15:00` (flight `14:30`), departure `08:00` (flight `11:00`). Both legs have `isInterHotel: false`.

---

### Scenario 2: Update a Single Leg

Resend the full Scenario 1 payload with **one change**: the arrival leg's `flightNumber` becomes `"QF45"`, `time` becomes `"16:00"` and `pickUpTime` becomes `"16:30"`. Keep `number`, `customer_given_name`, `customer_surname`, `customer_phone` and both leg `id`s unchanged.

```json
"legs": [
  {
    "id": "test-v21-001-arr-1",
    "type": "arrival",
    "date": "2026-12-15",
    "time": "16:00",
    "pickUpTime": "16:30",
    "isInterHotel": false,
    "flightNumber": "QF45",
    "channelFareType": "DPS-AR-Z1SED",
    "adults": 2,
    "children": 0,
    "voucherCode": "TV21AR01",
    "pickUpDescription": "Bali Denpasar Airport (DPS)",
    "dropOffDescription": "Nusa Dua Hotel",
    "notes": ""
  },
  {
    "id": "test-v21-001-dep-1",
    "type": "departure",
    "date": "2026-12-20",
    "time": "11:00",
    "isInterHotel": false,
    "pickUpTime": "08:00",
    "isInterHotel": false,
    "flightNumber": "QF44",
    "channelFareType": "DPS-DE-Z1SED",
    "adults": 2,
    "children": 0,
    "voucherCode": "TV21DE01",
    "pickUpDescription": "Nusa Dua Hotel",
    "dropOffDescription": "Bali Denpasar Airport (DPS)",
    "notes": ""
  }
]
```

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** The same booking is updated (matched by `number` + name + phone). Arrival leg now shows `QF45` at `16:00`, vehicle pick-up `16:30`. No second booking is created.

---

### Scenario 3: Cancel a Leg by Omission

Resend the Scenario 2 payload with **only the arrival leg** in `legs[]`:

```json
"legs": [
  {
    "id": "test-v21-001-arr-1",
    "type": "arrival",
    "date": "2026-12-15",
    "time": "16:00",
    "pickUpTime": "16:30",
    "isInterHotel": false,
    "flightNumber": "QF45",
    "channelFareType": "DPS-AR-Z1SED",
    "adults": 2,
    "children": 0,
    "voucherCode": "TV21AR01",
    "pickUpDescription": "Bali Denpasar Airport (DPS)",
    "dropOffDescription": "Nusa Dua Hotel",
    "notes": ""
  }
]
```

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** Leg `test-v21-001-dep-1` **stays in `legs[]`** with `status: "cancelled"` (more than 24h before the flight) or `"cancelled with charge"` (within 24h), plus `cancelledDate` and a `cancelPolicy` snapshot. Its vehicle is deactivated. The arrival leg is unchanged.

---

### Scenario 4: Reactivate a Leg

Resend the full Scenario 2 payload (both legs, same `id`s).

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** Leg `test-v21-001-dep-1` returns to `status: "confirmed"`.

---

### Scenario 5: Same Number, Same Name, Different Phone

Send `TEST-V21-001` again with the same customer name but a **different `customer_phone`**, new leg `id`s and new leg voucher codes:

```json
{
  "number": "TEST-V21-001",
  "stopFollowUpButton": true,
  "customer_given_name": "John",
  "customer_surname": "Smith",
  "customer_phone": "+61498765432",
  "transfer_information": {
    "checkInDate": "2026-12-15",
    "checkOutDate": "2026-12-20",
    "fullname": "John Smith",
    "countryCodePhone": "+61",
    "phone": "498765432",
    "luggage": 1,
    "oversizeLuggage": 0,
    "babyCarSeat": 0,
    "boosterSeat": 0,
    "legs": [
      {
        "id": "test-v21-001b-arr-1",
        "type": "arrival",
        "date": "2026-12-15",
        "time": "18:00",
        "pickUpTime": "18:30",
        "isInterHotel": false,
        "flightNumber": "JQ35",
        "channelFareType": "DPS-AR-Z1SED",
        "adults": 1,
        "children": 0,
        "voucherCode": "TV21AR02",
        "pickUpDescription": "Bali Denpasar Airport (DPS)",
        "dropOffDescription": "Nusa Dua Hotel"
      },
      {
        "id": "test-v21-001b-dep-1",
        "type": "departure",
        "date": "2026-12-20",
        "time": "13:00",
        "pickUpTime": "10:00",
        "isInterHotel": false,
        "flightNumber": "JQ36",
        "channelFareType": "DPS-DE-Z1SED",
        "adults": 1,
        "children": 0,
        "voucherCode": "TV21DE02",
        "pickUpDescription": "Nusa Dua Hotel",
        "dropOffDescription": "Bali Denpasar Airport (DPS)"
      }
    ]
  },
  "accommodation_items": [
    {
      "id": "test-v21-acc-2",
      "reservation": {
        "check_in": "2026-12-15",
        "check_out": "2026-12-20",
        "hotel_info": {
          "id": "HTL-TEST-001",
          "name": "Nusa Dua Hotel"
        }
      }
    }
  ]
}
```

> `customer_email` is omitted on purpose — it is optional in rev. 2.1.

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** A **second** booking is created with `number` `TEST-V21-001`. The Scenario 1 booking is untouched. `TEST-V21-001` now matches 2 bookings.

---

### Scenario 6: Cancel by Number Only — Shared Number

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V21-001" }'
```

**Expected Response (409):**
```json
{
  "status": 409,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking 'TEST-V21-001' matches 2 bookings. Provide voucherCode to identify which one to cancel."
  }
}
```

**Expected State Change:** None. Both bookings stay active.

---

### Scenario 7: Cancel by Number + voucherCode

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V21-001", "voucherCode": "TV21AR01, TV21DE01" }'
```

**Expected Response:**
```json
{
  "status": 200,
  "message": "Booking cancelled successfully"
}
```

**Expected State Change:** Only the Scenario 1 booking is cancelled. Each of its legs gets `"cancelled"` or `"cancelled with charge"` from the cancel time-limit rule, with `cancelledDate` and `cancelPolicy`. The Scenario 5 booking (voucher codes `TV21AR02`, `TV21DE02`) stays active.

---

### Scenario 8: Cancel with Wrong voucherCode

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V21-001", "voucherCode": "WRONGCODE" }'
```

**Expected Response (404):**
```json
{
  "status": 404,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "No leg of booking 'TEST-V21-001' matches voucherCode 'WRONGCODE'"
  }
}
```

**Expected State Change:** None.

---

### Scenario 9: Inter-hotel Legs

**Payload:**
```json
{
  "number": "TEST-V21-002",
  "stopFollowUpButton": true,
  "customer_email": "jane.doe@example.com",
  "customer_given_name": "Jane",
  "customer_surname": "Doe",
  "customer_phone": "+61400111222",
  "transfer_information": {
    "checkInDate": "2026-12-18",
    "checkOutDate": "2026-12-22",
    "fullname": "Jane Doe",
    "countryCodePhone": "+61",
    "phone": "400111222",
    "luggage": 2,
    "oversizeLuggage": 0,
    "babyCarSeat": 0,
    "boosterSeat": 0,
    "legs": [
      {
        "id": "test-v21-002-arr-1",
        "type": "arrival",
        "isInterHotel": true,
        "date": "2026-12-18",
        "time": "14:00",
        "flightNumber": "N/A",
        "pickupTime": "14:00",
        "channelFareType": "DPS-AR-Z1SED",
        "adults": 2,
        "children": 0,
        "voucherCode": "TV21IH01",
        "pickUpDescription": "Seminyak Resort",
        "dropOffDescription": "Nusa Dua Hotel",
        "notes": ""
      },
      {
        "id": "test-v21-002-dep-1",
        "type": "departure",
        "isInterHotel": true,
        "date": "2026-12-22",
        "time": "09:00",
        "flightNumber": "N/A",
        "pickupTime": "09:00",
        "channelFareType": "DPS-DE-Z1SED",
        "adults": 2,
        "children": 0,
        "voucherCode": "TV21IH02",
        "pickUpDescription": "Nusa Dua Hotel",
        "dropOffDescription": "Seminyak Resort",
        "notes": ""
      }
    ]
  },
  "accommodation_items": [
    {
      "id": "test-v21-acc-3",
      "reservation": {
        "check_in": "2026-12-18",
        "check_out": "2026-12-22",
        "hotel_info": {
          "id": "HTL-TEST-001",
          "name": "Nusa Dua Hotel"
        }
      }
    }
  ]
}
```

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** Booking `TEST-V21-002` with 2 legs, `isInterHotel: true` and pick-up times `14:00` / `09:00` stored on each leg. Each vehicle's pick-up point / drop-off point comes from the leg's `pickUpDescription` / `dropOffDescription`.

---

### Scenario 10: Cancel by Number Only — Single Booking

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V21-002" }'
```

**Expected Response:**
```json
{
  "status": 200,
  "message": "Booking cancelled successfully"
}
```

---

### Scenario 11: Missing Booking Number

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "" }'
```

**Expected Response (422):**
```json
{
  "status": 422,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking number is required"
  }
}
```

---

### Scenario 12: Booking Number Does Not Exist

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "NONEXISTENT" }'
```

**Expected Response (404):**
```json
{
  "status": 404,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking 'NONEXISTENT' not found"
  }
}
```

---

### Scenario 13: customer_email Optional — Invalid Format

`customer_email` is **optional** in `booking-complete` and is no longer used for matching (cancel only uses it as a deprecated fallback — scenarios 21–22). When it is sent with a value, it is still checked:

| `customer_email` sent | Result |
|-----------------------|--------|
| Field omitted, `null`, `""` or only spaces | Not checked — accepted |
| A value with exactly one `@` and text on both sides, e.g. `"john@example.com"` | Accepted. The check is basic: `"a@b"` also passes |
| Any other value, e.g. `"not-an-email"`, `"N/A"`, `"@example.com"`, `"a@@b.com"` | `422` |

> `"N/A"` is **not** treated as empty for this field (unlike `date`, `time` or `flightNumber`). To send no email, omit the field or send `null` / `""`.

Run both checks below. Both are rejected before the booking is queued, so they do not change any booking.

**13a — `"not-an-email"`:** copy `scenario1.json` to `scenario13.json` and change only `customer_email` to `"not-an-email"`.

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/booking-complete \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d @scenario13.json
```

**Expected Response (422):**
```json
{
  "status": 422,
  "error": 1,
  "messages": {
    "type": "error",
    "message": {
      "customer_email": "customer_email must be a valid email address"
    }
  }
}
```

**13b — `"N/A"`:** resend `scenario13.json` with `customer_email` set to `"N/A"`. Expected: the same `422` response.

**Expected State Change:** None for 13a and 13b. Validation runs before the booking is queued, so booking `TEST-V21-001` is not touched.

> Do not send a valid or empty email with `TEST-V21-001` here to check the accepted cases: that request would be processed and would reactivate the booking cancelled in Scenario 7 (see Scenario 16). The omitted-email case is already covered by Scenario 5.

---

### Scenario 14: Cancel with voucherCode of a Cancelled Booking

`TV21AR01` belongs to the Scenario 1 booking, which Scenario 7 cancelled. The Scenario 5 booking with the same `number` is still active, so only it is a candidate.

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V21-001", "voucherCode": "TV21AR01" }'
```

**Expected Response (404):**
```json
{
  "status": 404,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "No leg of booking 'TEST-V21-001' matches voucherCode 'TV21AR01'"
  }
}
```

**Expected State Change:** None.

---

### Scenario 15: Cancel an Already-Cancelled Booking Again

`TEST-V21-002` was cancelled in Scenario 10 and is the only booking with this `number`.

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V21-002" }'
```

**Expected Response:**
```json
{
  "status": 200,
  "message": "Booking cancelled successfully"
}
```

**Expected State Change:** The booking stays cancelled. Each leg's status is recalculated from the cancel time-limit rule at this moment and `cancelledDate` is updated.

---

### Scenario 16: Resend a Cancelled Booking

Resend the full Scenario 2 payload (`TEST-V21-001`, phone `+61412345678`, both legs). The Scenario 1 booking was cancelled in Scenario 7.

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** The Scenario 1 booking status goes back to `"Confirmed"`. Both legs are `"confirmed"` and their vehicles are reactivated. The Scenario 5 booking is untouched.

---

### Scenario 17: Omit pickUpTime — Stored Value Kept

Resend the Scenario 2 payload with the `pickUpTime` key **removed** from the departure leg `test-v21-001-dep-1`.

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** The departure vehicle pick-up time stays `08:00`; its flight time stays `11:00`.

---

### Scenario 18: Empty pickUpTime — Stored Value Cleared

Resend the Scenario 2 payload with `"pickUpTime": ""` on the departure leg `test-v21-001-dep-1`.

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** The stored pick-up time is cleared, so the departure vehicle pick-up time falls back to the flight time `11:00`.

---

### Scenario 19: Same Customer, New Number

Same customer as Scenario 1 (same name and exactly the same `customer_phone` string), new `number`, `checkInDate` within 30 days after the Scenario 1 `checkInDate`:

```json
{
  "number": "TEST-V21-003",
  "stopFollowUpButton": true,
  "customer_given_name": "John",
  "customer_surname": "Smith",
  "customer_phone": "+61412345678",
  "transfer_information": {
    "checkInDate": "2026-12-18",
    "checkOutDate": "2026-12-20",
    "fullname": "John Smith",
    "countryCodePhone": "+61",
    "phone": "412345678",
    "luggage": 1,
    "oversizeLuggage": 0,
    "babyCarSeat": 0,
    "boosterSeat": 0,
    "legs": [
      {
        "id": "test-v21-003-arr-1",
        "type": "arrival",
        "date": "2026-12-18",
        "time": "09:00",
        "pickUpTime": "09:30",
        "isInterHotel": false,
        "flightNumber": "QF47",
        "channelFareType": "DPS-AR-Z1SED",
        "adults": 1,
        "children": 0,
        "voucherCode": "TV21AR03",
        "pickUpDescription": "Bali Denpasar Airport (DPS)",
        "dropOffDescription": "Nusa Dua Hotel"
      }
    ]
  },
  "accommodation_items": [
    {
      "id": "test-v21-acc-3",
      "reservation": {
        "check_in": "2026-12-18",
        "check_out": "2026-12-20",
        "hotel_info": {
          "id": "HTL-TEST-001",
          "name": "Nusa Dua Hotel"
        }
      }
    }
  ]
}
```

**Expected Response:** `200` `"Booking accepted for processing"`

**Expected State Change:** `TEST-V21-003` is added as an additional booking to the Scenario 1 customer, which now holds `TEST-V21-001` and `TEST-V21-003`. No new customer is created. The Scenario 5 customer (different phone) is not used.

> Sending `"customer_phone": "61412345678"` (no `+`) here creates a new customer instead: this step compares the phone string as sent.

---

### Scenario 20: `MANUAL-` Number Rejected

Send the Scenario 1 payload with `"number": "MANUAL-TEST-V21"`.

**Expected Response (422):**
```json
{
  "status": 422,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Manual bookings are not accepted via ICS webhook. Use SaveLeads endpoint instead."
  }
}
```

**Expected State Change:** None.

---

### Scenario 21: Old Payload — Email Matches No Booking

Old `number + customer_email` payload (deprecated). Both `TEST-V21-001` bookings are active (scenario 1 booking reactivated in scenario 16).

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V21-001", "customer_email": "nobody@example.com" }'
```

**Expected Response (409):**
```json
{
  "status": 409,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking 'TEST-V21-001' matches 2 bookings. Provide voucherCode to identify which one to cancel."
  }
}
```

**Expected State Change:** None. Both bookings stay active.

---

### Scenario 22: Old Payload — Email Picks One Booking

**cURL:**
```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V21-001", "customer_email": "john.smith@example.com" }'
```

**Expected Response:**
```json
{
  "status": 200,
  "message": "Booking cancelled successfully"
}
```

**Expected State Change:** Only the Scenario 1 booking (customer email `john.smith@example.com`) is cancelled, same leg statuses as Scenario 7. The Scenario 5 booking was sent without `customer_email`, so it does not match and stays active.

---

## 11. Rev. 2.2 Scenarios: `orderId`

The payloads below reuse the Scenario 1 body; only the root fields that matter are shown. `...` stands for the unchanged `customer_*`, `transfer_information` and `accommodation_items`.

### Scenario 23: Create a Booking with `orderId`

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/booking-complete \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TEST-V22-001", "orderId": "11111111-aaaa-4bbb-8ccc-000000000001", "stopFollowUpButton": true, ... }'
```

**Expected:** `200`. The booking stores `orderId` `11111111-…0001`.

### Scenario 24: Same `number`, Different `orderId`, Same Customer

Send Scenario 23 again with `"orderId": "11111111-aaaa-4bbb-8ccc-000000000002"` and the same name and phone.

**Expected:** `200`. A **second** booking is created; the Scenario 23 booking is untouched. In 2.1 this request would have updated the first booking.

### Scenario 25: Re-send with `orderId`, Customer Phone Changed

Send Scenario 23 again with `"orderId": "11111111-…0001"` and a different `customer_phone`.

**Expected:** `200`. The Scenario 23 booking is updated: `orderId` + `number` identify it, so name and phone are not checked. In 2.1 a changed phone created a second booking.

### Scenario 26: Booking Created Before 2.2 Receives `orderId`

Take a booking created without `orderId` (for example Scenario 1) and send it again with the same `number`, name and phone, plus `"orderId": "11111111-…0003"`.

**Expected:** `200`. The existing booking is updated (2.1 matching) and now stores the `orderId`; later calls can identify it by `orderId`.

### Scenario 27: Cancel by `orderId` Only

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "orderId": "11111111-aaaa-4bbb-8ccc-000000000002" }'
```

**Expected:** `200`. Only the Scenario 24 booking is cancelled, although Scenario 23 shares its `number`.

### Scenario 28: Cancel with an Unknown `orderId` and a `number`

```bash
  -d '{ "orderId": "99999999-0000-4000-8000-000000000000", "number": "TEST-V21-001", "voucherCode": "<a leg voucherCode of that booking>" }'
```

**Expected:** the `orderId` matches nothing, so the 2.1 flow runs on `number` + `voucherCode` (bookings that hold another `orderId` are skipped): `200` if exactly one booking matches, otherwise `404` / `409` as in section 4.

### Scenario 29: Cancel with an Unknown `orderId` Only

```bash
  -d '{ "orderId": "99999999-0000-4000-8000-000000000000" }'
```

**Expected:** `404`, `"Booking with orderId '99999999-…' not found"`.

---

## 12. Rev. 2.3 Scenarios: ICS → LE fields

These scenarios use booking `TEST-V23-001`. The rev. 2.3 fields can be sent in `booking-complete` and can also be set by ICS staff in the Reservations dashboard (Edit Service) or the OPE supplier dashboard. Changes made by ICS staff reach LE in the booking-update push.

### Scenario 30: Create the Booking

```bash
curl -X POST https://trial-dev.tourchain.net/b2badminapi/api/v2/IcsTransfer/webhook/booking-complete \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "TEST-V23-001",
    "orderId": "c0ffee00-0000-4000-8000-000000000231",
    "stopFollowUpButton": true,
    "customer_given_name": "Test",
    "customer_surname": "V23",
    "customer_phone": "+61400000231",
    "transfer_information": {
      "fullname": "Test V23",
      "countryCodePhone": "+61",
      "phone": "400000231",
      "legs": [
        {
          "id": "aaaa1111-0000-4000-8000-000000000231",
          "type": "arrival",
          "date": "2027-01-15",
          "time": "23:40",
          "flightNumber": "QF43",
          "channelFareType": "DPS-AR-Z1VAN",
          "adults": 3,
          "children": 1,
          "voucherCode": "T23ARR01",
          "pickUpTime": "00:10",
          "pickUpDescription": "Bali Denpasar",
          "dropOffDescription": "Bali Rani Hotel",
          "notes": "Arrival late at night"
        },
        {
          "id": "bbbb2222-0000-4000-8000-000000000231",
          "type": "departure",
          "date": "2027-01-20",
          "time": "14:00",
          "flightNumber": "QF44",
          "channelFareType": "DPS-DE-Z1VAN",
          "adults": 3,
          "children": 1,
          "voucherCode": "T23DEP01",
          "pickUpTime": "11:00",
          "pickUpDescription": "Bali Rani Hotel",
          "dropOffDescription": "Bali Denpasar"
        }
      ]
    },
    "accommodation_items": [
      {
        "id": "acc-test-v23",
        "reservation": {
          "check_in": "2027-01-15",
          "check_out": "2027-01-20",
          "hotel_info": {
            "id": "hotel-bali-rani",
            "name": "Bali Rani Hotel",
            "geo_data": { "country": "Indonesia", "administrative_area_level_1": "Bali" }
          }
        }
      }
    ]
  }'
```

**Expected:** `200`. The booking has no rev. 2.3 values yet.

### Scenario 31: ICS Sets the Fields, LE Receives the Push

ICS staff open `TEST-V23-001` and set:

| Leg | Pick Up Date | Notes to Customer (`icsNotes`) |
|-----|--------------|--------------------------------|
| Arrival `T23ARR01` | 2027-01-16 (flight lands 23:40, car leaves after midnight) | `Exit B, Gate 4 – driver holds a name sign` |
| Departure `T23DEP01` | 2027-01-20 | `Driver waits at the hotel lobby` |

Internal Notes (`internalNotes`): `VIP guest, please call before pick-up`

**Expected push to LE:**

```json
{
  "orderId": "c0ffee00-0000-4000-8000-000000000231",
  "number": "TEST-V23-001",
  "voucherCode": "T23ARR01,T23DEP01",
  "transfer_information": {
    "internalNotes": "VIP guest, please call before pick-up",
    "legs": [
      {
        "id": "aaaa1111-0000-4000-8000-000000000231",
        "voucherCode": "T23ARR01",
        "icsNotes": "Exit B, Gate 4 – driver holds a name sign",
        "pickUpDate": "2027-01-16"
      },
      {
        "id": "bbbb2222-0000-4000-8000-000000000231",
        "voucherCode": "T23DEP01",
        "icsNotes": "Driver waits at the hotel lobby",
        "pickUpDate": "2027-01-20"
      }
    ]
  }
}
```

### Scenario 32: Send the rev. 2.3 Fields in `booking-complete`

Send Scenario 30 again with the same `number`, `orderId`, name and phone, and add the rev. 2.3 keys. Only the changed part of `transfer_information` is shown:

```json
"transfer_information": {
  "fullname": "Test V23",
  "countryCodePhone": "+61",
  "phone": "400000231",
  "internalNotes": "Sent by API – VIP guest",
  "legs": [
    {
      "id": "aaaa1111-0000-4000-8000-000000000231",
      "type": "arrival",
      "date": "2027-01-15",
      "time": "23:40",
      "flightNumber": "QF43",
      "channelFareType": "DPS-AR-Z1VAN",
      "adults": 3,
      "children": 1,
      "voucherCode": "T23ARR01",
      "notes": "Arrival late at night (re-sent)",
      "icsNotes": "Sent by API – Exit A, Gate 2",
      "pickUpDate": "2027-01-16"
    },
    { "...": "departure leg unchanged from Scenario 30" }
  ]
}
```

**Expected:** `200`.

- `legs[].notes`, the arrival `icsNotes` / `pickUpDate` and `internalNotes` are updated to the values sent.
- The departure leg omits the rev. 2.3 keys, so it keeps the values from Scenario 31. The stored arrival `pickUpTime` is kept because the request omits it.
- The edit history of the booking lists each changed field.
- Nothing is pushed back to LE, because LE's own webhook calls are never echoed.

### Scenario 32b: Invalid `pickUpDate`

Send Scenario 32 with `"pickUpDate": "16/01/2027"` on the arrival leg.

**Expected:** `422`, `"Leg pickUpDate must be yyyy-MM-dd or a valid ISO datetime"`. Nothing is stored.

### Scenario 33: ICS Clears a Value

ICS staff clear Notes to Customer on the arrival leg.

**Expected push to LE:**

```json
{
  "orderId": "c0ffee00-0000-4000-8000-000000000231",
  "number": "TEST-V23-001",
  "voucherCode": "T23ARR01,T23DEP01",
  "transfer_information": {
    "legs": [
      { "id": "aaaa1111-0000-4000-8000-000000000231", "voucherCode": "T23ARR01", "icsNotes": "" }
    ]
  }
}
```
