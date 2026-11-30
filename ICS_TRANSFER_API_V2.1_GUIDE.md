# ICS Transfer API V2 - Detailed Usage Guide (rev. 2.1)

> Same endpoints as [ICS_TRANSFER_API_V2_GUIDE.md](ICS_TRANSFER_API_V2_GUIDE.md); this revision documents the updated rules.

## What changed since the previous V2 guide

| Area | Before | Now |
|------|--------|-----|
| `customer_email` (booking-complete) | Required, used to match a booking | Optional, never used for matching ([Booking matching](#booking-matching)) |
| Booking matching | Same `number` + same customer name updated the booking | Same `number` + same name **+ same phone**. Same name with a different phone creates a separate booking |
| `legs[].pickUpTime` | Used as pick-up time for departure legs only | Used for arrival and departure legs; `time` stays the flight time |
| `legs[].isInterHotel` | — | New optional flag for hotel-to-hotel legs ([7.1](#71-inter-hotel-legs)) |
| Leg absent from `legs[]` | Moved to `transferInformation.cancelledLegs[]` | Stays in `legs[]` with a cancelled status; resending the `id` reactivates it |
| Cancel endpoint | `number` + `customer_email` | `number`, plus `voucherCode` (leg voucher codes) when the number is shared by 2+ bookings; new `409` response |
| Authentication (doc correction) | Described as a login JWT (HS256, claims, expiry) | Fixed ICS API token: no claims, no expiry, `Bearer ` prefix optional ([1](#1-authentication)) |

> **Base URL:** `https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer`
> **Content-Type:** `application/json`
> **Authentication:** Bearer ICS API token (required for all endpoints)
> **Relationship to V1:** V2 is a completely independent endpoint from `api/IcsTransfer` (see [ICS_TRANSFER_API_GUIDE.md](ICS_TRANSFER_API_GUIDE.md)). It replaces the separate `arrival` / `departure` objects with a single unified `legs[]` array. A booking should be integrated through **one** version only — do not mix V1 and V2 calls for the same booking `number`.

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
        "pickUpDescription": "Danang International Airport (DAD)",
        "dropOffDescription": "InterContinental Danang Sun Peninsula",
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
        "pickUpDescription": "InterContinental Danang Sun Peninsula",
        "dropOffDescription": "Danang International Airport (DAD)",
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
}
```

---

### 2.2 Request Parameters

#### Root fields

| Field                | Type       | Required | Description                                                  |
|----------------------|------------|----------|----------------------------------------------------------------|
| `number`             | `string`   | ✅ Yes   | Booking number. e.g. `"B2024-VN-9988"`. Matches the whole order. |
| `stopFollowUpButton` | `boolean`  | ✅ Yes   | **Must be `true`**. Confirms the booking is complete            |
| `customer_email`     | `string`   | ❌ No    | Customer email. Stored on the booking but **not** used to match an existing booking. If sent, must be a valid email address |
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

---

#### Booking matching

An incoming `booking-complete` is matched to an existing booking as follows. `customer_email` is **not** part of the match:

1. A booking already stored with the same `number`, the same customer name (`customer_given_name` + `customer_surname`) **and** the same phone is updated. The phone matches when `customer_phone` (or `transfer_information.countryCodePhone` + `phone`) equals the phone stored for that customer or the phone previously sent for this booking. Only digits are compared, so `"+62 812-3456"` equals `"628123456"`.
2. Otherwise, if the same customer — same name **and** exactly the same `customer_phone` string (compared as sent, not digits only) — already has a booking whose `checkInDate` is on or before this `checkInDate` and at most 30 days earlier, this `number` is added to that customer as an additional booking.
3. Otherwise a new booking is created.

The same `number` sent with a different customer name, or with the same name but a different phone, is treated as a different customer's booking. Keep the customer's phone unchanged across re-sends of the same booking — a changed phone creates a second booking.

---

#### `accommodation_items[]`, `reservation`, `hotel_info`, `geo_data`

Identical to V1 — see the [V1 guide](ICS_TRANSFER_API_GUIDE.md#accommodation_items-array) for field tables. Unchanged in V2.

---

### 2.3 Validation Rules

| Field                                  | Rule                                                                       |
|-----------------------------------------|-----------------------------------------------------------------------------|
| `number`                                | Must not be empty                                                           |
| `stopFollowUpButton`                    | Must be `true`                                                              |
| `customer_email`                        | Optional. If provided, must be a valid email address                        |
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
curl -X POST https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer/webhook/booking-complete \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "B2024-VN-9988",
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
   - Its `status` is set by the **cancel time-limit rule** (default 24 hours, configurable via the admin cancel-policy config — see `ICS_CANCEL_POLICY_CONFIG_FE_GUIDE.md`): if the leg's `date` + `time` (in the booking country's local time, per-country UTC offset from config, default +8) is **more than the limit** away from the current time, the status is `"cancelled"`; if it is **within the limit** (or already in the past), the status is `"cancelled with charge"`. A leg with a missing/unparseable `date` gets `"cancelled"`; a missing `time` is treated as `00:00`.
   - The leg stays in `transferInformation.legs[]` with that status, a `cancelledDate` and a `cancelPolicy` snapshot of the values used for the decision: `{ "cancelLimitHours": 24, "utcOffset": 7, "nation": "Vietnam" }`. Resending the same `id` later reactivates it.
   - Its downstream service/vehicle records are deactivated (`Deactive` / `DeactiveOPE = true`).
   - This happens automatically — you do not call a separate "remove leg" endpoint. To cancel a single car/leg, simply resend the booking without that leg's `id`.

**Resending a cancelled booking.** If `booking-complete` is sent for a booking that was cancelled (by the cancel endpoint or by OPE), the booking status goes back to `"Confirmed"`. Legs present in the payload become `"confirmed"` again and their services/vehicles are reactivated; legs absent from the payload stay cancelled. Only resend a cancelled booking when it has really been rebooked.

**Leg count is not fixed.** A booking may have 1 leg, a matched arrival/departure pair, or multiple legs per direction (e.g. two arrival cars and one departure car, or vice versa). Do not assume any pairing between arrival and departure legs.

---

## 4. API: Cancel Transfer Booking (whole order)

### `POST /api/v2/IcsTransfer/webhook/cancel`

Cancels an entire ICS transfer order by booking `number`. To cancel a single leg/car, resend `booking-complete` without that leg instead (see Update Semantics above).

`voucherCode` carries one or more of the leg voucher codes you sent in `legs[].voucherCode` (each leg has one code). It is needed when the same `number` exists on more than one booking (different customers), and when it is sent it is always checked: at least one code must belong to a leg of the booking, even if `number` matches a single booking. This protects against cancelling the wrong booking when a wrong `number` is sent. `customer_email` is no longer used and is ignored if sent.

### 4.1 Request Body (JSON)

```json
{
  "number": "TC-DPS-000011",
  "voucherCode": "7SNWFY9S,CFQSAPP3"
}
```

| Field         | Type     | Required | Description |
|---------------|----------|----------|-------------|
| `number`      | `string` | ✅ Yes   | LE booking code, same value as `number` in `booking-complete`. e.g. `"TC-DPS-000011"` |
| `voucherCode` | `string` | Only if `number` matches 2+ bookings (recommended always) | One or more leg voucher codes from `legs[].voucherCode`, separated by commas (spaces allowed), e.g. `"7SNWFY9S, CFQSAPP3"`. One matching code is enough. Case-insensitive. If sent, it must match a leg of the booking even when `number` matches a single booking |

### 4.2 Processing Flow

```
number
 ├─ not found ──────────────────────► 404
 ├─ no voucherCode
 │    ├─ 1 booking ─────────────────► cancel ✅
 │    └─ 2+ bookings ───────────────► 409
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
| `404`  | No booking with this `number`, or `voucherCode` was sent and no leg matches it |
| `409`  | Cannot identify one booking — send `voucherCode`, or a more specific one |
| `422`  | `number` missing |

**`422 Unprocessable Entity`** — `number` missing:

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
curl -X POST https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{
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
| `404`       | Booking not found (cancel: `number` doesn't exist, or no leg matches `voucherCode`) |
| `409`       | Cancel: `number` matches 2+ bookings and `voucherCode` is missing or does not identify one booking |
| `422`       | Input validation failed (missing number, invalid email format, etc.), or booking-complete `number` starts with `MANUAL-` |
| `500`       | booking-complete: the booking could not be saved — resend it |

---

## 6. Full Example: arrival-and-departure (1 car each way)

```bash
curl -X POST https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer/webhook/booking-complete \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "B2024-VN-9988",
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

Cancel by `number` only (works when the number belongs to one booking):

```bash
curl -X POST https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <ics_api_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "B2024-VN-9988" }'
```

Cancel when the number is shared by several bookings — add a leg voucher code:

```bash
curl -X POST https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer/webhook/cancel \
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
- For backward compatibility with older dashboard views and downstream sync (search, task lists, realtime zone updates), the system internally derives a legacy-shaped `arrival` / `departure` sub-document from the first leg of each direction (marked `derivedFromLegs: true` in storage). This is an internal storage detail — LE does not need to produce or consume it — but note that if a booking has multiple legs in the same direction, older dashboard views built for V1 will only display the first leg of that direction.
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
| (resolved from leg services)           | `packageName`          | `ResolveVehiclePackageContext`   |
| (resolved from leg services)           | `packageInternalName`  | `ResolveVehiclePackageContext`   |
| `legs[].pickUpTime` (fallback `legs[].time`) | `pickupTime`     | Leg document — same rule for arrival and departure |
| `legs[].time`                          | `pickupTimeFlight`     | Leg document (flight time)       |
| (resolved from leg)                    | `flightInfo`           | Built from flight number + time  |
| (resolved from transfer)               | `hotelName`            | Resolved from accommodation items|
| `legs[].pickUpDescription` / `dropOffDescription` | `pickupPoint` / `dropOffPoint` | Per-leg route when present; otherwise the top-level `pickUpDescription`/`dropOffDescription` (swapped for departure legs) |
| `legs[].notes`                          | `note`                  | Leg document                     |
