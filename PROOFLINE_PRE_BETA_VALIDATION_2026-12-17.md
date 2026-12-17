# ProofLine — Pre-beta validation record (2026-12-17)

**Repository:** `JLPARTIN/PROOFLINE-F-G-A-I-S`, main at `4504398` (development closeout, #62).
**Environment:** Claude Code cloud sandbox (Node 24.23, PostgreSQL 16, unrestricted outbound network). This is **not** the production or staging network.
**Scope:** live provider and catalog readiness, live checks on a case with made-up data, and the Android Codespaces guide (separate file).
**Roadmap:** unchanged. No new bundle was created. No operator gate is closed by this record.

---

## 1. Verdict

| Area | Result | Parity row status after this run |
|---|---|---|
| AI providers (rows 08, 14, 15, 18, 28) | **BLOCKED.** No valid AI credential was available (see §3). No AI request succeeded. | Unchanged: **NOT CONFIGURED** |
| Research Sweep catalogs (row 26) | **PARTIAL.** 3 of 4 public catalogs passed; Library of Congress failed (timeout); Brave not configured. | Unchanged: **LIVE VALIDATION PENDING** (operator review needed) |
| Codespaces start and test flow | **Verified in this sandbox** with the same commands, roles and database layout as the dev container. Not run on a real Android device. | n/a |
| Code defects found | **None.** No code change was needed, so no Large PR Bundle was opened. | n/a |

---

## 2. Readiness check (`npm run live:validate -- readiness`, 09:22 UTC)

- `live_request_made: false`, `ai_mode: OFF`.
- **AI providers:**
  - **anthropic, openai, google:** `NOT CONFIGURED`. Missing `AI_<P>_KEY`, `AI_<P>_MODEL`, `AI_<P>_ATTEMPT_CENTS`.
  - **local:** `NOT CONFIGURED`. Also missing `AI_LOCAL_ENDPOINT`.
- **Catalogs:**
  - archive, loc, books, scholarship: `CONFIGURED`.
  - web: `NOT CONFIGURED` (no `BRAVE_SEARCH_API_KEY`).
- No credential value appeared in the output (`credential: "set" | "not set"` only).

## 3. AI provider configuration attempts (genuine, unsuccessful)

1. **Anthropic: not possible from this environment.** The cloud environment's network-secret store refuses credentials for Anthropic's own hosts. No key was requested or used.
   - Supported alternative for the operator: an environment variable `AI_ANTHROPIC_KEY` on the deployment or Codespace (see the guide, §6), or a `*_FILE` mount.
   - Note: in a Claude cloud environment an environment variable is readable by every session and command in that environment.
2. **OpenAI: credential saved, but rejected by the provider.**
   - How it was entered: the operator was shown a secure form for `api.openai.com`, which reported `saved`. The value was never visible in the conversation or the repository.
   - First test: one free call to `GET /v1/models`, before any paid call. Result: `401 invalid_request_error / invalid_api_key`.
   - Retest after the 60 s proxy pickup delay: the same 401.
   - Confirmed: OpenAI's masked echo did **not** contain the placeholder, so the proxy did substitute the saved value. OpenAI rejected that value, and its masked form does not resemble an OpenAI key.
   - **Status: unresolved.** Replace the OpenAI network secret in the environment settings (environment menu → Edit → Network secrets) with a valid key, then re-run §5.
   - Charges: none. No completion request was sent.
3. **Google Gemini and Brave Search:** not requested; the operator did not select them.
4. **Spending cap chosen by the operator:** `AI_<P>_ATTEMPT_CENTS=5`. Not yet applied, because no provider was configured.

**Rows 08 (ROB-LEDGER), 14 (GRA), 15 (FAN), 18 (Adversarial Review) and 28 (AI router) remain NOT CONFIGURED.** Nothing in this record verifies them.

## 4. Catalog checks (`npm run live:validate -- run --target <t> --accept-charges`, 09:22 UTC)

Fixed query: `"Wilkes County" North Carolina 1850 census`.

| Target | Outcome | Results | Duration | Exit |
|---|---|---|---|---|
| archive (Internet Archive) | PASSED | 0 | 528 ms | 0 |
| loc (Library of Congress) | **FAILED**: "Transport failure or invalid index response" | 0 | 8 005 ms (timeout) | 1 |
| books (Open Library) | PASSED | 0 | 407 ms | 0 |
| scholarship (Crossref) | PASSED | 5 | 5 518 ms | 0 |
| web (Brave) | not run (not configured) | — | — | — |

A `PASSED` record shows connectivity and format compliance only. It says nothing about genealogical relevance or accuracy.

## 5. Live sweep on a synthetic case (through the real API, 10:20 UTC)

**Setup:**
- Disposable database `proofline_cs_test`, migrated by the schema owner.
- API run as the restricted runtime login (`proofline_app`), `NODE_ENV=development`, `PROOFLINE_SWEEP_ENABLED=true`.
- Account "Synthetic Validation", provisioned with `api-key:provision`.
- `RESEARCH_CORE`, `DOCUMENT_LAB` and `EXPORTS` granted through the audited `entitlements:admin` CLI (`--actor local-dev --authority-reference LOCAL-DEV`).

**Case:** "SYNTHETIC pre-beta validation case". Subject "Thomas Hale (synthetic)". Objective: locate him in Wilkes County, North Carolina, 1850. The person and the objective are invented for testing.

**Request:** `POST /api/cases/:id/research/sweep`, with:
- target "Thomas Hale";
- jurisdictions Wilkes County, North Carolina;
- years 1840–1860;
- all five automated catalogs;
- `publicDataConfirmed: true`.

**Response:** HTTP 201 in 8.1 s.

| Source | Status | Count | Note |
|---|---|---|---|
| archive | SEARCHED | 0 | year filter applied (`year:[1840 TO 1860]`) |
| loc | **FAILED** | 0 | "Transport failure or invalid index response" (8 s timeout) |
| books | SEARCHED | 0 | |
| scholarship | SEARCHED | 5 | e.g. doi.org/10.5962/bhl.title.32704, "The Woods and Timbers of North Carolina" (not relevant to the subject) |
| web | SKIPPED | 0 | "Subscription required" |
| genealogy (FamilySearch), federal (NARA), regional (state archives), geography, newspapers | SKIPPED | — | "Manual catalog and access review required." **Never searched; must never be reported as searched.** |

**Governance observed (correct):**
- All 5 candidates are `classification: INDEX_ONLY`, `verification: UNVERIFIED`.
- All 5 leads are `UNVERIFIED_PENDING` with `confidence: 0`.
- Nothing was promoted to evidence.
- The response states its limitations: "Index metadata only. First five hits per source. Only Archive filters by catalog year. Search syntax varies. No originals reviewed."
- The query expansion added the OCR-style variant "Thornas Hale".

## 6. Unresolved failures and limitations

| # | Item | Evidence | Disposition |
|---|---|---|---|
| U1 | **OpenAI credential rejected** (401 `invalid_api_key`) | §3 | Operator replaces the network secret; re-run. Not a ProofLine defect. |
| U2 | **No Anthropic path in Claude cloud network secrets** | §3 | Use an env var or a `*_FILE` mount on the operator's own host or Codespace. |
| U3 | **Library of Congress always fails the 8 s catalog timeout from this network** | Direct `curl` of the same `fo=json&c=5` endpoint returned **HTTP 200 in 34.7 s and 31.0 s**. Earlier (PL-MR-17) it was 13–17 s with 503. | **Candidate defect, not changed.** Raising the timeout would make every sweep wait up to the slowest catalog. That is a product decision. Re-measure from the deployment network first. The sweep already records the failure honestly as `FAILED` coverage. |
| U4 | Brave web search not configured | readiness | Optional; needs an operator subscription. |
| U5 | The sandbox network is not the deployment network | — | No row may be promoted on sandbox evidence alone (LIVE_PROVIDER_VALIDATION.md). |
| U6 | The Codespaces guide was not exercised on a physical Android device | — | The flow was verified in this sandbox; device-specific UI steps come from GitHub's browser UI and need a hands-on check. |

## 7. Regression checks run during this validation

- **Integration** against a database built exactly as the guide describes (the Prisma CLI creates it; the runtime login comes from the dev container): **217 / 217 passed** (23 files).
- **Playwright e2e**, desktop plus Pixel 7 phone viewport, axe WCAG 2.2 AA: **10 / 10 passed** (37 s).
- **First-run flow**, run as written in the guide: provision key → grant entitlements → start, then:
  - `GET /` returned 200 (web app served);
  - `GET /api/health` and `GET /api/health/ready` returned 200 `{"status":"ready"}`;
  - `POST /api/auth/session` returned 201 with `__Host-pl_session` (`HttpOnly; Secure; SameSite=Strict`).

  The `__Host-`/`Secure` cookie is why the guide says to open the app through the forwarded **https** Codespaces URL.
- The disposable database and the synthetic account key were discarded after the run.

## 8. What the operator must do to close the AI rows (unchanged procedure)

1. Configure one provider on an operator-controlled host or Codespace with **your own** key, through a Codespaces secret, deployment secret or `*_FILE` mount. Never paste a key into a conversation.
2. Set:
   - `AI_MODE=FAILOVER`;
   - `AI_<P>_MODEL` (a current model ID from the provider's console);
   - `AI_<P>_ATTEMPT_CENTS=5`.
3. Run `npm run live:validate -- readiness`, then `run --target <provider> --accept-charges --out <file outside the repo>`.
4. On a synthetic case, run ROB_LEDGER (08), GRA (14), FAN (15), ADVERSARIAL (18) and AUTO/FAILOVER routing (28).
5. Have a qualified researcher review the advisory output, then record the date, provider, model, outcome, record location and reviewer in `FRONTEND_PARITY.md`.

**Only the operator approves a status change. Release approval remains under operator control.**
