# ProofLine: repository status and continuation prompt (2026-12-16)

## Part A: Status update

**Repository:** `JLPARTIN/PROOFLINE-F-G-A-I-S`. **main** is `e9934fd` (merge of PR #46). There are no open PRs.

### Latest merge: PL-MR-11 part 2 (PR #46)
- **Pre-merge CI** on head `0a6beac`: build-test, database-integration and docker-runtime passed in run `49865036306`; validate passed in run `49865036205`.
- **Post-merge CI** on main `e9934fd`: run `49865781312` (ProofLine Nest Foundation CI: build-test, database-integration, docker-runtime) and run `49865781187` (ProofLine Repository Greenlight: validate). Both are green and were verified.
- **Local validation** (Node 24.23.0, npm 11.21.3, PostgreSQL 16, fresh database):
  - `npm ci`; both dependency audits found 0 vulnerabilities; the SBOM has 481 components (105 production) and 0 licence violations; the secret scan found 0 findings; `db:verify` showed no drift; typecheck passed.
  - Lint: 0 errors. Its 4 warnings were already on main, in `case.context.service.spec.ts`.
  - Unit tests: 789 passed, plus 1 skipped live-provider test.
  - Integration: 182/182. Upgrade: 11/11. Playwright with axe: 5/5.
  - The restore drill passed (155 cases, 155/155 integrity verdicts matched, `rto_measured_ms` 6136). The runtime smoke test passed.

### Bundle board

| Bundle | Status | Evidence |
|---|---|---|
| PL-MR-01 … PL-MR-09 | COMPLETE | Recorded in `docs/MARKET_READY_ROADMAP.md` |
| PL-MR-10 Observability & Operations | **COMPLETE** | #41, #42, #43 and #45 (`b152a05`; main runs `49856429051`, `49856429105`). Recorded in PR #46 |
| PL-MR-11 Privacy, Compliance & Data Governance | **IN PROGRESS** | Part 1: #44 (`4231b5c`). Part 2: #46 (`e9934fd`; main runs `49865781312`, `49865781187`) |
| PL-MR-12 Release Readiness & GA | PLANNED | Also holds the production RPO/RTO rehearsal and FIF-026 deployment evidence, moved from PL-MR-10 |

### What PL-MR-11 part 2 delivered
- **Migration** `20261222120000_privacy_governance_part2` adds three tables:
  - `person_privacy_classifications`: append-only; OWNER only; a DECEASED entry needs live evidence; a missing entry means UNKNOWN, which is protected; the case-level status is the upper limit.
  - `personal_data_erasures`
  - `ai_disclosure_records`
- **`EXTERNAL_REDACTED` export scope:** OWNER only, and it needs a recipient. It is refused, with the refusal recorded, unless the case is cleared and its source licence is verified.
  - Redaction runs before all six renderers.
  - DNA is included only with consent for that specific recipient.
- **AI disclosure boundary:** protected details are withheld; names are scrubbed in both the context and the typed question; DNA is never sent; a disclosure record is written before routing.
- **Audited erasure** through `privacy-admin erase` (owner login only):
  - Blanking is allowed only in the same transaction as the matching erasure record.
  - Hashes and the ledger are kept, and the row is immutable afterwards.
  - The verifier lists the row under `erased_records` and detects residual or ledger mismatches.
- **`privacy-admin` CLI:** `classify-case`, `record-dna-consent`, `erase`.
- **SBOM:** a lockfile-based CycloneDX 1.5 generator (`npm run sbom`) with a production licence allowlist, as a blocking step in `build-test`.
- **Docs:** `docs/PRIVACY_GOVERNANCE.md`, `docs/AI_PROVIDER_DATA_POLICY.md`, `docs/DATA_RETENTION.md`, and FORENSIC_INTEGRITY_SPEC §18.
- **Contracts pointer:** current `PL-MR-11-privacy-compliance-governance`, next `PL-MR-12-release-readiness`.

### Still open
- **PL-MR-11 gates still unmet:**
  - security review findings triaged, with every critical/high finding closed;
  - FIF-028 CLOSED.
- **FIF-028 remaining work:**
  - a subject-access export (per-person data report);
  - destroying stored export and backup artifacts that still contain erased data;
  - terms of service and a privacy notice (operator and counsel);
  - the project licence decision (`UNLICENSED`);
  - the external security review.
- **FIF-026** stays OPEN until PL-MR-12 produces live secrets-manager deployment evidence.
- **Stale status text on main:** the roadmap, FIF-028 and `CODEX_CONTINUE_PROMPT.md` still say part 2 is "under review". Correct this, with the merge and run IDs above, **inside the next bundle's PR**. Never open a documentation-only PR.
- **Known limits, by design:**
  - Per-case backup is refused for a case with erasures; use a full-database backup instead.
  - `packet_label` and case free text cannot be erased.
  - Name scrubbing is a safeguard, not a guarantee.
  - Provider-side logs are outside ProofLine's control.
  - Provider retention, training and region terms are an operator verification table and are not asserted.
- **Branches:**
  - Merged feature branches (`pl-mr-0x/*`, `pl-mr-10/*`, `pl-mr-11/privacy-governance-part2`) remain. This environment's proxy refuses ref deletion.
  - Keep `main`, `pl-mr-11/privacy-compliance-governance`, `complete-proofline-chunks-011-012`, `feat/export-service`, `migrate-proofline-pr80-freeze-bundle` and `phase-proofline-nest-02-contracts`. Each of the last four has commits that are not on main.
  - Dependabot branches exist (`docker/node-25-alpine`, `helmet-9.0.0`, `types/node-24.19.5`) with no open PRs. Node 25 is outside the Node 24 LTS policy; do not adopt it.

### Next scheduled step
A complete, deep-dive audit of the repository at **1:40 pm CST (2026-12-16)**. As with the previous audit: write a report first, and make no changes until the operator approves.

---

## Part B: Continuation prompt for the next coding agent

> You are continuing ProofLine (`JLPARTIN/PROOFLINE-F-G-A-I-S`) at main `e9934fd`, with no open PRs. PL-MR-01 to PL-MR-10 are COMPLETE. PL-MR-11 is IN PROGRESS (parts 1 and 2 merged as #44 and #46). PL-MR-12 is planned.
>
> **Start here**
> 1. Fetch main and confirm the open PRs and required checks (build-test, database-integration, docker-runtime, validate).
> 2. Read `AGENTS.md`, `CODEX_CONTINUE_PROMPT.md`, `docs/MARKET_READY_ROADMAP.md`, `docs/FORENSIC_INTEGRITY_FINDINGS.md`, `docs/FORENSIC_INTEGRITY_SPEC.md` (§18 for privacy), `docs/PRIVACY_GOVERNANCE.md`, `docs/DATA_RETENTION.md` and `docs/AI_PROVIDER_DATA_POLICY.md`.
> 3. Verify actual paths before editing. Avoid broad rediscovery.
>
> **Environment**
> - Node 24 LTS (`.nvmrc`, engines `>=24 <25`) with npm 11; PostgreSQL 16.
> - The API runs as the restricted login in role `proofline_runtime`, never as the schema owner or a superuser. Migrations and the `privacy-admin` / `case:restore` CLIs use the owner login.
> - Validation commands: `npm ci`, `npm run audit:prod`, `npm run audit:all`, `npm run sbom`, `node scripts/security/scan-secrets.mjs`, `npm run db:verify`, `npm run typecheck`, `npm run lint`, `npm run test:coverage`, `npm run build`, `npm run test:integration` (needs `RUNTIME_DATABASE_URL`; run on a fresh migrated database), `bash scripts/db/restore-drill.sh`, `npm run test:upgrade`, `npm run test:e2e -- --trace off`, and `scripts/smoke/runtime-smoke.sh`.
>
> **Next work (operator to choose)**
> - **(a) PL-MR-11 part 3, if wanted before PL-MR-12:**
>   - subject-access export (a per-person report across packets, FAN nodes, DNA, classifications and ledger references, honouring redaction rules);
>   - a governed review and destruction workflow for stored export and backup artifacts that contain erased data, recorded and verifiable, which must not weaken the append-only protections;
>   - tests for each;
>   - recording PL-MR-11 part 2's merge evidence.
>   Then the operator supplies the ToS/privacy notice, the licence decision and the external security review, which close FIF-028 and PL-MR-11.
> - **(b) PL-MR-12, Release Readiness:** environments as code, CD with signed images and SBOM attestation, semver and a changelog, load tests against SLOs, an OpenAPI reference, the production recovery rehearsal (RPO/RTO), and secrets-manager deployment evidence that closes FIF-026.
>
> **Non-negotiable rules**
> - **Completion and bundling**
>   - Never claim a bundle COMPLETE until it is merged and its post-merge CI on main is verified green.
>   - One consolidated branch and one Large PR Bundle; never a documentation-only PR. Record the previous bundle's completion in the next bundle's PR.
>   - No placeholders and no fabricated evidence.
> - **Proof and AI**
>   - No automatic proof promotion.
>   - No caller-supplied PASS field, no AI self-attestation and no automatic certification.
>   - A historical PASS never authorizes a changed investigation.
>   - No AI confidence score substitutes for human genealogical judgment.
> - **Enforcement and security**
>   - Never weaken GPS-STRICT, strict CSP, or immutable evidence governance.
>   - Never weaken the privacy fail-closed defaults: UNKNOWN is protected, the case is the upper bound, there is no external export without clearance and a verified licence, and DNA needs explicit recipient-specific consent.
>   - Never grant the runtime superuser or extra privileges.
> - **Database**
>   - Never modify an applied migration; add a new forward migration instead.
>   - Never weaken database protections to simplify test cleanup.
>   - Never replace required real-PostgreSQL integration evidence with mocks.
>   - Do not bypass Prisma's safety guard on `migrate reset`.
> - **Code and history**
>   - Preserve the canonical monolith and chunks 001–012. Never modify or delete frozen monolith source.
> - **Dependencies and CI**
>   - Keep Node 24 LTS and all Dependabot protections.
>   - Keep GitHub Actions pinned by commit SHA, with no unpinned actions.
>   - Never skip, disable or quarantine a test to get CI green.
> - **Branches and PRs**
>   - Never approve or merge without the operator's explicit request.
>   - Delete a branch only when it is verified fully merged. Preserve `main`, protected and active branches, and `pl-mr-11/privacy-compliance-governance`.
> - **Privacy**
>   - Treat operator personal details as private.
>   - Put no model identifiers in commits, PRs or code.
>   - The absence of CI on the separate audit repository is not CI validation.
>
> **When you finish a unit of work**
> - Run the full local validation above on a fresh database.
> - Open the PR as a draft with a body that records the evidence and the open gates honestly.
> - Watch CI and fix root causes.
> - Report to the operator.
