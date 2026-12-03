# Testing and acceptance — LinkFunnel

Status: **cases defined; execution not yet recorded**. Use an approved test product, provider test checkout and synthetic buyer. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| LF-F1-P / LF-F1-F | Create bio page | **Pass:** valid profile, theme and ordered http/https links publish to the safe slug and render publicly. | **Fail:** invalid URL scheme, over-limit links, unsafe slug or publish failure leaves the prior live page unchanged; buyer/worker cannot edit; cross-creator access is denied. |
| LF-F2-P / LF-F2-F | Add one product | **Pass:** one approved product with minor-unit price/currency and a private source file is linked to the page; no public source URL exists. | **Fail:** second active product, invalid price/currency, disallowed/oversize file or failed private upload leaves the product unavailable; buyer/worker cannot upload/replace; cross-creator access is denied. |
| LF-F3-P / LF-F3-F | Provider-hosted checkout | **Pass:** the buy action opens the approved provider link with the correct amount/currency and the operator records a pending purchase/provider reference. | **Fail:** unapproved provider, mismatched amount/currency or unavailable provider creates no verified purchase and no download; buyer cannot mark paid; no card data touches the app. |
| LF-F4-P / LF-F4-F | Verify/issue private download | **Pass:** the operator verifies provider status/amount/currency and approves one private expiring grant; the buyer downloads the correct file and issue/access is audited. | **Fail:** unverified, mismatched, refunded or charged-back purchase receives no active grant; expired/revoked/other-buyer tokens are denied; worker cannot verify; failed grant generation is retryable without public URL. |

## State, payment and expiry checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including pending verification, blocked refund/chargeback, expiry/revocation and reissue.
- Confirm the app never receives card data and that provider reference/amount/currency mismatch cannot be verified.
- Test token expiry, token scope to one purchase/file, revocation after refund/chargeback and the approved buyer recovery path.
- Verify reissue creates a new audited grant under the approved rule and does not expose the private source key.

## Security and operational checks

- Public sees only the published page/product/checkout; buyer cannot list purchases or access another buyer's file; anonymous source-file access is denied.
- Source file is private, type/size checked and absent from public URLs/logs; grant tokens are random, hashed at rest and short-lived.
- Staging smoke, backup restore and one representative page/product/purchase/grant verification are recorded before M3. Provider test versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, unpaid-access or data-loss defect is accepted. The business owner approves F1–F4, provider/verification/expiry/refund policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Payment evidence | Provider reference, amount/currency, operator verification and refund/chargeback outcome |
| Delivery evidence | Grant ID, expiry/revocation, private-access result and sanitized audit record |
| Handover | Accepted limitations, storage/retention owner and client signatory |
