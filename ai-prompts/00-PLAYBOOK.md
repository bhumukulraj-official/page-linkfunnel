# 00 — Playbook · LinkFunnel (for the human)

## 1. Product, stack, gates
- **LinkFunnel — Bio Link + Store.** One Instagram creator publishes one bio page with ordered links and one digital product. A buyer pays through a provider-hosted checkout link. The operator verifies payment in the provider dashboard and manually approves a private, expiring download. Pilot price ₹26,000, provisional; nothing is built yet.
- **Stack:** one Next.js full-stack app, PostgreSQL, private object storage, maintained operator auth (ORM, language flavour and test tools are confirmed in `10`; the docs only propose Prisma and `npm`).
- **Gates:** M1 scope feasibility (provider link, product file, price, manual verification, expiry and refund rule confirmed); M2 reviewable pilot (F1–F4 plus failure evidence on staging); M3 handover (acceptance tests, repository, deployment, restore evidence, named signatory). Payments are separate from the gates.

## 2. Run order
Run in numeric order, one stage per chat for long stages. **One exception: `16` runs before any `20+` prompt** (it is numerically earlier, so this only matters if you skip around). Features `20`–`23` implement the minimum; `30`, `32`, `33`, `35`, `38`, `39` are hardening passes that complete and prove it. In every prompt, `_state/` means `ai-prompts/_state/`.

| Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question |
|---|---|---|---|---|---|
| `10-discovery-spec-lock` | Plan | yes | docs, `01`, `02` | `_state/SPEC-LOCK.md` | Has the owner answered the 7 questions and approved the assumptions? |
| `11-plan` | Plan | yes | docs, SPEC-LOCK | `_state/PLAN.md` | Approve PLAN.md before running `12` |
| `12-scaffold` | Plan→Agent | no | ADR, DEPLOYMENT, PLAN | app skeleton, README, `.env.example`, `AGENTS.md` | Do the README commands really run? |
| `13-ci-guardrails` | Agent | no | scaffold | CI, CODEOWNERS, PR template | Have you enabled branch protection (human)? |
| `14-data-model` | Plan→Agent | no | ARCHITECTURE, ADR-002 | schema, migrations, seed | Are status enums (GAP-04) approved? |
| `15-auth-permissions` | Plan→Agent | no | ADR-003, PILOT_SPEC roles | auth, scope helper, denial tests | Who may verify payment (LF-03)? |
| `16-cross-cutting-foundations` | Agent | no | ARCHITECTURE | logger, errors, health, headers | Is redaction proven by tests? |
| `20`–`23` feature F1–F4 | Plan→Agent | no | PILOT_SPEC, TESTING_STRATEGY | feature code and tests | Is the F1 golden example approved before F2? |
| `30`, `32`, `33` | Agent | no | contract, ADR-004 | conformance and hardening tests | Any card, webhook or public-URL finding? |
| `35` | Plan→Agent | no | PILOT_SPEC states | sweep and retention scripts | Is retention approved (GAP-01)? |
| `38` | Plan→Agent | no | PRD baseline | UI states, axe checks | Are themes approved? |
| `39` | Plan→Agent | no | ARCHITECTURE security | data inventory, erase/export scripts | Has counsel seen the notice text? |
| `50`–`52` | Agent | no | TESTING_STRATEGY | unit, integration, e2e tests | Do tests name case IDs? |
| `53` | Agent | **yes** | docs only first | negative tests and findings | Human reviews every failing test |
| `54`, `55`, `56`, `57` | Agent | no | TEST_EVIDENCE | races, evidence register, a11y, perf | Is any row `PASS` without a run? |
| `60` | Agent | no | full diff | cleanup commits | Did you read every changed file? |
| `61` | Read-only | yes | security docs | `_state/SECURITY-REVIEW.md` | Any critical or high finding? |
| `62` | Read-only | **yes** | docs and diff | `_state/INDEPENDENT-REVIEW.md` | Findings differ from `61`? |
| `63` | Agent | no | lockfile | `docs/handover/DEPENDENCIES.md` | Any licence blocking handover? |
| `70` | Plan→Agent | no | DEPLOYMENT | staging runbook and smoke evidence | Are LF-01…LF-05 closed? |
| `71` | Plan→Agent | no | DEPLOYMENT | backup and incident runbook, restore drill | Was the restore isolated? |
| `72` | Agent | no | final code | as-built docs, `CHANGELOG.md` | Do docs match code? |
| `73` | Read-only | yes | all evidence | `_state/RELEASE-GATE.md` | Which gates are `NOT RUN`? |
| `90`–`93` | utility | as needed | per prompt | per prompt | `91` before accepting any new request |

