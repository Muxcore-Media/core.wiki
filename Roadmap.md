# Roadmap

**What's built, what's in progress, and where MuxCore is going.**

> Tracked in [GitHub Project: MuxCore Roadmap](https://github.com/orgs/Muxcore-Media/projects/1)

---

## Current status

Core platform (module lifecycle, event bus, gRPC mesh, storage orchestrator, cluster membership + leader election, spool, sidecar manager, admin gRPC, CA/mTLS, config hot-reload, built-in worker pool / retry / idempotency / dead letter / event store) is **deployed and operational**.

Infrastructure contracts are implemented by **modules** (or by core built-ins where noted). Domain media modules for movies, TV, scanning, native torrent, subtitles, and transcoder exist in the workspace. The `admin-ui` dashboard ships on the default spool tag. The `muxcorectl` CLI MVP exists (modules/cluster/events/storage/audit; lifecycle/spool admin deferred).

---

## Infrastructure modules (shipped)

| Contract | Module |
|----------|--------|
| CallPolicyProvider | `call-policy-default` |
| PublishPolicyProvider | `publish-policy-default` |
| SpoolResolver | `spool-resolver-http` |
| AuthProvider + Authorizer + IdentityProvider | `auth-local` |
| SecretsProvider | `secrets-file` |
| DatabaseProvider | `database-sqlite` |
| CacheProvider | `cache-redis` |
| RateLimiterProvider | `ratelimit-tokenbucket` |
| HealthMonitor | `health-monitor` |
| WorkerPool | Built-in `core.workerpool` (preferred). `worker-pool-memory` is **deprecated** / superseded. |
| Scheduler (module-only; no core built-in) | `scheduler-cron` |
| BackupProvider | `backup-local` |
| MetricsProvider | `metrics-prometheus` |
| TracingProvider | `tracing-otlp` |
| CircuitBreaker | `circuitbreaker-simple` |
| ConfigWatcher | `config-watcher` |
| StructuredLogger | `logging-file` |
| FeatureFlagProvider | `feature-flags-file` |
| SerializationProvider | `serialization-safe` |
| EncryptionProvider | `encryption-aesgcm` |
| DistributedLockProvider | `distributed-lock-sqlite` |
| DataRedactionProvider | `data-redaction-pattern` |
| WorkflowEngine | `workflow-tapestry` |
| InputValidator | `input-validate-jsonschema` |

### Core built-ins (not separate modules)

| Contract | Notes |
|----------|--------|
| Cluster | Implemented in core (`internal/grpcmesh`); always started, including single-node |
| AuditLogger | JSONL hash-chain logger in core |
| EventBus / Registry / Storage orchestrator | Core |
| DeadLetterProvider, RetryProvider, IdempotencyProvider, EventStore | Wired in `muxcored` |

### Still open

- [ ] SettingsProvider — optional per-module UI hooks for admin tooling (not a dedicated settings module)
- [ ] OIDC/SSO auth provider (beyond `auth-local`)
- [ ] Postgres / Vault / additional backend variants of existing contracts

### Domain contract packages

Shipped as separate repos:

- [x] `contracts-downloader`
- [x] `contracts-indexer`
- [x] `contracts-media-admin`
- [x] `contracts-reconciler`

---

## Media & tooling modules

### Shipped

- [x] **admin-ui** — web dashboard (standalone client; on default spool tag)
- [x] **downloader-native-torrent** — native torrent engine (no qBittorrent dependency)
- [x] **media-tvshows** — TV library manager
- [x] **media-movies** — movie library manager
- [x] **media-scanner** — import / organize / watch
- [x] **media-subtitles** — subtitle provider
- [x] **media-transcoder** — FFmpeg transcoder (GPU advertised when available)
- [x] **media-automation** — wanted queue / search / download dispatch
- [x] **metadata-tmdb** — TMDB metadata
- [x] **workflow-tapestry** — WorkflowEngine implementation

### In development / planned

- [x] **muxcorectl** — CLI MVP (`modules list`, `cluster status`, `events tail`, `storage ls`, `audit query`); lifecycle/spool admin deferred
- [ ] SABnzbd downloader
- [ ] Debrid downloader (Real-Debrid, AllDebrid)
- [ ] Music Manager (Lidarr replacement)
- [ ] OIDC/SSO auth provider
- [ ] S3/MinIO storage provider
- [x] Task redistribution across nodes when a worker dies (departed-node tasks return to Pending for redispatch up to MaxRetries; leader can resurrect orphaned tag modules)

---

## Phase 3: Platform

**Goal:** K8s-native, multi-tenant, language-agnostic modules.

- [ ] Kubernetes operator
- [ ] Helm chart
- [ ] Multi-tenant support
- [ ] Language-agnostic module SDK (Python, TypeScript, Rust)
- [x] Contract reconciliation engine (`contracts-reconciler`)
- [ ] Module marketplace with runtime install
- [ ] Module sandboxing (gVisor/Firecracker isolation)

### Modules (planned)

- [ ] Book Manager (Readarr replacement)
- [ ] Manga/Comic Manager
- [ ] Audiobook Manager
- [ ] Content tagging and classification
- [ ] Intro/outro detection
- [ ] Storage overlay: encryption, compression, dedup
- [ ] Ceph/Rook storage provider

---

## Long-Term Vision

### Features undifferentiated in the current market

| Feature | Why it matters |
|---------|----------------|
| **Distributed transcoding pool** | GPU workers anywhere on the network |
| **Intelligent orchestration** | Move work to idle GPUs, auto-balance storage |
| **Unified media graph** | Movies, TV, books, manga, music, audiobooks in one system |
| **Multi-tenant** | Share one instance with friends |
| **Cross-media awareness** | Request anime → discover manga + light novel adaptations |
| **Storage abstraction** | Local, S3, Ceph, Glacier — transparent to the user |

### Positioning

> **"Distributed event-driven media orchestration platform"**
>
> Not "replacement for Sonarr."

MuxCore is not just a better *arr. It's a fabric where every capability is a pluggable thread and the loom never changes.

---

## Next steps

- [Core Concepts](Core-Concepts) — architecture behind the roadmap
- [Getting Started](Getting-Started) — try it yourself
