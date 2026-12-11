# Tourchain → Luxury Escapes App: Push Data API

> **Date:** 2026-11-05 · **Updated:** 2026-12-02 (retry 3 attempts 10 s apart, max 30 updates/min, Retry resends the original payloads in order; every payload carries all booking keys Tourchain has: `orderId` when the booking has one, plus `number` and root `voucherCode`); 2026-12-01 (rev. 2.2: booking identified by `orderId` when Tourchain has it, otherwise by `number` + `voucherCode`; leg by `legs[].voucherCode`; `customer_email` is no longer sent; LE webhook rules of 2026-11-27 applied)
> **Content-Type:** `application/json`
> **Relationship to inbound V2.2:** every payload is a subset of the V2.2 `booking-complete` request, and the booking key is the same as the V2.2 `webhook/cancel` endpoint: `orderId`, or `number` + `voucherCode` for bookings that have no `orderId` (see [ICS_TRANSFER_API_V2.2_GUIDE.md](ICS_TRANSFER_API_V2.2_GUIDE.md)).
> **Q&A on LE's integration guide:** see [LE_WEBHOOK_QA_RESPONSE.md](LE_WEBHOOK_QA_RESPONSE.md).

---

## Overview

Tourchain will push two kinds of updates back to Luxury Escapes (LE). Each payload carries only the booking keys and the data that changed. The goal is to cut CS emails and calls by keeping LE's booking data in sync with what ICS operations has changed.

| Push | Triggered from | Carries |
| --- | --- | --- |
| Push 1: booking update | Reservations dashboard (Edit Service), OPE supplier dashboard, and booking confirmation | Booking confirmation status and updated transfer details |
| Push 2: transfer status | OPE supplier dashboard | Operational transfer status: confirmed (transfer done), cancelled, no-show, go-show |

**Same contract as the inbound API.** Every payload is a subset of the `booking-complete` request LE already sends us through ICS Transfer API V2.2 (`POST /api/v2/IcsTransfer/webhook/booking-complete`). It uses the same structure, key names, casing and value formats, so LE can parse it with the model it already uses to build that request.

- Root `orderId` is the same value LE sends as `orderId` in V2.2 `booking-complete` and `webhook/cancel`.
- Root `voucherCode` is not in the `booking-complete` request, but it is the same key, with the same format, that LE already sends to our `POST /api/v2/IcsTransfer/webhook/cancel` endpoint. It is sent in every payload, also when `orderId` is sent, so LE can still match the booking by `number` + `voucherCode` if it does not know the `orderId`.
- The only other keys that are not in the V2.2 requests are `customer_email_update`, `legs[].pickUpTime`, `legs[].transferStatus` and the V2.3 keys `legs[].icsNotes`, `legs[].pickUpDate` and `transfer_information.internalNotes`.
- `customer_email` is **not** sent. In V2.2 it is optional and never used to match a booking, so Tourchain may not even have one.

Re-assigning a supplier inside ICS does not trigger either push. LE only hears about changes that affect the guest.

---

## Authentication and transport

Same scheme LE already uses to call us: HTTPS `POST` with a JSON body and a Bearer token.

```
POST https://<LE API host>/api/experiences/webhook/ics
Authorization: Bearer <token issued by LE>
Content-Type: application/json
```

| Header | Value | Description |
| --- | --- | --- |
| `Authorization` | `Bearer <token issued by LE>` | Authenticates Tourchain. A missing or wrong token returns `401` |
| `Content-Type` | `application/json` | Request content type |

| Environment | Use |
| --- | --- |
| Staging | Integration testing against LE test bookings created through V2.2 `booking-complete` |
| Production | Live bookings, once the staging checklist passes |

LE shares the hosts and tokens through 1Password only. Tourchain keeps them in its secret configuration and never writes them to logs, tickets or chat. When LE rotates a token, it sends the new one through 1Password first and both sides agree the switch-over time.

