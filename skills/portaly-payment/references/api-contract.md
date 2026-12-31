# API Contract

## Use This Reference For

- merchant config setup
- subscription plan setup
- image upload for merchant logo or plan artwork
- third-party checkout session creation
- session query and reconciliation
- recurring subscription query, cancel, and resume
- subscription list query with pagination
- order and payment record query with pagination
- invoice record query (invoice number, issue status, e-invoice result)
- signed callback verification
- fallback manual completion flows
- rate limiting behavior and retry handling

## Bearer Auth

Use this when the human user asks how to authenticate third-party requests.

- Header:
  - `Authorization: Bearer {portaly_payment_api_key}`
- Notes:
  - the API key is tied to one `profileId`, which here means one **Payment product (merchant scope)** — not a Firebase UID, and not guaranteed to be a creator profile id:
    - for a merchant's first product it equals their creator `profileId`
    - from the second product onward it can be a generated id in the form `merch_<uuid>`
    - so do **not** reuse this value as a creator identity or account owner. When you need the person behind the product, ask the merchant — there is no API that maps a `merch_<uuid>` back to its owner for third parties
  - each key has a fixed `mode`: `live` or `test`
  - live keys start with `pcs_live_`, test keys start with `pcs_test_`
  - mode is derived from the key; it is not passed per-request
  - do not send `profileId` in write requests that derive it from the key
  - a key that belongs to a Payment product the creator has **closed** returns `403` with `code: "MERCHANT_INACTIVE"` on the creator-subscription endpoints: the product can no longer sell. To keep selling, the creator creates a key under a product that is still open (their main one) and replaces the value in `.env` (or their secret manager) themselves; don't retry. The endpoints that wind down what was already sold keep accepting it, so nothing a subscriber already paid for is stranded: looking up a checkout session (`GET /api/creator-subscription/checkout-sessions/{sessionId}`, a checkout started before the product closed can still be fulfilled), listing and looking up subscriptions and orders (`GET` on `/subscriptions`, `/subscriptions/{subscriptionId}`, `/orders`, `/orders/{orderId}`), canceling a subscription (`POST /api/creator-subscription/subscriptions/{subscriptionId}/cancel`), refunding an order (`POST /api/creator-subscription/orders/{orderId}/refund`) and creating a portal session (`POST /api/creator-subscription/portal-sessions`). Resuming a subscription is refused — a closed product doesn't start charging again

## API Key Creation

Use this when the human user is creating a new API key from the Portaly Payment Dashboard.

- Endpoint:
  - `POST /api/creator-subscription/api-keys`
- Required auth:
  - Firebase auth (Portaly Payment Dashboard only — not a third-party API)
- Request fields:
  - `profileId`: required
  - `mode`: optional, `live` (default) or `test`
- Response fields:
  - `data.apiKey.id`
  - `data.apiKey.profileId` — the product (merchant scope) this key is bound to; same caveat as **Bearer Auth** above, it is not necessarily a creator profile id
  - `data.apiKey.status`
  - `data.apiKey.mode`
  - `data.apiKey.keyPrefix`
  - `data.apiKey.callbackSecret` (masked)
  - `data.secret` (full API key — shown only once at creation)

Mode behavior:

- `live` keys use prefix `pcs_live_` and connect to production payment providers
- `test` keys use prefix `pcs_test_` and connect to sandbox payment providers (e.g., TapPay sandbox)
- Test mode orders are recorded in a separate sandbox ledger
- A single `profileId` can have both a live and a test key active simultaneously
- Mode is fixed at creation time and cannot be changed
- Omitting `mode` creates a **live** key — pass `mode: "test"` explicitly for a test key

Error codes:

- `400 Invalid mode. Use 'live' or 'test'.` — `mode` was present but not one of the two values; it is case-sensitive, so `"LIVE"` is rejected.
- `400 Invalid scope. Use 'full' or 'integration'.` — same for the optional `scope` field.
- `403 PREMIUM_REQUIRED` — a **live** key needs a Portaly premium membership (or above). A verified free member is still blocked; they upgrade first. A `test` key keeps working meanwhile.
- `403 PAYMENT_KYC_NOT_VERIFIED` — a **live** key needs the merchant (the person) to pass Portaly payment verification (金流審核 / KYC). Point them at the "金流審核" entry in the dashboard.
- `403 PRODUCT_REVIEW_NOT_VERIFIED` — the person is already verified, but **this product** has not passed its own payment review. Every product after the first is reviewed separately (service URL + business description). Do **not** send them back through identity verification — that part is done; they submit *this product* for review in the dashboard (Payment > 金流審核) and wait for approval.

None of the three `403`s apply to `mode: "test"` — a test key is available to every
member, verified or not, which is why the recommended path is test first.

## Merchant Config

Use this when the human user needs to set or update merchant branding for Portaly Payment.

- Read endpoint:
  - `GET /api/creator-subscription/config`
- Setup endpoints:
  - `PUT /api/creator-subscription/config`
  - `POST /api/creator-subscription/config/images`
- Setup headers:
  - `Authorization: Bearer {portaly_payment_api_key}`

`PUT /api/creator-subscription/config`

- Update endpoint for merchant profile config. All fields are optional — only the keys present in the body are updated; omitted keys keep their current value. Image upload goes through `/api/creator-subscription/config/images` (returns the storage URL to set on `merchantLogo`).

- Request fields:
  - `merchantName`: optional string
  - `merchantLogo`: optional string (URL returned by the images endpoint, or `""` to clear)
  - `appBaseUrl`: optional, must start with `https://` (max 255 chars; trailing slash stripped). Pass `""` to clear.
  - `inviteRedirectPath`: legacy field with **no effect** — still accepted (max 200 chars; must start with `/`, only letters/digits/`-`/`_`/`/`) and returned so existing callers keep working. Don't set it in new integrations.
  - `brandDescription`: legacy field with **no effect** — still accepted (max 4000 chars) and returned so existing callers keep working. Don't set it in new integrations.
  - `locale`: optional, `en-US` or `zh-TW`. Stored as `preferredLocale` and used as the language of the review-invite emails Portaly sends this merchant's buyers.

- Request body:
```json
{
  "merchantName": "Example Merchant",
  "appBaseUrl": "https://example.com"
}
```

- Response fields:
  - `data.profileId`
  - `data.merchantName`
  - `data.merchantLogo`
  - `data.appBaseUrl`
  - `data.inviteRedirectPath`
  - `data.brandDescription`
  - `data.updatedAt`
  - `data.updatedBy`

`POST /api/creator-subscription/config/images`

- Content type:
  - `multipart/form-data`
- Form fields:
  - `file`: required image file
  - `filename`: optional override filename
- Supported image types:
  - `image/jpeg`
  - `image/png`
  - `image/webp`
  - `image/gif`
- Size limit:
  - 8 MB
- Response fields:
  - `data.merchantLogo`
  - `data.file.id`
  - `data.file.publicURL`
  - `data.creatorSubscriptionConfig`

## Subscription Plans

Use this when the human user wants the Agent to create or maintain the product basics that will be listed on Portaly.

- **Plans belong to the `profileId` and are shared across live and test modes.** Always query existing plans before creating a new one to avoid duplicates.
- **Plan images are read-only on the plan object.** `GET` / `POST` / `PUT` responses return a resolved `imageUrl` (a public URL, or `null`) — never the internal storage ref. There is no writable `image` field on create or update; to set a plan's image, create the plan first, then upload via `POST /api/creator-subscription/plans/{planId}/images`.
- **`billingPeriod` and `pricingType` are locked after plan creation.** Both are set once at create time and cannot be changed by `PUT`. Sending either with a different value on update returns **`422 PLAN_FIELD_LOCKED`** — see the Update section below for the full editable/locked field breakdown.
- Read endpoints:
  - `GET /api/creator-subscription/plans`
  - `GET /api/creator-subscription/plans/{planId}`
- Setup endpoints:
  - `POST /api/creator-subscription/plans`
  - `PUT /api/creator-subscription/plans/{planId}`
  - `POST /api/creator-subscription/plans/{planId}/images`
- Setup headers:
  - `Authorization: Bearer {portaly_payment_api_key}`

`POST /api/creator-subscription/plans`

- Request fields:
  - `name`: required
  - `description`: optional. Accepts merchant-authored **rich HTML** (previously plain text only) — the server sanitizes it on write (`sanitize-html` allowlist); unsupported tags/attributes are stripped and plain text passes through unchanged. If the description references inline images, they must be hosted `https://` URLs (no embedded/base64 images).
  - `amount`: required for fixed pricing, a whole number between 60 and 100,000 TWD inclusive (same range in test and live mode). A price outside the range, or no `amount` at all, returns `400 PLAN_AMOUNT_OUT_OF_RANGE`; a fractional price inside the range returns a `400` with no `code`. Omit or set to `0` for dynamic pricing
  - `currency`: optional, defaults to `TWD`
  - `listPrice`: optional positive whole number; a fractional one returns a `400` with no `code`. Display-only original price ("原價") — shown struck-through above the charged `amount` on checkout. **Never charged**; omit it when there is no reference price to show.
  - `billingPeriod`: required, `monthly`, `yearly`, or `one-time` (`one-time` is a single-payment plan that does not auto-renew; `yearly` is billed once a year and **payout to the creator is released across 12 monthly installments** — refunds are blocked once the first installment has been released). **Locked after creation** — see the Update section below.
  - `pricingType`: optional, `fixed` (default) or `dynamic`. Dynamic pricing plans must use `one-time` billing period; the actual amount is set per checkout session. **Locked after creation** — see the Update section below.
  - `status`: optional, `active` or `inactive`
  - `merchantPlanId`: optional merchant-side product id
  - `collectPhone`: optional boolean, **defaults to `true` on a new plan**. When on, the hosted checkout asks the buyer for a mobile number and refuses the payment without one; it comes back as `customerPhone` on the completed callback. Send `false` for a plan that should not ask.
  - `termsOfService`: optional string, the merchant's terms of service for this plan — HTML, or plain text where each line becomes its own paragraph (line breaks inside HTML are not kept). Sanitized on write with the same allowlist as `description`; at most 20,000 characters of text (tags are not counted, over the limit is a `400`). An empty string, or markup with no text in it such as `<p></p>`, means no terms. `null` is treated as not sent. When non-empty and `termsEnabled` is not `false`, the hosted checkout shows the terms and the buyer must tick agreement before paying.
  - `termsEnabled`: optional boolean, **defaults to `true` on a new plan**. Whether the hosted checkout shows `termsOfService`. `false` keeps the text stored but skips the terms step. `null` is treated as not sent.
  - `externalInformationUrl`: optional object with `url` and `text` (both required when present)
