---
name: vsms-messaging
description: "The message path in vsms — the eleven-state lifecycle and why Postgres decides transitions, what sendMessage does before a row exists, GSM-7 versus UCS-2 and why segment counting is a packing loop, MSISDN parsing and addressability across countries, and inbound DLR ingestion. Load when changing anything about how a message is accepted, encoded, numbered, transitioned or reported on."
---

# vsms-messaging

> **Verified against vsms `f2662c7d` (2026-10-21).** Version-sensitive claims
> below carry the date they became true — a feature on vsms's `main` may be
> absent from the tree you are editing. On an older or newer vsms, trust the
> repository over this page. See
> [VERSIONING.md](https://github.com/vaam-apps/vsms-skills/blob/main/VERSIONING.md).

## The lifecycle

Eleven states. **Rust proposes, Postgres decides** (R2): the legal edges are
rows in `message_state_transitions` and a `BEFORE UPDATE` trigger rejects
everything else with SQLSTATE `SM001`.

```text
accepted → queued → routed → submitted → delivered
                                       → undelivered → queued (retry)
                                       → uncertain
            (any) → rejected / cancelled / expired / failed
```

Terminal: `delivered`, `failed`, `expired`, `rejected`, `cancelled`.
**Terminality is data** — a terminal state has no outgoing rows, so an `UPDATE`
moving a `delivered` message anywhere raises `SM001` and aborts the transaction,
including from a migration or a `psql` session.

`cargo xtask parity` checks the table against the design doc's diagram **in both
directions**. Adding an edge is a migration with a review, not a match arm.

`references/state-machine.md` has the three edges people get wrong and the retry
schedule.

## `sendMessage`: the decision, not the delivery

Everything it does happens **before a row exists**, so a refusal is synchronous
and actionable rather than a row that sits in `queued` and is silently dropped.

Authenticate → `sms:send` → parse the recipient → classify the operator →
suppression → consent and quiet hours → encode and segment → hash under the
pepper → persist at `accepted`.

Three invariants:

- **No caller can create a message in any state but `accepted`** —
  `@default('accepted')` excludes the field from the create input entirely. That
  is the control, not a check.
- **A refusal never persists a row.**
- **`idempotencyKey` is a verbatim copy of `clientRef`.** Purging one without
  the other purges nothing.

It does **not** choose a provider — routing runs in the worker, on the
`accepted → queued` edge. And it does **not** hold a message across a
quiet-hours boundary; see `vsms-compliance` for why accept-time refusal was
chosen over deferral.

A **human caller is refused outright**: `caller_client_id` requires
`kind == "app"`, because deriving an `App` for a human has no design yet. That
is why the console's composer is one of only two places that still uses the
machine credential.

## Encoding: never divide

> A GSM-7 escape pair or a UTF-16 surrogate pair must not straddle a segment
> boundary.

```text
152 × "a" + "€" + 152 × "a"  = 306 septets
306.div_ceil(153)            = 2   ← wrong
analyse(...).segments        = 3   ← the escape pair cannot start at 153
```

**Never compute a segment count by division anywhere in this codebase.**

And: **most uppercase accented vowels are not in GSM-7 even though the lowercase
forms are** (`à` is one septet, `À` is not; only `É` made the default alphabet).
A body that is one segment in sentence case becomes UCS-2 when upper-cased —
which is exactly what a shouty confirmation code does.

`normalise` runs unconditionally and only touches typographically identical
characters (`’ → '`). `transliterate_to_gsm7` is opt-in per app and is
**perceptible** (`ç → c`) — it must never run by default.

## Numbers: addressability, not mobility

`sms-msisdn` is backed by libphonenumber metadata. **Cameroon is still the
default** — `parse` and `parse_mobile` default to `CM`.

`parse_mobile` accepts `Mobile | FixedLineOrMobile`. A `Mobile`-only check
**rejects every US and Canadian number**, because the NANP does not encode the
distinction at all. Cameroon is unaffected: CM metadata still returns
`FixedLine` for `2xx`.

Operator classification is **advisory only**. Number portability means prefix
routing must never be load-bearing, and libphonenumber ships no carrier mapper —
so `operator` is honestly `unknown` for foreign traffic. See
`vsms-multi-country` before touching any of this.

`references/encoding-and-numbers.md` has the Cameroon-specific facts worth
keeping and the masking rules.

## DLR ingestion

`POST /dlr/{providerKey}` is a **raw axum route** — a provider webhook carries
no bearer token. Match on `providerMessageRef`, falling back to
`providerMessageRefAlt`; write a `DeliveryReceipt`; drive the transition.

- **A retryable failure arriving while a message is `uncertain` must land in
  `failed`** — `uncertain → undelivered` is not a legal edge.
- ~~**No signature verification exists** for any provider.~~ **Corrected
  2026-10-21:** `aws_sms` authenticates every callback (Amazon SNS signs each
  delivery); `orange_cm` and `mtn_cm` still do not, because neither documents a
  scheme. The gateway calls `SmsProvider::authenticate_callback` before parsing
  anything (`vsms-providers`, `vsms-aws-sms`). `RawCallback` still preserves exact
  bytes so a scheme can be added against stored evidence.
- **Response semantics:** `403` when authentication refuses the call (nothing
  parsed or stored), `200` for an authentic handshake with no delivery update, `503`
  when the check could not run, `400` for a body `parse_dlr` cannot read, and
  `200 OK` on a successful ingest — not `202`, which is the _send_ endpoint's rule.
  A `404` means only that no adapter is configured under that key.
- **A receipt proposes a transition only when it is a legal edge from the
  message's current state, for every provider** (2026-10-21).
  `next_state(current, outcome)` returns `None` for pre-submit and terminal states
  and for a same-state repeat. A late receipt — a `delivered` arriving after
  `expire_stale` has already made the message `expired`, as AWS's can up to 72
  hours on — is still recorded as a `DeliveryReceipt` but changes nothing. Before
  this it proposed `expired → delivered`, the trigger raised `SM001`, and the
  `sms_sm001_total` alert counted a non-fault. **`SM001` must mean a bug.**
- A DLR **can arrive before the submit response is persisted**, at which instant
  neither reference is set, so it is silently dropped and the message reaches a
  terminal state via `expire_stale`. Not stuck, not wrongly `delivered`. The
  chaos suite schedules that race on purpose.

## Delivery lookup without the body (checked against vsms `aecdc9f`, 2026-12-03)

`lookupDeliveryStatus` (`sms-api` `delivery_status.md`), gated on `delivery:read`,
answers "did this message arrive?" for someone who may not read the message. Its
answer, `DeliveryStatus`, is a type of its own: masked recipient, lifecycle
timestamps, state and newest receipt, and **no body, `bodyHash`, `msisdnHash`,
cost, `stateReason`, `clientRef`, provider refs or raw receipt**; a test reads
`schemas/vsms.cstack` for each of those names. Exactly one key per call:
`messageId`, `clientRef` or `msisdn`. A number is looked up by equality on
`msisdnHash` only, so the procedure cannot list numbers, and **only unpurged rows
inside the last 90 days** match a number, so a lookup cannot link a plain
number to purged history.
