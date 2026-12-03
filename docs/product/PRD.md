# Product requirements — LinkFunnel

Status: proposed for client confirmation. Budget envelope: ₹26,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Creators lose sales when their bio links to many apps. The pilot must prove one bio page, one digital product, a provider-hosted checkout and a controlled private download. It must not imply a five-product catalog or automatic entitlement at this price.

## Users and intended result

- **Creator/operator:** publishes the page/product, configures the payment link, verifies payment, issues/revokes private downloads and views history.
- **Buyer:** views the public page, uses provider-hosted checkout and accesses only the private download issued to their verified purchase.
- **Worker/service:** stores records and generates private links after operator approval; cannot verify payment or issue a download alone.
- **Anonymous/public:** only the published page/product/checkout. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Create one creator bio page with ordered, validated links.
2. **F2:** Add one digital product with minor-unit price/currency and a private source file.
3. **F3:** Use an approved provider-hosted checkout/payment link and record a purchase as pending verification; no card data touches the app.
4. **F4:** Let the operator verify provider payment and issue a private, expiring download grant; record delivery and block/revoke access for unverified, refunded or charged-back purchases.

## Main user journey

The creator publishes one bio page and one product. A buyer opens the provider-hosted checkout and pays; the operator records the provider reference, verifies status/amount/currency in the provider dashboard and approves a private expiring download. The buyer downloads the correct file, and issue/access is audited. Unverified, refunded or charged-back purchases receive no active grant. Automatic webhook entitlement and a multi-product catalog are not included.

Domain lifecycle proposal: `draft → published → purchased → download_available → expired`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove invalid page/product, provider mismatch, unverified payment, expired/revoked/other-buyer token, refund/chargeback and failed grant generation before go-live.
- Prove no public source-file URL exists and that only an operator-verified purchase receives a private, expiring grant.
- No unsupported claims of sales uplift, automatic delivery, piracy prevention or payment-provider approval. Agree numeric targets using the approved test product before acceptance.

## Dependencies and launch constraints

- The client supplies provider eligibility, product file/price/currency, manual verification/delivery responsibility, refund/chargeback handling and expiry rule (`PILOT_SPEC.md` §3).
- Provider-hosted checkout is required; the app does not collect card data. No public source-file URLs.
- Five-product catalog, automatic webhook-verified entitlement, subscriptions, marketplace and full storefront are excluded/later.

## Non-functional baseline

Use HTTPS, server-side secrets, secure operator sessions, private object storage, signed/authorized expiring downloads, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable bio/product screens. Baseline workload is one creator and one product, not a marketplace. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. LF-01 through LF-05 and LF-07 are unresolved build/acceptance blockers; LF-08 is a commercial gate. LF-06 records the resolved decision to keep one product and manual verified delivery at ₹26,000, deferring the catalog and automatic entitlement.
