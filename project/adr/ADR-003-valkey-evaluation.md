# ADR-003: Valkey 8.0 Evaluation as Optional OSI-Licensed Drop-In for Redis 7.4 (`OD-08`)

- **Date:** `2026-12-26`
- **Status:** `PROPOSED_READY_FOR_OWNER_DECISION` (`OD-08`)
- **Context:** Space Station Social uses an in-memory RESP store for Yii2 cache (`yii\redis\Cache`), HumHub queue (`humhub\modules\queue\driver\Redis`), and application rate-limit counters (`modules/sss-access`, `modules/sss-social`, `modules/sss-moderation`). Sessions remain stored in MariaDB (`user_http_session`).

## 1. Problem Statement

The default Compose stacks (`compose.yaml`, `compose.staging.yaml`, `compose.prod.yaml`) pin `redis:7.4-alpine@sha256:7f7d30b7fdd09467bac58198a1f166dd69789d348d4fe859cccb20e0cf287fbe`, which is distributed under **RSALv2 / SSPLv1** (source-available, not OSI-approved open source). While running unmodified Redis 7.4 as a private backing service for a social network does not trigger SSPL's "database-as-a-service" clause, the platform owner may prefer a strictly OSI-licensed (`BSD-3-Clause`) open-source stack end-to-end (`OD-08`).

## 2. Technical Evaluation

1. **Client Compatibility:** HumHub CE `v1.19.6` connects via `yiisoft/yii2-redis` using standard RESP2 commands (`GET`, `SET`, `DEL`, `INCR`, `EXPIRE`, `LPUSH`, `BRPOP`, `AUTH`, `PING`). Zero Redis-proprietary modules (RedisJSON, RediSearch, RedisTimeSeries) are used.
2. **Pinned OCI Image:** Official `valkey/valkey:8.0-alpine` (`BSD-3-Clause`, Linux Foundation) pinned to multi-arch digest:
   - `valkey/valkey:8.0-alpine@sha256:7b26010f29512ef45b2b99dffe25714d79a9db2e47337b87e2243faef6b5f286`
3. **Zero PHP Changes Required:** Switching between `redis:7.4-alpine` and `valkey/valkey:8.0-alpine` requires zero changes to HumHub core, Yii2 config, or SSS modules.
4. **Operational Caveat:** Do not mount an existing Redis 7.4 AOF/RDB persistence volume directly into Valkey 8.0 without flushing/recreating `redis_data` (safe for SSS because Redis holds only ephemeral cache, rate counters, and drained queue jobs, never sessions or primary records).

## 3. Decision & Delivered Override

- Keep `redis:7.4-alpine` as the default in `compose.prod.yaml` to preserve continuity with Stage 01–04 baselines until the owner confirms `OD-08`.
- Ship a digest-pinned, CI-tested optional override file **`compose.valkey.override.yaml`** validated in both `scripts/sss-ops.sh validate` and `.github/workflows/docker-image.yml` (step `[5/5]`), enabling immediate zero-code adoption:
  ```bash
  docker compose --env-file .env.prod -f compose.prod.yaml -f compose.valkey.override.yaml up -d
  ```

## 4. Consequences

- **If owner selects Valkey (`BSD-3-Clause`):** Deploy with `-f compose.prod.yaml -f compose.valkey.override.yaml` (or promote Valkey to default in a small pre-launch PR); entire SSS runtime stack is 100% OSI open source (`AGPL-3.0-only`, `GPL-2.0-only`, `BSD-3-Clause`, `MIT`, `SIL-OFL-1.1`, `CC-BY-SA-4.0`).
- **If owner keeps Redis 7.4:** Continue using `compose.prod.yaml` standalone with zero extra configuration.
