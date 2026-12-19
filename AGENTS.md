# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Cursor, Copilot, etc.) when working with code in this repository.

## Repository Overview

A collection of skills for AI coding agents to help Portaly creators integrate payment and digital products services. Skills are packaged instructions, reference docs, and example scripts that extend an agent's capabilities.

**This is not an application project** — there is no application build or npm dependency tree. Content is documentation-driven skill definitions, reference materials, copy-ready adapters, and a dependency-free conformance/eval harness.

## Directory Structure

```
skills/
  portaly-affiliate/          # Buyer promotion: switch it on, capture the referral code
    SKILL.md                  # Skill definition (entry point)
    references/               # Promotion API contract, attribution cookie, publishable copy
    scripts/                  # Read-only promotion preflight
  portaly-overview/           # Orientation/navigation across Portaly's open APIs
    SKILL.md                  # Skill definition (entry point; single-file, no references/scripts)
  portaly-payment/            # Portaly Payment integration
    SKILL.md                  # Skill definition (entry point)
    references/               # API contract, checkout and renewal docs
    scripts/                  # Callback adapters + production-derived conformance checks
  portaly-payment-integration/ # Lean integration-scope (pcs_*_itg_*) variant of the above
    SKILL.md                  # Skill definition (entry point)
    references/               # API contract for the integration-scope subset
    scripts/                  # Callback adapters + production-derived conformance checks
  portaly-product/            # Portaly digital products integration
    SKILL.md                  # Skill definition (entry point)
    references/               # API contract, bundle pricing algorithm
    scripts/                  # Callback adapters + production-derived conformance checks
  portaly-review/             # Embed Portaly's hosted review widget (Trustpilot-style badge)
    SKILL.md                  # Skill definition (entry point; single-file, no references/scripts)
  portaly-email/              # Email API, separate pem_ key
    SKILL.md                  # Skill definition (entry point)
    references/               # API contract (endpoints, error codes, statuses, simulator)
  portaly-email-mcp/          # Agent-operated newsletters over Portaly's MCP server (Premium Plus)
    SKILL.md                  # Skill definition (entry point; single-file, no references/scripts)
evals/                        # Cross-skill contract runner and fresh-agent prompt corpus
.github/workflows/            # Deterministic skill eval gate
```

## Skill Architecture

Each skill follows the same structure:

