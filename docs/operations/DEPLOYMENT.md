# Deployment, integrations and operations — LinkFunnel

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, payment link, database, private file storage or production URL exists yet. Runtime: one Next.js full-stack application with one provider-hosted checkout/payment link and private object storage. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database and private source-file/download storage.
- One approved payment provider/hosted checkout or payment link with account eligibility (LF-01). The pilot uses operator dashboard verification, not automatic webhook entitlement.
- Client creator supplies product file/type/size/price/currency/page/link content (LF-02), manual payment verification evidence/reference/verifier (LF-03), private download expiry/reissue/revoke/buyer recovery (LF-04), refund/chargeback handling (LF-05), representative product/payment/download fixtures and acceptance signatory.
- The client pays payment-provider, hosting, storage and transaction fees directly. No five-product catalog, automatic webhook entitlement or marketplace account is required.

## Provider-specific readiness

Close LF-01 to LF-05 before activation. Verify `../architecture/INTEGRATION_CONTRACT_PAYMENT.md` in provider test mode: hosted checkout/payment link, amount/currency, provider reference and manual dashboard verification. Confirm no card data touches the app and no automatic entitlement occurs. Test private source-file upload and expiring download grants. An unverified/refunded/charged-back purchase must receive no active download.

## Environment separation

Use separate synthetic development, staging and production creators, databases, payment links and storage prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `DOWNLOAD_TOKEN_SECRET` — application origin, PostgreSQL, creator session and private download tokens.
- `PAYMENT_PROVIDER`, `PAYMENT_CHECKOUT_URL`, `PAYMENT_CURRENCY`, `PAYMENT_AMOUNT_MINOR` — approved hosted link and product price.
- `PRODUCT_FILE_MAX_BYTES`, `PRODUCT_FILE_ALLOWED_TYPES`, `SOURCE_STORAGE_DIR` or `SOURCE_BUCKET` — private source-file constraints.
- `DOWNLOAD_EXPIRY_SECONDS`, `DOWNLOAD_REISSUE_RULE`, `DOWNLOAD_REVOKE_RULE`, `BUYER_RECOVERY_RULE` — approved grant behavior.
- `REFUND_CHARGEBACK_POLICY`, `PURCHASE_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — refund/retention and sanitized logging.

Never commit buyer/payment data, source files, download tokens, provider credentials or session secrets. Use synthetic products/purchases until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private source storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F4 smoke and failure cases: invalid page/link, invalid price/file, provider unavailable/mismatched reference, unverified/refunded purchase and expired/revoked download.
4. Verify the public bio/product page, provider-hosted checkout redirect, manual operator verification, private expiring download and delivery record. Confirm no public source URL, no automatic entitlement and no cross-buyer access. Re-enter a provider reference and confirm duplicate rejection.
5. Deploy production only after client approval. Record version, migration, product/payment/grant versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client creator/technical contact owns database/source-file backups, payment account recovery and buyer/purchase retention. Proposed baseline until LF-07 closes: daily encrypted PostgreSQL and private-source backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Product/purchase/grant/refund retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe checkout/provider availability, manual verification backlog, download grant/access failures, source storage growth, database health and backup age. Alert through one client-approved channel without buyer/payment payloads or secrets. Track payment/hosting/storage usage against the approved cap; no automatic entitlement or piracy-prevention service is implied.

## Minimal incident runbook

- **Payment provider outage:** pause buy action/verification, preserve pending purchases, reconcile provider references after recovery and verify no duplicate grants.
- **Incorrect verification/grant:** revoke affected download grants, preserve purchase/verification evidence, obtain creator correction and identify affected buyers before reissuing.
- **Source-file/buyer exposure:** revoke affected sessions/download tokens/storage access, stop public sharing, preserve sanitized evidence and notify the creator under the approved response process.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