**One endpoint.** Both pushes are sent to the same LE endpoint. LE tells them apart by content: only a transfer status update has `transfer_information.legs[].transferStatus`; a booking update never carries that key.

**Ordering.** Updates for the same booking are sent one at a time, in the order they happened. An update is not sent until the earlier ones for that booking have been accepted, so LE can apply them in the order received.

**Delivery.** We retry failed calls, so LE may receive the same update twice. Applying the same values again is safe (LE confirmed the second call changes nothing). Our retry policy is described under *Expected responses from LE*.

---

## Identification keys

These keys are in every payload, whether or not they changed: Tourchain sends every key it has for the booking. Nothing else is sent unless it changed.

**Why `orderId`.** One LE `number` can belong to more than one booking (two customers can share it), and `customer_email` is optional and never used for matching. `orderId` is LE's own id for the order and is unique per booking, so from rev. 2.2 it is the booking key.

**Bookings without `orderId`.** Bookings Tourchain received before rev. 2.2, and that LE has not re-sent with an `orderId` since, have no `orderId` on our side. For those, the key is `number` + `voucherCode`: the voucher codes LE gave each leg are unique to a leg, so together with `number` they identify one booking, the same rule as our `webhook/cancel` endpoint. A booking gets its `orderId` as soon as LE sends `booking-complete` with one.

#### Booking (root)

| Field | Type | When | Description |
| --- | --- | --- | --- |
| `orderId` | `string` | The booking has an `orderId` | **Booking key.** Same value as `orderId` in V2.2 `booking-complete`. When present, LE finds the booking by `orderId`; `number` and `voucherCode` are only used if no booking has this `orderId` |
| `number` | `string` | Always | LE booking number, same value as `number` in the V2.2 request. **Booking key, part 1** (with `voucherCode`), used when `orderId` is absent or matches no booking |
| `voucherCode` | `string` | Always | **Booking key, part 2** (with `number`). Every leg voucher code Tourchain holds for this booking (the codes LE sent, plus any code of a leg ICS added by hand), comma-separated, no spaces (e.g. `"5GRRSFAQ,22CAA4FZ"`). Same format as `voucherCode` in `webhook/cancel`. One matching code is enough. Sent even when no leg is in the payload |
| `customer_email_update` | `string` | Email changed | The new email. For LE CS only, never a key |

#### Leg (sent for every leg in `transfer_information.legs[]`)

| Field | Type | Description |
| --- | --- | --- |
| `voucherCode` | `string` | The leg voucher code LE sent in V2.2. **The leg key**, always present and never empty. Always one of the codes in root `voucherCode` |
| `id` | `string` | The leg `id`, for reference and as a fallback. Legs migrated from V1, or added by hand in Tourchain, have a Tourchain-generated `id` that LE does not know |

**What Tourchain never sends:**

- `customer_email`.
- A booking without `number`, or whose legs have no `voucherCode` at all (this includes bookings ICS created by hand in Tourchain, which LE has no record of).
- A leg without `voucherCode`.
- A leg that did not change. Only the changed legs are in `legs[]`.
- `null` values, or keys that are not listed in this document.

---

## How LE should read the data

Apply every payload in this order. Step 1 is the same flow as our V2.2 `webhook/cancel` endpoint.

```
orderId in the payload?
 ├─ yes
 │    ├─ booking found ────────────────────────────────► apply (steps 2–5)
 │    └─ no booking with this orderId ─► number + voucherCode below
 └─ no ─► number + voucherCode:

number
 ├─ no booking with this number ────────────────────────► 404
 └─ booking(s) found
      └─ keep those with a leg whose voucher code is in root voucherCode
           ├─ 0 bookings ────────────────────────────────► 404
           ├─ 1 booking ─────────────────────────────────► apply (steps 2–5)
           └─ 2+ bookings ───────────────────────────────► 409
```

