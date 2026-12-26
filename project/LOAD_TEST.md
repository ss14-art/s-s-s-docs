# Load Testing & Performance Report (`LOAD_TEST.md`)

> Stage: `04-rc` (`1.0.0-rc.1`) | Benchmark Date: `2026-12-26` | CI Run: [`51984187642`](https://github.com/ss14-art/s-s-s/actions/runs/51984187642) (`rc-evidence` artifact: `load-results.json`)

## 1. Test Profiles & Honest Scope Boundary

The load harness [`scripts/load/rc-load.mjs`](https://github.com/ss14-art/s-s-s/blob/main/scripts/load/rc-load.mjs) supports two reproducible profiles:

| Profile | Target Dataset | Concurrency / Workload | Environment | Status |
| --- | --- | --- | --- | --- |
| **`ci-smoke`** | `200` synthetic `load_u_*` users + `150` `LoadBenchPost` posts (+ seeded QA fixtures) | Cold cache (4 workers x 2 rounds = 8 reqs after `cache/flush-all`) + Warm cache (12 workers x 10 rounds = 120 reqs) across 7 SSR/API/health/SEO endpoints | Ubuntu 24.04 GitHub Actions runner (`2 vCPU`, `7,932 MiB RAM`, `linux/x64`) | **`PASS`** (`51984187642`) |
| **`staging-full`** | `10,000` synthetic users + `100,000` posts | `100` concurrent active workers x 30 rounds + write/DM/upload/report mix | Dedicated owner-provisioned staging VPS (`OD-07`) | **`BLOCKED`** (no dedicated staging VPS provisioned yet; command ready for Stage 05 pre-launch soak) |

!!! warning "No Extrapolation Beyond Measured Data"
    The `ci-smoke` numbers below validate response budgets, Redis cache behavior, queue drain, and MariaDB index plans on a 2-vCPU CI runner. They are **not** a substitute for running `--profile staging-full` on the target production-sized VPS before opening public registration.

## 2. Measured Server-Side Load Results (`ci-smoke`, Run `51984187642`)

- **Seed elapsed:** `2,039 ms` (`200` users via chunked `batchInsert`, `150` `Post` rows in public `QA Station B`).
- **Measured endpoints (round-robin):** `/dashboard/dashboard/index`, `/s/qa-station-b/`, `/space/spaces`, `/sss-moderation/rules/index`, `/sss-diagnostics/probe/health`, `/robots.txt`, `/sitemap.xml`.

| Phase | Requests | HTTP 2xx/3xx | HTTP 5xx | 5xx Rate | Elapsed | Throughput | `p50` | `p95` | `p99` | `max` | RC Budget (`p95 <= 800ms`, `5xx < 1%`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Cold-cache read** (after `cache/flush-all`, 4 workers) | `8` | `8` | `0` | `0.00%` | `385 ms` | `20.8 RPS` | `119.1 ms` | **`263.5 ms`** | `263.5 ms` | `263.5 ms` | **`PASS`** |
| **Warm-cache concurrent read** (12 workers) | `120` | `120` | `0` | `0.00%` | `1,929 ms` | **`62.2 RPS`** | **`177.7 ms`** | **`277.5 ms`** | **`307.9 ms`** | `322.4 ms` | **`PASS`** |

### Post-Load Operational Telemetry (`/app/yii sss-diag/metrics --json=1`)

| Metric | Measured Value | Budget / Expectation |
| --- | --- | --- |
| `sss_up` | `1` | `1` |
| `sss_db_ok` / `sss_cache_ok` | `1` / `1` | `1` / `1` |
| `sss_queue_waiting` / `delayed` / `reserved` | `0` / `0` / `0` | No unbounded backlog growth |
| `sss_cron_last_run_age_seconds` | `20 s` | `< 300 s` |
| `sss_maintenance_mode` | `0` | `0` |

## 3. MariaDB Query Plan Audit (`EXPLAIN`, Run `51984187642`)

Every hot query introduced by `modules/sss-moderation/` was audited via `/app/yii sss-qa/rc-explain` on the live seeded MariaDB `11.8` instance. Zero full-table scans (`type = ALL`) occurred:

| Query Name | Table | Access `type` | Selected Index (`key`) | Possible Keys | Examined `rows` | Result |
| --- | --- | --- | --- | --- | --- | --- |
| `mod_queue_status` (open Space/global queue filter) | `sss_mod_case` | `range` | `mod_case_status` | `mod_queue, mod_case_status` | `1` | `PASS` |
| `mod_sanction_active` (request-time write/mute guard) | `sss_mod_sanction` | `range` | `mod_sanction_user_active` | `mod_sanction_user_active` | `2` | `PASS` |
| `mod_audit_history` (case timeline lookup) | `sss_mod_audit_log` | `ref` | `mod_history` | `mod_history` | `1` | `PASS` |
| `mod_dedup_target` (repeat-report deduplication) | `sss_mod_case` | `ref` | `mod_case_target_open` | `mod_case_status, mod_case_target_open` | `1` | `PASS` |

## 4. Browser Lab-Proxy Performance Baseline (`V08`)

Measured separately in Chromium headless shell under the active `space-station-social` SWK theme (single-run lab proxy, [Stage 03 handoff](handoffs/03-swk.md)):

| Surface | `DCL` | `Load` | `LCP` | `CLS` | Active Fonts Loaded | Budget |
| --- | --- | --- | --- | --- | --- | --- |
| Guest (`/`) | `518 ms` | `519 ms` | `292 ms` | `0.0025` | `6` (`185 KB`) | `LCP <= 2500ms`, `CLS <= 0.1` (`PASS`) |
| Feed (`/dashboard`) | `593 ms` | `593 ms` | `348 ms` | `0.0206` | `5` (`165 KB`) | `PASS` |
| Space (`QA Station B`) | `527 ms` | `527 ms` | `272 ms` | `0.0096` | `7` (`205 KB`) | `PASS` |
| Search (`QuasarGarden`) | `459 ms` | `460 ms` | `620 ms` | `0.0006` | `7` (`208 KB`) | `PASS` |

Compiled asset payload (`1.0.0-rc.1`): `sss-swk.min.css` (`13.7 KB` gzip / `11.4 KB` brotli, SHA-256 `c281b3d980cb6f9e...`), `sss-ui.js` (`4.3 KB` gzip / `3.6 KB` brotli, SHA-256 `949198667a1da07b...`), zero React runtime, zero third-party CDN requests.

## 5. Running the Full Pre-Launch Staging Soak (Once VPS `OD-07` Is Provisioned)

Run **only** against an isolated disposable staging environment with synthetic data (never production):

```bash
# On the dedicated staging host after deploying the 1.0.0-rc.1 candidate:
node scripts/load/rc-load.mjs --profile staging-full
```

Stop immediately if memory/disk headroom drops below 20% or 5xx exceeds 1%. Record measured hardware, write/upload latency, and queue drain back into this document before Stage 05 public launch.
