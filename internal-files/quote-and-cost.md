# Cost — LinkFunnel

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹26,000
- Total in paise for payment APIs: 2600000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,200 | 520000 |
| Implement the approved pilot workflow | ₹14,300 | 1430000 |
| Acceptance tests and defect corrections | ₹3,900 | 390000 |
| Deployment instructions and handover | ₹2,600 | 260000 |
| **Total** | **₹26,000** | **2600000** |

## Payment schedule
- Advance, on accepted quote: ₹13,000 (1300000 paise)
- Final, on the agreed review gate: ₹13,000 (1300000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Five-product catalog, automatic webhook-verified entitlement/delivery, full storefront builder, marketplace, subscriptions and piracy-prevention guarantee. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| LF-01 payment provider/hosted checkout/payment link/eligibility | Client creator + provider | Open — blocker | M1; blocks checkout |
| LF-02 product file/type/size/price/currency/page content | Client creator | Open — blocker | M1; blocks product/checkout |
| LF-03 manual payment verification evidence/reference/verifier | Client creator | Open — blocker | M1; blocks verification/download |
| LF-04 private download expiry/reissue/revoke/buyer recovery | Client creator + Studio lead | Open — blocker | M1; blocks download |
| LF-05 refund/chargeback handling and access revocation | Client creator | Open — blocker | M2; blocks download acceptance |
| LF-07 acceptance signatory and product/payment/download fixtures | Client creator | Open — blocker | M2/M3; blocks acceptance |
| LF-06 one product plus manual verified delivery at ₹26,000; five-product catalog and automatic webhook entitlement are later | Studio lead + Client creator | Resolved for this pilot | Written in PRD/SCOPE/architecture |
| LF-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
