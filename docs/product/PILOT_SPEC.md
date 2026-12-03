# Pilot specification — LinkFunnel

Status: **Proposed for client confirmation**. Price: **₹26,000**. Buyer: Instagram Creator. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Creators lose sales when their bio links to many apps. The buyer is one Instagram creator selling one digital download. The buyer pays the studio **₹26,000**; tax treatment is unconfirmed. The client pays payment-provider, hosting and storage fees directly.

### Current workflow and cost baseline

Today the creator shares a list of links, takes payment through a separate page and manually sends the purchased file after checking the payment. Cost sits in repetitive delivery, delayed buyer access and multiple storefront/payment tools. Before M1, confirm products/orders per month, delivery minutes per order, current platform/payment fees and refund handling; no sales uplift or piracy prevention is claimed.

### Jobs to be done

1. Publish one creator bio page with ordered links and one digital product.
2. Send the buyer to an approved provider-hosted checkout/payment link.
3. Record the purchase and let the operator verify payment in the provider dashboard.
4. Issue a private, expiring download manually after verification and record the delivery.

### Client-showable outcome

The client can show one bio page, one product, a provider-hosted checkout, a purchase record and an operator-verified private download with expiry. No public source-file URL exists, an unverified payment does not receive a download, and refund/chargeback handling is recorded. Automatic webhook entitlement and multi-product catalog are later-phase work.

### Constraints and assumptions

- One creator, one bio page, one digital product, one price/currency, one provider-hosted checkout/payment link and one production environment. No full storefront, marketplace, subscriptions, five-product catalog or piracy-prevention guarantee.
- The operator manually checks payment and issues the private download in the pilot. Automatic webhook-verified entitlement/delivery is deferred.
- The client supplies provider eligibility, product file/price/currency, manual verification/delivery responsibility, refund/chargeback handling and download expiry rule.
- Success means F1–F4 pass, unverified/refunded purchases do not receive an active download, private links expire, and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Creator/operator:** creates/publishes the page and product, configures the payment link, records/verifies purchases, issues/revokes private downloads and views history.
- **Buyer:** views the public bio/product page, uses the provider-hosted checkout and accesses only the private download issued to their verified purchase.
- **Worker/service:** stores page/product/purchase records and generates private expiring links when the operator approves; cannot verify payment or issue a download on its own.
- **Anonymous/public:** can view the published page/product and checkout link; cannot read purchases, source files or other buyers' downloads.

### F1 — Create one creator bio page with ordered links

- **Actor:** Creator/operator.
- **Input:** profile text, theme choice, ordered links and publish action.
- **Output:** published `Page` with a safe public slug and ordered links.
- **Validation:** link count/length/URL scheme limits; safe text; slug uniqueness; only http/https links.
- **Empty state:** a new page has no links and shows a draft state; the product can still be added before publish.
- **Error state:** invalid URL/slug or failed publish leaves the prior published page unchanged and shows field errors.
- **Permission failure:** buyer/worker cannot edit/publish; cross-creator page access is denied.

### F2 — Add one digital product

- **Actor:** Creator/operator.
- **Input:** product title/description, price in minor units, currency and one private source file.
- **Output:** `Product` linked to the page with a private object key and file metadata.
- **Validation:** exactly one active product; price/currency approved; file type/size allowlist; source file is private and never exposed as a public URL.
- **Empty state:** no product means the page shows no buy action and checkout is unavailable.
- **Error state:** invalid price/file or failed private upload leaves the product unavailable and shows a retryable error.
- **Permission failure:** buyer/worker cannot upload/replace the source file; cross-creator product access is denied.

### F3 — Use approved provider-hosted checkout/payment link

- **Actor:** Buyer clicks; operator configures.
- **Input:** product price/currency, provider-hosted checkout/payment link and buyer email/reference if returned by the provider.
- **Output:** buyer redirected to the provider; `Purchase` record in `pending_verification` when the operator records the provider reference.
- **Validation:** only the approved provider/link is used; amount/currency must match the product; no card data touches the app.
- **Empty state:** no approved payment link means no buy action and a configuration blocker.
- **Error state:** provider unavailable or mismatched amount/reference leaves the purchase unverified and no download is issued.
- **Permission failure:** buyer cannot mark a purchase paid; worker cannot verify payment; cross-creator purchase access is denied.

### F4 — Verify payment and issue private expiring download

- **Actor:** Operator verifies in the provider dashboard and approves issue; worker generates the private link.
- **Input:** provider payment reference/status, purchase ID, product file and approved expiry.
- **Output:** `Purchase` in `download_available` with `DownloadGrant` (private URL/token, expiry, issuedBy) and a delivery record; later `expired`.
- **Validation:** operator must confirm provider status/amount/currency; refund/chargeback state blocks or revokes the grant; token is scoped to one purchase/file and expires.
- **Empty state:** no verified purchase means no download grant.
- **Error state:** failed grant generation leaves the purchase verified but download pending/retryable; expired/revoked links deny access and show the approved recovery path.
- **Permission failure:** buyer cannot issue/extend/revoke a grant or access another buyer's file; worker cannot verify payment; anonymous source-file access is denied.

### State and action rules

`draft → published → purchased → download_available → expired`

- Valid publish: `draft → published`; edits create a new draft and do not change the live page until republished.
- Buyer uses the provider checkout and operator records the provider reference: `published → purchased` in `pending_verification`.
- Operator verifies payment and approves issue: `purchased → download_available`; unverified/mismatched/refunded/charged-back purchases remain blocked.
- Expiry or operator revocation: `download_available → expired`; access is denied and the event is audited.
- Reissuing a download creates a new grant under the approved rule and never exposes the source file publicly.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| LF-01 | Payment provider, hosted checkout/payment link and account eligibility | Client creator + provider | **Open — blocker** | Blocks F3 and M1 |
| LF-02 | Product file, file type/size, price, currency and page/link content | Client creator | **Open — blocker** | Blocks F1/F2/F3 |
| LF-03 | Manual payment verification evidence, purchase reference and who may verify | Client creator | **Open — blocker** | Blocks F3/F4 |
| LF-04 | Private download expiry, reissue/revoke rule and buyer recovery path | Client creator + Studio lead | **Open — blocker** | Blocks F4 |
| LF-05 | Refund/chargeback handling and access revocation | Client creator | **Open — blocker** | Blocks F4 acceptance |
| LF-06 | One product plus manual verified delivery at ₹26,000; five-product catalog and automatic webhook entitlement are later | Studio lead + Client creator | **Resolved for this pilot** | Written in PRD/SCOPE/architecture |
| LF-07 | Named acceptance signatory and representative product/payment/download fixtures | Client creator | **Open — blocker** | Blocks M2/M3 |
| LF-08 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client creator | **Open — commercial gate** | Blocks quote/contract |

Unresolved provider, product, verification, expiry, refund and acceptance-owner items must be closed before a development prompt is treated as build-ready.