- Request body (fixed pricing):

```json
{
  "name": "Pro Monthly",
  "description": "Monthly subscription plan",
  "amount": 299,
  "listPrice": 399,
  "currency": "TWD",
  "billingPeriod": "monthly",
  "status": "active",
  "merchantPlanId": "merchant_plan_monthly_001",
  "externalInformationUrl": {
    "url": "https://example.com/plan-details",
    "text": "Learn more"
  }
}
```

- Request body (dynamic pricing):

```json
{
  "name": "Custom Payment",
  "description": "Pay any amount",
  "pricingType": "dynamic",
  "billingPeriod": "one-time",
  "status": "active",
  "merchantPlanId": "merchant_plan_dynamic_001"
}
```

- Response fields:
  - `data.id`
  - `data.profileId`
  - `data.name`
  - `data.description` (server-sanitized rich HTML, or plain text — safe to render as HTML on checkout)
  - `data.amount`
  - `data.currency`
  - `data.listPrice` — optional display-only reference price ("原價"); absent when the creator set no reference price. Never charged.
  - `data.billingPeriod`
  - `data.pricingType`
  - `data.status`
  - `data.merchantPlanId`
  - `data.collectPhone` — whether the checkout asks the buyer for a mobile number. Absent on plans created before 2026-09, which do not ask.
  - `data.termsOfService` — with a full-scope key, the terms stored on the plan (empty string when none), returned **even while they are switched off**. An integration-scope key gets only the terms checkout will show, so it is empty while they are switched off. Merchant-authored HTML — sanitize before rendering it yourself.
  - `data.termsEnabled` — full-scope keys only: whether the hosted checkout shows `termsOfService`. A plan has a terms step only when this is `true` **and** `termsOfService` is non-empty.
  - `data.imageUrl` (resolved public image URL, or `null`)
  - `data.externalInformationUrl`
  - `data.createdAt`
  - `data.updatedAt`
- **Encoding note:** On Windows, if `data.name` or `data.description` contains garbled text, fix the shell encoding and use `PUT /api/creator-subscription/plans/{planId}` to correct it.

`PUT /api/creator-subscription/plans/{planId}`

- Partial update — only the keys present in the body are changed; omitted keys keep their current value.
- **Editable fields** (send any subset):
  - `name`: optional
  - `description`: optional. Same rich-HTML acceptance and server-side sanitization as create (see `POST` above) — updating `description` re-sanitizes the new value through the same allowlist.
  - `amount`: optional. Fixed pricing plans: same rule as create — a whole number between 60 and 100,000 TWD, with the same two errors. Dynamic pricing plans: leave it out — they store no price, and sending `amount: 0` on its own fails the same range check.
  - `currency`: optional
  - `listPrice`: optional positive whole number. Same rule and display-only "原價" semantics as create — struck-through reference price shown above `amount`; never charged.
  - `status`: optional, `active` or `inactive`
  - `merchantPlanId`: optional
  - `collectPhone`: optional boolean. Turns the checkout's mobile-number field on or off for this plan. Only affects sessions created afterwards — a checkout already in flight keeps the setting it was created with.
  - `termsOfService`: optional string. Same rules as create. Send an empty string to remove the terms; `null` or leaving it out keeps the current text.
  - `termsEnabled`: optional boolean. Switches the terms step on or off without touching the stored text; `null` or leaving it out keeps the current setting.
  - Changes to `termsOfService` and `termsEnabled` only affect sessions created afterwards — a checkout already in flight keeps the terms it was created with.
  - `externalInformationUrl`: optional object with `url` and `text` (both required when present); previously settable only at create time
  - plan image: not part of this request body at all — update it via `POST /api/creator-subscription/plans/{planId}/images` instead (see below)
- **Locked fields — set at creation, cannot be changed afterward:**
  - `billingPeriod`
  - `pricingType`
  - Do not include either in the update body if you're trying to change its value. Doing so returns **`422 PLAN_FIELD_LOCKED`** — the plan's `billingPeriod` and `pricingType` are fixed for its lifetime. If the merchant needs a different billing period or pricing model, create a new plan instead of trying to convert an existing one. The old plan's terms of service and image do not carry over — set them on the new plan.

`POST /api/creator-subscription/plans/{planId}/images`

- Content type:
  - `multipart/form-data`
- Form fields:
  - `file`: required image file
  - `filename`: optional override filename
- Supported image types:
  - `image/jpeg`
  - `image/png`
  - `image/webp`
  - `image/gif`
- Size limit:
  - 8 MB
- Response fields:
  - `data.image`
  - `data.file.id`
  - `data.file.publicURL`
  - `data.plan`

## Discount Codes

Use this when the human user wants to issue promotional codes for the plans on Portaly. Codes are owned by a profile, shared across live/test, and immutable post-create on the `code` string. Each code carries one or more **rules**; each rule maps a discount + duration to a set of plans.

- Endpoints:
  - `POST /api/creator-subscription/discount-codes` — create
  - `GET /api/creator-subscription/discount-codes` — list (`?status=active|disabled&limit=&startAfter=`)
  - `GET /api/creator-subscription/discount-codes/{codeId}` — single
  - `GET /api/creator-subscription/discount-codes/lookup?code=X` — case-insensitive string lookup
  - `PUT /api/creator-subscription/discount-codes/{codeId}` — update (rejects `code` field with 400 `CODE_IMMUTABLE`)
  - `DELETE /api/creator-subscription/discount-codes/{codeId}` — soft delete (`status: disabled`)
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
  - `Content-Type: application/json`

### Rule shape

A **rule** is a discriminated union over three fields. The pipes below denote alternative variants — only one variant per field is sent on the wire.

```jsonc
{
  "appliesTo":
    | { "type": "all" }
    | { "type": "specific", "planIds": ["plan_..."] },          // planIds: at least 1
  "discount":
    | { "type": "fixed",   "value": 100, "currency": "TWD" }    // value: positive integer
    | { "type": "percent", "value": 20 }                         // value: 1..100
    | { "type": "free" },                                         // equivalent to 100% off
  "duration":
    | { "type": "repeating", "cycles": 3 }                       // cycles: 1..60
    | { "type": "forever" }
}
```

Rule semantics:

- `cycles` is **billing-period count**. Monthly plan + cycles 3 → discount applies to first 3 monthly charges. Yearly plan + cycles 1 → discount applies to the first yearly charge.
- `forever` is typically used with `fixed` (permanent low-price tier). It is also valid with `percent` or `free`, though those combinations are rarely what merchants want.
- For a given checkout, the rule that targets the plan via `specific.planIds` wins; otherwise the `all` fallback applies (at most one per code).

### `POST /api/creator-subscription/discount-codes`

Request fields:

- `code`: required, 3-40 chars, `[A-Z0-9_-]`. Stored and displayed in UPPERCASE; lookup is case-insensitive on input. Unique per profile.
- `rules`: required array, ≥ 1. Validation: at most one `all` rule; planIds may not appear in more than one rule.
- `redeemFrom`, `redeemBy`: optional ISO datetime; `redeemBy` must be after `redeemFrom`.
- `maxRedemptions`: optional positive integer (total cap).
- `maxRedemptionsPerCustomer`: optional positive integer (per-email cap).
- `note`: optional string, ≤ 30 chars after trimming, counted in UTF-16 code units (an emoji takes 2 or more). Internal label for the creator (e.g. which channel the code was shared on). Portaly never shows it to buyers, but every discount-code read (list, single, `lookup`) returns it, so relay only the fields a buyer-facing page needs. `""` or `null` stores no note.
- `status`: optional, `active` (default) | `disabled`.

Response 201:

```json
{
  "data": {
    "id": "dc_abc123",
    "profileId": "profile_xyz",
    "code": "EARLYBIRD",
    "status": "active",
    "rules": [
      {
        "appliesTo": { "type": "specific", "planIds": ["plan_monthly_pro"] },
        "discount": { "type": "percent", "value": 50 },
        "duration": { "type": "repeating", "cycles": 3 }
      },
      {
        "appliesTo": { "type": "specific", "planIds": ["plan_lifetime_pro"] },
        "discount": { "type": "fixed", "value": 200, "currency": "TWD" },
        "duration": { "type": "repeating", "cycles": 1 }
      }
    ],
    "redeemFrom": null,
    "redeemBy": "2026-12-31T23:59:59.000Z",
    "maxRedemptions": null,
    "maxRedemptionsPerCustomer": 1,
    "note": "IG 限動",
    "timesRedeemed": 0,
    "createdAt": "2026-04-25T03:00:00.000Z",
    "updatedAt": "2026-04-25T03:00:00.000Z"
  }
}
```

