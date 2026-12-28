# Changelog

## 3.8.56.0

- Upstream base bumped to `v3.8.56` (tag `1644dcc888f310047d4938f003ea535579475485`, released 2026-12-24; the cycle spans 1,314 PRs and 1,427 changelog entries)
- Upstream behavior changes to review before upgrading (from the v3.8.56 release notes):
  - **API-key groups with model rules** now apply to combos, `/v1/search`, `/v1/web/fetch`, embeddings, images, video, audio, moderation and rerank — not only direct chat. Check each group allows the models/combos its keys use (`search` / `web-fetch` for those routes)
  - **API-key budgets**: every daily, weekly and monthly limit above 0 now blocks in its own period (previously only the "Reset Interval" limit did). Set unwanted limits to 0 in **Costs > Budget**
  - **Process-spawning routes** (CLI tools, plugins, skills, tunnels, auto-update, MITM, embedded services, ACP agents) now require a dashboard session or an API key with the `manage` scope. In Docker this applies even from the same machine; enable **Require login** or set `INITIAL_PASSWORD`
  - **IP access lists** now follow standard CIDR prefix rules (`0.0.0.0/0` matches every IPv4 address) and IPv6 CIDR entries take effect; re-check Block/Allow lists after upgrading
  - Browser-backed providers need Chromium downloaded again for the new Playwright (not relevant to this add-on's bundled standalone image unless you installed them yourself); disabled combos now answer `400 Routing combo is inactive`
  - Claude Web (`cw/`) old models now answer 400; Arena (`lmarena/`) model list was replaced (old aliases mostly 404)
- `07-command-code-session-id` — **removed**: upstream #23311 shipped in v3.8.56 (the provider endpoint now sends a conversation-stable `CommandCode-Session-Id` header itself, including the native client-header override). The `.55.1` backport is no longer needed
- `02-quota-refresh-apikey` — **reworked**:
  - The refresh half is replaced by upstream's new opt-in flag `APIKEY_QUOTA_REFRESH_ENABLED` (#22007, default off). The runner sets `ENV APIKEY_QUOTA_REFRESH_ENABLED=true` to preserve the add-on's background quota refresh for API-key providers such as command-code and opencode-go; a dashboard feature-flag override still wins
  - The hydration half remains required: `getQuotaCache()` still reads only the in-memory cache, while routing call-sites read through it. The patch now extracts `getCachedQuotaEntry()` (preserving the Codex owner-epoch fence) and hydrates from `quota_snapshots` on a miss; `hydrateQuotaCacheFromSnapshots()` reads through that accessor instead of `getQuotaCache()` so the two do not recurse
- `01-opencode-monthly-alias` — **regenerated** against upstream's new `matchesResetWindowKey()` helper. Still needed: `quotaScoring.ts` does not treat `mcp_monthly` as monthly (the provider-specific alias in `expiryFirstMetrics.ts` does not reach `getWindowsMapQuotaWindow`); the alias is now added in the helper
- `03-reset-aware-monthly-pace` — applies with a 5-line offset; upstream still has no `pace` monthly mode and keeps the 25% monthly blend untouched
- `04-provider-quota-window-aliases` — applies with a 6-line offset; upstream still does not map command-code's `credits` / `five_hour` in `normalizeQuotaWindows`
- `05-command-code-slow-enrichments` — applies with a 28-line offset; still needed and coexists with upstream's `PLAN_CREDIT_CAPS` / `PLAN_ID_ALIASES`
- `06-models-dev-commandcode-map` — applies with a 4-line offset; still needed (`models.dev` has no `commandcode` entry in `MODELS_DEV_PROVIDER_MAP`)
- Dockerfile: base image bumped from `node:26.13.0-trixie-slim` to `node:26.15.1-trixie-slim` (upstream v3.8.56 fixes the V8 `JSON.parse()` use-after-free, CVE-2026-143945). Workspace set unchanged (`open-sse`, `browser-pool`, `ui-kit`). Healthcheck start period raised from 15s to 180s to match upstream (first boot can spend >60s on migrations)
- Verified locally against a clean `v3.8.56` clone: all six patches apply in order with 0 fuzz and each introduced symbol appears once; `npm ci` + native `better-sqlite3` rebuild succeeds; targeted unit tests pass 76/78. The two failing assertions are in upstream's new `kimi-apikey-quota-and-ui.test.ts` and expect `getQuotaCache()` to return `null` after a cache eviction — patch 02 intentionally changes that by hydrating persisted snapshots (the documented hydration half), so those are expected local deviations

## 3.8.55.1

- `07-command-code-session-id` — **new**, backport of upstream [#23311](https://github.com/cheaper-inference/OmniRoute/pull/23311) (shipped in `v3.8.56`). Command Code's Provider API now rejects requests without a per-conversation `CommandCode-Session-Id` header (`400 Missing session ID`). The id is reused from the client session (e.g. opencode's `x-opencode-session` / `x-session-affinity`) or derived from the conversation prefix
- A custom `CommandCode-Session-Id` header set on the connection still overrides the derived id: remove it if it was added as a workaround
- **Drop patch 07 when bumping to `v3.8.56` or later**

## 3.8.55.0

- Upstream base bumped to `v3.8.55` (tag `dc272bfe`, released 2026-12-06; 142 commits over the `.54` cycle)
- **Do not target `v3.8.54-hotfix.1`** (`d76ee27a`, 2026-12-02): it is a *parallel* line on top of `.54`, NOT an ancestor of `.55`. Its one runtime fix (antigravity Argon entitlement for Gemini 4, `#21132`) is already present in `.55` — verified: `src/lib/usage/providerLimits/argonExclusions.ts` is identical in both tags. Pinning the hotfix would drop everything `.55` shipped
- All six patches still apply; **none is superseded**. Five apply exactly, `03` needs a 6-line offset, `02` is regenerated (see below)
- `02-quota-refresh-apikey` — **regenerated against v3.8.55** (the previous copy applied with `fuzz 2`). Still required: `refreshEntry` keeps `authType !== "oauth"` and `getQuotaCache` still returns early without hydrating. The regeneration preserves the anti-recursion rule documented in the Dockerfile: `getQuotaCache` hydrates on the miss, while `hydrateQuotaCacheFromSnapshots` reads the map directly instead of calling back into `getQuotaCache`
- `03-reset-aware-monthly-pace` — applies with a 6-line offset. `.55` grew the monthly-related code by ~116 lines, but inside `scoreExpiryFirstQuota`, not `scoreResetAwareQuota`; there is still no `pace` mode upstream (`scoreDepletionPace`: 0 occurrences)
- `05-command-code-slow-enrichments` — applies with a 28-line offset and coexists with `.55`'s new `PLAN_CREDIT_CAPS` / `PLAN_ID_ALIASES` (upstream now derives the credits total from a per-plan cap; the patch only adds timeouts + caches for the slow `/alpha` enrichments). Single `creditsTotal` assignment after applying — no double logic
- `04-provider-quota-window-aliases` and `06-models-dev-commandcode-map` — apply exactly; upstream `normalizeQuotaWindows` still maps only `session`/`code_5h` and `weekly`/`code_7d`, with no command-code keys (`five_hour`/`credits`), and `modelsDevSync/transform.ts` has no `commandcode` mapping
- `01-opencode-monthly-alias` — **kept, but now nearly redundant**: see the note below
- Dockerfile: follow upstream's base-image bump from `node:26.12.1-trixie-slim` to `node:26.13.0-trixie-slim` (the handoff only bumps the source tag). The workspace set is unchanged (`open-sse`, `browser-pool`, `ui-kit`), so the manifest copies stay as they were
- Verified locally as well: all six patches apply on a clean tag, `npm ci` with the new lockfile succeeds, `wreq-js` and `better-sqlite3` load, and `quota-cache-hydrate-5015` + `models-dev-commandcode-map` + `generic-quota-fetcher` pass 28/28
- Note on patch 05 vs the new plan caps: upstream now derives `total` from `PLAN_CREDIT_CAPS` (`individual-goat` = 70) and only falls back to `periodUsed + remaining` when there is no cap. Patch 05 keeps that fallback accurate by making the subscription/summary calls succeed where they used to time out, but with a known plan the cap wins — so the credits row is bound by the cap, not by the monthly API figure

### Absorbed / superseded upstream work

| Local change | Upstream status in v3.8.55 | Action |
|---|---|---|
| Alias `mcp_monthly` → monthly (patch 01) | **partially absorbed**: `getOpencodeUsage` still files the plan window as `mcp_monthly`, but `.55` added `MONTHLY_WINDOW_KEY_BY_PROVIDER` in `src/sse/services/expiryFirstMetrics.ts` which already aliases `mcp_monthly`→`monthly` for `opencode-go`/`opencode-zen`, and the bespoke opencode fetcher now emits a structural top-level `windowMonthly` too | **keep for now, candidate to drop**: our patch covers the `quotaScoring` paths that read the raw `windows` map (`getWindowsMapQuotaWindow`), which upstream's per-provider alias does not reach. Re-evaluate on the next bump |
| `credits` total for command-code (old 3.8.51.1 fix, already dropped from the set) | **fully absorbed** by `PLAN_CREDIT_CAPS` + `PLAN_ID_ALIASES` + the monthly/extra split in `.55` (`#20587`, `#20816`) | nothing to do — it is no longer one of our patches |
| Snapshot hydration accessor (patch 02, hydration half) | **partially absorbed**: `.55` ships `getQuotaCacheOrSnapshot()` (#18541), but only `expiryFirstAccountSelection.ts` uses it; `getQuotaCache()` and the routing call-sites still miss snapshots | keep patch 02 |
| Reset-aware monthly window (old patch 01 of the `.50` era) | **fully absorbed** upstream since `.52` (#15480) | already dropped |

## 3.8.54.0

- Upstream base bumped to `v3.8.54` (tag `1c880c5c`, released 2026-11-17; 920 commits over the `.53` cycle, ~66% of the diff is `docs/`, ~15% `tests/`, ~12% runtime)
- All six patches still apply; **none is superseded**. Five apply exactly, `03` needs a 6-line offset:
  - `01-opencode-monthly-alias` — exact. Upstream still does not recognise `mcp_monthly` as the monthly window in `getWindowsMapQuotaWindow`
  - `02-quota-refresh-apikey` — **regenerated for v3.8.54 and reworked**, not just re-anchored: `getQuotaCache()` now starts with a Codex owner-epoch check that returns early, and `hydrateQuotaCacheFromSnapshots()` calls `getQuotaCache()` on entry. Applying the old patch text verbatim makes the two functions call each other (`RangeError: Maximum call stack size exceeded`, reproduced on `tests/unit/quota-cache-hydrate-5015.test.ts`, 3/3 failing). The regenerated patch hydrates on the miss **and** reads the cache map directly inside the hydrator
  - `03-reset-aware-monthly-pace` — applies exactly against the new tag context (offset -6 on two hunks, 0 fuzz). Upstream's monthly blend (25%) and weights are untouched
  - `04-provider-quota-window-aliases` — exact. Upstream maps `session` / `session (5h)` / `code_5h`, still not command-code's `five_hour` / `credits`
  - `05-command-code-slow-enrichments` / `06-models-dev-commandcode-map` — exact; neither `usage/command-code.ts` nor `modelsDevSync/transform.ts` changed in the range (the executor did, the usage adapter did not)
- Nothing in `v3.8.53..v3.8.54` reverses a local fix, and none of the watchdog/504 issues recorded in the `.53` audit is fixed here either: `omni-sse/utils/directResponseStartTimeout.ts` only gains an image-request floor (`OMNIROUTE_DIRECT_IMAGE_HEADERS_TIMEOUT_MS`) plus a message change; the reasoning/local floors and the #13703 retry ceiling are unchanged from `.53`
- Data: 18 new migrations (`226`..`241`), all additive (`ALTER TABLE ... ADD COLUMN`, `CREATE TABLE IF NOT EXISTS`, indexes). Replayed against a copy of the production `storage.sqlite` (ledger at 225): 18/18 applied, 0 failures, row counts unchanged
- Dockerfile: base image and workspace layout unchanged upstream (still `node:26.12.1-trixie-slim`, same three workspaces). Upstream added `COPY LICENSE` to its runner; not needed here (this addon's runner is a local replica)
- Verified: the six patches apply in order on the tag, the patched tree is byte-identical to the hand-audited tree, the introduced symbols appear once each, `tsc` reports no diagnostics in the touched files, and `quota-cache-hydrate-5015`, `quota-cache-snapshot-dedup-4438`, `quota-cache-is-exhausted-per-window-5923`, `quota-cache-freshness`, `generic-quota-fetcher`, `reset-aware-request-scope-12600` and `models-dev-commandcode-map` all pass
- Verified locally on this machine as well, independently of the handoff: all six patches apply with 0 fuzz on a clean `v3.8.54` clone, `quota-cache-hydrate-5015` + `models-dev-commandcode-map` pass 5/5 after `npm ci`, and re-introducing the `.53` behaviour by hand (`getQuotaCache` falling back to the hydrator) reproduces `RangeError: Maximum call stack size exceeded` 3/3 — so the rework is load-bearing, not cosmetic

## 3.8.53.0

- Upstream base bumped to `v3.8.53` (tag `599a2d83`, released 2026-11-06)
- All six patches still apply; **none required rework** — audited against the tag:
  - `01-opencode-monthly-alias` — applies with offset (upstream exported `parseResetTimeMs` / `getQuotaWindowEntries` and added `fractionReported`, none of which touch the alias)
  - `02-quota-refresh-apikey` — **regenerated against v3.8.53** (the old copy applied with fuzz 1-2 after `quotaCache.ts` grew; the new one applies exactly and produces a byte-identical result). v3.8.53 added the read-through accessor `getQuotaCacheOrSnapshot` (#18541) but did NOT switch `getQuotaCache` to it, and `refreshEntry` still drops non-oauth connections — the bug this patch fixes is alive
  - `03-reset-aware-monthly-pace` — applies with offset; the check for `fractionReported === false` added in v3.8.53 flows through `monthlyRemaining` unchanged
  - `04-provider-quota-window-aliases` — applies with offset; upstream maps `session`/`session (5h)`/`code_5h` but still not command-code's `five_hour`/`credits`
  - `05-command-code-slow-enrichments` / `06-models-dev-commandcode-map` — their files are untouched between v3.8.52 and v3.8.53, so both apply exactly
- Nothing in `v3.8.52..v3.8.53` reverses a local fix: the release is 5 commits (release bump + CI/Docker/Electron), and the only logic drift in our files is `quotaCache.ts` (+401 lines: snapshot read-through accessor, Codex-specific hydration, `isQuotaExhaustedForRequest` now hydrates) and `quotaScoring.ts` (+202: helper exports, `fractionReported`, a new expiry-related block)
- Dockerfile: pin the base image to `node:26.12.1-trixie-slim` (upstream's CA fix — 26.12.0 still trusted the compromised eMudhra intermediates) and copy the new `packages/ui-kit` (plus the existing `packages/browser-pool`) workspace manifests before `npm ci`, so npm materializes the workspace links that the v3.8.53 build imports
- Verified with the handoff `verify.sh`: all six patches apply in order on the tag, with the expected symbol counts and no double application; the regenerated patch 02 applies exactly (no fuzz)

## 3.8.52.1

- Add `06-models-dev-commandcode-map.patch`: models.dev keys the provider `commandcode` while OmniRoute uses `command-code` (alias `cmd`), so a models.dev sync wrote pricing/capabilities under a key no request reads and every command-code call logged $0 in analytics. The map now writes under both ids; the new unit test covers the transform
- No runtime change while the models.dev sync stays disabled (default). The live command-code pricing comes from the user table (`namespace=pricing`), which still takes precedence
- Upstream v3.8.52 is unchanged; this is a fork-only patch on top of the rebase from 3.8.52.0

## 3.8.52.0

- Upstream base bumped to `v3.8.52` (tag `ad6f33f6`)
- Rebased all five patches onto v3.8.52:
  - `01-opencode-monthly-alias.patch` — reduced to the opencode `mcp_monthly` → monthly alias. Upstream now ships its own reset-aware monthly window (fixed 25% blend, session 0.35 / weekly 0.65), so the fork no longer re-implements it
  - `02-quota-refresh-apikey.patch` — unchanged behavior: hydrate `getQuotaCache` from persisted SQLite snapshots and keep apikey usage-capable providers alive across background refreshes
  - `03-reset-aware-monthly-pace.patch` — now only adds the opt-in per-combo `resetAwareMonthlyMode` (`pressure`/`pace`) on top of upstream's weights and monthly blend. `resetAwareMonthlyWeight` is no longer used (saved combos that set it are ignored, not rejected)
  - `04-provider-quota-window-aliases.patch` — unchanged (command-code `credits`→monthly, `five_hour`→5h)
  - `05-command-code-slow-enrichments.patch` — rebased onto upstream's proxy-aware command-code fetcher; keeps the 30s timeout + org/subscription caching that fixes the credits row showing `0 / remaining` instead of the real spend
- Upstream v3.8.52 does not fix the command-code credits spend on its own: its only fetcher change is routing through the connection proxy

## 3.8.51.1

- Fix command-code credits showing `0 / <remaining>` instead of the real spend: `/alpha/billing/subscriptions` and the default (no-`since`) `/alpha/usage/summary` now take ~16s on larger accounts, beyond the fetcher's 10s timeout, so the plan/period/spend enrichment soft-failed and the credits total collapsed to the remaining pools
- Applied as `05-command-code-slow-enrichments.patch`: 30s timeout for those two calls and in-process caching of orgId (6h) + subscription period (15min), so per-minute refreshes stay fast; period-scoped summary keeps its fast path

## 3.8.51.0

- Upstream base bumped to `v3.8.51` (tag `c1e30b76`)
- Upstream v3.8.51 replaced the opencode cookie/dashboard scraper with the official quota API (`GET /zen/go/v1/usage`), so no scraper patch is needed anymore
- Rebased all patches onto v3.8.51 (no behavior change for existing combos):
  - `01-reset-aware-monthly.patch` — re-adds the monthly window to reset-aware scoring (session/weekly/monthly, default 25/45/30) on top of upstream's refactored window helpers; adds `resetAwareMonthlyWeight`
  - `02-quota-refresh-apikey.patch` — still required: `getQuotaCache` misses persisted snapshots, and `refreshEntry` deletes non-oauth entries every background tick
  - `03-reset-aware-monthly-pace.patch` — opt-in per-combo `resetAwareMonthlyMode` (pressure/pace) for the monthly window
- New `04-provider-quota-window-aliases.patch` — maps provider-native window names to canonical structural windows:
  - command-code: `credits` → monthly, `five_hour` → 5h window
  - opencode: `mcp_monthly` treated as the monthly window on the account-level paths
- Dockerfile updated to match upstream's v3.8.51 build: `wreq-js` replaces `tls-client-node`, `better-sqlite3 --force_build` + native-binding check, `npm ci --include=optional`, and `OMNIROUTE_BUILD_WORKERS=2` to avoid CI OOM

## 3.8.50.1

- reset-aware scoring: optional per-combo `resetAwareMonthlyMode` for the monthly window
  - `"pressure"` (default, unchanged): remaining quota + reset pressure — keeps draining the account whose reset is closest
  - `"pace"` (new, opt-in): depletion pace (remaining quota ÷ window time left) — consumes first the account with the most quota per day of runway, so accounts deplete evenly instead of one being drained to zero while the other idles
- Applied as `03-reset-aware-monthly-pace.patch` (on top of `01-reset-aware-monthly.patch`, same file — order matters)

## 3.8.50.0

- Upstream base bumped to `v3.8.50` (tag `6f5d4e00`)
- Dropped `01-opencode-quota-cache.patch` — superseded upstream by #11234 (dashboard snapshot bridge in opencode-go preflight, with extra guards)
- Dropped `02-pr-9353.patch` — PR #9353 (reset-window fix) merged upstream as `696435efa`
- Renumbered remaining patches: `01-reset-aware-monthly.patch` (was 03), `02-quota-refresh-apikey.patch` (was 04) — both still apply cleanly against v3.8.50 (verified with dry-run + real apply, no duplicates)

## 3.8.49.6

- opencode-go quota: hydrate the domain cache from persisted snapshots on cold start (before the first background refresh)

## 3.8.49.5

- Fix quota cache refresh dropping apikey connections (opencode-go) every 60s — the root cause that left opencode-go quota empty and routing falling back to the dead public endpoint

## 3.8.49.4

- opencode-go quota: read from the domain cache (dashboard cookie scraper) instead of the broken public endpoint
- reset-aware scoring: add monthly window with re-normalized weights

## 3.8.49.3

- Run as root (fix `/app/data` permission error with HA addon_config mount)
- Smaller image: dropped the duplicate chown layer

## 3.8.49.2

- Multi-stage build: patches now applied to source BEFORE compile (they take real effect)
- PR #9353 (reset-window fix) now actually included in the compiled bundle

## 3.8.49.1

- Applied PR #9353: fix reset-window strategy prioritization

## 3.8.48-2

- Removed ingress and nginx reverse proxy (interferes with SSE/WebSocket)
- Access dashboard directly at `http://homeassistant:20128`

## 3.8.48-1

- Fixed EACCES permissions error on `/app/data` with `USER root`
- Added red diamond logo

## Initial release

- OmniRoute 3.8.48 (non-web, lightweight ~460 MB)
- 250+ AI providers, unified API proxy
- Auto-generated secrets on first boot