1. **Find the booking.**
    - **`orderId` present:** the booking with this `orderId`. If no booking has it (LE does not know this `orderId`), continue with `number` + `voucherCode`.
    - **No `orderId`, or `orderId` not found:** by `number` + `voucherCode`: among the bookings with this `number`, take the one that has at least one leg whose voucher code is in root `voucherCode`.
    - **Not found: skip it.** Do not create a booking. Reply `404` and log the payload (`orderId`, `number`, `voucherCode`, time received) so CS on both sides can check it.
    - **Still 2+ bookings: skip it.** Reply `409` and log it the same way.
2. **Email change.** If `customer_email_update` is present, alert LE CS (LE keeps its own contact details).
3. **Find each leg** in `transfer_information.legs[]` by `voucherCode` within that booking. `id` may be used as a fallback.
4. **Leg not found:** do not create it. Reply `200`, apply the rest of the payload, and alert LE CS.
5. **Apply the fields.** Update only the fields present in the payload. A field that is absent stays unchanged; an empty string `""` means the value was cleared.

---

## Update semantics and value formats

Payloads are **sparse**: apart from the identification keys, a key that is present has changed and a key that is absent has not. This is the opposite of the V2.2 inbound rule for legs, so please do not reuse the V2.2 update logic as it stands.

| Rule | Outbound (this API) | Inbound V2.2 `booking-complete` |
| --- | --- | --- |
| Legs in `legs[]` | Only legs with at least one changed field | The complete set of legs |
| A leg missing from `legs[]` | Unchanged. **Never** a cancellation | Cancelled |
| A key missing from an object | Unchanged | Field is optional / defaulted |

**Resend.** When an update could not be delivered (see *Expected responses from LE*), ICS staff resend it from the Tourchain outbound log, one booking at a time (**Retry**) or every failed booking oldest first (**Retry all**). Each undelivered push is sent again with its **original payload**, in the order it was first created, so LE receives the changes in the same order they happened. If the same payload failed more than once, it is sent only once. A failed transfer status (Push 2) is not resent when a later status for that leg was already delivered.
| Empty string `""` | The value was cleared | Accepted as empty |

Fields that always travel together:

- `adults` + `children` (either changed).
- `countryCodePhone` + `phone` (either changed).
- `pickUpTime` with `date` or `time`: a leg that sends `date` or `time` always carries the leg's current `pickUpTime`. If the leg has no pickup time in Tourchain yet, its `date`/`time` change is held back until ICS sets one.

Values that fail these formats are not sent (Tourchain logs them for ICS to fix). `date`, `time` and `pickUpTime` are never sent as `""`.

**Value formats follow V2.2:**

- Dates: `"YYYY-MM-DD"`, a real calendar day (`2027-02-30` is never sent)
- Times: `"HH:mm"`, 24h, `00:00`–`23:59`, local time at the destination, as in V2.2
- `babyCarSeat`: integer `0` or `1`
- `boosterSeat`, `children`: integer ≥ 0; `adults`: integer ≥ 1
- Booking `status`: `"Confirmed"`, `"Cancelled"` or `"Cancelled with charge"`
- `transferStatus`: lowercase, as listed under Push 2

Booking-level `pickUpDescription`, `dropOffDescription`, `checkInDate` and `checkOutDate` are **not** sent: LE takes these from the legs, so Tourchain only sends leg-level changes.

---

## Push 1: booking update

`POST https://<LE API host>/api/experiences/webhook/ics`

This push is sent when someone in the Reservations dashboard or the OPE supplier dashboard saves a change to any field below, including when ICS confirms or cancels the booking there. A save that changes nothing sends nothing. Data LE itself sends through the V1/V2 webhooks (`booking-complete`, `cancel`) is never echoed back.

#### Field mapping

