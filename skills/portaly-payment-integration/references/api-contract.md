# API Contract (Integration-Scope Subset)

This is the contract subset available to an **integration-scope** Portaly Payment API key (`pcs_test_itg_…` / `pcs_live_itg_…`). It covers only what these keys can do: read plans and orders, create checkout sessions, verify payment/refund callbacks, and optionally drive subscriber self-service. Refund initiation plus plan, merchant config, and discount code **write** endpoints are out of scope and called out below so you do not waste time debugging a 403.

## Use This Reference For

- reading active subscription plans at runtime
- third-party checkout session creation
- session query and reconciliation
- signed callback verification
- subscriber self-service subscription actions (cancel, resume, portal)
- order query and refund-outcome reconciliation
- rate limiting behavior and retry handling
- skill version reporting

For anything about creating/editing plans, merchant branding, or discount codes, stop — that's the merchant's job in the Portaly dashboard, not this key's job (see Guardrails in `SKILL.md`).

## Bearer Auth

- Header:
  - `Authorization: Bearer {pcs_test_itg_… or pcs_live_itg_… key}`
- Host:
  - `https://portaly.ai` (default), overridable via the `PORTALY_API_HOST` environment variable
  - `const PORTALY_API_HOST = process.env.PORTALY_API_HOST || 'https://portaly.ai'`
