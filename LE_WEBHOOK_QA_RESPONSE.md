# Tourchain reply to "LE transfer-updates webhook: integration guide for ICS"

> **Date:** 2026-12-01
> **Replying to:** *LE transfer-updates webhook: integration guide for ICS* (LE, 2026-11-27)
> **Updated contract:** [LE_APP_PUSH_DATA_API.md](LE_APP_PUSH_DATA_API.md) (updated 2026-12-01)

Thank you for the guide. This document answers your question and goes through every rule and difference you raised. Each item shows what you wrote, our answer, and what changed in our contract.

---

## The main change: no more `customer_email`

Since ICS Transfer API **V2.1**, `customer_email` is optional in `booking-complete` and is no longer used to match a booking. One LE `number` can also belong to more than one booking. So Tourchain can no longer send `customer_email` as a key: we may not have one, and even when we do, it doesn't identify the booking.

From now on, every push is identified like this:

| What | Key | Notes |
| --- | --- | --- |
| Booking | root `number` + root `voucherCode` | `voucherCode` = every leg voucher code Tourchain holds for the booking (in practice, the codes LE sent in V2.1), comma-separated (e.g. `"5GRRSFAQ,22CAA4FZ"`). Same key and format as our V2.1 `webhook/cancel` endpoint. Always sent, even when the payload has no legs |
| Leg | `legs[].voucherCode` | Always present, never empty. `legs[].id` is still sent, for reference and as a fallback |
| Email | not sent | `customer_email` is never sent. `customer_email_update` stays, only to alert LE CS of a new email |

Before:

```json
{ "number": "4BCE03", "customer_email": "guest@example.com", "status": "Confirmed" }
```

Now:

```json
{ "number": "4BCE03", "voucherCode": "5GRRSFAQ,22CAA4FZ", "status": "Confirmed" }
```

**This needs a change on LE's side**, otherwise every payload is rejected with `422` (missing `customer_email`, unknown key `voucherCode`). See *Action items for LE* below.

---

## Questions and answers

### 1. Your question: how many times do you retry after a `5xx` before stopping?

**Our answer:** 28 attempts in total, over about one day. The backoff is 1 min, 5 min, 15 min, 1 h, then hourly. Each retry sends exactly the same payload. After the last attempt, the update is flagged for ICS support to review and resend by hand. While an update is retrying, later updates for the same booking wait behind it, so the order is kept.

**Contract:** already in *Expected responses from LE → Our behaviour per response*.

---

### 2. "Required keys: `number` and `customer_email` at the root; `id` and `voucherCode` on every leg"

**Our answer:** `number` stays. `customer_email` is replaced by root `voucherCode` (see *The main change*). `id` and `voucherCode` stay on every leg.

**Please change:** the required root keys become `number` + `voucherCode`, and `customer_email` is no longer required or expected.

**Contract:** *Identification keys* rewritten.

---

### 3. "`customer_email` must always be the email LE sent you in `booking-complete`, even after an email change"

**Our answer:** this no longer applies, because `customer_email` is not sent at all. Root `voucherCode` never changes when the guest's details change, so it does the job the fixed email used to do.

**Contract:** `customer_email` removed from every payload and example.

---

### 4. "LE finds the booking by `number` + `customer_email`"

**Our answer:** please find it by `number` + `voucherCode`, the same flow our V2.1 `webhook/cancel` endpoint uses:

```
number
 ├─ no booking with this number ─────────────────► 404
 └─ booking(s) found
      └─ keep those with a leg whose voucher code is in root voucherCode
           ├─ 0 bookings ─────────────────────────► 404
           ├─ 1 booking ──────────────────────────► apply the update
           └─ 2+ bookings ────────────────────────► 409
```

One matching code is enough. Root `voucherCode` lists every code we hold for the booking, so it still matches after a leg was added or removed on either side.

**New response we propose:** `409` when `number` + `voucherCode` still match 2+ bookings, with the same body shape as your `422`. We treat `409` as final (no retry) and flag it for ICS support, like `404`.

**Contract:** *How LE should read the data* step 1, *Expected responses from LE*, new Example G (shared number).

---

### 5. "…then each leg by `id`, falling back to `voucherCode`"

**Our answer:** please match by `legs[].voucherCode` first and use `id` only as a fallback. `voucherCode` is the one key that is always right: legs migrated from V1, and legs ICS added by hand, have a Tourchain-generated `id` that LE has never seen. For legs LE created, both orders give the same result, so this is a low-risk change.

**Contract:** *How LE should read the data* step 3.

---

### 6. "Pickup time travels with schedule changes. Your Example E (date only) is rejected as written"

**Our answer:** agreed. A leg that sends `date` or `time` now always carries the leg's current `pickUpTime`. If ICS has not set a pickup time yet, the `date`/`time` change is held back until it does. Example E now includes `pickUpTime`.

**Contract:** *Update semantics → Fields that always travel together*; Example E fixed.

---

### 7. "`transferStatus` is sent alone… The 'Full payload reference' sample mixes these, so it is rejected"

**Our answer:** agreed. Push 2 carries root `number` + `voucherCode` and exactly one leg with only `id`, `voucherCode` and `transferStatus`. It is never mixed with Push 1 fields. The full reference now has two separate samples.

Note that the root keys of Push 2 are now `number` + `voucherCode` instead of `number` + `customer_email`.

