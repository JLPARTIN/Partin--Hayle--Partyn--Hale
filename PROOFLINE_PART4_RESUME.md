# PL-MR-11 part 4 — resume notes (branch pl-mr-11/privacy-governance-part4, from main e383e92)
Done (WIP commit, typecheck clean, migration applies, db:verify no drift):
- migration 20261223120000_privacy_governance_part4 (export_artifact_destructions + export_records.artifact_destroyed_at, guarded update)
- schema.prisma ExportArtifactDestruction; contracts: EXPORT_ARTIFACT_DESTROYED, SUBJECT_ACCESS_INVENTORIED, ARTIFACT_DESTRUCTION_UNRECORDED, DestroyedArtifact, IntegrityReport.destroyed_artifacts
- verifier: destructions query + destroyed artifact checks + collectRecordedDestruction
Next:
1. case-tables.ts EXCLUDED_FROM_BACKUP += export_artifact_destructions (+ COMPATIBLE lists; case-restore.spec)
2. export.service download: destroyed -> GoneException 410 before quarantine check
3. privacy-admin.ts: destroyArtifacts(case, authorityRef, requestedBy) (lock case, quarantined & undestroyed, INSERT destruction xact 0, UPDATE artifact=''::bytea, artifact_destroyed_at=destroyed_at, ledger EXPORT_ARTIFACT_DESTROYED {destruction_id, export_id, erasure_id, artifact_sha256, authority_reference} — no content_hash); fix erase stored_artifacts_to_review to quarantined-undestroyed count
4. subject access: authority ref + requested-by, ledger SUBJECT_ACCESS_INVENTORIED (ids/counts, no content_hash), ledger refs via strpos(payload::text, id) for packet+fan+dna ids (computed before appending), sequential queries
5. erasure-manifest --out / reapply-erasures --manifest (idempotent, fail loudly); restore-drill section: after restore, erase+destroy on source, manifest, reapply on target, rerun = 0
6. CLI header/usage + parse; specs: verifier spec mock order (+destructions), privacy-admin.spec, export.service.spec 410
7. integration: privacy-part4.int-spec (destruction guard refusals, verify DESTROYED_HASH_RETAINED, 410, subject inventory scope+ledger event+no payload leak, concurrent erase/destroy), catalog RESTRICT list, persistence migration list, enforcement schema_migration, build-provenance SCHEMA_MIGRATION
8. docs: PRIVACY_GOVERNANCE, DATA_RETENTION, SPEC §18, README, roadmap (part 2 e9934fd runs 49865781312/49865781187; part 3 #47 e383e92 runs 49872732290/49872732309, partial), FIF-028, CODEX prompt
9. full validation, PR (draft), subscribe
Audit report: audit repo PROOFLINE_AUDIT_2026-12-16_PM.md (pushed).

## Status 2026-12-16 (afternoon): all steps done
Branch pushed at `ba6e2c0`; draft PR #48 opened. Local validation was full and green: unit 796, integration 186, drill with erasure_reapply, upgrade 11, e2e 5, smoke. Next: CI on PR #48, then the operator's review and merge.