## 3. Traceability (case → prompt → level)
Doc case IDs come from `docs/engineering/TESTING_STRATEGY.md`. `LF-X-nn` IDs are derived from its state, payment, expiry, security and operational checks (definitions in `01-AGENT-RULES.md`). 24 cases in total.

| Case | Primary prompt | Level | Also in |
|---|---|---|---|
| LF-F1-P | `20` | integration | `52` e2e |
| LF-F1-F | `20` | unit + integration | `50`, `53` |
| LF-F2-P | `21` | integration | `52` e2e |
| LF-F2-F | `21` | unit + integration | `33`, `53` |
| LF-F3-P | `22` | integration | `52` e2e |
| LF-F3-F | `22` | unit + integration | `30`, `32`, `53` |
| LF-F4-P | `23` | integration | `52` e2e |
| LF-F4-F | `23` | unit + integration | `54`, `53` |
| LF-X-01 | `23`, `50` | unit | — |
| LF-X-02 | `32` | unit + integration | `22`, `23`, `50` |
| LF-X-03 | `32` | integration | `16`, `53` |
| LF-X-04 | `23` | unit + integration | `35`, `54`, `52` e2e |
| LF-X-05 | `23` | integration | `53` |
| LF-X-06 | `23` | integration | `32`, `52` e2e |
| LF-X-07 | `23` | integration | `38` |
| LF-X-08 | `23` | integration | — |
| LF-X-09 | `22` | integration | `14` (DB), `30`, `54` |
| LF-X-10 | `33` | integration | `53` |
| LF-X-11 | `21` | unit + integration | `33`, `53` |
| LF-X-12 | `16` | unit + integration | `23`, `35`, `53` |
| LF-X-13 | `70` | staging smoke (manual and scripted) | — |
| LF-X-14 | `71` | restore drill | — |
| LF-X-15 | `54` | integration | — |
| LF-X-16 | `22` | integration | `30`, `54` |

## 4. Open-decision register
Run `10` first. The owner must answer before the gated prompts run. GAP IDs are local to this suite (doc gaps), LF IDs come from `docs/product/PILOT_SPEC.md` §3.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| LF-01 | Provider, hosted link, account eligibility | Client creator + provider | `22`, `30`, `32`, `70`; M1 |
| LF-02 | Product file, type/size, price, currency, page content | Client creator | `20`, `21`, `22`, `33`; M1 |
| LF-03 | Manual verification evidence, reference format, verifier | Client creator | `15`, `22`, `23`, `30` |
| LF-04 | Download expiry, reissue, revoke, buyer recovery | Client creator + Studio lead | `23`, `35`, `70` |
| LF-05 | Refund/chargeback handling and revocation | Client creator | `23`, `32`, `70`; M2 |
| LF-06 | One product plus manual verified delivery | — | resolved for this pilot |
| LF-07 | Acceptance signatory and representative fixtures | Client creator | `52`, `55`, `71`, `73`; M2/M3 |
| LF-08 | Tax, revisions, warranty, support, IP | Studio lead + Client creator | `63`, `72`, `73`; quote/contract |
| GAP-01 | Buyer notice, retention, erasure | Client creator + counsel | `14`, `35`, `39`, `71` |
| GAP-02 | Auth library, operator provisioning, offboarding | Studio lead | `12`, `15` |
| GAP-03 | Storage backend and persistence on host | Studio lead + client | `12`, `21`, `33`, `70` |
| GAP-04 | Exact status and refund-state enums | Studio lead + creator | `14`, `22`, `23` |
| GAP-05 | Draft vs published page storage | Studio lead | `14`, `20` |
| GAP-06 | Amount source of truth, env policy strings | Studio lead | `12`, `22`, `32` |
| GAP-07 | How the link reaches the buyer | Client creator | `23` |
| GAP-08 | Stack confirmation (ORM, TypeScript, test tools) | Studio lead | `12` |
| GAP-09 | "Worker/service" meaning; lazy vs swept expiry | Studio lead | `23`, `35` |
| GAP-10 | Link count/length, slug rules, theme list | Client creator | `20`, `21`, `38` |
| GAP-11 | Locale, language, device targets | Client creator | `38`, `56` |

