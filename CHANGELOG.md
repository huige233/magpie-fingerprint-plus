# Changelog

## 0.3.1 — One-Click Re-run Previous Batch

### Added
- **One-click re-run & load from history (`web/main.tsx`)**:
  - Adds **Re-run** (`重测`) and **Load** (`载入`) buttons on every history row to immediately re-run a previous test group/batch (preserving its targets, pinned accounts, protocol, effort, strict mode, and retry settings) or load its targets into the queue for editing.
  - Adds **Re-run batch** (`一键重测本组`) to finished result headers alongside **Retry incomplete**.

## 0.3.0 — Magpie Fingerprint Plus

Based on [`KaranocaVe/magpie-fingerprint`](https://github.com/KaranocaVe/magpie-fingerprint) `v0.2.13` (`143b382`, MIT).
Published as standalone package `magpie-fingerprint-plus` with dedicated default port `4389`, data directory `fingerprint-plus`, and Magpie marketplace metadata (`magpie.name` / `magpie.summary`) so it coexists cleanly with upstream `magpie-fingerprint`.

### Added
- **Routing group detection (`src/gateway.ts`, `src/detector.ts`, `web/main.tsx`)**:
  - Reads local routing groups from Magpie `providers.json` (`groups` array), resolving `:effort` member suffixes, nested `group/*`, wildcard patterns, and disabled providers.
  - Exposes gateway and remote routing groups (`<peer>/group/*` / `magpie_cards`) in `GET /api/bootstrap` and `GET /api/models` under `groups`.
  - Allows explicit direct routing group probes (`target.isGroup = true`) without triggering false provider/model mismatch failures, while preserving upstream's stale-catalog rejection for ordinary non-group targets.
  - Adds a **Models / Groups** switcher in the left panel with `+ Members`, `+ All accts`, and `+ Group` quick actions.
- **Per-account & direct `remote-magpie` account pinning (`src/gateway.ts`, `src/server.ts`, `web/main.tsx`)**:
  - Merges accounts from `/v1/magpie/quotas?kept=1`, `/v1/magpie/accounts`, and enabled accounts from configured `remote-magpie` peers (`preset === "remote-magpie"`, skipping `on === false`).
  - Adds expandable per-row account pickers (`N accts ▾`) on both model and routing group rows to pick one specific account or all accounts.
  - Directly routes pinned `remote-magpie` account requests from the local loopback transport proxy to the remote peer URL, stripping `<peer>/` from `body.model` and forwarding `X-Magpie-Account`, with peer keys kept server-side and redacted from errors.
  - Records `provenance.account` and `provenance.directPeer`.
- **Auto-retry for insufficient or failed samples (`src/detector.ts`, `web/main.tsx`)**:
  - Adds `maxRetries` (`0`–`3`) to `RunConfig` and Run settings to retry only failed, truncated, or under-counted (`< max(80, ceil(0.55 * expected_count))`) challenge rounds while retaining the best sample.
  - Adds a **Retry incomplete** button on finished batches to re-run only failed, cancelled, partial, or unscorable targets.
- **Per-target manual cancellation (`src/detector.ts`, `src/server.ts`, `web/main.tsx`)**:
  - Adds `POST /api/jobs/:id/targets/:targetId/cancel` with per-target linked `AbortController`s and immediate upstream stream teardown (`reader.cancel()`).
  - Adds a quiet stop button on running/queued result rows.
- **Higher concurrency & cross-provider interleaving (`src/detector.ts`, `web/main.tsx`)**:
  - Raises target batch cap from `24` to `96` and `targetParallel` from `1`–`3` to `1`–`32` (default `4`).
  - Schedules worker execution round-robin across providers while preserving selected display order.
- **Collapsible selected queue drawer (`web/main.tsx`, `web/style.css`)**:
  - Adds a collapsed-by-default **Selected N ▾** drawer to inspect or remove individual queued `(model, account, effort)` targets.
- **Tests (`tests/fork-enhancements.test.ts`)**:
  - Adds unit and integration tests covering cross-provider interleaving, insufficient-sample auto-retry, local/remote routing group discovery, direct `remote-magpie` account routing, and per-target API cancellation.

### Fixed
- Prevents a transient `409` race when starting a new batch immediately after a prior batch reaches a terminal state before background persistence finishes.
