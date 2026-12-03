# Scope and commercial plan — LinkFunnel

**Proposed bounded pilot, pending client acceptance.** Price: **₹26,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** One creator bio page with ordered, validated links.
2. **F2:** One digital product with minor-unit price/currency and a private source file.
3. **F3:** One approved provider-hosted checkout/payment link and a purchase record pending operator verification; no card data in the app.
4. **F4:** Operator-verified payment and manually approved private, expiring download grant, with delivery audit and refund/chargeback block/revocation.

One creator, one bio page, one product, one price/currency, one provider-hosted checkout/payment link and one production environment. The operator checks payment and issues the download; automation is not implied.

## Explicitly excluded / later phase

Five-product catalog, automatic webhook-verified entitlement/delivery, full storefront builder, marketplace, subscriptions and piracy-prevention guarantee. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹5,200 |
| Implement the approved pilot workflow | ₹14,300 |
| Acceptance tests and defect corrections | ₹3,900 |
| Deployment instructions and handover | ₹2,600 |
| **Total** | **₹26,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, AI usage, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Provider eligibility/link, product file/price/currency, manual verification, expiry and refund/chargeback rule confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F4 demonstrated on staging with invalid product, provider mismatch, unverified payment, expired/revoked/other-buyer token and failed grant evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized payment/grant records | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹13,000 on accepted quote/agreement; 50% ₹13,000 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms provider eligibility and the product. Estimate duration after M1. Additional products, automatic webhook entitlement, subscriptions or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Provider account eligibility must be confirmed or a supported provider re-quoted. No card data touches the app.
- No public source-file URLs. Only an operator-verified purchase receives a private, expiring grant.
- Unverified, mismatched, refunded or charged-back purchases receive no active download; access is revoked under the approved rule.
- Automatic webhook entitlement and the five-product catalog are not part of this pilot.