Error codes:

- `400 Validation failed` — Zod failure (rules conflict, percent out of range, redeem window inverted, etc.).
- `403 UPGRADE_REQUIRED` — profile lacks the entitlement to create discount codes (parity with plan creation).
- `409 DUPLICATE_CODE` — same code already exists for this profile.

### Single-rule examples

Percent + repeating, scoped to the monthly plan:

```json
{
  "code": "BLACKFRIDAY",
  "rules": [
    {
      "appliesTo": { "type": "specific", "planIds": ["plan_monthly_pro"] },
      "discount": { "type": "percent", "value": 20 },
      "duration": { "type": "repeating", "cycles": 3 }
    }
  ],
  "redeemBy": "2026-12-31T23:59:59.000Z",
  "maxRedemptions": 100,
  "maxRedemptionsPerCustomer": 1
}
```

Free first cycle, all plans:

```json
{
  "code": "FREEMONTH",
  "rules": [
    {
      "appliesTo": { "type": "all" },
      "discount": { "type": "free" },
      "duration": { "type": "repeating", "cycles": 1 }
    }
  ]
}
```

Founder pricing (fixed forever, single plan):

```json
{
  "code": "FOUNDER100",
  "rules": [
    {
      "appliesTo": { "type": "specific", "planIds": ["plan_pro_monthly"] },
      "discount": { "type": "fixed", "value": 100, "currency": "TWD" },
      "duration": { "type": "forever" }
    }
  ]
}
```

### Update / Disable

`PUT /api/creator-subscription/discount-codes/{codeId}` accepts any subset of `rules`, `redeemFrom`, `redeemBy`, `maxRedemptions`, `maxRedemptionsPerCustomer`, `note`, `status`. Send `note: ""` or `note: null` to clear the note; omitting it leaves the note unchanged. **Sending `code` returns 400 `CODE_IMMUTABLE`.** Rule changes do not retroactively affect already-redeemed subscriptions; their snapshot stays put.

`DELETE /api/creator-subscription/discount-codes/{codeId}` soft-deletes by flipping `status` to `disabled`. Disabled codes are excluded from default `GET` listings; pass `?status=disabled` to inspect them.

### Referral codes

Portaly does not record referral codes per user or apply them automatically. To give buyers who signed up through a referral link a discount, store the code on the user in your own app and pass it as `discountCode` when you create that user's checkout session. If the code can no longer be used — expired, disabled, or the buyer already hit its per-customer cap — session creation returns `400`, so retry without `discountCode` rather than blocking the purchase.

### Rate limit

Discount-code endpoints fall in the **write** group (20 requests/min); read endpoints share the 120/min budget.

## Session Creation

Use this when the human user needs to send the buyer into Portaly hosted checkout.

- Endpoint:
  - `POST /api/creator-subscription/checkout-sessions`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
  - `Content-Type: application/json`
- Request fields:
  - `planId`: Portaly plan id
  - `amount`: **required** for dynamic pricing plans, a whole number between 60 and 100,000 TWD inclusive (same range in test and live mode, checked before any discount is applied). A whole number above zero but outside the range returns `422 PLAN_AMOUNT_OUT_OF_RANGE`; leaving `amount` out, or sending zero, a negative number, or a fraction, returns a `400` with no `code`. Fixed pricing plans charge the plan price and ignore `amount`, so leave it out there
  - `successRedirectUrl`: optional merchant success page
  - `cancelRedirectUrl`: optional. The way back to your site when the buyer cannot finish on Portaly's hosted pages: the session expired (30 minutes after creation), the plan is no longer available, or a live-mode payment failed. There is no cancel button. The expired screen only shows its button for an `http://` / `https://` URL; without one it tells the buyer to return to your site. The old session cannot be reused, so point this at a page that creates a new session (such as your pricing page), not a static "cancelled" page.
  - `callbackUrl`: optional merchant callback endpoint. Receives `creator_subscription.checkout.completed`, and — unless `subscriptionCallbackUrl` is set — the recurring renewal (`payment.succeeded` / `payment.failed`) and lifecycle (`active` / `cancel_requested` / `canceled`) callbacks too.
  - `subscriptionCallbackUrl`: optional. When set, recurring renewal and lifecycle callbacks are delivered here instead of `callbackUrl` (the checkout-completion callback still goes to `callbackUrl`). Falls back to `callbackUrl` when empty.
  - `merchantOrderNumber`: optional merchant-side order id
  - `metadata`: optional string-keyed extra context. **Echoed into the signed callback body.** Put your own data under the `tracking` key as a JSON string, not an object — it is committed in the callback vectors and verifies under every adapter, while an object there has its inner keys checked and fails closed. Any other custom key is only verifiable by the Node/WebCrypto adapters; the Python/Go v1 adapters fail closed on it.
  - `discountCode`: optional. When provided, Portaly validates and applies the discount up-front. Invalid codes return `400 INVALID_DISCOUNT_CODE` (`reason` describes the failure: not found / not applicable to this plan / out of redemption window / per-customer cap reached). When omitted, the session starts at the plan price; the buyer can still type a code on the hosted checkout page.
  - `customerEmail`: optional pre-known buyer email, pre-filled on the hosted checkout page. On its own it is informational only — the buyer still confirms it with an emailed verification code, and that buyer-confirmed email is the one used to enforce the per-customer cap. Send `emailVerified: true` alongside it to skip that code.
  - `customerName`: optional. The buyer's name from your own system, pre-filled on the hosted checkout page so they need not retype it. The buyer can still edit it, and the name they submit is what lands on the order and invoice. Max 100 chars; control and formatting characters are stripped.
  - `emailVerified`: optional boolean. Set to `true` to declare that **you** have already verified `customerEmail` in your own product — the buyer then skips the emailed verification code entirely. Ignored unless `customerEmail` is also present and non-blank. Only accepted on this API-key-authenticated create call; every request the buyer's browser can make silently drops the field (no error is returned, so there is nothing to handle — it simply has no effect). Never pass it from front-end code. The email field is rendered read-only at checkout, because a buyer editing it would invalidate your declaration. Portaly verifies that the declaration came from you, not that the mailbox is real — accuracy, and the consequences of getting it wrong, are yours.
  - `profitSharingId`: optional. The referral code a buyer arrived with when you run buyer promotion on a plan — the `ps` value from the promotion link, which your server reads from its own cookie. Only accepted on this API-key-authenticated create call; a request the buyer's browser can make must never carry it, or anyone could claim someone else's sale. 1–64 characters. **Omit the field entirely when you have no cookie value — an empty string is a validation error (`400`), not a silent ignore.** An unknown, disabled, or mismatched code *is* silently ignored and the checkout still completes — losing the attribution is bad, losing the sale is worse. Only meaningful on plans that have buyer promotion switched on (one-time, fixed-price plans); see the `portaly-affiliate` skill.

Request body (fixed pricing plan):

```json
{
  "planId": "plan_123",
  "successRedirectUrl": "https://merchant.example/success",
  "cancelRedirectUrl": "https://merchant.example/pricing",
  "callbackUrl": "https://merchant.example/api/portaly/callback",
  "merchantOrderNumber": "order_001",
  "customerEmail": "buyer@example.com",
  "customerName": "Mary Smith-Jones",
  "emailVerified": true,
  "profitSharingId": "a1b2c3d4",
  "metadata": {
    "source": "web",
    "cartId": "cart_123"
  }
}
```

Request body (dynamic pricing plan):

```json
{
  "planId": "plan_dynamic_456",
  "amount": 500,
  "successRedirectUrl": "https://merchant.example/success",
  "cancelRedirectUrl": "https://merchant.example/pricing",
  "callbackUrl": "https://merchant.example/api/portaly/callback",
  "merchantOrderNumber": "order_002",
  "customerEmail": "buyer@example.com",
  "customerName": "Mary Smith-Jones",
  "emailVerified": true,
  "metadata": {
    "source": "web"
  }
}
```

- Response fields:
  - `data.sessionId`: Portaly checkout session id
  - `data.status`: initial status, usually `checkout_ready`
  - `data.checkoutUrl`: URL the buyer should visit
  - `data.checkoutToken`: server-side token for provider routes or manual completion
  - `data.expiresAt`: session expiry timestamp
  - `data.amount`: the amount the buyer will be charged — the **post-discount** total when a discount applied at creation, otherwise the plan's amount.
  - `data.appliedDiscount`: `null` when no discount applied at session creation. Otherwise `{ codeId, code, rule, originalAmount, discountedAmount, finalAmount, source: 'manual' }`, and `data.amount` is the post-discount total (`finalAmount`). It is present only when the `discountCode` you passed was applied.

```json
{
  "data": {
    "sessionId": "session_123",
    "status": "checkout_ready",
    "checkoutUrl": "https://payment-host/checkout/subscription/session_123",
    "checkoutToken": "hex_token",
    "expiresAt": "2026-03-20T12:30:00.000Z",
    "amount": 500,
    "appliedDiscount": null
  }
}
```

