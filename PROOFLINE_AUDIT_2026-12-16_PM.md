# ProofLine audit: main `e383e92` (2026-12-16, afternoon)

**Scope:** repository state after PR #46 (PL-MR-11 part 2) and PR #47 (PL-MR-11 part 3). This is a report-first audit. The operator then approved the fixes it proposes (see Decisions).

## 1. State

| Item | Finding |
|---|---|
| main | `e383e92`, the PR #47 squash merge by JLPARTIN at 2026-12-16T18:30:54Z |
| Open PRs | none |
| CI on main `e383e92` | run `49872732290` (build-test, database-integration, docker-runtime) and run `49872732309` (validate): **green** |
| CI on #47 head `99cfc24` | runs `49870745343` and `49870745316`: green |
| CI on #46 merge `e9934fd` | runs `49865781312` and `49865781187`: green (verified earlier) |
| Dependabot alerts / branch protection | not readable with this integration (HTTP 403). This is **not** evidence of a clean state |

## 2. PR #47 review

PR #47's own description says: "Partial implementation for CI feedback, not merge-ready… No acceptance gates claimed closed." It was merged anyway. It changed five files (+93/−4).

| # | Severity | Finding |
|---|---|---|
| A1 | MEDIUM | `subject-inventory` takes no authority reference and leaves no ledger record. A privileged read of one person's data is unaudited. |
| A2 | MEDIUM | Ledger references match only `payload->>'packet_id'`. Events for the person's FAN nodes (`fan_node_id`), DNA records (`dna_id`), classifications (`subject_id`) and erasures are missed. |
| A3 | MEDIUM | No PostgreSQL integration test covers the inventory, the artifact inventory or the download quarantine; there is one mocked unit test. The standing rule requires real-PostgreSQL evidence. |
| A4 | MEDIUM | Quarantine is not destruction. Bytes stay in `export_records.artifact` and remain readable to the owner login and in every backup. |
| A5 | MEDIUM | A full-database backup taken before an erasure restores the erased data and drops the erasure record, silently undoing the erasure. Nothing detects this. |
| A6 | LOW | `erase` reports `stored_artifacts_to_review` as every export in the case, while `artifact-inventory` counts only artifacts created up to the latest erasure. The two definitions differ. |
| A7 | LOW | The CLI file header does not document `subject-inventory` or `artifact-inventory`. `PRIVACY_GOVERNANCE.md` and `DATA_RETENTION.md` do not describe the quarantine. |
| A8 | LOW | `Promise.all` inside an interactive transaction: one connection serves the queries, so they run serially anyway. Harmless, but inconsistent with the rest of the code. |
| A9 | INFO | Download quarantine is case-wide and applies to both sharing scopes. That is conservative and correct. A refused download is not ledger-recorded, which is consistent with other refused reads. |

## 3. Status records (stale on main)
- The roadmap and the PL-MR-11 status still say part 2 is "under review". Part 3 (#47) is not mentioned.
- The FIF-028 progress entry and `CODEX_CONTINUE_PROMPT.md` have the same staleness.
- Per policy, the fix belongs in the next bundle PR, never in a documentation-only PR.

## 4. Residual personal data (checked)
- Ledger payloads of domain events carry only ids, hashes and `packet_label`. There are no names, notes or DNA measurements.
- The residual personal data the ledger can hold is therefore `packet_label`, already documented as non-erasable.

## 5. Decisions (operator, 2026-12-16)

Every item was approved as recommended:

1. **Audited artifact destruction.** Same pattern as erasure:
   - a same-transaction destruction record;
   - hashes and size kept;
   - the verifier reports "destroyed (hash retained)";
   - download returns 410.
2. **Audited subject-access inventory.**
   - It needs an authority reference and records a ledger event.
   - It finds every ledger event that references any of the person's records.
   - Real-PostgreSQL tests, concurrency included.
3. **Erasure manifest and re-apply** after any restore, exercised in the restore drill.
4. The scheduled 1:40 pm audit is cancelled; this audit replaces it.

**Delivery:** one consolidated PL-MR-11 part 4 bundle that also corrects the stale status records (A1–A8, plus section 3).