| Requested field | Key (V2.2 path) | Notes |
| --- | --- | --- |
| Booking confirmation | `status` | `"Confirmed"` when ICS confirms the booking. Also sent if the dashboard sets `"Cancelled"` / `"Cancelled with charge"`. LE records it and alerts CS; LE does not cancel or refund automatically |
| Travel date | `transfer_information.legs[].date` | Always with `pickUpTime` |
| Pickup location | `transfer_information.legs[].pickUpDescription` | Per leg, as in V2.2 |
| Drop-off location | `transfer_information.legs[].dropOffDescription` | Per leg, as in V2.2 |
| Total passengers | `transfer_information.legs[].adults` + `children` | V2.2 has no total field; total = adults + children |
| Phone number | `transfer_information.countryCodePhone` + `phone` | Root `customer_phone` when the customer phone changes. LE alerts CS |
| Child seat | `transfer_information.babyCarSeat`, `boosterSeat` | Integers, as in V2.2 |
| Pickup time | `transfer_information.legs[].pickUpTime` | **Not in the V2.2 request.** Time the driver will pick the guest up, set by ICS |
| Flight number | `transfer_information.legs[].flightNumber` | Plus `legs[].time` (flight time, always with `pickUpTime`) when it changes |
| Email address | `customer_email_update` | New email. LE alerts CS |
| Guest name | `transfer_information.fullname` | As in V2.2. LE alerts CS |
| Notes | `transfer_information.legs[].notes` | Per leg, as in V2.2 |
| ICS notes for the customer | `transfer_information.legs[].icsNotes` | **V2.3.** ICS information for the customer about that car (e.g. `"Exit B, Gate 4"`). `""` = cleared |
| Pickup date | `transfer_information.legs[].pickUpDate` | **V2.3.** `"YYYY-MM-DD"`, date ICS sends the car to pick the guest up. `""` = cleared |
| Internal notes for LE CS | `transfer_information.internalNotes` | **V2.3.** ICS remarks for LE customer service, whole booking. Not for the customer. `""` = cleared |

#### Request body

Every key Tourchain has for the booking is sent: `orderId` (when the booking has one), `number` and root `voucherCode`. A booking without `orderId` gets the same payload without `orderId`.

```json
{
  "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
  "number": "4BCE03",
  "voucherCode": "5GRRSFAQ,22CAA4FZ",
  "transfer_information": {
    "babyCarSeat": 1,
    "legs": [
      {
        "id": "11111111-2222-3333-4444-555555555555",
        "voucherCode": "5GRRSFAQ",
        "time": "14:05",
        "flightNumber": "QF43",
        "pickUpTime": "14:45"
      }
    ]
  }
}
```

---

## Push 2: transfer status

`POST https://<LE API host>/api/experiences/webhook/ics` (the same endpoint as Push 1)

This push is sent when ICS operations sets the outcome of a transfer leg on the OPE dashboard. It follows the V2.2 structure: the status sits on the leg it belongs to, and the payload holds one leg. Changing or re-assigning the supplier does not send this push.

#### `transferStatus` values

