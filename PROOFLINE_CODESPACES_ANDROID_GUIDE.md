# ProofLine on GitHub Codespaces from an Android device

A short start-and-test guide. Everything runs in the Codespace; the Android device only needs a browser.

- **Verified:** every command below was run on 2026-12-17 in a Linux sandbox using the dev container's Node 24, PostgreSQL 16 and the same roles. Results: 217/217 integration tests, 10/10 e2e (desktop and Pixel 7), and the first-run flow.
- **Not verified:** the Android-specific screens (GitHub's own web UI) were not tested on a physical device.

## 1. What you need

- **Browser:** Chrome (or another Chromium browser) on Android.
  - The GitHub Mobile app does not open Codespaces; use the browser.
  - A tablet, a phone with a keyboard, or a Chromebook is much easier than a bare phone.
- **GitHub account:** one with access to `JLPARTIN/PROOFLINE-F-G-A-I-S` and Codespaces hours available. Stop the Codespace when you finish (§8).
- **Machine size:** 4-core is recommended (`npm ci` plus three builds). 2-core works, just more slowly.

## 2. Create the Codespace

1. In Chrome, open `github.com/JLPARTIN/PROOFLINE-F-G-A-I-S`.
2. If the page shows the cut-down mobile layout without a **Code** button, open the ⋮ menu and turn on **Desktop site**.
3. Tap **Code → Codespaces → Create codespace on main**.
4. VS Code for the Web opens in the browser. The dev container then runs `scripts/dev/codespace-setup.sh`, which:
   - checks Node 24;
   - runs `npm ci`;
   - applies migrations as the schema owner;
   - builds contracts, API and web app.

   This takes several minutes. Wait for the **"ProofLine is installed, migrated and built."** message.
5. Open a terminal: ☰ menu → **Terminal → New Terminal**.

## 3. First run (your own local account)

```bash
# 1. Create an account and its OWNER key. The key is printed ONCE; copy it into
#    your password manager. Note the account_id in the same output.
npm run api-key:provision -- --account-name "My Research"

# 2. Accounts start with no entitlements. Grant the research modules
#    (an audited operator action, so it uses the schema-owner login):
DATABASE_URL="$OWNER_DATABASE_URL" npm run entitlements:admin -- grant \
  --account <account_id> --entitlement RESEARCH_CORE,DOCUMENT_LAB,EXPORTS \
  --actor local-dev --authority-reference LOCAL-DEV

# 3. Start the API and web app on port 3000
npm start
```

**Open the app:**
1. When the "port 3000" notification appears, tap **Open in Browser**. Otherwise use the **Ports** tab → port 3000 → globe icon.
2. The address looks like `https://<name>-3000.app.github.dev`. Always use this **https** address: the sign-in cookie is `__Host-`/`Secure` and is not set over plain http.
3. Paste your key into the sign-in field. The page swaps it for a session cookie and never stores the key.

**Port visibility:** leave port 3000 **Private** (the default). Only your signed-in GitHub account can reach it. Do not make it Public.

## 4. Optional: the Research Sweep (live public catalogs)

The sweep is off unless the server is started with it enabled:

```bash
PROOFLINE_SWEEP_ENABLED=true npm start
```

Then, in a case, run Research Sweep and tick the public-data confirmation.

- **Searched automatically:** Internet Archive, Open Library and Crossref.
- **Library of Congress:** often exceeds the 8-second limit and is shown as `FAILED` coverage.
- **Manual only:** FamilySearch, NARA, state archives, maps and newspapers are listed for manual review and are never searched automatically.
- **Hits are leads, not evidence:** every hit is `INDEX_ONLY` / `UNVERIFIED`.

## 5. Run the tests

Stop the server first (Ctrl+C in its terminal).

**On-screen keyboards:** many Android keyboards have no Ctrl key. Use the terminal's **trash/kill** icon, or a keyboard app with a Ctrl key (for example Hacker's Keyboard).

