# LE transfer-updates webhook: integration guide for ICS

Nov 27, 2026 · @Eugene Moskvita

## Overview

LE accepts Tourchain's booking updates (Push 1) and transfer statuses (Push 2) on one endpoint, as described in your `LE_APP_PUSH_DATA_API.md` (2026-11-05). This guide covers only what you need on top of that contract: where to send, how to authenticate, the extra rules LE enforces, and what each response means.

| Environment | Use it for | Token |
| --- | --- | --- |
| Staging | Integration testing against LE test bookings | <https://share.1password.com/s#U47w9q9WiGAxQZOBzeixtxLAcCnebN5i0g6dOfS8--g> |
| Production | Live bookings, once staging tests pass | <https://share.1password.com/s#o8zzaqHOpMwZP7s-2uoSRBl59e5dfuFrXFZjNESNwvs> |

## Endpoint and authentication

Send every update as an HTTPS `POST` with a JSON body to:

```
POST https://<LE API host>/api/experiences/webhook/ics
Authorization: Bearer <token issued by LE>
Content-Type: application/json
```

- LE sends you the staging and production hosts and tokens through a 1Password share link. Please don't paste tokens into Slack, email or tickets.
- A missing or wrong token returns `401`, and nothing is recorded on LE's side.
- LE replies within about 10 seconds, well inside your 30-second timeout.
- Rotation: when LE rotates a token, we send the new one through 1Password first and agree the switch-over time with you.

## Payload rules

Payloads follow your contract: sparse fields, the identification keys on every call, and V2 key names. LE rejects a payload with `422` when it breaks any rule below.

| Rule | Detail | Error path on `422` |
| --- | --- | --- |
| **Pickup time travels with schedule changes** | A leg that sends `date` or `time` must also send `pickUpTime`. Your Example E (date only) is rejected as written; add the leg's pickup time. | `transfer_information.legs[i].pickUpTime` |
| `transferStatus` is sent alone | Exactly one leg, carrying only `id`, `voucherCode` and `transferStatus`, plus `number` and `customer_email` at the root. The "Full payload reference" sample mixes these, so it is rejected. | `transfer_information.legs[i].transferStatus` or `transfer_information.legs` |
| Pairs | `adults` with `children`; `countryCodePhone` with `phone` | the missing field |
| Required keys | `number` and `customer_email` at the root; `id` and `voucherCode` on every leg | the missing field |
| Dates | `YYYY-MM-DD` and a real calendar day (`2027-02-30` is rejected) | the field |
| Times | `HH:mm`, 24-hour, `00:00`–`23:59` | the field |
| Numbers | `babyCarSeat` 0 or 1; `boosterSeat` and `children` ≥ 0; `adults` ≥ 1 | the field |
| Values | `status`: `Confirmed`, `Cancelled`, `Cancelled with charge`. `transferStatus`: `confirmed`, `cancelled`, `no-show`, `go-show` | the field |
| No extra keys, no `null` | Unknown keys and `null` values are rejected | the field |

`customer_email` must always be the email LE sent you in `booking-complete`, even after an email change.

## How LE applies an update

LE finds the booking by `number` + `customer_email`, then each leg by `id`, falling back to `voucherCode`. Only the fields you send are changed, and `""` clears a value. Where LE's handling differs from your contract, the table says so.

| What you send | What LE does |
| --- | --- |
| Leg fields: date, flight time, flight number, passengers, pickup/drop-off, notes, pickup time, seats | Updated on the matching leg |
| `transferStatus` | Recorded on the leg; `no-show` alerts LE customer service |
| `status` `Confirmed` | Recorded on the booking |
| `status` `Cancelled` / `Cancelled with charge` | Recorded, and LE customer service is alerted. LE does not cancel or refund the booking automatically |
| `customer_email_update`, `fullname`, phone fields | LE customer service is alerted. LE keeps its own contact details, and later LE calls still use the original email |
| A leg LE can't match by `id` or `voucherCode` | **Differs from your step 5:** LE does not create the leg. It returns `200`, applies the rest of the payload, and alerts LE customer service |
| Booking-level `pickUpDescription`, `dropOffDescription`, `checkInDate`, `checkOutDate` | Accepted but not applied; LE takes these from the legs, so send leg-level changes |

- Sending the same update twice is safe: the second call changes nothing.
- LE does not send these changes back to you in its own V2 calls.

## Responses and retries

LE replies in your V2 format, and every code maps onto your retry table. Retry only on `5xx` or a timeout; every `4xx` is final.

| Code | Meaning | Retry? |
| --- | --- | --- |
| `200` | Update applied (including when a leg wasn't matched) | No: send the next update |
| `401` | Missing or wrong token | No: check the token |
| `404` | No booking matches `number` + `customer_email` | No: LE logs it for checking |
| `422` | Payload broke a rule; every error is listed | No: fix and resend |
| `500` / timeout | Temporary LE-side failure | Yes: your backoff; re-applying is safe |

```json
{ "status": 200, "message": "Update applied" }
```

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

`404` and `500` use the same shape as the `422` example.

## Staging test checklist

Run these against staging bookings LE created through V2 `booking-complete`, then tell us the results so we can share the production token.

- [ ] Wrong token → `401`
- [ ] Example A (booking confirmed) → `200`
- [ ] Push 1 (flight time, flight number, pickup time, baby seat) → `200`
- [ ] Push 2 (`no-show`), then Example F (`confirmed`) → `200` both times
- [ ] Examples B, C and D → `200`
- [ ] Example E as written (date only) → `422` at `legs[0].pickUpTime`; the same with `pickUpTime` added → `200`
- [ ] Unknown booking number → `404`
- [ ] Same update sent twice → `200` both times

**One question for you:** how many times do you retry after a `5xx` before stopping?