- Integration notes:
  - persist `checkoutUrl`, `sessionId`, `checkoutToken`, and `expiresAt`
  - redirect the buyer to `checkoutUrl`
  - `callbackSecret` is not passed in the request; Portaly derives it from the authorized API key
  - the session inherits `mode` from the API key used to create it (`live` or `test`)
  - current implementation contract: `subscriptionId === checkoutSessionId === sessionId`
  - for recurring subscriptions, persist `sessionId` as the subscription identifier used by cancel or resume APIs
  - for dynamic pricing plans, include `amount` in the request body; see `amount` above for the range and the errors

Node.js example:

```js
const response = await fetch(
  "https://portaly.example/api/creator-subscription/checkout-sessions",
  {
    method: "POST",
    headers: {
      "content-type": "application/json",
      authorization: `Bearer ${process.env.PORTALY_VIBE_PAYMENT_API_KEY}`,
    },
    body: JSON.stringify({
      planId: "plan_123",
      successRedirectUrl: "https://merchant.example/success",
      cancelRedirectUrl: "https://merchant.example/pricing",
      callbackUrl: "https://merchant.example/api/portaly/callback",
      merchantOrderNumber: "order_001",
      metadata: {
        source: "web",
        cartId: "cart_123",
      },
    }),
  }
);

const result = await response.json();

if (!response.ok) {
  // result.error is a human-readable message; result.code (when present) is
  // the stable identifier to branch on. Map it to your own localized copy
  // instead of showing result.error to buyers verbatim.
  throw new Error(result.code || result.error || "checkout session failed");
}

const { sessionId, checkoutUrl, checkoutToken, expiresAt } = result.data;
```

### Error responses

Every failure returns `{ "error": string }`. Business-rule failures also include a
stable `{ "code": string }` you should branch on — do **not** match on `error`
text, it is copy and may change. Always check `response.ok` before reading
`result.data`; a failed call has no `checkoutUrl`, so redirecting blindly leaves
the buyer on a dead page.

| HTTP | `code` | When | Surface to buyer as |
| --- | --- | --- | --- |
| 422 | `PLAN_INACTIVE` | The plan was archived / deactivated by the creator. | "This plan is no longer available." Do not retry. |
| 404 | `PLAN_NOT_FOUND` | `planId` does not exist for this merchant. | Misconfiguration — log it; don't show the buyer a payment error. |
| 422 | `YEARLY_TEMPORARILY_UNSUPPORTED` | Yearly billing period is temporarily disabled. | "Yearly billing is temporarily unavailable." Offer monthly if you have it. |
| 422 | `PLAN_AMOUNT_OUT_OF_RANGE` | The price is outside 60–100,000 TWD. Dynamic pricing plan: the `amount` you sent. Fixed pricing plan: the price stored on the plan, so it has stopped taking new buyers (existing subscriptions keep renewing) and sending an `amount` changes nothing. | Dynamic: "Please enter an amount between NT$60 and NT$100,000." Create the session again with the corrected `amount`. Fixed: "This plan is not available right now." Ask the merchant to change the plan's price. Do not retry the same request. |
| 400 | `INVALID_DISCOUNT_CODE` | Manual `discountCode` is invalid (see `reason`). | "That discount code can't be applied." Let them retry without it. |
| 400 | _(none)_ | Dynamic-pricing plan called without an `amount`, or with one that is zero, negative, or not a whole number; or malformed body. | Misconfiguration — log it; fix the request. |
| 401 | _(none)_ | Missing/invalid bearer token. | Never surface — this is a server-side key problem. |
| 403 | _(none)_ | API key not authorized for this plan's profile, or missing callback secret. | Never surface — server-side key problem. |
| 403 | `MERCHANT_INACTIVE` | The plan belongs to a Payment product the creator has closed. | Never surface the code — tell the merchant the product is closed; they create a key under an open one and replace the value in `.env` themselves. Don't retry. |

A best-practice plan-selection UI never shows a pay button for a plan that isn't
`status: "active"` (query `GET …/plans` first), so `PLAN_INACTIVE` should only
ever fire on a race — a plan archived between page load and checkout. Treat it as
the friendly "no longer available" state above, not a generic payment failure.

## Session Query

Use this when the human user needs reconciliation or a status page.

- Endpoint:
  - `GET /api/creator-subscription/checkout-sessions/{sessionId}`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
- Useful response fields (this endpoint returns the **nested** checkout-session object, not the flat callback payload):
  - `status`
  - `merchantOrderNumber`
  - `amount`
  - `billingPeriod`
  - `appliedDiscount`
  - `customer.name`
  - `customer.email`
  - `customer.phone` — the mobile number the buyer entered; empty until they submit, and empty when nothing was collected. Collected only when the plan's `collectPhone` is on
  - `collectPhone` — whether this checkout asks for a mobile number (copied from the plan when the session was created)
  - `termsOfService` — the terms copied from the plan when the session was created (merchant-authored HTML; empty string when this checkout has no terms step). Later edits to the plan do not change it
  - `termsOfServiceHtml` — the same terms, sanitized by the server and safe to render as-is; prefer it if you display the terms. A session completed on the hosted checkout always has the buyer's acceptance, so there is no separate consent flag; manual completion skips the terms step (see Manual Completion)
  - `plan.{id, name, amount, currency, status}`
  - `expiresAt`
  - `createdAt`
  - `updatedAt`
- There is **no** flat `customerEmail`, no `metadata`, and no `completedAt` on this response — read the buyer email as `data.customer.email`. Completion time is carried only by the checkout callback's `completedAt`, not by this query.
- Common uses:
  - merchant status pages
  - reconciliation jobs
  - callback retry fallback for one known session (for bulk retrieval, use `GET /checkout-sessions` list — see below)

## Session List

Use this when the merchant needs **the unfinished-checkout list** — abandoned carts, declined first charges, in-flight sessions — to reconcile, re-market, or audit. This is the only way to get those: `GET /orders` only returns records that settled, and the `creator_subscription.checkout.failed` callback only fires when a payment attempt fails (a decline, or the buyer canceling on the 91APP page) — not when the buyer closed the tab or let the session expire.

- Endpoint:
  - `GET /api/creator-subscription/checkout-sessions`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}` (`read`-tier rate limit, 120/minute)
- Query parameters (all optional):
  - `outcome` — comma-separated subset of `completed`, `failed`, `abandoned`, `pending` (`pending` = still in progress: not yet expired, or handed to the payment provider and inside the grace period below). Unknown values are rejected with 400. Example: `outcome=failed,abandoned`.
  - `startDate` / `endDate` — filter by `createdAt`. A bare `YYYY-MM-DD` is read as a Taipei (UTC+8) calendar day; a datetime without a timezone offset is also read as Taipei. Include `Z` or `±HH:MM` to use the value as given. Same rules as `GET /orders`.
  - `limit` — 1–200, defaults to 50.
  - `startAfter` — cursor from the previous page's `pagination.nextCursor`.
- Scope: the API key's `profileId` + `mode`. A test key can never see live sessions, and vice versa.
- Response: `{ data: SessionListItem[], pagination: { hasMore, nextCursor, count } }`. Each `SessionListItem`:
  - `sessionId`, `outcome`, `status` (raw status, for debugging — use `outcome` for logic), `mode`
  - `planId`, `planName`, `amount`, `currency`, `merchantOrderNumber`
  - `customerName`, `customerEmail`, `customerPhone` (`null` until known; see the known limits below and the `customer.phone` note above)
  - `metadata` — the metadata the merchant sent at session creation, plus bookkeeping keys Portaly writes during checkout (for example `paymentMethod`, `paymentReference`, `paidAmount`, `failureReason`); card secrets are stripped. Read only the keys the merchant set.
  - `failureReason`, `paymentCanceled`, `paymentSubmitted`
  - `createdAt`, `updatedAt`, `expiresAt`
- Pagination: `outcome` is applied after each page is read, so a page can hold fewer rows than `limit` — even zero — while `pagination.hasMore` is still `true`. Keep requesting with `startAfter=pagination.nextCursor` until `hasMore` is `false`; never stop on a short or empty page. `count` is the number of rows in this page.
- The response is a **flat summary**, not the hydrated single-session shape — no nested `customer.*`, no `plan.*`, no `invoice`. Buyer email lives in `customerEmail` (top-level), unlike the single-session response. Optional fields with no value are `null`, not empty strings.
- Matching the Portaly dashboard: its order list labels these sessions in Chinese, and each label is one query here, decided by the same rules. When the merchant asks for "the 未完成結帳 list", call `outcome=abandoned`.
  - 「未完成結帳」 (Unfinished checkout) → `outcome=abandoned`
  - 「付款失敗」 (Payment failed) → `outcome=failed`, rows with `paymentCanceled: false`
  - 「付款取消」 (Payment canceled) → `outcome=failed`, rows with `paymentCanceled: true`
  - The dashboard list also mixes in digital-product checkouts (get those from `GET /api/digital-products/checkout-sessions`) and shows only the most recent 200 of each kind; this endpoint pages through every session of the key's mode.
- Important behavior for `outcome`:
  - An `initiated` session (buyer handed to the payment provider — 91APP in live mode, TapPay 3-D Secure in test mode — waiting for it to report back) gets a **3.5-hour grace period** after `expiresAt` before it is counted as `abandoned`. Buyers currently mid-payment therefore do **not** appear in the `abandoned` list — if they did, the merchant could email "you did not finish" to someone who was still paying.
  - **`abandoned` combined with `paymentSubmitted: true`** means the buyer did submit payment but the callback was lost. The money may already be in the merchant's account — **reconcile that row, do not re-market to it**. `paymentSubmitted` is only meaningful on `abandoned` rows; ignore it on the others.
  - **`paymentCanceled: true`** is a 91APP "payment canceled" (`recordStatus=3`), distinct from a payment failure (`recordStatus=2`). It is only set on `failed` rows, and means the buyer bailed on the 91APP page rather than being declined by the bank. Like every `failed` row, that session also sent `checkout.failed` (when it has a `callbackUrl`).
- Known limits of the list (not bugs; call them out when the merchant notices):
  - The earlier the buyer bailed, the sparser the row. `customerEmail` / `customerName` start as whatever was passed when the session was created; otherwise the email is filled in when the buyer requests the verification code, and the name when they press pay. `customerPhone` is only filled in when they press pay on a plan with `collectPhone` on. A session that stopped at `checkout_ready` has at most the name / email passed at creation plus the email the buyer typed.
  - The email a buyer types to request a verification code is kept even if they never enter the code, so on a row that never reached payment it may be unconfirmed — a typo, or someone else's address. Treat it as unverified before emailing.
  - Buyer phones cannot be seeded by the merchant at session creation. If the merchant needs to join back to their own user, pass their own user id via `metadata` at session creation.
  - There is still **no webhook for abandonment** — only `checkout.failed`. Poll this endpoint on a schedule to detect abandoned carts. A session turns `abandoned` up to about 4 hours after it is created (the 30-minute session window plus the 3.5-hour grace period), so set each run's `startDate` to **4.5 hours before the previous run** — using the previous run time itself silently misses sessions created just before it — and dedupe on `sessionId` across runs.
  - A failed or expired session cannot be paid again: a buyer who retries does so on a new session, and the old row stays on this list.
- Common uses:
  - abandoned-cart email campaigns — `outcome=abandoned`, then before sending **filter out `paymentSubmitted: true`** (those rows are a lost callback, not a lost buyer) and **drop buyers who have since paid** — any `customerEmail` that also has a `completed` row from the same period, or an active subscription in the merchant's own records
  - declined-payment follow-up (`outcome=failed`) — drop buyers who have since paid, as above. Sessions with a `callbackUrl` already sent `checkout.failed`, so dedupe on `sessionId` if the merchant acts on both
  - monthly reconciliation (`outcome=failed,abandoned` + `startDate` / `endDate`) — `paymentSubmitted: true` rows are the ones that most need checking against the merchant's own records

## Subscription Query And Lifecycle

Use this when the human user needs to look up a recurring subscription or stop or resume future renewals.

- Endpoints:
  - `GET /api/creator-subscription/subscriptions/{subscriptionId}`
  - `POST /api/creator-subscription/subscriptions/{subscriptionId}/cancel`
  - `POST /api/creator-subscription/subscriptions/{subscriptionId}/resume`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`

