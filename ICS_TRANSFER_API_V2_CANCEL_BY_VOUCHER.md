# ICS Transfer API V2 — Cancel Booking

## Endpoint

```
POST /api/v2/IcsTransfer/webhook/cancel
Authorization: Bearer <jwt_token>
Content-Type: application/json
```

Cancels the **whole booking**. To cancel a single leg, resend `booking-complete` without that leg.

## Request

```json
{
  "number": "TC-DPS-000011",
  "voucherCode": "7SNWFY9S,CFQSAPP3"
}
```

| Field         | Required | Description |
|---------------|----------|-------------|
| `number`      | ✅ Yes   | LE booking code (same as `booking-complete`) |
| `voucherCode` | Only if `number` matches 2+ bookings (recommended always) | Leg voucher code(s) sent in `legs[].voucherCode` (one code per leg). One code or several separated by commas. One matching code is enough. If sent, it must match a leg of the booking even when `number` matches a single booking. |

## Flow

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

## Responses

| Status | When |
|--------|------|
| `200` | Booking cancelled |
| `401` | Token invalid or missing |
| `404` | Booking not found / `voucherCode` sent but no leg matches it |
| `409` | Cannot identify one booking — send `voucherCode` (or a more specific one) |
| `422` | `number` missing |

Success:

```json
{ "status": 200, "message": "Booking cancelled successfully" }
```

Error:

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

## Example

```bash
curl -X POST https://tourchain.icstravelgroup.com/tourchain/api/v2/IcsTransfer/webhook/cancel \
  -H "Authorization: Bearer <jwt_token>" \
  -H "Content-Type: application/json" \
  -d '{ "number": "TC-DPS-000011", "voucherCode": "7SNWFY9S" }'
```
