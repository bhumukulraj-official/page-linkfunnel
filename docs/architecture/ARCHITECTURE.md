# Architecture — LinkFunnel

Status: proposed minimal design for the ₹26,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with one provider-hosted checkout link and private file storage.** Modules: creator identity/page builder → one product/private source file → provider-hosted checkout → purchase record/pending verification → operator verification → private expiring download grant → audit/error handling. Every mutation passes server-side validation and creator-scope authorization.

Data flow: draft page/product → published public page → provider checkout → operator records provider reference → operator verifies status/amount/currency → approved grant → private expiring download. Payment verification and grant approval are manual operator actions; no payment webhook or automatic entitlement exists. A failed grant leaves visible retryable state and never a public file.

## Conceptual data model and access

- `Page(id,businessId,slug,theme,links,status,publishedVersion)` — Creator read/write; Public read published only; Worker read.
- `Product(id,pageId,title,description,priceMinor,currency,sourceObjectKey,fileMeta,status)` — Creator read/write; Public read published product fields only; Worker read for approved grant. Exactly one active product.
- `Purchase(id,productId,buyerEmail,providerReference,amountMinor,currency,status,verifiedBy,verifiedAt,refundState)` — Creator read/write/verify; Buyer read only own issued grant status if exposed; Worker read.
- `DownloadGrant(id,purchaseId,tokenHash,expiresAt,issuedBy,revokedAt,status)` — Creator read/issue/revoke; Buyer access only with valid token; Worker create after operator approval.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Creator read; service append. Redact tokens and buyer/payment details.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-creator/product/purchase/grant relationships. Price is integer minor units with currency. Source files and grant tokens are private; exact indexes/retention are implemented after LF-01 to LF-05 close.

## State flow and invariants

`draft → published → purchased → download_available → expired`

- Valid publish: `draft → published`; edits create a new draft and leave the live page unchanged until republished.
- Buyer uses provider checkout and operator records the provider reference: `published → purchased` in `pending_verification`.
- Operator verifies payment and approves issue: `purchased → download_available`; unverified/mismatched/refunded/charged-back purchases remain blocked.
- Expiry or operator revocation: `download_available → expired`; access is denied and audited.
- Reissuing creates a new grant under the approved rule and never exposes the source file publicly.

Reject buyer-initiated verification, unapproved grants and actions that do not apply to the current state. Use version/transaction guards on purchase/grant mutations. A failed grant preserves retryable state and visible evidence. No preview or public page issues a download.

## Security and privacy model

- Single-creator scope. Every page, product, purchase and grant query checks creator ownership; public routes expose only published page/product/checkout fields.
- Use maintained creator/operator auth with secure sessions. Worker cannot verify payment or issue a grant without operator approval. Buyers have no account/list access.
- Store the source file privately with authorized access only. Generate random grant tokens, store only hashes, scope to one purchase/file and enforce short expiry/revocation.
- Validate URLs, slug, price/currency, file type/size, provider reference and buyer email; parameterize database access and rate-limit public entry points.
- Record audit entries for publish, purchase verification, grant issue/access/revoke and denied attempts; redact tokens and buyer/payment details from logs.
- Use provider test mode and synthetic buyers until production approval. Agree retention/backup and refund handling before real sales.

## Product-specific safety / design decisions

- Provider-hosted checkout only; the app does not collect card data.
- No public source-file URLs. Only an operator-verified purchase receives a private, expiring grant.
- Unverified/mismatched/refunded/charged-back purchases receive no active download.
- Automatic webhook entitlement and the five-product catalog are later-phase decisions.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