Current identifier contract:

- `subscriptionId === checkoutSessionId === sessionId`
- If the merchant only has the checkout completed callback payload, it may use `sessionId` directly as `subscriptionId`

`GET /api/creator-subscription/subscriptions/{subscriptionId}`

- Useful response fields:
  - `id`
  - `profileId`
  - `planId`
  - `mode` (`live` or `test`)
  - `billingPeriod`
  - `status` (`active` | `past_due` | `canceled`)
  - `cancelAtPeriodEnd`
  - `nextBillingAt`
  - `lastChargedAt` — timestamp of the last successful charge
  - `lastPaymentReference` — provider reference of the last successful charge
  - `failureCount` — consecutive renewal-charge failures (reset to 0 on success; subscription is auto-canceled at 3)
  - `lastFailureReason` — provider message for the most recent failed charge
  - `lastFailureAt` — timestamp of the most recent failed charge
  - `cancelRequestedAt`
  - `cancelEffectiveAt`
  - `canceledAt`
  - `discount` — the discount snapshot frozen at checkout, or `null` when none was applied. Later edits to the discount code do not change it.
- **`amount` is this subscription's base price, not the amount charged.** It is frozen at checkout — repricing the plan later does not change it — and renewals charge off it. When `discount` is present and still in effect the actual charge is lower; the exception is a dynamic-priced plan (always `one-time`), where `amount` is the session amount and is already discounted. To reconcile what was really collected, use the renewal callback's `amount` (preferred, see below) or the per-payment `amount` in the orders/invoices records — never recompute from the subscription.
- `discount` shape:

```jsonc
{
  "codeId": "code_123",
  "code": "EARLYBIRD",
  "appliedRule": { "appliesTo": {...}, "discount": {...}, "duration": {...} },  // same shape as a rule in the discount code
  "startedAt": "2026-08-01T00:00:00.000Z",
  "endsAt": "2026-11-01T00:00:00.000Z",   // null = forever
  "source": "manual",                      // always "manual": a discountCode sent at checkout or entered by the buyer
  "originalAmount": 1000,                  // undiscounted price at checkout; absent on subscriptions created before this was recorded
  "finalAmount": 700                       // price actually charged at checkout; absent on subscriptions created before this was recorded
}
```

- Renewal reconciliation by polling: a successful renewal advances `nextBillingAt` and updates `lastChargedAt`; a failed renewal increments `failureCount` and sets `status: past_due` (or `canceled` on the 3rd failure). When 91APP cannot confirm a renewal, a due subscription can sit with `nextBillingAt` in the past and `status`/`failureCount` unchanged — for up to 45 minutes while Portaly retries, and longer if it pauses for manual reconciliation. That is a pending renewal, not a missed charge; `nextBillingAt` moves on once Portaly records the charge, and otherwise the next run charges normally. Prefer the renewal callbacks below over polling when possible.

`POST /api/creator-subscription/subscriptions/{subscriptionId}/cancel`

- Supported only for recurring subscriptions:
  - `billingPeriod = monthly`
  - `billingPeriod = yearly`
- Behavior:
  - stops the next recurring charge
  - does not issue a refund (yearly: any unreleased deferred installments continue to settle through the original 12-month schedule)
  - keeps the current paid period active until `cancelEffectiveAt`
- Request fields:
  - `reason`: optional, one of `customer_requested | payment_failures | manual | other`
  - `reasonNote`: optional string

```json
{
  "reason": "customer_requested",
  "reasonNote": "Customer asked to stop renewal"
}
```

- Useful response fields:
  - `id`
  - `status`
  - `cancelAtPeriodEnd`
  - `cancelRequestedAt`
  - `cancelEffectiveAt`
  - `nextBillingAt`

`POST /api/creator-subscription/subscriptions/{subscriptionId}/resume`

- Supported only when the recurring subscription is pending end-of-period cancellation
- Behavior:
  - clears the pending cancellation
  - allows future recurring renewal to continue
  - sends `creator_subscription.active` when the subscription is `active`; a `past_due` subscription gets no webhook until a renewal succeeds

```json
{}
```

- Useful response fields:
  - `id`
  - `status`
  - `cancelAtPeriodEnd`
  - `nextBillingAt`

Common validation notes:

- `one-time` plans do not support cancel or resume
- a fully `canceled` subscription cannot be resumed
- these lifecycle APIs are merchant-system APIs and do not use Firebase auth

## Manual Completion

Use this only for controlled recovery or non-hosted payment flows.

What it does — and does not do:

- It **only** sets the session to `completed` / `failed`, records the discount-code redemption (on `completed`), and sends `creator_subscription.checkout.completed` / `.failed` to `callbackUrl`.
- It creates **no** subscription, payment record, order, or invoice. After it, `GET /subscriptions/{sessionId}` returns `404` and cancel / resume have nothing to act on; a monthly or yearly plan never renews; the payment never reaches the merchant's Portaly revenue, `GET /orders`, or payout; no e-invoice is issued.
- It skips the hosted checkout's terms-of-service step: the buyer never sees or accepts the plan's terms, so if the plan has terms, getting the buyer's agreement is up to your flow.
- The `checkout.completed` it sends looks the same as a hosted one, so a receiver that treats that event as "subscription exists" will be wrong for manually completed sessions. Track which sessions you completed this way.
- Never use it to "finish" a hosted checkout that looks stuck — the buyer's payment may still be in flight. Poll `GET /checkout-sessions/{sessionId}` instead.

- Endpoint:
  - `POST /api/creator-subscription/checkout-sessions/{sessionId}/complete`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
  - `Content-Type: application/json`
- Request fields:
  - `checkoutToken`
  - `customerName`
  - `customerEmail`
  - `paymentReference`
  - `paymentMethod`
  - `paidAmount`
  - `status`
  - `failureReason`: optional when status is `failed`

Request body:

```json
{
  "checkoutToken": "hex_token",
  "customerName": "David",
  "customerEmail": "david@example.com",
  "paymentReference": "txn_123",
  "paymentMethod": "custom-provider",
  "paidAmount": 299,
  "status": "completed"
}
```

Allowed `status` values:

- `completed`
- `failed`

`canceled` is rejected with `400` — it is not a status a session can be finalized into.

## Signed Callback

Use this when the human user needs to verify Portaly callback requests.

- Headers:
  - `x-portaly-event`
  - `x-portaly-timestamp`
  - `x-portaly-signature`
- Payload fields to persist:
  - `sessionId`
  - `subscriptionId` if present
  - `mode` (`live` or `test`)
  - `merchantOrderNumber`
  - `status`
  - `paymentReference`
  - `paymentMethod`
  - `customerEmail`
  - `customerPhone?` — present on `checkout.completed` only when the plan's `collectPhone` is on. Absent, not empty, otherwise. (Before 2026-10 a zero-amount live checkout that saved a card also asked for one regardless of the plan.)
  - `completedAt`
  - `appliedDiscount?` — present when a discount was applied to this checkout. Shape: `{ codeId, code, rule, originalAmount, discountedAmount, finalAmount, source: 'manual' }`. The payload's `amount` is the actually-charged (post-discount) amount.

