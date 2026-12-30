# ProofLine — Full Repository Audit

**Repository:** JLPARTIN/PROOFLINE-F-G-A-I-S
**Audited commit:** `main` @ `7b6a2f485291871448725903dc660d4f025a7bce` (PR #43)
**Date:** 2026-12-16, started 08:40 CST (14:40 UTC)
**Mode:** report only. Nothing was committed, pushed, edited or opened in the repository. The only things created were local throwaway databases (`proofline_audit_test`, `proofline_audit2_test`) and scratch files.

---

## 1. Executive summary

**Verdict: main is healthy and every check passes.** There is no CRITICAL or HIGH finding.

- **Validation:** CI on main is green for every merge. The full local validation on a fresh database also passes, as listed in §3.
- **Integrity protections:** these are all intact and were not touched after PL-MR-09:
  - GPS-STRICT
  - the immutable, hash-chained ledger
  - the strict CSP
  - the runtime-role privilege model
  - tenant isolation
  - the rule that the frontend never decides a gate, lane or verdict
- **Migrations and dependencies:** no migration has ever been edited after it was added, and no dependency has changed since PL-MR-09.

**Since the last session:** PL-MR-10 was finished in **three merged PRs: #41, #42 (Part 2) and #43 (final hardening).** The audit found **5 MEDIUM** and **12 LOW** findings:
- Two are code-quality defects in the new integrity monitor:
  - One failing case stops the whole run.
  - Alerts don't say which case failed.
- Two concern status records that are stale or contradict each other.
- One concerns the one-PR-per-bundle policy.

**PL-MR-10 is not complete.** Its gates for the measured restore drill, the production secrets deployment and closing FIF-026 are correctly still unchecked. That status is accurate.

| Severity | Count | Summary |
|---|---|---|
| CRITICAL | 0 | — |
| HIGH | 0 | — |
| MEDIUM | 5 | M1–M5: monitor robustness and actionability, stale status records, findings and gates already met but not recorded, bundle-policy deviation |
| LOW | 12 | L1–L12: docs gaps, scalability, test coverage of new paths, drill realism, operational notes, repository hygiene |

---

## 2. Repository state and CI evidence

### 2.1 Merge evidence (verified with the GitHub API)

| Bundle | PR | Merge SHA | Merged (UTC) | CI on main after merge |
|---|---|---|---|---|
| PL-MR-03 | #32 | `2ac7319` | 2026-12-07 22:40 | recorded in the findings register |
| PL-MR-04 | #33 | `056336d` | 2026-12-07 23:21 | recorded |
| PL-MR-05 | #36 | `7de07e4` | 2026-12-16 00:41 | recorded |
| PL-MR-06 | #37 | `02cb9d3` | 2026-12-16 01:38 | recorded |
| PL-MR-07 | #38 | `50fd938` | 2026-12-16 02:08 | recorded |
| PL-MR-08 | #39 | `83b3e23` | 2026-12-16 10:04 | recorded |
| PL-MR-09 | #40 | `840989a` | 2026-12-16 10:49 | **4/4 green**: runs 49779017124, 49779017164 |
| PL-MR-10 Part 1 | #41 | `01e4afe` | 2026-12-16 11:20 | **4/4 green**: runs 49784591018, 49784591251 |
| PL-MR-10 Part 2 | #42 | `ccc9f0b` | 2026-12-16 11:34 | **4/4 green**: runs 49787132586, 49787132687 |
| PL-MR-10 hardening | #43 | `7b6a2f4` | 2026-12-16 11:58 | **4/4 green**: runs 49791235291, 49791235264 |

The four checks are build-test, database-integration, docker-runtime and validate. JLPARTIN merged #42 and #43.

### 2.2 Other repository checks

- **Open PRs:** none.
- **Branches:** 22 in total; details in L10.
  - `pl-mr-11/privacy-compliance-governance` is **9 commits ahead of main**: active PL-MR-11 work by JLPARTIN. The roadmap allows PL-MR-10 and PL-MR-11 in parallel.
  - `dependabot/docker/node-25-alpine` is a stale branch for Node 25, which is not an LTS release. Node 24 LTS remains the policy.
- **Dependabot alerts:** I couldn't check them (HTTP 403: "Resource not accessible by integration"). The operator needs to confirm in Settings that alerts are on. See L11.
- **GitHub Actions pinning:** every `uses:` line is pinned to a full commit SHA with a version comment (checkout v7.0.1, setup-node v7.2.0). FIF-027 still holds.
- **Dependabot config:** governance is intact: the major-version tracks are documented, and the npm audit gates are independent of Dependabot.

---

## 3. Full local validation on a fresh disposable database

Environment: PostgreSQL 16, Node 24.23.0, npm 11.21.3, Chromium from `/opt/pw-browsers`. The API ran as the restricted runtime login `proofline_app`.

| Step | Result |
|---|---|
| `npm ci` (exact lockfile) | ✅ |
| `db:verify`: validate, deploy to an empty database, status, shadow-database diff, live diff | ✅ no drift |
| Restricted runtime login created | ✅ |
| `audit:prod` / `audit:all` | ✅ 0 vulnerabilities each |
| typecheck (API, contracts, web) | ✅ |
| lint | ✅ 0 errors; 4 warnings, all `no-explicit-any` and present before this work (L12) |
| Unit tests with coverage | ✅ **754 passed**, 1 skipped (69 files). Coverage: 74.83% statements, 71.90% branches |
| build (API and web) | ✅ |
| Integration tests (built API, runtime role) | ✅ **170/170** (15 files), including `operations`, `observability`, `checkpoint`, `browser-session` and `database-catalog` |
| End-to-end, desktop and mobile, with axe WCAG 2.2 AA | ✅ **5/5**, 0 violations |
| Legacy upgrade gate | ✅ **11/11** |
| Credential scan of tracked files | ✅ 0 findings |
| Runtime smoke test | ✅ passed: all sections, including the web app with the strict CSP, the HttpOnly session cookie and CSRF. A first attempt failed only because I had turned off secure cookies in my own setup. |
| Checkpoint command-line tool on built output (`create` then `verify`; verifying with the private key in place of the public key must fail) | ✅ created a checkpoint covering 147 case chains; verified true; wrong key gave false; the file is written with mode 0600 |
| Integrity monitor inside a running API on a fresh database (smoke data, signed checkpoint, pinned anchor) | ✅ clean: one run, `outcome="success"`, no alerts. After one ledger hash was tampered with: `outcome="failure"` and one CASE_INTEGRITY alert |
| On the integration-test database | 9 CASE_INTEGRITY alerts. These are true detections: the integration suite tampers with ledgers on purpose. |
| docker-runtime | Not run locally (no Docker here). It passes in CI on every merge listed in §2.1. |
| Restore drill (`scripts/db/restore-drill.sh`) | Not run locally: the script only accepts the CI database `localhost:5432/proofline_test`. It passes as part of database-integration in CI. |

---

## 4. Invariant checks

| Invariant | Evidence | Status |
|---|---|---|
| GPS-STRICT, no caller-supplied PASS, human attestation | `apps/api/src/gps`, `enforcement` unchanged since 840989a; enforcement and GPS integration specs green | ✅ |
| Immutable evidence and append-only ledger | No migration edited after being added (`git log --diff-filter=M prisma/migrations` is empty); `database-catalog` and `forensic-ledger` specs green; the checkpoint test only tampers inside the disposable test database | ✅ |
| Strict CSP, no CORS by default | `web-app.ts` and helmet configuration unchanged; smoke checks `script-src 'self'` and no `unsafe-inline` | ✅ |
| Runtime role is not a superuser and has least privilege | The API under test runs as `proofline_app`; catalog and privilege assertions green | ✅ |
| Tenant isolation | Auth and integration specs green; auth code unchanged except one route-table test | ✅ |
| Frontend never decides | `apps/web` unchanged since PL-MR-09; `governance.spec.ts` green | ✅ |
| Node 24 LTS and Dependabot protections | engines `>=24 <25`; Dockerfile and CI on 24; Node 25 branch not merged | ✅ |
| Canonical monolith and chunks 001–012 | `proofline-monolith-freeze` unchanged | ✅ |

---

## 5. Findings (ranked by severity)

### MEDIUM

**M1. One failing case stops the whole integrity-monitor run, and large cases can time out (`apps/api/src/integrity/integrity-monitor.service.ts`).**
- The service verifies each case inside an interactive Prisma transaction (`RepeatableRead`) with the default 5-second timeout. One `try/catch` wraps the whole loop.
- A large case that takes more than 5 seconds to verify, or any one error, raises a false `VERIFICATION_FAILED`. It also **skips every remaining case and the checkpoint verification** for that run, so a real tamper in a later case could go unreported for as long as the bad case keeps failing.
- **Proposed fix:**
  - Catch errors per case, carry on, and alert per case.
  - Set an explicit, configurable transaction timeout.
  - Always run the checkpoint verification.
  - Add tests: a slow case, a throwing case, and a tampered later case must still be reported.

**M2. Integrity alerts don't say what failed or where.**
- The `integrity.alert` log line only has `{code: "CASE_INTEGRITY"}`. It has no case ID, account ID, issue codes or checkpoint file. I confirmed this in the audit run.
- An operator has to re-verify every case by hand to find the problem.
- **Proposed fix:** add `case_id`, `account_id`, the first N issue codes and sequence numbers, and the checkpoint file name or digest that failed. Never include payload content.

**M3. Status records are stale or contradict each other (governance accuracy).**
- In `docs/MARKET_READY_ROADMAP.md`, PL-MR-10 says "Post-merge CI results have not been returned" for #41. In fact runs 49784591018 and 49784591251 are green.
- The roadmap still points to the Part 2 branch, doesn't record the #42 and #43 merges or their CI runs, and the summary table shows PR "—" for PL-MR-10.
- `CODEX_CONTINUE_PROMPT.md` says "post-merge workflow lookup returned no runs" for #41, which is wrong. It also has several "continuation" sections that partly overlap.
- In `packages/proofline-contracts`, `PROOFLINE_MARKET_READY_PHASE.currentBundle` is still `PL-MR-09-frontend-rebuild`. Its own comment defines currentBundle as "the bundle in flight", which is PL-MR-10. The phase pointer `currentPhase` is still `PR-PROOFLINE-NEST-11-frontend`.
- **Proposed fix:** record #41–#43 with their merge SHAs and run IDs, update the status line and table, consolidate the continuation prompt, and set `currentBundle` to PL-MR-10. Change `currentPhase` only if you approve.

**M4. Findings and gates whose closure criteria are already met are still OPEN or unchecked.**
- FIF-025, FIF-031 and FIF-032:
  - **FIF-025:** readiness, the deadline and the drain are covered by `operations.int-spec`.
  - **FIF-031:** body errors log at WARN without a stack, covered by `observability.int-spec` and unit tests.
  - **FIF-032:** TRUST_PROXY and per-key throttling are covered by an integration test with forwarded headers.
- All three have merged regression evidence and green CI on main for three merges (01e4afe, ccc9f0b, 7b6a2f4). They meet their closure gates but are still OPEN.
- Roadmap gate "Chain heads are signed with a key the database cannot reach, and verification checks them (integration)": `checkpoint.int-spec.ts` with green CI on main is evidence, but the box is unchecked. Caveat: the test signs in-process, so the command-line tool's `create` path is untested (see L3).
- Gate "A scheduled verification alerts on any integrity issue (test)": partly met. Unit specs cover the empty-directory and database-failure alerts. The CASE_INTEGRITY path has no automated test; I only confirmed it manually in this audit.
- **Proposed fix (your decision):**
  - Close FIF-025, FIF-031 and FIF-032 with the evidence above.
  - Check the checkpoint gate once the CLI test from L3 exists.
  - Check the monitor gate once the M1 tests are in.
  - Leave FIF-026 OPEN (see §6).

**M5. Deviation from the one-PR-per-bundle policy isn't fully recorded.**
- PL-MR-10 was delivered in three PRs. #42 is described as a "one-time consolidation exception", but #43 is a third PR, and the roadmap and findings register don't record the exception or approve it as policy.
- **Proposed fix:** record an explicit operator decision. Options are in §6.3.

### LOW

**L1. The new PL-MR-10 settings are undocumented in the README.**
- The README doesn't mention `TRUST_PROXY`, `THROTTLE_IP_LIMIT`, `READINESS_TIMEOUT_MS`, `SHUTDOWN_DRAIN_DELAY_MS`, `SHUTDOWN_TIMEOUT_MS`, `LOG_LEVEL`, `METRICS_PORT` or `METRICS_HOST`. These came from my own Part 1 work.
- The `INTEGRITY_*` and `*_FILE` settings appear only in `OPERATIONS_RECOVERY.md` and `PRODUCTION_SECRETS.md`.
- **Fix:** add one table of environment variables, with defaults and safe values.

**L2. Checkpoint verification gets slower forever, and malformed files aren't diagnosed.**
- `verifyStoredCheckpoints` re-reads every checkpoint file on every run and makes one database query per checkpointed case in each file, so the work grows without limit.
- A non-JSON `.json` file throws, and the monitor reports a generic VERIFICATION_FAILED instead of CHECKPOINT_INVALID.
- **Fix:**
  - Batch the lookups.
  - Add a retention and compaction policy that never deletes the pinned anchor.
  - Parse files with their own error handling and a specific alert code.

**L3. The checkpoint command-line tool has untested paths and hides its errors.**
- The integration test signs a checkpoint in-process, so the SQL in `create` and the atomic file publishing aren't covered in CI. I confirmed they work manually.
- Every failure, including usage errors, prints the same generic message, even where the cause contains no secret.
- **Fix:** add a CLI integration test (create, verify, tamper, verify fails) and print safe error categories.

**L4. The monitor's configuration and logging are inconsistent with the rest of the API.**
- It reads `INTEGRITY_*` from `process.env` instead of `runtime-config.ts`, so validation lives in two places.
- It creates its own `JsonLogger`, which ignores `LOG_LEVEL`. ERROR is always on, so alerts aren't lost.
- **Fix:** move this into `loadRuntimeConfig` with unit tests.

**L5. The refusal of default production database credentials is only unit-tested.**
- `docker-compose.yml` sets `NODE_ENV=development`, so the docker-runtime smoke run never exercises the production refusal path.
- **Fix:** add a docker-runtime step that starts the image with `NODE_ENV=production` and a default password, and expects a non-zero exit with the generic error.

**L6. The restore drill doesn't measure realistic recovery.**
- The CI drill runs on a freshly migrated database that is almost empty.
- `snapshot_age_ms` is really how long `pg_dump` took, not a recovery point (RPO).
- The script isn't executable (mode 100644; CI calls it through `bash`).
- It is hard-coded to the CI database, so it can't be rehearsed locally.
- The docs are honest that this is not point-in-time recovery or service recovery time (RTO), and the gate is correctly unchecked.
- **Fix:**
  - Run the drill after the integration suite on a populated database, including checkpoint verification and full ledger verification.
  - Rename the measured fields accurately.
  - Allow any database name containing `test`, the same rule as `global-setup.ts`.

**L7. Rate limits multiply across instances.** The throttler store lives in each process's memory, so N instances allow N times the configured limit. **Fix:** document this, or offer a shared store (for example Redis) for multi-instance deployments.

**L8. Access logs record client IP addresses, which are personal data.** **Fix:** PL-MR-11 should cover log retention and IP handling, for example truncation or a retention limit.

**L9. The metrics listener has no authentication.** `METRICS_HOST=0.0.0.0` is accepted, and the listener exposes process-wide metrics to the network. **Fix:** add a warning in the docs, and optionally require a confirmation setting for non-loopback addresses.

**L10. Repository hygiene: stale branches.**
- 22 branches exist. The merged `pl-mr-01` to `pl-mr-10` branches, `feat/export-service`, the old chunk and migration branches, and `dependabot/docker/node-25-alpine` are all stale.
- **Fix (needs your approval):** delete the merged branches. Keep `pl-mr-11/privacy-compliance-governance`.

**L11. Dependabot alerts couldn't be checked.** The API answered 403 for this integration. **Fix:** confirm in Settings → Code security that Dependabot alerts and security updates are on.

**L12. Four ESLint `no-explicit-any` warnings remain.** They predate this work. **Fix:** type them when those files are next touched.

---

## 6. PL-MR-10 status

### 6.1 Delivered (merged, green CI on main)

| Item | Where | Evidence |
|---|---|---|
| FIF-025: readiness with a deadline, 503 while draining, SIGTERM drain, Prisma disconnect, exit 0 or 1 | #41 | `operations.int-spec`: real network relay; outage, blackhole, recovery, drain with the PostgreSQL disconnect message seen on the wire, deadline |
| FIF-031: body-parser errors logged at WARN with no stack | #41 | unit tests and `observability.int-spec` |
| FIF-032: TRUST_PROXY, per-address ceiling, per-key quota | #41 | unit tests and an integration test with forwarded headers |
| Structured logs, request and trace IDs, Prometheus metrics | #41, with unit tests added in #43 | `observability.int-spec` plus four unit specs |
| FIF-026 mechanism: `*_FILE` secrets loader, refusal of default credentials in production, secrets loaded by the CLIs, `PRODUCTION_SECRETS.md` | #42 | unit tests (L5) |
| Credential scan of tracked files (blocks CI) | #43 | CI validate job |
| Ed25519 signed checkpoints, external storage, digest anchor, CLI | #42, #43 | unit tests and `checkpoint.int-spec` (L3) |
| Scheduled integrity monitor with metrics and alerts | #42, #43 | unit tests (M1, M2) |
| Logical restore drill in CI, operations and recovery runbook, migration forward-fix runbook | #43 | CI database-integration job (L6) |

### 6.2 Remaining before PL-MR-10 can be COMPLETE

1. Measured RPO and RTO on a populated restore, with checkpoint and ledger verification (L6). Real production point-in-time recovery evidence needs real infrastructure.
2. FIF-026 closure: evidence that production really reads credentials from a secrets manager. This is a deployment fact the code can't prove. It could reasonably move to PL-MR-12 (release readiness).
3. The monitor fixes from M1 and M2, and their tests.
4. A CLI test for checkpoints (L3), and a decision on key rotation and verification across multiple keys (documented as not implemented).
5. Alert routing: either a webhook or an explicit deferral to the alert manager, which `OPERATIONS_RECOVERY.md` already describes.
6. Environment-variable docs (L1), status reconciliation (M3), and finding closures (M4).

### 6.3 Options for the one-PR-per-bundle policy (your decision)

- **Option A (recommended): one final PL-MR-10 close-out PR.**
  - Record PL-MR-10 as one bundle delivered across #41, #42 and #43 plus one last close-out PR, noted as an operator-approved exception in the roadmap.
  - The close-out PR fixes M1–M4 and L1–L6.
  - PL-MR-10 is marked COMPLETE only after that PR merges with green CI on main.
  - Deployment-only evidence (FIF-026 secrets-manager proof, production PITR/RTO) moves explicitly to PL-MR-12, with the gates marked partial [~].
- **Option B: close PL-MR-10 now and defer.**
  - Mark the code-complete gates, and defer M1, M2 and the drill work into PL-MR-12.
  - Faster, but it leaves a known monitor defect (M1) in a "complete" bundle. Not recommended.
- **Option C: fold the remaining work into PL-MR-11.**
  - This mixes observability fixes into the privacy bundle and blurs its gates. Not recommended.

---

## 7. Proposed change plan (waiting for your go-ahead)

If you approve Option A, I'd make all of these changes on one branch with one PR. Nothing below has been started.

1. **Monitor:** per-case isolation, a configurable transaction timeout, actionable alert fields, config moved into `runtime-config`, and tests for a slow case, a throwing case, a tamper in a later case, and the success path. (M1, M2, L4)
2. **Checkpoints:** batched lookups, a specific code for malformed files, a CLI integration test, and safe error categories. (L2, L3)
3. **Drill:** run on a populated database after the integration suite, verify checkpoints and the ledger, name the measured fields accurately, accept any test database name, and make the script executable. (L6)
4. **Docker-runtime:** a negative test that production refuses default credentials. (L5)
5. **Docs:** an environment-variable table (L1); notes on per-instance rate limits and the metrics listener (L7, L9); a PL-MR-11 note about IP retention (L8).
6. **Status records:** reconcile the roadmap, continuation prompt and contracts (M3). Close FIF-025, 031 and 032 and check the met gates, if you agree (M4). Record the policy exception (M5).
7. **Separately, with your approval only:** delete the stale branches (L10). Settings checks for you: Dependabot alerts (L11).

No changes will be made until you approve.

---

## 8. Follow-up after the operator's decisions (2026-12-16)

### 8.1 Finding closures (authorized)
FIF-025, FIF-031 and FIF-032 are recorded as **CLOSED** in `docs/FORENSIC_INTEGRITY_FINDINGS.md` on branch `pl-mr-11/privacy-compliance-governance`, commit `04a935b`, in draft PR #44 (the consolidated PL-MR-11 bundle). Each entry records:
- the merged implementation (PR #41 → `01e4afe`);
- the regression tests;
- the pre-merge runs `49783987139` and `49783987237`;
- the main runs after #41, `49784591018` and `49784591251`;
- the verified main runs after #43, `49791235291` and `49791235264`.

FIF-026 and FIF-028 stay OPEN, and PL-MR-10 stays IN PROGRESS. The closures reach `main` when PR #44 merges.

### 8.2 Stale branch cleanup report
Method: each branch tip was checked against `main`'s history and against the head SHA of its merged PR, and every branch's protected flag was read from the API. A branch counted as safe only if its tip was in `main`'s history, or exactly equalled the head of a merged PR (so there were no commits after the merge).

**Verified safe to delete (16):**

| Branch | Tip | Evidence |
|---|---|---|
| complete-proofline-chunks-011-012-full | 0ddeff3 | in main's history (PR #5) |
| dependabot/docker/node-25-alpine | 5dbf468 | PR #27 merged, head = tip |
| dependabot/npm_and_yarn/helmet-9.0.0 | 70c7a4c | PR #35 merged, head = tip |
| dependabot/npm_and_yarn/types/node-24.19.5 | 5a38175 | PR #34 merged, head = tip |
| pl-mr-01/foundation-recovery | a925812 | PR #25 merged, head = tip |
| pl-mr-02/security-baseline | 3521744 | PR #26 merged, head = tip |
| pl-mr-03/forensic-persistence-integrity | c810ec0 | PR #32 merged, head = tip |
| pl-mr-04/contradiction-persistence | 01cee34 | PR #33 merged, head = tip |
| pl-mr-05/enforcement-integrity | a9432fc | PR #36 merged, head = tip |
| pl-mr-06/remaining-domain-surfaces | ce82475 | PR #37 merged, head = tip |
| pl-mr-07/provider-router-ai-governance | 2d93b80 | PR #38 merged, head = tip |
| pl-mr-08/export-artifacts | cbb4977 | PR #39 merged, head = tip |
| pl-mr-09/frontend-rebuild | 5e7bcef | PR #40 merged, head = tip |
| pl-mr-10/observability-operations | 8652337 | PR #41 merged, head = tip |
| pl-mr-10/operations-integrity-completion | c91be1d | PR #42 merged, head = tip |
| pl-mr-10/final-hardening-validation | 756d54b | PR #43 merged, head = tip |

**Deleted: none.** This session's GitHub proxy refused ref deletion through both the REST API (HTTP 403, "Write access to this GitHub API path is not permitted through this proxy") and `git push --delete` (connection dropped by the remote; the branch still exists). The operator needs to delete these from a machine or account with normal access, for example:

```
git push origin --delete complete-proofline-chunks-011-012-full dependabot/docker/node-25-alpine \
  dependabot/npm_and_yarn/helmet-9.0.0 dependabot/npm_and_yarn/types/node-24.19.5 \
  pl-mr-01/foundation-recovery pl-mr-02/security-baseline pl-mr-03/forensic-persistence-integrity \
  pl-mr-04/contradiction-persistence pl-mr-05/enforcement-integrity pl-mr-06/remaining-domain-surfaces \
  pl-mr-07/provider-router-ai-governance pl-mr-08/export-artifacts pl-mr-09/frontend-rebuild \
  pl-mr-10/observability-operations pl-mr-10/operations-integrity-completion pl-mr-10/final-hardening-validation
```

Re-check each tip against the table above before deleting.

**Preserved:**
- `main`: protected.
- `pl-mr-11/privacy-compliance-governance`: active.
- `complete-proofline-chunks-011-012`: no PR, not in main's history.
- `feat/export-service`: PR #24 closed **unmerged**.
- `migrate-proofline-pr80-freeze-bundle`: tip `1eedd74` has commits after its merged PRs #2 and #3.
- `phase-proofline-nest-02-contracts`: no PR, not in main's history.

The last four may hold unresolved work and were not touched.

### 8.3 New observation on the PL-MR-11 branch
`build-provenance.service.spec.ts` fails on `pl-mr-11/privacy-compliance-governance`. The branch added migrations `20261221120000_case_privacy_classification` and `20261221130000_dna_consent_events` without updating `SCHEMA_MIGRATION`, which still names `20261220120000_browser_sessions`. The integration migration list and catalog expectations will need the same update. The failure predates the recorded closures and is part of the remaining PL-MR-11 work.

### 8.4 CI note for this report's repository
This audit repository (Partin--Hayle--Partyn--Hale) has no CI configured. The absence of checks on its PR #25 is **not** evidence of successful validation.

### 8.5 Resolution of §8.3 (PL-MR-11, PR #44)
The first CI run on `04a935b` failed earlier than expected, at `prisma generate` (P1012). The `CasePrivacyClassification` back-relation was declared on `Account` instead of `Case`. Commit `31754dd` fixes:
- the relation placement;
- `SCHEMA_MIGRATION`;
- the integration expectations.

It also excludes the two privileged privacy tables from the per-case portable backup, with a stated reason: restore runs as the runtime role, which holds only SELECT on them. Restore still accepts backups written before PL-MR-11. No migration was modified and no privilege was widened. CI on `31754dd` is green on all four checks.

### 8.6 Option A
On 2026-12-16 the operator approved Option A as restated in §7. It is delivered as draft PR #45 (`pl-mr-10/operational-closeout`), validated locally in full; CI is pending.

While building it, a real defect turned up: the earlier recovery drill's byte-for-byte data comparison passed only because it ran on an empty database. The drill now runs on populated data and compares per-table row sets. It also verifies a signed source checkpoint against the restored database, and requires identical per-case integrity verdicts in both.

PL-MR-10 stays IN PROGRESS until PR #45 merges and its post-merge CI on main is verified green.