| Value | Meaning |
| --- | --- |
| `confirmed` | The transfer ran: the guest was picked up and carried (this is LE's "Completed"). Also sent when ICS sets a status back after a mistake |
| `cancelled` | The transfer did not run because it was cancelled |
| `no-show` | The driver was there; the guest did not come. LE alerts CS |
| `go-show` | The guest turned up for a transfer that was not planned for them, and was carried |

These are exactly the four transfer statuses ICS operations sets on the OPE dashboard, sent in lowercase. A leg with no status set yet is not pushed.

#### Request body

`transferStatus` always arrives alone: the root booking keys (`orderId` when the booking has one, `number`, `voucherCode`), then exactly one leg with only `id`, `voucherCode` and `transferStatus`.

```json
{
  "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
  "number": "4BCE03",
  "voucherCode": "5GRRSFAQ,22CAA4FZ",
  "transfer_information": {
    "legs": [
      {
        "id": "66666666-7777-8888-9999-000000000000",
        "voucherCode": "22CAA4FZ",
        "transferStatus": "no-show"
      }
    ]
  }
}
```

---

## Full payload reference (every field)

Both pushes use one endpoint. A real payload only holds the identification keys plus the fields that changed. Push 1 and Push 2 are never mixed in one payload.

### Push 1: every field

```json
{
  "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
  "number": "4BCE03",
  "voucherCode": "5GRRSFAQ,22CAA4FZ",
  "customer_email_update": "new.guest@example.com",
  "status": "Confirmed",
  "customer_phone": "+61418302099",
  "transfer_information": {
    "fullname": "Laura M. Grant",
    "countryCodePhone": "+61",
    "phone": "418302099",
    "babyCarSeat": 1,
    "boosterSeat": 1,
    "internalNotes": "Guest asked twice about the booster seat, please confirm with them.",
    "legs": [
      {
        "id": "11111111-2222-3333-4444-555555555555",
        "voucherCode": "5GRRSFAQ",
        "date": "2026-11-05",
        "time": "14:05",
        "flightNumber": "QF43",
        "pickUpTime": "14:45",
        "pickUpDate": "2026-11-05",
        "icsNotes": "Driver waits at Exit B, Gate 4 with a name sign.",
        "adults": 2,
        "children": 1,
        "pickUpDescription": "Bali Denpasar International Airport (DPS)",
        "dropOffDescription": "Merusaka Nusa Dua",
        "notes": "Guest has a 4-year-old child. Booster seat required."
      }
    ]
  }
}
```

The same Push 1 for a booking that has **no** `orderId`: `orderId` is left out, `number` + `voucherCode` identify the booking.

```json
{
  "number": "4BCE03",
  "voucherCode": "5GRRSFAQ,22CAA4FZ",
  "status": "Confirmed"
}
```

### Push 2: every field

```json
{
  "orderId": "3f2a9c1e-7b4d-4e8a-9c2f-1a5b6d7e8f90",
  "number": "4BCE03",
  "voucherCode": "5GRRSFAQ,22CAA4FZ",
  "transfer_information": {
    "legs": [
      { "id": "66666666-7777-8888-9999-000000000000", "voucherCode": "22CAA4FZ", "transferStatus": "no-show" }
    ]
  }
}
```

| Path | Type | When present |
| --- | --- | --- |
| `orderId` | `string` | The booking has an `orderId` (booking key, matched first) |
| `number` | `string` | Always (booking key, part 1, used when `orderId` is absent or unknown) |
| `voucherCode` | `string` | Always (booking key, part 2): every leg voucher code of the booking, comma-separated |
| `customer_email_update` | `string` | Email changed: the new email |
| `status` | `string` | Booking status changed to `Confirmed`, `Cancelled` or `Cancelled with charge` |
| `customer_phone` | `string` | Customer phone changed |
| `transfer_information.fullname` | `string` | Guest name changed |
| `transfer_information.countryCodePhone` | `string` | Either phone field changed (sent together with `phone`) |
| `transfer_information.phone` | `string` | Either phone field changed (sent together with `countryCodePhone`) |
| `transfer_information.babyCarSeat` | `integer` 0/1 | Baby car seat changed |
| `transfer_information.boosterSeat` | `integer` ≥ 0 | Booster seat changed |
| `transfer_information.legs[].voucherCode` | `string` | Always, for each leg sent (leg key) |
| `transfer_information.legs[].id` | `string` | Always, for each leg sent (reference / fallback) |
| `transfer_information.legs[].date` | `string` `YYYY-MM-DD` | Travel date changed (with `pickUpTime`) |
| `transfer_information.legs[].time` | `string` `HH:mm` | Flight time changed (with `pickUpTime`) |
| `transfer_information.legs[].flightNumber` | `string` | Flight number changed |
| `transfer_information.legs[].pickUpTime` | `string` `HH:mm` | Pick-up time changed, or `date`/`time` sent |
| `transfer_information.legs[].adults` | `integer` ≥ 1 | Either pax field changed (sent together with `children`) |
| `transfer_information.legs[].children` | `integer` ≥ 0 | Either pax field changed (sent together with `adults`) |
| `transfer_information.legs[].pickUpDescription` | `string` | Leg pick-up point changed |
| `transfer_information.legs[].dropOffDescription` | `string` | Leg drop-off point changed |
| `transfer_information.legs[].notes` | `string` | Leg notes changed (`""` = cleared) |
| `transfer_information.legs[].icsNotes` | `string` | V2.3: ICS notes for the customer changed (`""` = cleared) |
| `transfer_information.legs[].pickUpDate` | `string` `YYYY-MM-DD` | V2.3: pick-up date changed (`""` = cleared) |
| `transfer_information.internalNotes` | `string` | V2.3: internal notes for LE CS changed (`""` = cleared) |
| `transfer_information.legs[].transferStatus` | `string` | Push 2 only: `confirmed`, `cancelled`, `no-show` or `go-show`. Sent alone, exactly one leg per payload |

These are all the keys Tourchain can send. Any other key, and `null`, is never sent.

**`transferStatus` values.** The four transfer statuses ICS operations sets on the OPE dashboard, in lowercase:

| `transferStatus` | OPE status | Meaning for LE |
| --- | --- | --- |
| `confirmed` | Confirmed | The transfer ran: the guest was picked up and carried. This is LE's "Completed". Also sent when ICS corrects a status set by mistake |
| `cancelled` | Cancelled | The transfer did not run because it was cancelled |
| `no-show` | No-Show | The driver was there; the guest did not come |
| `go-show` | Go-Show | The guest turned up for a transfer that was not planned for them, and was carried |

`transferStatus` is not the booking `status` (`Confirmed` / `Cancelled` / `Cancelled with charge` at root level, Push 1). One is the booking's confirmation state; the other is what happened to one transfer leg on the day.

---

## Examples

Pickup time + flight change and a no-show are shown above. The cases below cover the rest.

#### A. Booking confirmed

No leg changed, so `legs[]` is not sent. Root `voucherCode` still tells LE which booking it is.

```json
{
  "number": "4BCE03",
  "voucherCode": "5GRRSFAQ,22CAA4FZ",
  "status": "Confirmed"
}
```

#### B. Email, guest name and phone changed

LE finds the booking by `number` + `voucherCode`; `customer_email_update` is the new email for LE CS.

```json
{
  "number": "4BCE03",
  "voucherCode": "5GRRSFAQ,22CAA4FZ",
  "customer_email_update": "new.guest@example.com",
  "transfer_information": {
    "fullname": "Laura M. Grant",
    "countryCodePhone": "+61",
    "phone": "418302099"
  }
}
```

#### C. Pickup point, child seat and notes changed on the OPE dashboard

```json
{
  "number": "9KD27Q",
  "voucherCode": "9QX2LM7T,22CAA4FZ",
  "transfer_information": {
    "boosterSeat": 1,
    "legs": [
      {
        "id": "66666666-7777-8888-9999-000000000000",
        "voucherCode": "22CAA4FZ",
        "pickUpDescription": "The Mulia, Nusa Dua - main lobby",
        "notes": "Guest has 1 child aged 4. Booster seat required."
      }
    ]
  }
}
```

#### D. Two departure cars, only one changed

The booking has two departure legs. Only the second car's passengers changed, so only that leg is sent. The first car is unchanged and still active. Root `voucherCode` lists both cars' codes.

```json
{
  "number": "B2024-VN-9988",
  "voucherCode": "CFQSAPP3,CFQSAPP4",
  "transfer_information": {
    "legs": [
      {
        "id": "aaaa2222-bbbb-cccc-dddd-eeeeffff0002",
        "voucherCode": "CFQSAPP4",
        "adults": 3,
        "children": 0
      }
    ]
  }
}
```

#### E. Leg migrated from V1 (Tourchain-generated id)

LE will not find this `id`; it finds the leg by `voucherCode` `7SNWFY9S`. The date change carries the leg's `pickUpTime`.

```json
{
  "number": "LE-OLD-7710",
  "voucherCode": "7SNWFY9S",
  "transfer_information": {
    "legs": [
      {
        "id": "0b9f3c1e-5d7a-4e2b-8c6f-91a2b3c4d5e6",
        "voucherCode": "7SNWFY9S",
        "date": "2026-12-20",
        "pickUpTime": "10:30"
      }
    ]
  }
}
```

#### F. Transfer status corrected

The operator set `no-show` by mistake and set the leg back to done. LE receives `confirmed`, which replaces the earlier `no-show`.

```json
{
  "number": "4BCE03",
  "voucherCode": "5GRRSFAQ,22CAA4FZ",
  "transfer_information": {
    "legs": [
      {
        "id": "66666666-7777-8888-9999-000000000000",
        "voucherCode": "22CAA4FZ",
        "transferStatus": "confirmed"
      }
    ]
  }
}
```

#### G. One number shared by two bookings

LE has two bookings with `number` `TEST-V21-001`. Only one of them has a leg with code `JS0001AA`, so LE applies the update to that booking. If the codes matched both bookings, LE would reply `409`.

```json
{
  "number": "TEST-V21-001",
  "voucherCode": "JS0001AA,JS0001BB",
  "status": "Confirmed"
}
```

#### H. Booking identified by `orderId`

The booking was received with `orderId` in V2.2. LE finds it by `orderId` alone, even if another booking shares `number` `TEST-V21-001`.

```json
{
  "orderId": "11111111-aaaa-4bbb-8ccc-000000000002",
  "number": "TEST-V21-001",
  "voucherCode": "JS0002AA",
  "transfer_information": {
    "legs": [
      {
        "id": "aaaa2222-bbbb-cccc-dddd-eeeeffff0009",
        "voucherCode": "JS0002AA",
        "pickUpTime": "09:15"
      }
    ]
  }
}
```

#### cURL

```bash
curl -X POST https://<LE API host>/api/experiences/webhook/ics \
  -H "Authorization: Bearer <token issued by LE>" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "4BCE03",
    "voucherCode": "5GRRSFAQ,22CAA4FZ",
    "status": "Confirmed"
  }'
```

---

## Expected responses from LE

LE replies in the same format our V2.2 API uses, so both sides log errors the same way. Any `2xx` counts as delivered. LE replies within about 10 seconds.

**200 OK**: update applied, including when a leg was not matched (LE alerts CS)

```json
{
  "status": 200,
  "message": "Update applied"
}
```

**422 Unprocessable Entity**: the payload broke a rule; every error is listed

```json
{
  "status": 422,
  "error": 1,
  "messages": {
    "type": "error",
    "message": {
      "transfer_information.legs[0].pickUpTime": "Required when date or time is sent"
    }
  }
}
```

**404 Not Found**: no booking matches `orderId`, nor `number` + `voucherCode`. Same body shape as 422. An unknown leg is not a 404 (see *How LE should read the data*, step 4).

**409 Conflict**: `orderId` is absent or matches no booking, and `number` + `voucherCode` still match 2+ bookings. Same body shape as 422.

**401 Unauthorized**: missing or wrong token. Nothing is recorded on LE's side.

#### Our behaviour per response

| Response | What Tourchain does |
| --- | --- |
| `2xx` | Marks the update delivered and sends the next update for that booking |
| `408`, `429`, `5xx`, timeout, connection error | Retries 10 seconds later, at most twice (3 attempts in total). Each retry sends the same payload. If all 3 fail, the booking is listed as failed for ICS staff until they resend it with **Retry** (original payload, see *Update semantics*) |
| `400`, `401`, `403`, `404`, `409`, `422` | No retry. The booking is listed as failed for ICS staff to review and resend with **Retry** |

LE treats only `5xx` and timeouts as temporary and does not return `408` or `429`, so the two policies match. Request timeout is 30 seconds. Tourchain sends at most 30 updates per minute and keeps them in order per booking.