1. **SKILL.md** — Core skill definition with YAML frontmatter (name, description, triggers), workflow steps, guardrails, and output preferences
2. **references/** — Detailed technical docs (API contracts, setup guides, event definitions)
3. **scripts/** — Copy-ready reference implementations (`.mjs`, `.py`, `.go`) plus local conformance checks

Repository-level `evals/` verifies that both independently installable skills keep byte-identical callback artifacts and provides behavior prompts without shipping answer-bearing eval content inside either skill package.

SKILL.md is the entry point when an agent loads a skill. References are loaded on-demand — do not read all of them upfront.

### Guardrails state what the API enforces, not policy

Agents relay a skill's Guardrails to the end user as hard rules. A guardrail that forbids something the
API accepts becomes a false limitation: `portaly-email` once said "no marketing or bulk mail through
this API", and agents told creators they could not send newsletters, which the API sends fine. Write
API limits as limits (with the error code), and best practice as how to do it well (add an unsubscribe,
separate subdomains), never as a ban. If a restriction is a product decision, enforce it in the API
first.

## Key Domain Concepts

**Payment Skill:**
- API host and payment page: `https://portaly.ai`
- Dual mode: live (`pcs_live_`) / test (`pcs_test_`), determined by API key
- Plans are shared across modes — query existing plans before creating new ones
- Core contract: `subscriptionId === checkoutSessionId === sessionId`
- Callback verification: HMAC-SHA256, timestamp is ISO datetime (not Unix), valid within 5 minutes
- Rate limit: read 120 req/min, write 20 req/min
- `callbackUrl` must use HTTPS

**Product Skill:**
- API host: `https://portaly.ai`
- Uses the same Creator Subscription API Key (`pcs_live_*` / `pcs_test_*`) as the payment skill
- Redirect-based hosted checkout: third party lists products on their own site → checkout redirects to Portaly's hosted page. Don't compare it to another payment provider's hosted checkout — Portaly runs its own checkout on TapPay / 91APP, and such analogies were removed from the skill deliberately
- Test mode is chosen by the API key, but the payment provider follows from it: `pcs_test_*` charges via TapPay on the checkout page, `pcs_live_*` hands off to 91APP and finishes on its callback. A digital-product `checkout.failed` callback carries `paymentProvider` accordingly — `checkout.completed` carries no provider field at all, and `paymentMethod` is a subscription-callback field, not a product one — and a test run never exercises the live redirect-and-return path
- A test-mode order lands in a separate sandbox ledger, which is off the settlement chain: no buyer email, no invoice, no revenue/payout, no commission, no review invite. It *is* listed and refundable in the Payment admin once the orders table's Live/Test toggle is set to Test (there is no "test tab" — the page's tabs are Subscriptions and Orders) — that distinction matters, and the skills state it explicitly
- Always price from `effectivePrice` (handles sale / countdown / free), never `sale ?? price`
- Bundle pricing: proportional split, last item absorbs rounding (`sum(allocations) === totalAmount`); each item becomes its own order
- Webhook events: `digital_product.checkout.completed` (per session), `digital_product.order.refunded` (per order)
- HMAC-SHA256 webhook signature verification, ISO-datetime timestamp valid within 5 minutes

**Affiliate Skill:**
- API host: `https://portaly.ai`; same Creator Subscription API Key. Writes need a **full-scope** key — `pcs_*_itg_*` gets `403 KEY_SCOPE_FORBIDDEN` on `PUT /promotion` and `PUT /plans/{planId}`, while reads work on either
- The switch is **per product, not per plan**: one `enabled` + one `commissionRate` covers every eligible plan. There is no per-plan rate
- Eligible plans are one-time, fixed-price, active, and priced above zero; the account must be Taiwan-based
- `plans[].included` is the only field that means "live" — a `200` from `PUT /promotion` does not, because that call's gate ignores the landing page
- `plans[].promotionUrl` is the **resolved** value (plan's own, else the product's `appBaseUrl`), and `commissionAmount` is computed at **list price** — re-base it against active discount codes before publishing a figure
- Attribution: `?ps=` → server-set `httpOnly` cookie `portaly:profitSharing` (3 days, last-touch) → `profitSharingId` (1–64 chars) on checkout-session creation
- Commission, refund clawback and payout are Portaly's alone — never computed or displayed from the creator's own code

**Email Skill:**
- Open to every account since 2026-11-18 (portaly-vercel `ACTIVE_BETA_LOCKS.emailSender` unlocked); creating a key or binding a domain needs Premium — the skill says so up front. `403 FORBIDDEN` stays in the contract but only fires if that lock is put back
- API host: `https://portaly.ai`, which rewrites only the public email paths (`/api/email/emails`, `/emails/{id}`, `/emails/{id}/cancel`, `/batches`, `/domains`, `/domains/{id}/verify`, `/quota`) to the implementation in **portaly-vercel**, not portaly-vibe
- Own-domain setup is agent-driven: the human creates a `full` key and adds the DNS records; the agent binds with `POST /domains`, checks the records with `dig`, and confirms with `POST /domains/{id}/verify`. Until a domain first verifies, nothing but verify (or the admin's 「重新檢查」) refreshes its status
- Its own key, `pem_*` (from `https://portaly.cc/admin/email/api-keys`); it cannot call payment endpoints and `pcs_*` keys cannot send email. No live/test split — a key limited to `sandbox.portaly.tw` is the test key
- Sandbox: `<name>@sandbox.portaly.tw` (3–32 chars, no `portaly`, reserved names like `noreply` / `support` refused), delivers only to the account owner's verified sign-in email, 50/day, no quota. A key created before any domain is verified covers only the sandbox by default. Mailbox simulator addresses need a verified custom domain
- Quota is per recipient and shared with admin broadcasts; `429 SEND_QUOTA_EXCEEDED` is not transient — the skill must tell agents to alert, not retry
- Idempotency keys never expire and the body is not compared — one key per email, never per user. After `502` the key answers `409` until the outcome is known, possibly forever, so the skill caps `409` retries
- Complaints are not suppressed for API email (only the global list is checked); the integrator must stop mailing `complained` addresses
- No webhooks yet: delivery is polled via the list with `recipientStatus` (reads are 120/min per key)
- No version report (no step 1.5): it is account-level and often has only a `pem_` key, which the payment-key report flow does not fit. `evals/run-conformance.mjs` lists it in `SKILLS_WITHOUT_VERSION_REPORT` and fails if `SKILL.md` calls `skill-version` again
- Contract changes surface as a red tripwire test in portaly-vercel (`tests/unit/lib/email/publicContract.test.ts`), not in portaly-vibe

**Email MCP Skill:**
- Not an integration skill: the agent itself drafts and sends newsletters through the tools on `https://portaly.cc/mcp` (OAuth sign-in; `Authorization: Bearer mcp_ptly_…` token as fallback). Tools and their rules live in **portaly-vercel** `lib/mcp/emailTools.ts`
- Gated by the plan only: Premium Plus, including the 14-day Premium Plus trial. Who may claim the trial is decided server-side, so the skill says the admin *may* offer it and never promises it. The per-account beta has been lifted; `email_mcp_activation_required` / `email_mcp_not_enabled` only fire if Portaly turns Email MCP back off. The server hides the email tools from `tools/list` when the account does not qualify, and every call re-checks (`email_mcp_plan_required` otherwise). Clients cache the tool list, so the skill tells the creator to reconnect after the plan changes
- Nothing reaches a list until the creator approves that exact version on the confirmation link (`submitForConfirmation` → 「確認上線」 in the admin). Any edit cancels the approval; `sendEmailCampaign` answers `approval_required`. The agent can never approve
- Scheduling is `sendEmailCampaign` with `scheduledAt` (time zone required) and needs the same approval; the agent cannot change or cancel a schedule, and `deleteEmailCampaign` deletes drafts only. Test copies go only to the owner's sign-in email or the test addresses saved in the admin (`test_recipient_not_allowed` otherwise), so a test can never become an unapproved send
- Visual blocks (product / support cards, buttons, callouts, dividers, social links) are written as `<div data-block='{JSON}'></div>`. The server stores them in the editor's `<div data-card>` format and fills a card's link, price, currency, rating, and sales from the product listed by `listEmailOffers`; the agent cannot set those. The card is a snapshot taken when the block is written, not refreshed at send time. Existing `data-card`s must be kept verbatim, and one the agent writes itself is refused (`invalid_block`). `getEmailCampaign` returns `blocks`, and for sending/sent campaigns per-link `links` with a product funnel
- Portaly does not review content: `banned_copy_terms` is a fixed word list. The skill says so instead of implying anything not refused is fine
- Version is reported through the MCP `reportSkillVersion` tool with the same `{"skillName", "version"}` literal the runner checks, not through `skill-version` (no `pcs_` key here)
- The public guide is the "Email MCP" part of the Email tag in portaly-vibe `lib/api-docs/emailMcpGuide.ts`; keep the tool table and error codes in step with it

## These Skills Mirror a Backend That Ships Without Them

The APIs documented here are implemented in a **separate repo** (`portaly-vibe`, the Portaly
Payment backend; the email API is in `portaly-vercel`). Nothing in that repo's build can see this
one, so a shipped API change does **not** automatically reach the skill docs. It has already gone wrong once: POR-4373 added
`customerName` / `emailVerified` to both create-checkout-session calls, the feature went live,
and integrators had no way to discover it.

That repo now carries a tripwire test (`lib/api-docs/__tests__/public-checkout-fields.test.ts`)
that goes red when a merchant-facing checkout field is added or removed, pointing back here.
When that test sends you here, or when you otherwise learn of an API change:

1. Update `references/api-contract.md` — field rules **and** the JSON request example.
2. Update `SKILL.md` — the workflow bullet and any copy-ready code snippet. Agents act on
   SKILL.md first and often never open the reference.
3. Do all of the above for **every** skill that touches the endpoint. Checkout-session fields
   land in four: `portaly-payment`, `portaly-payment-integration` (both the subscription
   endpoint), `portaly-product` (digital products), and `portaly-affiliate`, which documents
   `profitSharingId` on the same subscription endpoint in both its reference and its
   copy-ready snippet.
4. Bump that skill's version — the top-level `version:`, `metadata.version` if present, and the
   literal in its "Report the installed skill version" example. The dashboard uses it to flag
   stale installs, so an unbumped skill looks current while being wrong.
5. Mirror that version into `portaly-vibe`'s `packages/skills-catalog/src/entries.ts`
   (`latestVersion`) — it feeds the public `llms.txt` skill table, and nothing links the two
   repos, so it has drifted before. Once this repo's change is on `main`, that side has
   `npx tsx scripts/sync-skills.ts --apply` (dry-run without `--apply`) to pull the versions
   across; before then it is a hand edit.
6. If any callback payload gains a key — including a bookkeeping key Portaly writes into
   `metadata` (portaly-vibe `docs/creator-subscription/data-model-and-api.md` lists them) —
   add it to `_SUPPORTED_KEY_ORDER` / `supportedKeyOrder` in all three skills' adapters and
   regenerate the `known-callback-key-order` vector with the production signer. Both adapters
   fail closed on an unlisted key, so a Python or Go receiver starts rejecting that event while
   Portaly only sees a failed delivery; this list has drifted before, taking every real
   `checkout.*` and refund event with it. `node evals/run-conformance.mjs --runtime all` must
   pass.

   Do **not** extend the list with integrator-supplied keys such as `utm_source` or `gclid`.
   `tracking` exists for that: it is committed, and because the list governs keys rather than
   values a JSON string under it carries any structure an integrator invents. Adding their keys
   one at a time is unbounded and each one needs its own production-derived vector.

## Provider Abstraction

API host defaults to `https://portaly.ai`, overridable via `PORTALY_API_HOST`. See `PROVIDER.md` for the backend compatibility contract.

When editing skill content:

- **Scripts** (`.mjs` in `scripts/`) must read the host via `process.env.PORTALY_API_HOST || 'https://portaly.ai'`. Never hardcode it.
- **`SKILL.md` / `references/`** keep the literal `https://portaly.ai` as the documented default. Example code in these docs should use the env-var pattern.
- **Dashboard URLs and brand strings** are intentionally hardcoded today — forks rebrand via find/replace.

## End-User Installation

```bash
npx skills add portaly-ai/portaly-skills
```
