# ICS Transfer API V2 — Cancel Booking by `number` + `voucherCode`

> **Status: PROPOSAL — pending alignment between TourChain and LE.** Nothing in this document is live yet.
> Until both sides confirm, the current contract in `ICS_TRANSFER_API_V2_GUIDE.md` §4 (`number` + `customer_email`) stays in force.

This document replaces **§4 Cancel Transfer Booking (whole order)** of the V2 guide. Every other part of the V2 guide (booking-complete, leg update semantics, cancel time-limit rule, auth) is unchanged.

---

## 1. Why the change

The current cancel endpoint requires `customer_email` to pick the right booking when one `number` exists on more than one booking. In practice LE does not always hold the same customer email that was sent on `booking-complete`, so valid cancellations fail with `404`.

The new contract drops `customer_email` and uses data LE already owns:

- `number` — the LE booking code (same value as `number` on `booking-complete`).
- `voucherCode` — the leg voucher code(s) LE sent in `legs[].voucherCode` on `booking-complete`.

## 2. Summary of changes

| | Current (§4 of V2 guide) | Proposed |
|---|---|---|
| Identify booking by | `number` + `customer_email` | `number`, plus `voucherCode` only when `number` is ambiguous |
| `customer_email` | Required | Removed (ignored if sent) |
| `voucherCode` | — | Optional; required only when `number` matches 2+ bookings |
| `number` matches 1 booking | Cancelled only if email matches | Cancelled |
| `number` matches 2+ bookings | Pick by email | Pick by `voucherCode` against each booking's `legs[]` |
| What gets cancelled | Whole order | Whole order (unchanged) |

---

## 3. API: Cancel Transfer Booking (whole order)

### `POST /api/v2/IcsTransfer/webhook/cancel`

Cancels an entire ICS transfer order. To cancel a single leg/car, keep using `booking-complete` and omit that leg (V2 guide, Update Semantics) — `voucherCode` here identifies the booking, it does **not** select which legs to cancel.

### 3.1 Request Body (JSON)

```json
{
  "number": "TC-DPS-000011",
  "voucherCode": "7SNWFY9S,CFQSAPP3"
}
```

| Field         | Type     | Required | Description |
|---------------|----------|----------|-------------|
| `number`      | `string` | ✅ Yes   | LE booking code — the `number` sent on `booking-complete`. Exact match. |
| `voucherCode` | `string` | ⚠️ Conditional | One leg voucher code, or several separated by commas (`"code_leg1,code_leg2"`). Must be values previously sent in `legs[].voucherCode`. Not needed when `number` matches a single booking; **required** when it matches 2 or more. Sending it always is allowed and recommended. |

Format rules for `voucherCode`:

- Separator is `,` (`;` is also accepted). Spaces around each code are trimmed, empty entries are ignored.
- Comparison is case-insensitive.
- Order does not matter, and it is not necessary to list every leg — **one** code belonging to the booking is enough to identify it.

### 3.2 Matching Rules

1. Find every booking whose `number` equals the request `number`.
2. **0 bookings** → `404 Not Found`.
3. **Exactly 1 booking** → cancel it. `voucherCode` is not checked in this case (see §5, point 1).
4. **2 or more bookings**:
   1. No `voucherCode` in the request → `409 Conflict` (ambiguous, caller must send `voucherCode`).
   2. For each candidate booking, collect the voucher codes of its active legs (`transferInformation.legs[].voucherCode`, each also split on `,`).
   3. A booking **matches** if at least one request code is among its leg codes.
   4. Exactly **1** booking matches → cancel it.
   5. **0** match → `404 Not Found`.
   6. **2 or more** match (the same leg voucher code exists on several bookings, or the codes sent point to different bookings) → `409 Conflict`; nothing is cancelled.

```
number ──► candidates
             │
             ├─ 0 ─────────────────────────────► 404
             ├─ 1 ─────────────────────────────► cancel
             └─ 2+ ─► voucherCode sent?
                        ├─ no ─────────────────► 409
                        └─ yes ─► match legs[].voucherCode
                                   ├─ 0 ───────► 404
                                   ├─ 1 ───────► cancel
                                   └─ 2+ ──────► 409
```

### 3.3 Processing After a Match

Unchanged from the current V2 guide §4.2, steps 3–7:

