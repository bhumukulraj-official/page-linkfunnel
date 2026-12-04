# Progress ledger · LinkFunnel

Build agents update this file after every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case status: `NOT RUN`, `PASS` (only with a recorded run), `FAIL`. `_state/` means `ai-prompts/_state/`.

## Prompts

| Prompt | Title | Status |
|---|---|---|
| `10-discovery-spec-lock.md` | 10 — Discovery and spec lock | NOT STARTED |
| `11-plan.md` | 11 — Implementation plan | NOT STARTED |
| `12-scaffold.md` | 12 — Project scaffold and tooling | NOT STARTED |
| `13-ci-guardrails.md` | 13 — CI pipeline and repo guardrails | NOT STARTED |
| `14-data-model.md` | 14 — Data model, migrations and seed | NOT STARTED |
| `15-auth-permissions.md` | 15 — Operator authentication and permissions | NOT STARTED |
| `16-cross-cutting-foundations.md` | 16 — Cross-cutting foundations | NOT STARTED |
| `20-feature-F1.md` | 20 — F1 Creator bio page with ordered links | NOT STARTED |
| `21-feature-F2.md` | 21 — F2 One digital product with private source file | NOT STARTED |
| `22-feature-F3.md` | 22 — F3 Provider-hosted checkout and pending purchase | NOT STARTED |
| `23-feature-F4.md` | 23 — F4 Operator verification and private expiring download | NOT STARTED |
| `30-integration-payment-link.md` | 30 — Integration contract: hosted payment link | NOT STARTED |
| `32-payments.md` | 32 — Payment safety and amount integrity | NOT STARTED |
| `33-files-and-storage.md` | 33 — Private files, upload validation and download delivery | NOT STARTED |
| `35-background-work.md` | 35 — Expiry sweep and retention task | NOT STARTED |
| `38-ui-states-and-a11y.md` | 38 — UI states, forms and accessibility | NOT STARTED |
| `39-privacy-consent-retention.md` | 39 — Buyer data inventory, retention and erasure | NOT STARTED |
| `50-unit-test-gap-pass.md` | 50 — Unit test gap pass | NOT STARTED |
| `51-integration-tests.md` | 51 — Integration tests with a real database | NOT STARTED |
| `52-e2e-acceptance.md` | 52 — E2E critical journeys | NOT STARTED |
| `53-negative-security-privacy-tests.md` | 53 — Negative, security and privacy tests | NOT STARTED |
| `54-concurrency-idempotency-resilience.md` | 54 — Concurrency, idempotency and resilience tests | NOT STARTED |
| `55-test-evidence-register.md` | 55 — Test evidence register | NOT STARTED |
| `56-accessibility-and-responsive-checks.md` | 56 — Accessibility and responsive checks | NOT STARTED |
| `57-performance-smoke.md` | 57 — Performance smoke | NOT STARTED |
| `60-self-review-and-human-pass.md` | 60 — Self-review and human pass | NOT STARTED |
| `61-security-review.md` | 61 — Security review | NOT STARTED |
| `62-independent-review.md` | 62 — Independent fresh-context review | NOT STARTED |
| `63-supply-chain-and-license-audit.md` | 63 — Supply chain and licence audit | NOT STARTED |
| `70-deployment-staging.md` | 70 — Staging deployment | NOT STARTED |
| `71-backup-restore-runbook.md` | 71 — Backup, restore drill and incident runbook | NOT STARTED |
| `72-handover-docs.md` | 72 — Handover documentation | NOT STARTED |
| `73-release-gate-audit.md` | 73 — Release gate audit | NOT STARTED |
| `90-bugfix.md` | 90 — Bug fix | NOT STARTED |
| `91-change-request.md` | 91 — Change request check | NOT STARTED |
| `92-resume-context.md` | 92 — Resume context in a new chat | NOT STARTED |
| `93-dependency-update.md` | 93 — Safe dependency update | NOT STARTED |

## Acceptance cases

Doc IDs come from `docs/engineering/TESTING_STRATEGY.md`. `LF-X-nn` IDs are derived; definitions are in `01-AGENT-RULES.md`.

| Case | Owning prompt | Level | Status |
|---|---|---|---|
| LF-F1-P | `20` | integration; e2e in `52` | NOT RUN |
| LF-F1-F | `20` | unit + integration | NOT RUN |
| LF-F2-P | `21` | integration; e2e in `52` | NOT RUN |
| LF-F2-F | `21` | unit + integration | NOT RUN |
| LF-F3-P | `22` | integration; e2e in `52` | NOT RUN |
| LF-F3-F | `22` | unit + integration | NOT RUN |
| LF-F4-P | `23` | integration; e2e in `52` | NOT RUN |
| LF-F4-F | `23` | unit + integration | NOT RUN |
| LF-X-01 | `23`, `50` | unit | NOT RUN |
| LF-X-02 | `32` | unit + integration | NOT RUN |
| LF-X-03 | `32` | integration | NOT RUN |
| LF-X-04 | `23` | unit + integration | NOT RUN |
| LF-X-05 | `23` | integration | NOT RUN |
| LF-X-06 | `23` | integration; e2e in `52` | NOT RUN |
| LF-X-07 | `23` | integration | NOT RUN |
| LF-X-08 | `23` | integration | NOT RUN |
| LF-X-09 | `22` | integration (DB constraint in `14`) | NOT RUN |
| LF-X-10 | `33` | integration | NOT RUN |
| LF-X-11 | `21` | unit + integration | NOT RUN |
| LF-X-12 | `16` | unit + integration | NOT RUN |
| LF-X-13 | `70` | staging smoke | NOT RUN |
| LF-X-14 | `71` | restore drill | NOT RUN |
| LF-X-15 | `54` | integration | NOT RUN |
| LF-X-16 | `22` | integration | NOT RUN |

## Decisions and deviations

(empty — record approved assumptions, ADR-style deviations, and the F1 golden example file paths here)