- Notes:
  - the key is tied to one `profileId` (the merchant's Portaly account)
  - each key has a fixed `mode` (`live` or `test`) — live keys start with `pcs_live_itg_`, test keys start with `pcs_test_itg_`
  - each key has a fixed **scope** — this contract assumes `integration` scope. The authoritative scope is stored server-side against the key, not just the prefix.
  - mode is derived from the key; it is not passed per-request
  - **integration-scope keys are checkout-only.** They can read plans, create checkout sessions, query sessions/subscriptions/orders, and drive cancel/resume/portal-session. Calls to refund, manual checkout completion, plan, merchant config, or discount-code **write** endpoints return `403 KEY_SCOPE_FORBIDDEN` — see "Out of Scope" below.
  - a key for a Payment product the merchant has **closed** returns `403 MERCHANT_INACTIVE` on every endpoint here except the ones that wind down what was already sold: `GET /checkout-sessions/{sessionId}`, `GET /subscriptions`, `GET /subscriptions/{subscriptionId}`, `POST /subscriptions/{subscriptionId}/cancel`, `GET /orders`, `GET /orders/{orderId}` and `POST /portal-sessions` keep working, so a checkout started before the close can still be fulfilled and subscribers can still be looked up and canceled. Resuming a subscription is refused. To keep selling, the merchant creates a key under a product that is still open, and whoever holds it replaces the value in `.env` (or the secret manager) themselves.

## Read Subscription Plans

Use this at **runtime**, every time you need to render a plan list or a pay button. Never cache plan data into your build output — the merchant can add, reprice, or archive plans at any time in the Portaly dashboard, and your app must reflect that on the next load.

- Endpoint:
  - `GET /api/creator-subscription/plans`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
- Query parameters:
  - `status`: optional, `active` | `inactive` | `all`. Defaults to `all` when omitted. An invalid value returns `400 INVALID_STATUS_FILTER`.
  - Pass `?status=active` when rendering a plan-selection UI — only an `active` plan should ever get a pay button. A checkout session for an `inactive` plan is rejected with `422 PLAN_INACTIVE` (see Session Creation below).
- Response fields (per plan):
  - `data[].id`
  - `data[].profileId`
  - `data[].name`
  - `data[].description`
  - `data[].amount` — the actual chargeable amount; always use this for checkout math
  - `data[].currency`
  - `data[].billingPeriod` (`monthly` | `yearly` | `one-time`)
  - `data[].pricingType` (`fixed` | `dynamic`)
  - `data[].status` (`active` | `inactive`)
  - `data[].merchantPlanId`
  - `data[].imageUrl` — resolved public image URL, or `null`
  - `data[].collectPhone` — whether the hosted checkout asks the buyer for a mobile number and refuses the payment without one. On by default for plans created from 2026-09 onwards; the merchant turns it on or off per plan in their dashboard, and it is absent on older plans, which don't ask. You pass nothing at session creation — just expect `customerPhone` on the completed callback when it is `true`.
  - `data[].termsOfService` — the merchant's terms of service for this plan, set in their dashboard. Merchant-authored HTML — sanitize before rendering if you display it yourself. When non-empty, the hosted checkout shows the terms and requires the buyer to tick agreement before paying. Empty or absent when the plan has no terms **or the merchant switched them off** — there is no separate on/off field to read, so treat empty as "no terms step on this checkout". Display-only for you: you send nothing for it, and the callback carries no consent field (a `completed` session implies acceptance).
  - `data[].listPrice` — optional display-only reference ("原價"). Show it struck-through next to `amount` **only when `listPrice > amount`**. It is never charged — `amount` is the sole source of truth for checkout.
  - `data[].wavePricing` — `null`, or the merchant's running scheduled price increase ("波段優惠"): the price starts low and steps up at a fixed interval until the campaign ends, capped at `amount`. One-time fixed-price plans only. When non-null it carries:
    - `price` — what checkout charges **right now**. Display this instead of `amount`.
    - `priceEndsAt` — ISO 8601; when this price steps up. Use it as the countdown target and refetch the plan once it passes.
    - `nextPrice` — the price after `priceEndsAt` (equals `amount` on the last segment).
    - `campaignEndsAt` — ISO 8601; when the campaign ends and the price returns to `amount`.
  - `data[].externalInformationUrl`
  - `data[].createdAt`
  - `data[].updatedAt`

```js
const PORTALY_API_HOST = process.env.PORTALY_API_HOST || "https://portaly.ai";

const res = await fetch(
  `${PORTALY_API_HOST}/api/creator-subscription/plans?status=active`,
  { headers: { authorization: `Bearer ${process.env.PORTALY_API_KEY}` } }
);
const { data: plans } = await res.json();

// Render: name, the current price (wavePricing?.price ?? amount), imageUrl, billingPeriod,
// and a struck-through listPrice when it is higher. Only show a pay button when
// plan.status === 'active'.
const currentPrice = (plan) => plan.wavePricing?.price ?? plan.amount;
```

## Session Creation

Use this when the buyer is ready to go to Portaly hosted checkout.

- Endpoint:
  - `POST /api/creator-subscription/checkout-sessions`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
  - `Content-Type: application/json`
- Request fields:
  - `planId`: required, Portaly plan id
  - `amount`: **required** for dynamic pricing plans, a whole number between 60 and 100,000 TWD inclusive (same range in test and live mode, checked before any discount is applied). A whole number above zero but outside the range returns `422 PLAN_AMOUNT_OUT_OF_RANGE`; leaving `amount` out, or sending zero, a negative number, or a fraction, returns a `400` with no `code`. Fixed pricing plans charge the plan price and ignore `amount`, so leave it out there
  - `callbackUrl`: merchant callback endpoint, **must use HTTPS**. Receives `creator_subscription.checkout.completed`, and — unless `subscriptionCallbackUrl` is set — the recurring renewal and lifecycle callbacks too
  - `subscriptionCallbackUrl`: optional. When set, recurring renewal/lifecycle callbacks go here instead; falls back to `callbackUrl` when empty
  - `successRedirectUrl`: optional merchant success page
  - `cancelRedirectUrl`: optional. The way back to your site when the buyer cannot finish on Portaly's hosted pages: the session expired (30 minutes after creation), the plan is no longer available, or a live-mode payment failed. There is no cancel button. The expired screen only shows its button for an `http://` / `https://` URL; without one it tells the buyer to return to your site. The old session cannot be reused, so point this at a page that creates a new session (such as your pricing page), not a static "cancelled" page.
  - `merchantOrderNumber`: optional merchant-side order id
  - `metadata`: optional string-keyed extra context. **Echoed into the signed callback body. The Python/Go v1 adapters fail closed on any key outside the committed signing whitelist (see the Signed Callback section) — notably every ad identifier, so keep those in your own store instead.**
  - `discountCode`: optional. When provided, Portaly validates and applies the discount up front. **Do not create or manage discount codes yourself** — the merchant issues codes in the Portaly dashboard; you only ever pass a code a buyer typed in, verbatim, to this field.
  - `customerEmail`: optional pre-known buyer email, pre-filled on the hosted checkout page. On its own it is informational only — the buyer still confirms it with an emailed verification code, and that confirmed email is the one used to enforce a discount code's per-customer redemption cap. Send `emailVerified: true` alongside it to skip that code.
  - `customerName`: optional. The buyer's name from your own system, pre-filled on the hosted checkout page so they need not retype it. Still editable by the buyer; the name they submit is what lands on the order and invoice. Max 100 chars; control and formatting characters are stripped.
  - `emailVerified`: optional boolean. Set to `true` to declare that **you** have already verified `customerEmail` in your own product — the buyer then skips the emailed verification code entirely. Ignored unless `customerEmail` is also present and non-blank. Only accepted on this API-key-authenticated create call; every request the buyer's browser can make silently drops the field (no error is returned, so there is nothing to handle — it simply has no effect). Never pass it from front-end code. The email field is rendered read-only at checkout, because a buyer editing it would invalidate your declaration. Portaly verifies that the declaration came from you, not that the mailbox is real — accuracy is your responsibility.
  - `profitSharingId`: optional. The referral code a buyer arrived with when the merchant runs buyer promotion on a plan — the `ps` value from the promotion link, which **your server** reads from its own cookie. Only accepted on this API-key-authenticated create call; a request the buyer's browser can make must never carry it, or anyone could claim someone else's sale. 1–64 characters. **Omit the field entirely when you have no cookie value — an empty string is a validation error (`400`), not a silent ignore.** An unknown, disabled, or mismatched code *is* silently ignored and the checkout still completes. You never create these codes — the merchant's buyers get them from Portaly.

If your users already sign in to your product, send all three (`customerEmail`, `customerName`, `emailVerified: true`) — the buyer then lands on checkout with nothing to fill in but payment details.

Request body (fixed pricing plan):

```json
{
  "planId": "plan_123",
  "callbackUrl": "https://merchant.example/api/portaly/callback",
  "successRedirectUrl": "https://merchant.example/success",
  "cancelRedirectUrl": "https://merchant.example/pricing",
  "merchantOrderNumber": "order_001",
  "customerEmail": "buyer@example.com",
  "customerName": "Mary Smith-Jones",
  "emailVerified": true,
  "profitSharingId": "a1b2c3d4",
  "metadata": { "source": "web" }
}
```

- Response fields:
  - `data.sessionId`: Portaly checkout session id
  - `data.status`: initial status, usually `checkout_ready`
  - `data.checkoutUrl`: URL to redirect the buyer to — treat as authoritative, never reconstruct it
  - `data.checkoutToken`: server-side token for manual completion (rare)
  - `data.expiresAt`: session expiry timestamp
  - `data.amount`: the amount the buyer will be charged — the **post-discount** total (`appliedDiscount.finalAmount`) when a discount applied, otherwise the plan's `amount`
  - `data.appliedDiscount?`: present when the `discountCode` you passed was applied. Shape: `{ codeId, code, rule, originalAmount, discountedAmount, finalAmount, source: 'manual' }`. When present, `data.amount` is the **post-discount** amount.

```json
{
  "data": {
    "sessionId": "session_123",
    "status": "checkout_ready",
    "checkoutUrl": "https://portaly.ai/checkout/subscription/session_123",
    "checkoutToken": "hex_token",
    "expiresAt": "2026-03-20T12:30:00.000Z"
  }
}
```

- Integration notes:
  - current implementation contract: `subscriptionId === checkoutSessionId === sessionId`
  - for recurring subscriptions, persist `sessionId` as the subscription identifier used by cancel/resume/portal APIs
  - `POST /checkout-sessions` is **not** subject to rate limiting (nor is `POST /portal-sessions`)

### Error responses

Every failure returns `{ "error": string }`; business-rule failures also include a stable `{ "code": string }` — branch on `code`, not the `error` text (copy may change). Always check `response.ok` before reading `result.data`.

| HTTP | `code` | When | Handle as |
| --- | --- | --- | --- |
| 422 | `PLAN_INACTIVE` | The plan was archived by the merchant between page load and checkout. | Friendly "this plan is no longer available" message. Re-fetch `GET /plans?status=active` and re-render. Do not retry the same call. |
| 404 | `PLAN_NOT_FOUND` | `planId` does not exist for this merchant. | Misconfiguration (or the plan was removed) — log it. Recover like `PLAN_INACTIVE`: re-fetch `GET /plans?status=active`, re-render, and prompt the user to pick an available plan. Don't show the buyer a raw payment error; don't retry the same `planId`. |
| 422 | `PLAN_AMOUNT_OUT_OF_RANGE` | The price is outside 60–100,000 TWD. Dynamic pricing plan: the `amount` you sent. Fixed pricing plan: the price stored on the plan, so it has stopped taking new buyers (existing subscriptions keep renewing) and sending an `amount` changes nothing. | Dynamic: "Please enter an amount between NT$60 and NT$100,000." Create the session again with the corrected `amount`. Fixed: "This plan is not available right now." Tell the merchant to adjust the plan's price in the Portaly dashboard. Do not retry the same request. |
| 400 | `INVALID_DISCOUNT_CODE` | The buyer-entered `discountCode` is invalid (see `reason`). | "That discount code can't be applied." Let them retry without it. |
| 400 | `PER_CUSTOMER_LIMIT_REACHED` | The buyer-entered `discountCode` has hit its per-customer redemption cap for this buyer. | "That discount code can't be applied." Let them proceed without it — don't retry the same code for the same buyer. |
| 400 | _(none)_ | Dynamic pricing plan called without an `amount`, or with one that is zero, negative, or not a whole number; or malformed body. | Misconfiguration — log it; fix the request. |
| 403 | `KEY_SCOPE_FORBIDDEN` | You called refund, manual checkout completion, or a plan/config/discount **write** endpoint with this key. | This should not happen from a correctly-scoped integration — see "Out of Scope" below. Do not retry or attempt a workaround; ask the merchant to use the authorized path. |
| 403 | `MERCHANT_INACTIVE` | The plan belongs to a Payment product the merchant has closed. | Never surface the code to the buyer. Tell the merchant the product is closed; they create a key under an open one and replace the value in `.env` themselves. Don't retry. |
| 401 | _(none)_ | Missing/invalid bearer token. | Server-side key problem — never surface to the buyer. |

A best-practice plan-selection UI never shows a pay button for a plan that isn't `status: "active"` (query `GET …/plans?status=active` first), so `PLAN_INACTIVE` should only ever fire on a race.

## Session Query

- Endpoint:
  - `GET /api/creator-subscription/checkout-sessions/{sessionId}`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
- Useful response fields (this endpoint returns the **nested** checkout-session object, not the flat callback payload): `status`, `merchantOrderNumber`, `amount`, `billingPeriod`, `appliedDiscount`, `customer.name`, `customer.email`, `customer.phone`, `collectPhone`, `termsOfService`, `termsOfServiceHtml`, `plan.{id, name, amount, currency, status}`, `expiresAt`, `createdAt`, `updatedAt`
- `customer.phone` is the mobile number the buyer typed at checkout — empty until they submit, and empty when nothing was collected. It is collected only when the plan's `collectPhone` is on.
- `termsOfService` is the terms copied from the plan when the session was created (merchant-authored HTML; empty string when none). The same response carries `termsOfServiceHtml`, a server-sanitized version safe to render as-is — prefer it if you display the terms. A session cannot reach `completed` without the buyer accepting them, so there is no separate consent flag to read.
- There is **no** flat `customerEmail`, no `metadata`, and no `completedAt` on this response — the buyer email is `customer.email`, and completion time is only carried by the checkout callback's `completedAt`, not by this query. Read the buyer email as `data.customer.email`.
- Common uses: status pages, reconciliation of one known `sessionId`, callback retry fallback (abandoned or expired sessions fire no callback; only `checkout.completed` / `checkout.failed` exist). For **bulk retrieval** — abandoned carts, declined first charges, periodic audits — use the list endpoint below instead.

## Session List

- Endpoint:
  - `GET /api/creator-subscription/checkout-sessions`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}` (`read`-tier rate limit, 120/minute)
- Query parameters (all optional):
  - `outcome` — comma-separated subset of `completed`, `failed`, `abandoned`, `pending` (`pending` = still in progress: not yet expired, or handed to the payment provider and inside the grace period below). Unknown values are rejected with 400. Example: `outcome=failed,abandoned`.
  - `startDate` / `endDate` — filter by `createdAt`. A bare `YYYY-MM-DD` is read as a Taipei (UTC+8) calendar day; a datetime without a timezone offset is also read as Taipei. Include `Z` or `±HH:MM` to use the value as given. Same rules as `GET /orders`.
  - `limit` — 1–200, defaults to 50.
  - `startAfter` — cursor from the previous page's `pagination.nextCursor`.
- Scope: pinned to the integration key's `profileId` + `mode`. A `pcs_test_itg_` key never sees live sessions and vice versa.
- Response: `{ data: SessionListItem[], pagination: { hasMore, nextCursor, count } }`. Each `SessionListItem` is a **flat summary** — not the hydrated single-session shape; optional fields with no value are `null` — with `sessionId`, `outcome`, `status`, `mode`, `planId`, `planName`, `amount`, `currency`, `merchantOrderNumber`, `customerName`, `customerEmail`, `customerPhone`, `metadata` (your keys plus bookkeeping keys Portaly writes during checkout, such as `paymentMethod`, `paymentReference`, `failureReason`; card secrets stripped — read only the keys you set), `failureReason`, `paymentCanceled`, `paymentSubmitted`, `createdAt`, `updatedAt`, `expiresAt`.
- Why this endpoint exists: `GET /orders` only returns records that settled, and `creator_subscription.checkout.failed` only fires when a payment attempt fails (a decline, or the buyer canceling on the 91APP page) — not when the buyer closed the tab or let the session expire. This is the only way to see those sessions.
- Pagination: `outcome` is applied after each page is read, so a page can hold fewer rows than `limit` — even zero — while `pagination.hasMore` is still `true`. Keep requesting with `startAfter=pagination.nextCursor` until `hasMore` is `false`; never stop on a short or empty page. `count` is the number of rows in this page.
- Matching the merchant's Portaly dashboard: its order list labels these sessions in Chinese, and each label is one query here, decided by the same rules. When asked for "the 未完成結帳 list", call `outcome=abandoned`.
  - 「未完成結帳」 (Unfinished checkout) → `outcome=abandoned`
  - 「付款失敗」 (Payment failed) → `outcome=failed`, rows with `paymentCanceled: false`
  - 「付款取消」 (Payment canceled) → `outcome=failed`, rows with `paymentCanceled: true`
  - The dashboard list also mixes in digital-product checkouts and shows only the most recent 200 of each kind; this endpoint covers subscription checkouts only and pages through every session of the key's mode.
- An `initiated` session (buyer handed to the payment provider — 91APP in live mode, TapPay 3-D Secure in test mode — waiting for it to report back) gets a **3.5-hour grace period** after `expiresAt` before it is counted as `abandoned`, so buyers currently mid-payment do not appear in the `abandoned` list.
- A row with `outcome: "abandoned"` and `paymentSubmitted: true` means the buyer did submit payment but the callback was lost — the money may already be in the merchant's account. **Reconcile that row, do not re-market to it.** `paymentSubmitted` is only meaningful on `abandoned` rows; ignore it on the others.
- `paymentCanceled: true` is a 91APP "payment canceled" (`recordStatus=3`), distinct from a payment failure (`recordStatus=2`). It is only set on `failed` rows, and means the buyer bailed on the 91APP page rather than being declined by the bank. Like every `failed` row, that session also sent `checkout.failed` (when it has a `callbackUrl`).
- Known limits of the list (call these out when the merchant notices):
  - The earlier the buyer bailed, the sparser the row. `customerEmail` / `customerName` start as whatever was passed when the session was created; otherwise the email is filled in when the buyer requests the verification code, and the name when they press pay. `customerPhone` is only filled in when they press pay on a plan with `collectPhone` on. A session that stopped at `checkout_ready` has at most the name / email passed at creation plus the email the buyer typed.
  - The email a buyer types to request a verification code is kept even if they never enter the code, so on a row that never reached payment it may be unconfirmed — a typo, or someone else's address. Treat it as unverified before emailing.
  - Buyer phones cannot be seeded by the merchant at session creation. If you need to join abandoned sessions back to your own user, pass your own user id via `metadata` at session creation.
  - There is still **no webhook for abandonment** — only `checkout.failed`. Poll this endpoint on a schedule to detect abandoned carts. A session turns `abandoned` up to about 4 hours after it is created (the 30-minute session window plus the 3.5-hour grace period), so set each run's `startDate` to **4.5 hours before the previous run** — using the previous run time itself silently misses sessions created just before it — and dedupe on `sessionId` across runs.
  - A failed or expired session cannot be paid again: a buyer who retries does so on a new session, and the old row stays on this list.
- Common uses:
  - abandoned-cart email campaigns — `outcome=abandoned`, then before sending **filter out `paymentSubmitted: true`** (those rows are a lost callback, not a lost buyer) and **drop buyers who have since paid** — any `customerEmail` that also has a `completed` row from the same period, or an active subscription in your own records
  - declined-payment follow-up (`outcome=failed`) — drop buyers who have since paid, as above. Sessions with a `callbackUrl` already sent `checkout.failed`, so dedupe on `sessionId` if you act on both
  - periodic reconciliation (`outcome=failed,abandoned` + `startDate` / `endDate`) — `paymentSubmitted: true` rows are the ones that most need checking against the integrator's own records

## Signed Callback

- Headers: `x-portaly-event`, `x-portaly-timestamp`, `x-portaly-signature`
- Verification rule:
  - base string: `{timestamp}.{stable_json(payload)}`
  - algorithm: `HMAC-SHA256`
  - secret: the key's `callbackSecret`
- **Reject callbacks whose `x-portaly-timestamp` is more than 5 minutes from now in either direction** — too old (stale/replay) or too far in the future (forged/badly-skewed). The symmetric ±5-minute window tolerates ordinary NTP drift; don't tighten the future side to "reject any future timestamp" (it 401s legitimate callbacks — see `callback-signature-v1.md`). `x-portaly-timestamp` is an ISO datetime string, not Unix seconds.
- **Dedup on an event-specific key, not `sessionId` alone.** Because `subscriptionId === checkoutSessionId === sessionId` is identical across every event on a subscription, keying idempotency on it drops each later event (`payment.succeeded`, `cancel_requested`, `canceled`) as a false duplicate. Compose a per-event key whose varying part comes **from inside the payload**: `event + sessionId` for `checkout.*`, `` `${event}:${subscriptionId}:${chargedAt}` `` for `payment.succeeded`, the same with `failedAt` for `payment.failed`, `event + orderId` for refunds. Do **not** use `x-portaly-timestamp`: a redelivery replays the stored payload but re-signs the transport headers, so that value changes and the same charge is processed twice. Lifecycle events have **no *documented* delivery identifier**, so make the state assignment itself idempotent. `canceled` is the exception worth keying: it is terminal and emitted at most once per subscription, so `event + subscriptionId` is both safe and correct there — which matters when acting on it has non-idempotent side effects of its own, like sending a cancellation email or revoking access. `active` is re-sent whenever a subscription recovers from `past_due` or a pending cancellation is resumed, and `cancel_requested` is re-sent on every cancel after a resume.
- Payload fields to persist: `sessionId`, `subscriptionId` (falls back to `sessionId` if absent), `mode`, `merchantOrderNumber`, `status`, `paymentReference`, `paymentMethod`, `customerEmail`, `customerPhone?`, `completedAt`, `appliedDiscount?`.
- `customerPhone` is present on `checkout.completed` only when the plan's `collectPhone` is on (see Read Subscription Plans). It is absent — not empty — otherwise, so treat it as optional and never make it a required column on the way in. (Before 2026-10 a zero-amount live checkout that saved a card also asked for one; existing subscriptions from that path may still carry a number.)

Payload example (`creator_subscription.checkout.completed`):

```json
{
  "event": "creator_subscription.checkout.completed",
  "sessionId": "session_123",
  "subscriptionId": "session_123",
  "profileId": "profile_123",
  "planId": "plan_123",
  "mode": "live",
  "status": "completed",
  "merchantOrderNumber": "order_001",
  "amount": 299,
  "currency": "TWD",
  "customerEmail": "buyer@example.com",
  "customerName": "Buyer",
  "customerPhone": "0912345678",
  "completedAt": "2026-03-12T10:05:00.000Z",
  "metadata": { "source": "web" },
  "paymentReference": "txn_123456",
  "paymentMethod": "tappay"
}
```

### Callback events

| `x-portaly-event` | When | Notes |
|---|---|---|
| `creator_subscription.checkout.completed` | Initial hosted checkout completes | Sent for a successful first charge, after the subscription and its first order are written — `GET /subscriptions/{sessionId}` works as soon as it arrives. |
| `creator_subscription.checkout.failed` | Initial hosted checkout charge fails (declined, or the buyer canceled on the 91APP page) | Payload: `sessionId`, `profileId`, `planId`, `planName`, `mode`, `amount`, `currency`, `customerEmail`, `failureReason`, `failedAt`, `metadata`. **No `subscriptionId`** — none was created; dedup on `sessionId`. Sent in `test` mode too. Cannot be re-delivered with an API key (the retry route is dashboard-only, `403` to a `pcs_*` key); if you missed it, `GET /checkout-sessions/{sessionId}` returns `status: "failed"`. |
| `creator_subscription.payment.succeeded` | A recurring **renewal** charge succeeds | Not sent for the first checkout charge. |
| `creator_subscription.payment.failed` | A recurring **renewal** charge fails | Sent on every failed attempt; `willCancel: true` + `status: canceled` on the 3rd consecutive failure. Not sent when 91APP cannot confirm the outcome (maintenance, 5xx, timeout, lost response): Portaly resends the identical charge silently for up to 45 minutes, and if the outcome is still unknown the renewal pauses until Portaly reconciles it with 91APP by hand. A renewal confirmed that way may arrive without a callback, so poll the subscription if a renewal looks stuck. |
| `creator_subscription.payment.refunded` | A merchant/admin refund succeeds | Deduplicate on `event + orderId` (the two refund outcomes share an `orderId`); integration-scope keys receive the event but cannot initiate the refund. |
| `creator_subscription.payment.refund_failed` | A merchant/admin refund reaches terminal failure | Deduplicate on `event + orderId`; no money moved and Portaly must handle it manually. Exception: `refundFailureReason: "insufficient_balance"` — the creator's balance could not cover refunding a settled order, the order is back to `liquid`, nothing was reversed, and the merchant can refund again later. |
| `creator_subscription.active` | Subscription transitions into active, or a pending cancellation is resumed | Not re-sent for an already-active renewal, but re-sent on recovery from `past_due` and on every resume. Also fires on the first checkout, in **no guaranteed order** relative to `checkout.completed` — don't make handling it depend on having processed `checkout.completed` first. |
| `creator_subscription.cancel_requested` | `cancelAtPeriodEnd` set true | Sent again on every cancel after a resume. |
| `creator_subscription.canceled` | Subscription becomes `canceled` | Includes the 3rd-failure auto-cancel. |

- `amount` on `payment.succeeded` / `payment.failed` is the **charged (or attempted) post-discount** amount, not the plan price. The lifecycle events (`active` / `cancel_requested` / `canceled`) carry the subscription's undiscounted base amount in that same field — they move no money, so never reconcile from them.

Refund terminal payloads share: `event`, the subscription lifecycle base fields, `orderId`, `paymentId`, `paymentReference`, `orderMerchantOrderNumber`, `amount`, `currency`, `refundedAmount`, `refundRequestedAt`, `refundRequestedBy`, `refundReason`, `refundReasonNote`, `refundProvider`, and `subscriptionCanceledByRefund`. Success adds `refundedAt` and `refundReference`; failure adds `refundFailedAt`, `refundFailureReason`, and nullable `refundFailureRetryable`. A separate `creator_subscription.canceled` event has no ordering guarantee; refund events deduplicate on `orderId`, while `canceled` has no delivery identifier — make the cancellation state assignment idempotent rather than permanently deduplicating it on `subscriptionId`.

All events are signed and delivered the same way. Use `scripts/sign_callback.mjs` (Node/TypeScript), `scripts/sign_callback.py` (reference/other stacks), or `scripts/sign_callback.webcrypto.mjs` (edge / WebCrypto runtimes — Cloudflare/Vercel Edge, Deno, InsForge edge functions, no `node:crypto`). Do not hand-roll the key ordering: `stableJson` sorts with `localeCompare`; a naive `.sort()` is UTF-16 order and silently rejects real callbacks. Note the Python and Go adapters cannot reproduce v1's `localeCompare` ordering for arbitrary keys, so they accept only keys whose ordering is committed in the golden vectors (`_SUPPORTED_KEY_ORDER` in `scripts/sign_callback.py`, `supportedKeyOrder` in `scripts/verify_callback.go`) and **fail closed on anything else** — lowercase ASCII does not make a key safe. That list is wider than the callback schema: `tracking`, `campaign`, `source`, `cart_id`, `productId`, `productName` and `code` are on it and pass fine. Ad identifiers are not — `clientId`, `fbp`, `fbc`, `session_id`, `utm_source`, `gclid` and `fbclid` are all absent, and one of them as its own `metadata` key makes such a receiver reject the whole callback. Put them under `tracking` as a JSON string instead (the list covers keys, not values, so one string carries any structure; an object there would have its inner keys checked and fail the same way), or keep them in your own store keyed by `sessionId` (`merchantOrderNumber` is optional and absent from `checkout.failed`); check the constant before sending any other custom key, or send it only to a Node or WebCrypto receiver.

## Subscription Query And Lifecycle (Optional)

Use when the integration needs to let subscribers cancel/resume, or needs to reconcile subscription state. Current identifier contract: `subscriptionId === checkoutSessionId === sessionId`.

- `GET /api/creator-subscription/subscriptions` — list, with `status`, `customerEmail`, `limit`, `startAfter` (pagination)
- `GET /api/creator-subscription/subscriptions/{subscriptionId}` — single subscription (`status`, `cancelAtPeriodEnd`, `nextBillingAt`, `cancelEffectiveAt`, `canceledAt`, `failureCount`, `discount`, …)
- `POST /api/creator-subscription/subscriptions/{subscriptionId}/cancel` — body `{ "reason": "customer_requested", "reasonNote": "optional" }`. Stops the next recurring charge; not a refund; current period stays active until `cancelEffectiveAt`. Only for `billingPeriod = monthly | yearly`.
- `POST /api/creator-subscription/subscriptions/{subscriptionId}/resume` — body `{}`. Only works before the subscription is fully `canceled`. Sends `creator_subscription.active` when the subscription is `active` (a `past_due` one gets no webhook until a renewal succeeds).
- **`amount` on a subscription is its base price, not what the buyer pays.** It is frozen at checkout (repricing the plan later does not change it) and renewals charge off it. When the subscription carries a `discount` snapshot (`code`, `appliedRule`, `startedAt`, `endsAt` — `null` = forever, `source`, plus `originalAmount` / `finalAmount` on subscriptions created after those were recorded) and that discount is still in effect, the real charge is lower (exception: dynamic-priced plans, always one-time, store the already-discounted session amount in `amount`). Reconcile money against the renewal callback's `amount`, or `GET /orders`, never against `subscriptions[].amount`.

These are unaffected by the integration scope — cancel/resume are explicitly allowed for this key.

## Portal Session (Subscriber Self-Service, Optional)

Lets a subscriber manage their own subscription without you building cancel/resume UI.

- Endpoint: `POST /api/creator-subscription/portal-sessions`
- Required headers: `Authorization: Bearer {portaly_payment_api_key}`, `Content-Type: application/json`
- Request fields: `customerEmail` or `subscriptionId` (at least one required; the other may be omitted or sent as `null`), `returnUrl` (required)
- Errors: `400` (neither field, body not valid JSON, or a malformed field), `401` (missing/invalid key), `404` (the subscription doesn't exist, belongs to another product, doesn't match the key's mode, or has no customer email on file). Don't retry the same request.
- Response: `data.portalUrl` (redirect the subscriber here), `data.portalSessionId`, `data.expiresAt` (30 minutes)
- This is a **server-to-server** call — never expose the API key client-side.

```json
{ "customerEmail": "subscriber@example.com", "returnUrl": "https://merchant.example/account" }
```

## Order Query (Optional)

- Endpoints: `GET /api/creator-subscription/orders` and `GET /api/creator-subscription/orders/{orderId}`
- Required headers: `Authorization: Bearer {portaly_payment_api_key}`
- Query parameters: `status` (comma-separate for multiple, e.g. `paid,liquid`; allowed: `pending`, `awaiting_atm`, `paid`, `liquid`, `refund`, `failed`, `tracked` — anything else returns `400`), `startDate`/`endDate` (filters `createdAt`, which for these orders **is** the payment time — the order is only written once payment succeeds, so `createdAt === paidAt`; `YYYY-MM-DD` or a datetime with no offset is read as Taipei/UTC+8, pass `Z`/`±HH:MM` to override; `startDate` later than `endDate` returns `400`), `planId` (exact match on `creatorSubscriptionPlanId`), `limit` (default 20, max 100), `startAfter` (cursor)
- Response fields per order: `id`, `amount`, `netTotal`, `currency`, `status`, `name`, `email`, `paymentMethod`, `merchantOrderNumber`, `creatorSubscriptionId`, `creatorSubscriptionPlanId`, `refundRequestedAt`, `refundedAt`, `refundFailedAt`, `refundFailureReason`, `createdAt`, `paidAt`, plus list-only `pagination.hasMore` / `pagination.nextCursor` / `pagination.count`
- Use the single-order endpoint to reconcile a missing refund event without scanning the list. A delayed TapPay refund can remain pending through up to three daily scheduled attempts, so a terminal outcome can take about three days from the `202`. Keep polling while both terminal timestamps are null; contact Portaly support if `refundFailedAt` appears or neither terminal outcome arrives after that retry window.

## Skill Version Report

- Endpoint: `POST /api/creator-subscription/skill-version`
- Required headers: `Authorization: Bearer {portaly_payment_api_key}`, `Content-Type: application/json`
- Body: `{ "skillName": "portaly-payment-integration", "version": "<this file's frontmatter version>" }`
- Fire-and-forget: send once per session per `SKILL.md` §1.5; ignore failures.

## Out Of Scope For This Key (403 `KEY_SCOPE_FORBIDDEN`)

The following endpoints move money or manage the merchant's product catalog, branding, and promotions. **Do not call these with an integration-scope key**, and do not attempt to work around a `403`:

- `POST /api/creator-subscription/orders/{orderId}/refund` — full refunds require a live full-scope key; ask the merchant to perform the refund. Test-mode API refunds are not available yet.
- `POST /api/creator-subscription/plans` / `PUT /api/creator-subscription/plans/{planId}` — plan create/update
- `POST /api/creator-subscription/plans/{planId}/images` — plan image upload
- `PUT /api/creator-subscription/config` / `POST /api/creator-subscription/config/images` — merchant branding and logo
- `POST /api/creator-subscription/discount-codes` / `PUT /api/creator-subscription/discount-codes/{codeId}` / `DELETE /api/creator-subscription/discount-codes/{codeId}` — discount code create/update/delete
- `POST /api/creator-subscription/checkout-sessions/{sessionId}/complete` — manual completion. It charges nothing yet sends `checkout.completed`, so it could unlock access without payment

If the merchant needs a new plan, a price change, updated branding, or a new discount code, ask them to do it in the Portaly dashboard — then re-fetch `GET /plans` at runtime; no redeploy needed on your side.

Manual completion is not part of this integration even with a full-scope key: it only marks the session and sends `checkout.completed` / `.failed` — no subscription, payment record, order, or invoice is created, so `GET /subscriptions/{sessionId}` returns `404` and nothing renews. A hosted checkout that looks stuck is never finished this way; poll the session instead.

## Rate Limiting

All creator-subscription endpoints are rate limited **except** `POST /checkout-sessions` and `POST /portal-sessions` — both are unlimited.

| Group | Window | Max requests | Applies to |
|---|---|---|---|
| read | 1 minute | 120 | GET plans, GET checkout-sessions, GET checkout-sessions/{id}, GET subscriptions(-/{id}), GET orders, GET orders/{id} |
| write | 1 minute | 20 | POST subscriptions/{id}/cancel, POST subscriptions/{id}/resume |
| _(unlimited)_ | — | — | POST checkout-sessions, POST portal-sessions |

Response headers on every rate-limited call: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (Unix seconds). On `429`, use the `Retry-After` header to schedule a retry.
