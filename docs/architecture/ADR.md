# Architecture Decision Records — LinkFunnel

These records cover the ₹26,000 bounded pilot for one creator, one bio page, one digital product and operator-verified delivery.

## ADR-001 — Next.js full-stack application with provider-hosted checkout

- **Status:** Accepted
- **Context:** The original concept combined a five-product catalog, live payments, file storage and automatic webhook entitlement. That exceeds the lower-band price. The core job is to sell one download from a bio link.
- **Decision:** Use one maintained Next.js full-stack application with one creator page, one product and an approved provider-hosted checkout/payment link. Do not process card data in the app. The operator verifies payment in the provider dashboard and approves delivery; automatic webhook-verified entitlement is later-phase work.
- **Consequences:** The pilot has one provider contract and a manual control point. The client must close provider eligibility and verification ownership. A multi-product catalog, subscriptions or automated entitlement requires a new ADR and scope/price review.

## ADR-002 — PostgreSQL for page, product, purchase and grant records

- **Status:** Accepted
- **Context:** A buyer must not receive a download before the operator verifies payment, and every issued link must be traceable and revocable.
- **Decision:** Use PostgreSQL for `Page`, `Product`, `Purchase`, `DownloadGrant` and `AuditEntry`. Store price as integer minor units with currency and the provider reference/status evidence. A purchase starts `pending_verification`; only an operator action can move it to verified and create a grant. Grants store token hash, expiry, issuer and revocation state.
- **Consequences:** Payment and delivery evidence is auditable. The client must approve provider reference format, retention and refund handling. Exact indexes/retention are set after LF-01 to LF-05 close.

## ADR-003 — Creator/operator and buyer authorization

- **Status:** Accepted
- **Context:** The bio/product page is public, but purchase verification and source files are private. Buyers must only access their own issued download.
- **Decision:** Use maintained creator/operator authentication with secure sessions and creator-scoped authorization. Public pages expose only published page/product/checkout fields. Worker may generate a private link only after an operator-approved grant and cannot verify payment. Buyer download tokens are random, hashed at rest, scoped to one purchase/file and short-lived.
- **Consequences:** No public purchase list or buyer account is required. The client must own operator offboarding and token/secret rotation. A customer portal, multi-creator marketplace or automated entitlement needs a new ADR and price.

## ADR-004 — Private object storage and manual, expiring delivery

- **Status:** Accepted
- **Context:** The source file must never be public, and automatic webhook delivery is outside the pilot. Manual issue is acceptable only if it is controlled, expiring and auditable.
- **Decision:** Store the source file in private object storage (or a private database-backed equivalent) referenced by key. After operator verification, create a `DownloadGrant` and a short-lived signed/authorized download URL; store only the token hash. Expire/revoke access by policy and record issue/access/revoke events. Do not add a payment webhook or automatic entitlement in the pilot.
- **Consequences:** The client must approve storage, expiry and refund/chargeback revocation. Manual delivery depends on the named operator and is not instant/automatic. Automation requires a later provider webhook contract, idempotency and acceptance tests.
