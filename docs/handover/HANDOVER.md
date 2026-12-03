# Handover — LinkFunnel

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹26,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for bio page, product, hosted checkout and verified private download |
| Live/staging application | Not deployed | HTTPS URL, creator/buyer access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Private source/download storage | Not configured | Access policy, expiry/revocation and buyer-scoped download evidence |
| Payment provider/link | Not configured | Client-owned hosted checkout/payment link, test evidence and manual verification procedure |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named creator signatory and approval date |

## Product-specific artifacts to verify

- One creator bio page with ordered safe links and one digital product with approved price/currency.
- Private source-file upload with type/size limits and no public source URL.
- Provider-hosted checkout/payment link and purchase record in `pending_verification` with provider reference.
- Operator dashboard verification evidence and private expiring download grant/delivery record; unverified/refunded/charged-back purchases receive no active download.
- Expiry/reissue/revoke/buyer recovery and permission evidence: buyer/worker cannot verify payment or access another buyer's file.

## Open integration/compliance gates

- LF-01: payment provider, hosted checkout/payment link and account eligibility — Client creator + provider — **Open — blocker**.
- LF-02: product file, file type/size, price, currency and page/link content — Client creator — **Open — blocker**.
- LF-03: manual payment verification evidence, purchase reference and verifier — Client creator — **Open — blocker**.
- LF-04: private download expiry, reissue/revoke rule and buyer recovery path — Client creator + Studio lead — **Open — blocker**.
- LF-05: refund/chargeback handling and access revocation — Client creator — **Open — blocker**.
- LF-06: one product plus manual verified delivery — Studio lead + Client creator — **Resolved for this pilot**.
- LF-07: named acceptance signatory and representative product/payment/download fixtures — Client creator — **Open — blocker**.
- LF-08: tax, revisions, warranty/support and IP terms — Studio lead + Client creator — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, product/payment/grant rule versions, synthetic fixtures, page/download samples and known limitations. Invite the client to its own hosting, storage and payment provider rather than emailing passwords. Rotate temporary download/session secrets and remove developer access only after the client verifies page, checkout, manual verification, download and restore. Confirm product/purchase/grant/refund export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, provider test/live mode, purchase/grant IDs, verification evidence, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed LinkFunnel one-product manual-verified-delivery pilot for one creator**. Do not call it built, automatically entitled or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed buyer/payment data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm provider/product/manual verification/download expiry/refund rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
