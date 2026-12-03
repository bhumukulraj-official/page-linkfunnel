# Integration contract — Hosted checkout/payment link (LinkFunnel)

Status: **proposed; payment provider, hosted checkout/payment link and account eligibility not yet confirmed**. Owner: Client creator + Studio lead. Close LF-01/LF-03 before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved payment provider; outbound buyer redirect to a provider-hosted checkout/payment link. The pilot has **no automatic webhook entitlement**; the operator verifies payment in the provider dashboard and records the reference. |
| Sandbox vs live | Provider test payment link and synthetic purchase first; live only after provider eligibility and client approval. |
| Credentials / scopes | No provider secret is required if the provider hosts the link and verification is manual. Any future API credential must be server-side, least-privileged and rotated at handover. |
| Callback | Not used in the pilot. The operator records provider reference, amount/currency, status and verification evidence manually; automatic callbacks are a later phase. |
| Idempotency | Unique provider payment reference per purchase; duplicate entry is rejected and cannot create a second download grant. |
| Failure / timeout | Provider unavailable, abandoned checkout or mismatched amount/reference leaves `pending_verification` and no download is issued. |
| Retry | The buyer may retry checkout under the provider's rules; the operator must verify the final reference before issuing access. No automatic entitlement retry exists. |
| Refund / chargeback | The operator records refund/chargeback state and revokes or blocks the grant under LF-05 with an audit reason. |
| Data limits | No card data touches the app. Logs and buyer pages exclude provider secrets, other buyers' references and the private source-file key. |