**Contract:** *Push 2* and *Full payload reference* split into "Push 1: every field" and "Push 2: every field".

---

### 8. "Pairs: `adults` with `children`; `countryCodePhone` with `phone`"

**Our answer:** confirmed, we always send both fields of a pair when either changes.

**Contract:** no change.

---

### 9. Dates, times and numbers (real calendar day, `00:00`–`23:59`, `babyCarSeat` 0/1, `adults` ≥ 1)

**Our answer:** aligned. We check every value before sending. A value that fails is not sent; Tourchain logs it for ICS to fix. `date`, `time` and `pickUpTime` are never sent as `""`.

**Contract:** *Value formats* updated (`adults` ≥ 1, real calendar day, `00:00`–`23:59`).

---

### 10. "No extra keys, no `null`"

**Our answer:** we never send `null`. The complete list of keys we can send is in *Full payload reference*. The only key LE has not seen in our earlier contract is root `voucherCode`. Please add it to your allowed keys.

**Contract:** *Full payload reference* lists every key; *What Tourchain never sends* updated.

---

### 11. "A leg LE can't match: LE does not create the leg. It returns `200`, applies the rest of the payload, and alerts LE customer service"

**Our answer:** accepted. We dropped our earlier request to create the leg.

**Contract:** *How LE should read the data* step 4. The "create a new leg" step and the manual-legs table were removed.

---

### 12. "Booking-level `pickUpDescription`, `dropOffDescription`, `checkInDate`, `checkOutDate`: accepted but not applied"

**Our answer:** understood. We no longer send these four booking-level fields; changes are sent at leg level only.

**Contract:** removed from *Field mapping* and *Full payload reference*.

---

### 13. "`customer_email_update`, `fullname`, phone fields: LE customer service is alerted. LE keeps its own contact details"

**Our answer:** accepted. These fields are now described as CS notifications only. `customer_email_update` is never used as a key.

**Contract:** *Identification keys* and *Field mapping* notes.

---

### 14. "`status` `Cancelled` / `Cancelled with charge`: recorded, and LE CS is alerted. LE does not cancel or refund automatically"

**Our answer:** understood and fine for us. The push is informational. A full cancellation that starts on LE's side still goes through our V2.1 `webhook/cancel` endpoint.

**Contract:** note added in *Field mapping*.

---

### 15. "Retry only on `5xx` or a timeout; every `4xx` is final"

**Our answer:** this matches our policy. We also retry `408` and `429`, but LE does not return those, so there is no conflict. `401`, `404`, `409` and `422` are final and flagged for ICS support.

**Contract:** note added under *Our behaviour per response*.

---

### 16. Endpoint, tokens, rotation, response time, idempotency, no echo

**Our answer:** acknowledged:

- We send to `POST https://<LE API host>/api/experiences/webhook/ics` with `Authorization: Bearer <token>`.
- Tokens stay in 1Password and in our secret configuration. They are never put in Slack, email, tickets or logs.
- Token rotation: we wait for the new token through 1Password and agree the switch-over time with you.
- Your ~10 s reply fits inside our 30 s timeout.
- We rely on "sending the same update twice is safe" for our retries.
- We note that LE does not echo these changes back in its V2.1 calls. We don't echo LE's V2.1 changes back either.

**Contract:** *Authentication and transport* updated with the real endpoint path, environments and token handling.

---

## Action items for LE

- [ ] Stop requiring `customer_email` at the root, and stop expecting it.
- [ ] Require root `number` + `voucherCode`, and add `voucherCode` (root) to the allowed keys.
- [ ] Find the booking by `number` + `voucherCode` (flow in item 4). Return `404` when nothing matches and `409` when 2+ bookings still match.
- [ ] Match legs by `legs[].voucherCode` first, `id` as fallback.
- [ ] In the `404` / `409` log, record `number` + `voucherCode` instead of `customer_email`.
- [ ] Confirm the changes above, then we run the staging checklist below.

---

## Staging test checklist (updated)

Your checklist, updated for the new keys and the fixed examples. All payloads below come from [LE_APP_PUSH_DATA_API.md](LE_APP_PUSH_DATA_API.md). Run against staging bookings LE created through V2.1 `booking-complete`.

| # | Test | Expected |
| --- | --- | --- |
| 1 | Wrong token | `401` |
| 2 | Example A (booking confirmed; `number` + `voucherCode`, no `customer_email`) | `200` |
| 3 | Push 1 sample (flight time, flight number, pickup time, baby seat) | `200` |
| 4 | Push 2 (`no-show`), then Example F (`confirmed`) | `200` both times |
| 5 | Examples B, C and D | `200` |
| 6 | Example E as written (date + `pickUpTime`) | `200` |
| 7 | Example E with `pickUpTime` removed by hand | `422` at `transfer_information.legs[0].pickUpTime` |
| 8 | Unknown booking `number` | `404` |
| 9 | Known `number`, root `voucherCode` that matches none of its legs | `404` |
| 10 | Example G: `number` shared by 2 bookings, `voucherCode` picks one | `200`, only that booking updated |
| 11 | Shared `number`, `voucherCode` listing codes of both bookings | `409` |
| 12 | Leg `voucherCode` and `id` both unknown, inside a known booking | `200`, the rest applied, LE CS alerted |
| 13 | Same update sent twice | `200` both times, the second changes nothing |

Once these pass, please share the production token through 1Password.