```bash
# Unit tests (no database needed)
npm test

# --- A disposable test database (name must contain "test") ---
echo 'DROP DATABASE IF EXISTS proofline_test WITH (FORCE)' | \
  npx prisma db execute --url "$OWNER_DATABASE_URL" --stdin
echo 'CREATE DATABASE proofline_test' | \
  npx prisma db execute --url "$OWNER_DATABASE_URL" --stdin
export TEST_OWNER=postgresql://proofline:proofline@127.0.0.1:5432/proofline_test
export TEST_RUNTIME=postgresql://proofline_app:proofline_app_dev@127.0.0.1:5432/proofline_test
DATABASE_URL=$TEST_OWNER npx prisma migrate deploy

# PostgreSQL integration suite (runs the BUILT API as the restricted runtime login)
npm run build
DATABASE_URL=$TEST_OWNER RUNTIME_DATABASE_URL=$TEST_RUNTIME npm run test:integration

# Browser end-to-end tests (desktop + Pixel 7 viewport, WCAG 2.2 AA scans).
# Recreate the test database first (repeat the DROP / CREATE / migrate lines above).
npx playwright install --with-deps chromium
DATABASE_URL=$TEST_OWNER RUNTIME_DATABASE_URL=$TEST_RUNTIME npm run test:e2e -- --trace off
```

**Notes:**
- The runtime login `proofline_app` already exists in the dev container's PostgreSQL. It is created on first start, and the migrations grant it the restricted privileges in each database.
- The test commands never touch your `proofline` research database.
- Expected results on main `4504398`: integration **217 passed**, e2e **10 passed**.

## 6. Live AI and catalog validation (operator, with your own key)

**Never paste a key into a chat, an issue, a commit or a screenshot.**

1. **Store the key as a Codespaces secret** in GitHub: Settings → Codespaces → Secrets → **New secret**.
   - Name it, for example, `AI_OPENAI_KEY` (or `AI_ANTHROPIC_KEY` / `AI_GOOGLE_KEY`) and give it access to this repository only.
   - For the web catalog, use `BRAVE_SEARCH_API_KEY`.
2. **Restart the Codespace** so the secret appears as an environment variable. Codespaces offers a reload when secrets change.
3. **Add the non-secret settings** to the terminal session:
   ```bash
   export AI_MODE=FAILOVER AI_PROVIDER=openai
   export AI_OPENAI_MODEL=<current model id from your provider console>
   export AI_OPENAI_ATTEMPT_CENTS=5
   ```
4. **Run the checks:**
   ```bash
   npm run build
   npm run live:validate -- readiness                       # contacts nothing
   npm run live:validate -- run --target openai --accept-charges --out ~/openai-run.json
   npm run live:validate -- run --target scholarship --accept-charges --out ~/crossref-run.json
   ```
   - Keep the `--out` files **outside the repository**.
   - The tool refuses to overwrite a file and scans its output for your key.
5. **Grant `AI_ASSIST`** to your account the same way as in §3. Then, on a case with **made-up data only**, run the ROB_LEDGER, GRA, FAN and ADVERSARIAL workflows.
6. **Record the results.** A `PASSED` run proves connectivity and format only. Rows change status only after a qualified researcher reviews the output and the operator records it in `docs/FRONTEND_PARITY.md` (procedure: `docs/LIVE_PROVIDER_VALIDATION.md`).

## 7. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `ProofLine needs Node 24` | The Codespace was created without the dev container. Rebuild: Command Palette → **Codespaces: Rebuild Container**. |
| `EBADENGINE` from npm | Same cause: wrong Node/npm. Use the dev container. |
| Sign-in appears to work, then you are signed out | You opened `http://` or a non-forwarded address. Use the `https://…app.github.dev` URL. |
| 403 on a module | That entitlement was not granted (§3, step 2). |
| `Refusing to run integration tests against database …` | `DATABASE_URL` does not point at a database whose name contains `test`. |
| `RUNTIME_DATABASE_URL is required` | Export `TEST_RUNTIME` as shown in §5. |
| AI calls return nothing / readiness shows `NOT CONFIGURED` | A missing `AI_MODE`, `AI_<P>_MODEL` or `AI_<P>_ATTEMPT_CENTS`, or the Codespace was not restarted after adding the secret. |
| Library of Congress `FAILED` | Known: it answers slowly (13–35 s observed) and exceeds the 8 s catalog limit. Recorded honestly; no action needed. |

## 8. Stop or delete

- **Stop:** `github.com/codespaces` → ⋯ → **Stop codespace**. Your database volume is kept.
- **Delete:** the same menu → **Delete**. This removes the local database and every key you provisioned in it.