- Booking `status = "Cancelled"`, `updatedDate = now (UTC)`.
- **Every** leg in `transferInformation.legs[]` gets `"cancelled"` or `"cancelled with charge"` by the cancel time-limit rule, plus `cancelledDate` and a `cancelPolicy` snapshot.
- Downstream services are deactivated; assigned vehicles get the matching cancel status and the supplier portal is synced.
- `LeadEditLog` and `IcsTransferLog` (action `CancelV2`) are written. The log payload now stores `number`, `voucherCode` and how the booking was matched (`number` or `number+voucherCode`).

### 3.4 Success Response

**HTTP Status: `200 OK`**

```json
{
  "status": 200,
  "message": "Booking cancelled successfully"
}
```

### 3.5 Error Responses

**`422 Unprocessable Entity`** — `number` missing or empty:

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

**`404 Not Found`** — no booking with this `number`:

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

**`409 Conflict`** — `number` matches several bookings and no `voucherCode` was sent:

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

**`404 Not Found`** — `number` matches several bookings and none has a leg with the given `voucherCode`:

```json
{
  "status": 404,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "Booking 'TC-DPS-000011' matches 2 bookings, but none has a leg with voucherCode [7SNWFY9S, CFQSAPP3]"
  }
}
```

**`409 Conflict`** — the given `voucherCode` is found on more than one of those bookings:

```json
{
  "status": 409,
  "error": 1,
  "messages": {
    "type": "error",
    "message": "voucherCode [7SNWFY9S] matches 2 bookings with number 'TC-DPS-000011'. Nothing was cancelled."
  }
}
```

### 3.6 cURL Examples

Single voucher code:

```bash
curl -X POST https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "TC-DPS-000011",
    "voucherCode": "7SNWFY9S"
  }'
```

Several legs:

```bash
curl -X POST https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "number": "TC-DPS-000011",
    "voucherCode": "7SNWFY9S,CFQSAPP3"
  }'
```

---

## 4. HTTP Status Codes Summary (cancel endpoint)

| Status Code | Scenario |
|-------------|----------|
| `200` | Booking cancelled |
| `401` | Token is invalid, expired, or missing |
| `404` | No booking with this `number`, or `number` is ambiguous and no booking has a leg with the given `voucherCode` |
| `409` | `number` is ambiguous and `voucherCode` is missing, or `voucherCode` matches more than one booking |
| `422` | `number` missing or empty |

---

## 5. Points to Confirm with LE

1. **Single match + wrong `voucherCode`.** Proposal: when `number` matches exactly one booking, cancel it even if the `voucherCode` sent does not match its legs. Alternative: when `voucherCode` is sent, always require it to match (`404` otherwise). The stricter option prevents a cancel based on stale data but fails when the leg voucher was never sent on `booking-complete`.
2. **Leg voucher codes must be present.** Disambiguation only works if LE sends `legs[].voucherCode` on every `booking-complete`. Today that field is optional. Should it become required in V2?
3. **Same `number` on several bookings with identical leg vouchers** (for example a booking resent as a duplicate). Proposal: reject with `409` and resolve manually. Alternative: cancel all of them.
4. **`customer_email` removal.** Requests that still send `customer_email` keep working (the field is ignored). Confirm LE can drop it on their side.

---

## 6. Internal Notes (TourChain)

- Handler: `modules/IcsTransfer/B2BAdmin.IcsTransfer.Application/Queries/IcsTransfer/CancelIcsTransferV2Command.cs`. The validator rule `CustomerEmail NotEmpty().EmailAddress()` must be removed, otherwise requests without email still return `422`.
- Reuse the same token parsing as booking-complete (`ParseVoucherCodeTokens` in `CreateOrUpdateIcsTransferV2Command.cs`: split on `,`/`;`, trim, case-insensitive). Comparing the whole string misses multi-value codes silently.
- Behaviour change for legacy duplicates: today, several leads with the same `number` **and** the same email are all cancelled. Under the new rules they return `409` unless `voucherCode` tells them apart (point 3 above).
- Scope every write to the matched booking (`icsBookings` element with that `number` on the matched lead), never by `number` alone, since the same `number` exists on other leads.
- V1 cancel (`/api/IcsTransfer`) is not affected.