Payload example:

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
  "invoice": {
    "type": "b2c",
    "carrierType": "phone",
    "carrierNumber": "/ABCDE12"
  },
  "completedAt": "2026-03-12T10:05:00.000Z",
  "metadata": {
    "source": "web"
  },
  "paymentReference": "txn_123456",
  "paymentMethod": "tappay"
}
```

### Callback events

| `x-portaly-event` | When | Notes |
|---|---|---|
| `creator_subscription.checkout.completed` | Initial hosted checkout completes | Sent for a successful first charge, after the subscription and its first order are written — `GET /subscriptions/{sessionId}` works as soon as it arrives. A session finished through manual `POST /complete` sends it too but has no subscription (see Manual Completion). |
| `creator_subscription.checkout.failed` | Initial hosted checkout charge fails (declined, or the buyer canceled on the 91APP page) | No `subscriptionId` — none was created. Idempotency key is `sessionId`. Carries `metadata`. Sent in `test` mode too. |
| `creator_subscription.payment.succeeded` | A recurring **renewal** charge succeeds (monthly/yearly) | Not sent for the first checkout charge — that is `checkout.completed`. |
| `creator_subscription.payment.failed` | A recurring **renewal** charge fails | Sent on **every** failed attempt. On the 3rd consecutive failure the subscription is canceled and `creator_subscription.canceled` is also sent. Not sent when 91APP cannot confirm the outcome (maintenance, 5xx, timeout, lost response): Portaly resends the identical charge silently for up to 45 minutes, and if the outcome is still unknown the renewal pauses until Portaly reconciles it with 91APP by hand. A renewal confirmed that way may arrive without a callback, so poll the subscription if a renewal looks stuck. |
| `creator_subscription.payment.refunded` | A payment order is fully refunded | Deduplicate on `event + orderId` — the two refund outcomes share an `orderId`, so without the event prefix they cancel each other out. `amount` and `refundedAmount` are the same post-discount order amount. |
| `creator_subscription.payment.refund_failed` | A refund reaches a terminal failure | Deduplicate on `event + orderId`. No money moved; statistics reversal and subscription cancellation are not rolled back, so Portaly must handle it manually. Exception: `refundFailureReason: "insufficient_balance"` (see Order Refund) — the order is back to `liquid`, nothing was reversed, and the refund can be requested again later. |
| `creator_subscription.active` | Subscription transitions **into** active, or a pending cancellation is resumed | Not re-sent for an already-active renewal, but it *is* re-sent each time a subscription recovers from `past_due` and each time `POST /subscriptions/{id}/resume` clears a pending cancellation (`status` stays `active`, `cancelAtPeriodEnd` goes back to `false`), so treat it as repeatable. A hosted checkout creates the subscription already active, so this also fires on the first checkout — in **no guaranteed order** relative to `checkout.completed`. Don't make handling it depend on having processed `checkout.completed` first. |
| `creator_subscription.cancel_requested` | `cancelAtPeriodEnd` set true | Sent again on every cancel after a resume, so don't dedupe it on `subscriptionId` alone. |
| `creator_subscription.canceled` | Subscription becomes `canceled` | Fired for any cancellation, including the 3rd-failure auto-cancel. |

All events are signed and delivered the same way as `checkout.completed`. They are POSTed to the subscription's `subscriptionCallbackUrl` when set, otherwise to the checkout `callbackUrl`. Differentiate by the `x-portaly-event` header / payload `event` field. Idempotency is event-specific; see the callback notes below instead of globally deduplicating by `subscriptionId`.

Failed-first-charge payload (`creator_subscription.checkout.failed`):

```json
{
  "event": "creator_subscription.checkout.failed",
  "sessionId": "session_123",
  "profileId": "profile_123",
  "planId": "plan_123",
  "planName": "Pro Plan",
  "mode": "live",
  "amount": 299,
  "currency": "TWD",
  "customerEmail": "buyer@example.com",
  "failureReason": "TapPay payment failed",
  "failedAt": "2026-03-12T10:05:00.000Z",
  "metadata": { "source": "web" }
}
```

- **`metadata` is echoed here too**, as on `checkout.completed` — the object you sent to create-session, so a declined charge can still be joined back to whatever context you stored. Portaly also keeps bookkeeping keys of its own in the same object; they are not part of this contract and may change, so read only the keys you sent. In particular, a `paidAmount` key on this event is the amount that was attempted, not money received. The key-ordering limit in `references/conversion-tracking.md` applies unchanged: ad identifiers still do not belong in `metadata`.
- **No `subscriptionId`, on purpose.** Every other `creator_subscription.*` event follows `subscriptionId === checkoutSessionId === sessionId`, but a declined first charge never creates a subscription. Key this event on `sessionId` alone; do not synthesize a subscription record from it.
- Covers both payment paths (TapPay and 91APP). Not to be confused with `creator_subscription.payment.failed`, which is a **renewal** failure on an existing subscription and does carry `subscriptionId`.
- **`test` mode dispatches it too** — check `mode` before acting on it in production systems.
- It cannot be re-delivered with an API key: `POST /api/creator-subscription/checkout-sessions/{sessionId}/retry-callback` accepts only a Portaly dashboard login and answers `403` to a `pcs_*` key. If your endpoint missed it, `GET /api/creator-subscription/checkout-sessions/{sessionId}` returning `status: "failed"` is the same fact.

Renewal-success payload (`creator_subscription.payment.succeeded`):

```json
{
  "event": "creator_subscription.payment.succeeded",
  "subscriptionId": "session_123",
  "profileId": "profile_123",
  "planId": "plan_123",
  "mode": "live",
  "status": "active",
  "billingPeriod": "monthly",
  "amount": 299,
  "currency": "TWD",
  "paymentReference": "txn_renewal_001",
  "paymentId": "pay_456",
  "chargedAt": "2026-07-15T10:00:00.000Z",
  "nextBillingAt": "2026-08-15T10:00:00.000Z",
  "customerEmail": "buyer@example.com"
}
```

Renewal-failure payload (`creator_subscription.payment.failed`):

```json
{
  "event": "creator_subscription.payment.failed",
  "subscriptionId": "session_123",
  "profileId": "profile_123",
  "planId": "plan_123",
  "mode": "live",
  "status": "past_due",
  "billingPeriod": "monthly",
  "amount": 299,
  "currency": "TWD",
  "paymentReference": "txn_renewal_002",
  "failureReason": "card declined",
  "failureCount": 1,
  "failedAt": "2026-08-15T10:00:00.000Z",
  "nextRetryAt": "2026-08-16T10:00:00.000Z",
  "willCancel": false,
  "customerEmail": "buyer@example.com"
}
```

- `willCancel` is `true` and `nextRetryAt` is `null` on the final (3rd) failure; `status` is then `canceled`.
- `amount` on `payment.succeeded` / `payment.failed` is the **charged (or attempted) post-discount** amount, not the plan price. The lifecycle events (`active` / `cancel_requested` / `canceled`) carry the subscription's undiscounted base amount in that same field — they move no money, so never reconcile from them.

Refund terminal payload fields shared by both events: `event`, the subscription lifecycle base fields, `orderId`, `paymentId`, `paymentReference`, `orderMerchantOrderNumber`, `amount`, `currency`, `refundedAmount`, `refundRequestedAt`, `refundRequestedBy`, `refundReason`, `refundReasonNote`, `refundProvider`, and `subscriptionCanceledByRefund`. Successful refunds add `refundedAt` and `refundReference`; failures add `refundFailedAt`, `refundFailureReason`, and nullable `refundFailureRetryable`. `refundFailureReason: "insufficient_balance"` means the creator's withdrawable balance could not cover refunding an already-settled order: no money moved, the subscription was not canceled (`subscriptionCanceledByRefund: false`), and the order is back to `liquid`.

```json
{
  "event": "creator_subscription.payment.refunded",
  "subscriptionId": "session_123",
  "orderId": "creatorSubscription_pay_456",
  "paymentId": "pay_456",
  "amount": 249,
  "currency": "TWD",
  "refundedAmount": 249,
  "refundRequestedAt": "2026-08-20T05:00:00.000Z",
  "refundRequestedBy": "api",
  "refundReason": "customer_requested",
  "refundReasonNote": "Buyer asked for a refund",
  "refundProvider": "tappay",
  "refundReference": "refund_789",
  "refundedAt": "2026-08-20T05:02:00.000Z",
  "subscriptionCanceledByRefund": true
}
```

`creator_subscription.canceled` and the refund outcome are emitted by independent backend processes, so either can arrive first or fail independently. Sort by `canceledAt` / `refundedAt` and never treat one as proof of the other. Refunds deduplicate on `event + orderId`; `canceled` is terminal and emitted at most once per subscription, so `event + subscriptionId` is a correct key for it. Do not generalise that to the other lifecycle events — `active` repeats on recovery from `past_due`. The older orders webhook can also send a legacy `refund` event with a different payload and signature; it is a separate product with separate deduplication.

Verification rule:

- base string: `{timestamp}.{stable_json(payload)}`
- algorithm: `HMAC-SHA256`
- secret: the API key's `callbackSecret`

Callback notes:

- current implementation contract: `subscriptionId === sessionId`
- if the callback payload consumed by the merchant side does not explicitly expose `subscriptionId`, the merchant may safely persist `sessionId` as the recurring subscription identifier
- use event-specific idempotency: checkout completion uses `event + sessionId`; renewal success uses `event + subscriptionId + chargedAt` and renewal failure `event + subscriptionId + failedAt`; refund success/failure uses `event + orderId`. Do **not** key renewals on `paymentId` or `paymentReference`: `payment.failed` carries no `paymentId`, and `paymentReference` is `''` on effectively every 91APP failure, so either collapses all failed renewals onto one key
- lifecycle callbacks do not currently document a delivery identifier; make status assignments idempotent and do not permanently suppress all later lifecycle transitions with one `sessionId` key
- the `mode` field indicates whether this callback originated from a live or test checkout; merchants should use it to route test callbacks to sandbox order handling

Inspect the repository's language, framework, and runtime before choosing an adapter. Node, server-side WebCrypto, Python, and Go implementations plus production-derived vectors are documented in `callback-signature-v1.md`. Do not hand-roll or translate the key ordering: the built-in `cancel*` keys already make code-point sorting diverge from the production `localeCompare` contract. Python and Go deliberately fail closed outside their proven key/number domain; other runtimes must pass the same vectors or use an explicit server-side Node bridge.

Express-style callback example:

```js
import express from "express";
import { verifyPortalyCallback } from "../portaly/sign_callback.mjs";