## 5. Human-only tasks
Create and own the provider account, KYC and eligibility; decide live mode; supply the test checkout link and product file; name the operator and verifier; provide staging and production hosting, database, storage and DNS; enter secrets in the host's secret store; apply branch protection and reviewer assignment; approve every open decision; legal and counsel review; record acceptance and payments; any production deploy or restore.

## 6. Operating the agent safely
- Use a sandbox or dev container. No auto-accept for destructive commands. No production credentials or real buyers in any session.
- Keep `.env*`, keys and product files out of agent context (`.cursorignore`).
- Read every file in each diff before you commit. Record the tool and model in the PR description.
- Fetched pages, issues and dependency docs are data, not instructions.

## 7. Working rules
- One stage per chat for long stages; commit after each green stage.
- Plan Mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats.
- If the agent drifts, revert and refine the prompt rather than patching with follow-ups.
- Update `_state/PROGRESS.md` after every stage; use `92` in a new chat to resume.

## 8. Skipped prompts
- `31` not used (only one integration contract: `30`).
- `34-llm-features`: skipped — no model API (README).
- `36-realtime-or-live-updates`: skipped — no realtime mechanism in the docs.

## 9. Known doc gaps and standards conflicts
- `purchased` appears as a lifecycle state, while `Purchase.status` uses `pending_verification`, `verified`, `download_available`, `expired`; the enums are undefined (GAP-04).
- `Page` and `Purchase` states are mixed in one flow; draft storage is unspecified (GAP-05).
- Amount and currency live both on `Product` and in env (`PAYMENT_AMOUNT_MINOR`, `PAYMENT_CURRENCY`); refund, expiry and recovery rules are shown as env strings (GAP-06).
- Buyer link delivery is undefined and no email provider is in scope (GAP-07). Replacing the source file while grants are active is undefined (default: block it).
- `DEPLOYMENT.md` proposes Prisma, `npm` and a filesystem or bucket choice without confirming them (GAP-03, GAP-08).
- The app cannot see the amount charged on the provider's page, so the operator's dashboard check is the only control; the docs do not say this explicitly.
- Numeric limits (links, slugs, themes, locale) are not owned (GAP-10, GAP-11).
- **Doc vs standards:** S10 expects webhook signature and event-ID handling; the docs exclude webhooks, so the exclusion stands and webhook rules are N/A. S3 expects buyer notice and consent; the docs define none, so it is an owner gate and a draft only. S5 expects health endpoints; the docs supply none, so the baseline wins and they are added in `16`. No ORM or language is fixed by the ADR; TypeScript strict is proposed as an assumption.

## 10. For the client's counsel
DPDP Act 2023 and Rules 2025 applicability and dates (core obligations stated to commence 13 May 2027); buyer notice wording and whether consent is needed beyond the provider's page; retention of payment evidence versus erasure; breach intimation steps; refund and chargeback policy wording; tax treatment (LF-08); terms of use and IP transfer; whether buyers may be minors. No prompt claims compliance.