const app = express();
app.use(express.json());

app.post("/api/portaly/callback", async (req, res) => {
  const event = req.header("x-portaly-event") || "";
  const timestamp = req.header("x-portaly-timestamp") || "";
  const signature = req.header("x-portaly-signature") || "";
  const timestampMs = Date.parse(timestamp);

  if (!event || !signature || !Number.isFinite(timestampMs)) {
    return res.status(400).json({ error: "missing callback headers" });
  }
  // Allow up to five minutes of clock skew in either direction so ordinary NTP
  // drift between the sender and receiver does not reject legitimate callbacks.
  const ageMs = Date.now() - timestampMs;
  if (Math.abs(ageMs) > 5 * 60 * 1000) {
    return res.status(401).json({ error: "stale callback" });
  }

  const verified = verifyPortalyCallback({
    secret: process.env.PORTALY_CALLBACK_SECRET,
    timestamp,
    payload: req.body,
    signature,
  });

  if (!verified) {
    return res.status(401).json({ error: "invalid signature" });
  }
  if (req.body.event !== event) {
    return res.status(400).json({ error: "event mismatch" });
  }

  const {
    sessionId,
    subscriptionId = sessionId,
    merchantOrderNumber,
    status,
    paymentReference,
  } = req.body;

  // Apply event-specific idempotency, then reconcile local state. Do not log
  // the callback secret, full signing base, or customer payload.
  const callbackIdentity = {
    sessionId,
    subscriptionId,
    merchantOrderNumber,
    status,
    paymentReference,
  };
  // `reconcileVerifiedCallback` is a placeholder for your own persistence step:
  // apply the event-specific idempotency key, then perform the state transition.
  await reconcileVerifiedCallback(event, callbackIdentity);

  return res.status(200).json({ ok: true });
});
```

## Subscription List

Use this when the human user needs to list all subscriptions for a profile, with optional filtering and pagination.

- Endpoint:
  - `GET /api/creator-subscription/subscriptions`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
- Query parameters:
  - `profileId`: optional for API key auth (derived from key), required for Firebase auth
  - `status`: optional, `active` | `past_due` | `canceled`
  - `customerEmail`: optional, filter by subscriber email
  - `limit`: optional, number of results per page (default 20, max 100)
  - `startAfter`: optional, cursor from previous page's `pagination.nextCursor`
- Response fields:
  - `data[]`: array of subscription objects
  - `data[].id`
  - `data[].profileId`
  - `data[].planId`
  - `data[].planName`
  - `data[].amount`
  - `data[].currency`
  - `data[].billingPeriod`
  - `data[].status`
  - `data[].mode`
  - `data[].cancelAtPeriodEnd`
  - `data[].nextBillingAt`
  - `data[].customerName`
  - `data[].customerEmail`
  - `data[].createdAt`
  - `data[].discount`: discount snapshot or `null` — see the shape under **Subscription Query And Lifecycle**, along with why `data[].amount` is not the amount charged.
  - `pagination.hasMore`: boolean
  - `pagination.nextCursor`: string or null
  - `pagination.count`: number of items in current page
- Notes:
  - API key auth automatically filters subscriptions by the key's mode (live or test)
  - Supports cursor-based pagination — pass `nextCursor` as `startAfter` for the next page

Pagination example:

```js
const PORTALY_API_HOST = process.env.PORTALY_API_HOST || "https://portaly.ai";

// First page
const page1 = await fetch(
  `${PORTALY_API_HOST}/api/creator-subscription/subscriptions?limit=20`,
  { headers: { authorization: `Bearer ${apiKey}` } }
).then(r => r.json());

// Next page (if hasMore)
if (page1.pagination.hasMore) {
  const page2 = await fetch(
    `${PORTALY_API_HOST}/api/creator-subscription/subscriptions?limit=20&startAfter=${page1.pagination.nextCursor}`,
    { headers: { authorization: `Bearer ${apiKey}` } }
  ).then(r => r.json());
}
```

## Order Query

Use this when the human user needs to query payment/order records for a profile.

- Endpoint:
  - `GET /api/creator-subscription/orders`
  - `GET /api/creator-subscription/orders/{orderId}` for one order without pagination
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
- Query parameters:
  - `profileId`: optional for API key auth (derived from key), required for Firebase auth
  - `mode`: optional, `live` (default) or `test` — only used with Firebase auth; API key auth derives mode from the key
  - `status`: optional, filter by order status. Comma-separate for multiple values (e.g., `paid,liquid`). Allowed values: `pending`, `awaiting_atm`, `paid`, `liquid`, `refund`, `failed`, `tracked` — anything else returns `400`
  - `startDate`: optional, only orders on or after this point. Filters `createdAt` — for creator-subscription orders that **is** the payment time, since the order is only written once payment succeeds (`createdAt === paidAt`), so this is what you reconcile a payout period against. `YYYY-MM-DD` is read as a Taipei (UTC+8) calendar day starting 00:00:00; a datetime with no timezone offset is also read as Taipei — pass `Z` or `±HH:MM` to override
  - `endDate`: optional, only orders on or before this point. Same field and same Taipei rules; `YYYY-MM-DD` ends at 23:59:59.999. A `startDate` later than `endDate` returns `400` rather than an empty list
  - `planId`: optional, filter by `creatorSubscriptionPlanId` (exact match)
  - `limit`: optional, number of results per page (default 20, max 100)
  - `startAfter`: optional, cursor from previous page's `pagination.nextCursor`
- Response fields:
  - `data[]`: array of order objects
  - `data[].id`
  - `data[].profileId`
  - `data[].amount`
  - `data[].netTotal`
  - `data[].fee`
  - `data[].feeAmount`
  - `data[].taxFee`
  - `data[].taxFeeAmount`
  - `data[].currency`
  - `data[].status`
  - `data[].name`: customer name
  - `data[].email`: customer email
  - `data[].paymentMethod`
  - `data[].merchantOrderNumber`
  - `data[].creatorSubscriptionId`
  - `data[].creatorSubscriptionPlanId`
  - `data[].refundRequestedAt`: request acceptance time, or null
  - `data[].refundedAt`: provider-confirmed success time, or null
  - `data[].refundFailedAt`: terminal failure time, or null
  - `data[].refundFailureReason`: failure reason, or null. `insufficient_balance` comes with `status: "liquid"` (see Order Refund)
  - `data[].createdAt`
  - `data[].paidAt`
  - `pagination.hasMore`: boolean
  - `pagination.nextCursor`: string or null
  - `pagination.count`: number of items in current page
- Notes:
  - API key auth automatically routes to the correct ledger based on the key's mode — you never name it in a request
  - Only returns orders with `projectId = 'creatorSubscription'`
  - Supports cursor-based pagination

## Order Refund

- Endpoint: `POST /api/creator-subscription/orders/{orderId}/refund`
- Authentication: live full-scope API key only. Integration-scope keys return `403 KEY_SCOPE_FORBIDDEN`; test keys return `409 TEST_MODE_REFUND_UNSUPPORTED` before the order is read.
- Body: `reason` (`customer_requested` | `duplicate` | `fraudulent` | `manual` | `other`) is required for API-key callers; optional `reasonNote` is limited to 500 characters; optional positive integer `amount` must exactly equal the order amount because partial refunds are unsupported.
- `202`: this request changed a `paid` / `liquid` order to `refund`. A terminal `creator_subscription.payment.refunded` or `.refund_failed` event will follow.
- A `liquid` (already settled) order is refunded only when the creator's withdrawable balance covers it. If it does not, the request still returns `202`, then `.refund_failed` arrives with `refundFailureReason: "insufficient_balance"`, the order returns to `liquid`, and nothing is reversed. This is not `REFUND_ATTEMPT_FAILED`: once the balance covers it (for example after new sales settle), the same request is accepted again. Tell the creator the refund is waiting on their balance; don't retry in a loop.
- `200`: the order was already refunded or is already processing, including a delayed provider retry; no second provider refund starts.
- `400 PARTIAL_REFUND_NOT_SUPPORTED`: `amount` does not equal the full order amount.
- `409`: `ORDER_NOT_REFUNDABLE`, `ZERO_AMOUNT_NOT_REFUNDABLE`, `REFUND_LOCKED_DEFERRED_RELEASED`, `REFUND_ATTEMPT_FAILED`, or `TEST_MODE_REFUND_UNSUPPORTED`.
- `REFUND_ATTEMPT_FAILED`: a previous refund attempt reached terminal failure; contact Portaly support for help completing the refund.
- `404`: missing order, other profile, non-subscription order, or mode mismatch all look identical.
- Reconciliation: poll `GET /api/creator-subscription/orders/{orderId}`. A delayed TapPay refund can remain pending through up to three daily scheduled attempts, so a terminal outcome can take about three days from the `202`. Keep polling while both terminal timestamps are null; contact Portaly support if `refundFailedAt` appears or neither terminal outcome arrives after that retry window.
- Mode caveat: a sandbox id listed with `GET /orders?mode=test` returns 404 when sent to this live-only refund endpoint; a dashboard credential given a sandbox id also returns 404.

## Invoice Query

Use this when the human user needs the invoice records for a profile — invoice number, issue status, and e-invoice (ECPay) result. `GET /api/creator-subscription/orders` returns the transaction/payment side; this endpoint returns the invoice side of the same payments.

- Endpoint:
  - `GET /api/creator-subscription/invoices`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
- Query parameters:
  - `profileId`: optional for API key auth (derived from key), required for Firebase auth
  - `mode`: optional, `live` or `test` — only honored for Firebase auth (omit to list all modes). API key callers are pinned to the key's own mode and cannot read the other mode's invoices
- Response fields:
  - `data[]`: array of invoice records, newest first
  - `data[].id`
  - `data[].creatorSubscriptionId`
  - `data[].checkoutSessionId`
  - `data[].profileId`
  - `data[].mode`
  - `data[].planId`
  - `data[].planName`
  - `data[].amount`
  - `data[].currency`
  - `data[].status`: `SUCCESS` or `FAILED` (the payment result)
  - `data[].customerName`
  - `data[].customerEmail`
  - `data[].invoice`: the requested carrier info (`{ type, carrierType, carrierNumber, company, companyId }`) or `null`
  - `data[].invoiceStatus`: `pending` | `processing` | `issued` | `voided` | `skipped` | `not_applicable`. `voided` = issued, then cancelled because the payment was refunded; if the tax platform rejects that cancellation the status stays `issued` and `invoiceLastError` starts with `Invoice void failed:`. `skipped` = test mode, a zero-amount charge, or a payment refunded before its invoice was issued — no invoice will ever be issued
  - `data[].invoiceTaskId`
  - `data[].invoiceLastError`
  - `data[].invoiceIssuedAt`
  - `data[].timestamp`
  - `data[].createdAt`
  - `data[].updatedAt`
  - `data[].ecpayInvoice`: the issued e-invoice result (`InvoiceNo`, `InvoiceDate`, …) or `null`
  - `data[].appliedDiscount`: present when a discount applied to this charge (`{ codeId, code, rule, source }`); otherwise `null`
- Notes:
  - API key auth scopes results to the key's mode (a live key never sees test invoices and vice versa)
  - Returns all matching records (no pagination); use `GET /api/creator-subscription/orders` for cursor-paginated transaction records

## Rate Limiting

All creator-subscription API endpoints are rate limited **except** checkout session creation (`POST /api/creator-subscription/checkout-sessions`).

### Rate limit tiers

| Group | Window | Max requests | Applies to |
|---|---|---|---|
| read | 1 minute | 120 | GET checkout-sessions, GET checkout-sessions/{id}, GET subscriptions, GET subscriptions/{id}, GET plans, GET config, GET orders, GET orders/{id}, GET invoices |
| write | 1 minute | 20 | POST cancel, POST resume, POST orders/{id}/refund, PUT plans/{id}, PUT config, POST plans |
| api-keys | 1 minute | 10 | POST/GET/DELETE api-keys |

### Rate limit scope

- API key auth: rate limit is per API key
- Firebase auth: rate limit is per user UID

### Response headers

All rate-limited endpoints return these headers on every response:

```
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 119
X-RateLimit-Reset: 1711612860
```

- `X-RateLimit-Limit`: maximum requests allowed in the current window
- `X-RateLimit-Remaining`: remaining requests in the current window
- `X-RateLimit-Reset`: Unix timestamp (seconds) when the window resets

### 429 response

When the rate limit is exceeded:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 42
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1711612860
```

```json
{
  "error": "Rate limit exceeded. Try again in 42 seconds."
}
```

Use the `Retry-After` header value to schedule retries.

## Portal Session (Subscriber Self-Service)

Use this when the human user wants to let their subscribers manage their own subscriptions (view, cancel, resume) without leaving the merchant's UX flow.

### How It Works

1. The subscriber is already logged into the merchant's website.
2. The subscriber clicks "Manage Subscription".
3. The merchant backend creates a **portal session** via server-to-server API call.
4. Portaly returns a `portalUrl` with a short-lived token.
5. The merchant redirects the subscriber to `portalUrl`.
6. The subscriber can view subscriptions, cancel, resume, and view payment history — no additional login required.
7. The subscriber clicks "Back" and returns to the merchant's `returnUrl`.

### Create Portal Session

- Endpoint:
  - `POST /api/creator-subscription/portal-sessions`
- API host:
  - `https://portaly.ai`
- Required headers:
  - `Authorization: Bearer {portaly_payment_api_key}`
  - `Content-Type: application/json`
- Request fields:
  - `customerEmail`: optional, the subscriber's email (required if `subscriptionId` is not provided)
  - `subscriptionId`: optional, scope to a single subscription (required if `customerEmail` is not provided)
  - `returnUrl`: required, URL to redirect the subscriber back to after they finish managing
- At least one of `customerEmail` or `subscriptionId` must be provided. The one you don't use may be omitted or sent as `null`.
- Error responses (`{ "error": string }`):
  - `400` — neither `customerEmail` nor `subscriptionId` given, the body is not valid JSON, or a field is malformed. Fix the request; don't retry as-is.
  - `401` — missing or invalid API key.
  - `404` — the `subscriptionId` doesn't exist, belongs to another product, doesn't match the key's mode (a test key with a live subscription), or has no customer email on file to open the portal for. Don't retry the same request.

Request body (by email — shows all subscriptions for this email):

```json
{
  "customerEmail": "subscriber@example.com",
  "returnUrl": "https://merchant.example/account"
}
```

Request body (by subscription — scoped to one subscription):

```json
{
  "subscriptionId": "session_123",
  "returnUrl": "https://merchant.example/account"
}
```

- Response fields:
  - `data.portalSessionId`: the portal session id
  - `data.portalUrl`: URL to redirect the subscriber to
  - `data.expiresAt`: session expiry timestamp (30 minutes)

```json
{
  "data": {
    "portalSessionId": "portal_abc123",
    "portalUrl": "https://portaly.ai/portal/portal_abc123?token=hex_token",
    "expiresAt": "2026-03-29T12:30:00.000Z"
  }
}
```

- Integration notes:
  - This is a **server-to-server** call — never expose the API key in client-side code
  - The `portalUrl` contains a short-lived token; do not cache it beyond `expiresAt`
  - The portal session inherits `mode` from the API key (live or test)
  - After the session expires, the subscriber must request a new portal session from the merchant

Node.js example:

```js
const PORTALY_API_HOST = process.env.PORTALY_API_HOST || "https://portaly.ai";

// Server-side: create portal session and redirect subscriber
const response = await fetch(
  `${PORTALY_API_HOST}/api/creator-subscription/portal-sessions`,
  {
    method: "POST",
    headers: {
      "content-type": "application/json",
      authorization: `Bearer ${process.env.PORTALY_API_KEY}`,
    },
    body: JSON.stringify({
      customerEmail: subscriber.email,
      returnUrl: "https://merchant.example/account",
    }),
  }
);

const result = await response.json();
// Redirect the subscriber to the portal
res.redirect(result.data.portalUrl);
```

Express route example:

```js
const PORTALY_API_HOST = process.env.PORTALY_API_HOST || "https://portaly.ai";

app.get("/manage-subscription", async (req, res) => {
  // req.user is the authenticated subscriber on the merchant's side
  const response = await fetch(
    `${PORTALY_API_HOST}/api/creator-subscription/portal-sessions`,
    {
      method: "POST",
      headers: {
        "content-type": "application/json",
        authorization: `Bearer ${process.env.PORTALY_API_KEY}`,
      },
      body: JSON.stringify({
        customerEmail: req.user.email,
        returnUrl: `${process.env.BASE_URL}/account`,
      }),
    }
  );

  const { data } = await response.json();
  res.redirect(data.portalUrl);
});
```

### What the Subscriber Can Do in the Portal

- View all subscriptions associated with their email under this merchant
- See plan name, amount, billing period, status, and next billing date
- **Cancel** a recurring subscription (stops next renewal, current period remains active)
- **Resume** a pending cancellation (before it becomes fully canceled)
- View payment history per subscription

### Portal Session Security

- The portal token is valid for 30 minutes
- The token is validated on every API call within the portal
- Subscription actions (cancel/resume) verify that the subscription belongs to the portal session's email and profile
- The merchant API key is only used server-to-server; it is never exposed to the subscriber's browser

## External Ownership Split

Third party usually owns:

- plan selection UI
- session creation API call
- storing merchant order context
- success/cancel pages
- callback receiver and reconciliation

Portaly owns:

- hosted checkout page
- email verification
- TapPay and 91APP payment initiation/finalization
- subscription and payment persistence
- invoice task creation
- bridge order creation
