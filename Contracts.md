# Contracts & API Reference

## Overview

All module capabilities are defined by **versioned contracts**. Contracts are the interface definition language of MuxCore — they define what a module must implement and what callers can expect.

## Contract Layers

### 1. Go Interfaces (Core SDK)

For Go-native modules. Defined in `pkg/contracts/`.

### 2. Protobuf Definitions (Language Agnostic)

For external modules in any language. Defined in `proto/`.

### 3. OpenAPI Spec (External API)

For the REST API consumed by the UI and external tools.

---

## Core Contracts

### Module (module.go)

```go
type Module interface {
    Info() ModuleInfo
    Init(ctx context.Context) error
    Start(ctx context.Context) error
    Stop(ctx context.Context) error
    Health(ctx context.Context) error
}

type ModuleKind string
const (
    ModuleKindAuth, ModuleKindProvider, ModuleKindDownloader,
    ModuleKindMediaManager, ModuleKindProcessor, ModuleKindPlayback,
    ModuleKindWorkflow, ModuleKindStorage, ModuleKindUI,
    ModuleKindAPI, ModuleKindEventBus, ModuleKindScheduler
)
```

Every module implements this. The core manages the lifecycle.

### ServiceRegistry (module.go)

```go
type ServiceRegistry interface {
    FindByKind(kind ModuleKind) []ModuleEntry
    FindByCapability(cap string) []ModuleEntry
    SupportsCapability(moduleID, cap string) bool
    Resolve(id string) (ModuleEntry, error)
    ListAll() []ModuleEntry
    RegisterMediaSchema(schema MediaTypeSchema) error
    MediaSchema(mediaType MediaType) (MediaTypeSchema, bool)
    MediaSchemas() []MediaTypeSchema
}

type ModuleEntry struct {
    Info   ModuleInfo
    State  ModuleState
    Module Module
}
```

Modules use this to discover each other at runtime. `FindByKind` returns all modules of a given kind. `FindByCapability` returns modules advertising a specific capability (e.g., `"playback.jellyfin"`). `Resolve` looks up a module by ID. `RegisterMediaSchema` lets modules declare metadata fields for their media type; core validates `MediaObject.Fields` against the registered schema. The returned `ModuleEntry.Module` can be type-asserted to a specific capability interface (e.g., `contracts.Downloader`).

### RouteRegistrar (module.go)

```go
type RouteRegistrar interface {
    Handle(pattern string, handler http.Handler)
    HandleFunc(pattern string, handler func(http.ResponseWriter, *http.Request))
}
```

Modules register HTTP handlers with the core API server during `Start()`. Core owns the HTTP mux; modules add routes to it.

### ModuleFactory + ModuleDeps (module.go)

```go
type ModuleFactory func(deps ModuleDeps) Module

type ModuleDeps struct {
    Registry ServiceRegistry
    EventBus EventBus
    Routes   RouteRegistrar
}
```

Modules call `contracts.Register(factory)` in their `init()` function. Core calls all registered factories with the runtime dependencies, creating module instances.

### EventBus (events.go)

```go
type EventBus interface {
    Publish(ctx context.Context, event Event) error
    Subscribe(ctx context.Context, eventType string, handler EventHandler) error
    Unsubscribe(ctx context.Context, eventType string, handler EventHandler) error
    Request(ctx context.Context, event Event, timeout time.Duration) (Event, error)
}
```

The central nervous system of the platform.

### StorageProvider (storage.go)

```go
type StorageProvider interface {
    Put(ctx context.Context, key string, data io.Reader, size int64) error
    Get(ctx context.Context, key string) (io.ReadCloser, error)
    Delete(ctx context.Context, key string) error
    Move(ctx context.Context, src, dst string) error
    Exists(ctx context.Context, key string) (bool, error)
    Stat(ctx context.Context, key string) (ObjectInfo, error)
    List(ctx context.Context, prefix string) ([]ObjectInfo, error)
}
```

Base interface all storage providers implement.

### Storage Capabilities (storage.go)

```go
type Streamable interface { Stream(ctx, key string, offset, length int64) (io.ReadCloser, error) }
type Seekable interface { Seek(ctx, key string, offset int64) (int64, error) }
type Watchable interface { Watch(ctx, prefix string) (<-chan StorageEvent, error) }
type AtomicMovable interface { AtomicMove(ctx, src, dst string) error }
type Hardlinkable interface { Hardlink(ctx, src, dst string) error }
```

Optional capability interfaces for storage providers.

### Downloader (downloader.go)

```go
type Downloader interface {
    Add(ctx context.Context, task DownloadTask) (string, error)
    Remove(ctx context.Context, id string, deleteData bool) error
    Pause(ctx context.Context, id string) error
    Resume(ctx context.Context, id string) error
    Status(ctx context.Context, id string) (DownloadInfo, error)
    List(ctx context.Context) ([]DownloadInfo, error)
}
```

### Indexer (indexer.go)

```go
type Indexer interface {
    Name() string
    Search(ctx context.Context, query SearchQuery) ([]IndexerResult, error)
    Capabilities(ctx context.Context) ([]string, error)
}
```

### MediaLibrary (media.go)

```go
type MediaLibrary interface {
    Add(ctx context.Context, obj MediaObject) error
    Remove(ctx context.Context, id string) error
    Get(ctx context.Context, id string) (MediaObject, error)
    List(ctx context.Context, mediaType MediaType, offset, limit int) ([]MediaObject, error)
    Search(ctx context.Context, query string) ([]MediaObject, error)
}
```

### MediaTypeSchema (media.go)

Modules that own a media type declare their metadata schema via `MediaTypeSchemaProvider`. Core validates `MediaObject.Fields` against the registered schema on `Add()`.

```go
type MediaTypeSchema struct {
    MediaType MediaType
    Fields    []MediaFieldSchema
    ModuleID  string
}

type MediaFieldSchema struct {
    Key         string
    Type        MediaFieldType  // string, int, float, bool, string_slice
    Description string
}

type MediaTypeSchemaProvider interface {
    MediaTypeSchema() MediaTypeSchema
}
```

The `MediaObject` struct has a `Fields map[string]any` — modules declare what keys are valid for their media type, core validates on storage, and consumers discover schemas at runtime via `ServiceRegistry.MediaSchema(mediaType)`.

Example: the movie module registers:
```go
Fields: []MediaFieldSchema{
    {Key: "tmdb_id", Type: FieldTypeString},
    {Key: "year",    Type: FieldTypeInt},
    {Key: "quality", Type: FieldTypeString},
}
```

A book module would register `author`, `isbn`, `pages`. A music module would register `artist`, `album`, `track_number`. Core never knows about these fields — it only validates types against the declared schema.

### SupplementaryContentProvider (content.go)

```go
type SupplementaryContentProvider interface {
    Search(ctx context.Context, media MediaObject, kind string, language string) ([]ContentCandidate, error)
    Fetch(ctx context.Context, candidate ContentCandidate) (*ContentResult, error)
    SupportedKinds() []string
}
```

Finds and fetches supplementary content for media objects — subtitles, lyrics, chapter titles, alternate artwork. Kind strings (`"subtitle"`, `"lyrics"`, `"chapters"`) are defined by modules, not core. A single module can support multiple kinds. Modules are discovered via `FindByCapability("content.subtitle")`.

### Scheduler (scheduler.go)

```go
type Scheduler interface {
    Schedule(ctx context.Context, task Task) (string, error)
    Cancel(ctx context.Context, taskID string) error
    Status(ctx context.Context, taskID string) (TaskStatus, error)
}
```

### WorkflowEngine (workflow.go)

```go
type WorkflowEngine interface {
    Define(ctx context.Context, def WorkflowDefinition) error
    Run(ctx context.Context, workflowID string, params map[string]any) (string, error)
    Status(ctx context.Context, runID string) (WorkflowRun, error)
    Cancel(ctx context.Context, runID string) error
}
```

### AuthProvider / Authorizer (auth.go)

```go
type AuthProvider interface {
    Authenticate(ctx context.Context, credentials any) (Session, error)
    Validate(ctx context.Context, token string) (Session, error)
    Revoke(ctx context.Context, token string) error
}

type Authorizer interface {
    Can(ctx context.Context, session Session, action string, resource string) (bool, error)
}
```

### DatabaseProvider (database.go)

```go
type DatabaseProvider interface {
    Open(ctx context.Context, connString string) error
    Close(ctx context.Context) error
    Health(ctx context.Context) error
    Query(ctx context.Context, query string, args ...any) (Rows, error)
    Exec(ctx context.Context, query string, args ...any) (Result, error)
    Transaction(ctx context.Context, fn func(Tx) error) error
    Migrate(ctx context.Context, migrations []Migration) error
}
```

Core defines the contract. Implementations are modules: `database-postgres`, `database-sqlite`, `database-mysql`.

### CacheProvider (cache.go)

```go
type CacheProvider interface {
    Get(ctx context.Context, key string) ([]byte, error)
    Set(ctx context.Context, key string, value []byte, ttl time.Duration) error
    Delete(ctx context.Context, key string) error
    Exists(ctx context.Context, key string) (bool, error)
    Incr(ctx context.Context, key string, delta int64) (int64, error)
    Lock(ctx context.Context, key string, ttl time.Duration) (Lock, error)
    Publish(ctx context.Context, channel string, msg []byte) error
    Subscribe(ctx context.Context, channel string) (<-chan []byte, error)
}
```

Core defines the contract. Implementations are modules: `cache-redis`, `cache-valkey`, `cache-memcached`.

### Playback (playback.go)

```go
type Playback interface {
    Ping(ctx context.Context) error
    GetSessions(ctx context.Context) ([]PlaybackSession, error)
    RefreshLibrary(ctx context.Context) error
    GetStreamURL(ctx context.Context, itemID string) (string, error)
}
```

Implemented by media server connectors (Jellyfin, Plex, Emby) to provide playback status, library sync, and streaming capabilities.

### Cluster (cluster.go)

```go
type Cluster interface {
    Start(ctx context.Context) error
    Stop(ctx context.Context) error
    Members() []NodeInfo
    Leader() *NodeInfo
    LocalNode() NodeInfo
    Events() <-chan ClusterEvent
    Health(ctx context.Context) error
}
```

Manages node membership, leader election, and peer discovery. Core is cluster-agnostic — the cluster is discovered as a module. Single-node deployments run with `Cluster` nil.

### WorkerPool + Executor (worker.go)

```go
type WorkerPool interface {
    Submit(ctx context.Context, task WorkerTask) (string, error)
    Status(ctx context.Context, taskID string) (WorkerTask, error)
    Cancel(ctx context.Context, taskID string) error
    List(ctx context.Context, filter *WorkerTaskFilter) ([]WorkerTask, error)
}

type Executor interface {
    CanHandle(taskType string) bool
    Execute(ctx context.Context, task WorkerTask) (result []byte, err error)
}
```

Schedules tasks across cluster nodes. Modules implement `Executor` to declare which task types they handle (e.g., `"transcode"`, `"analyze"`). The worker pool discovers executors via the registry and routes tasks by capability.

### AuditLogger (audit.go)

```go
type AuditLogger interface {
    Log(ctx context.Context, entry AuditEntry) error
    Query(ctx context.Context, filter AuditFilter) ([]AuditEntry, error)
    Export(ctx context.Context, format string) (io.Reader, error)
}
```

Records every action (who did what, when, from where) for security and compliance. Implementations: `audit-logger`.

### NotificationProvider (notification.go)

```go
type NotificationProvider interface {
    Send(ctx context.Context, n Notification) error
    SupportedChannels() []string
    Validate(ctx context.Context) error
}
```

Delivers notifications to external channels (Discord, Telegram, email, Pushover). Multiple providers coexist — a notification router dispatches each event to the appropriate provider(s) based on per-event-type routing rules.

### ImportListProvider (importlist.go)

```go
type ImportListProvider interface {
    FetchItems(ctx context.Context) ([]ImportListItem, error)
    ListInfo(ctx context.Context) ImportListInfo
}
```

Syncs watchlists and wanted items from external services (Trakt, Plex Watchlist, MyAnimeList, RSS feeds). Media managers consume imported items and create requests from them.

### MediaInfoProvider (mediainfo.go)

```go
type MediaInfoProvider interface {
    Analyze(ctx context.Context, path string) (MediaInfo, error)
    Probe(ctx context.Context, path string) (MediaInfo, error)
}
```

Analyzes media files for codec, resolution, bitrate, HDR, audio channels, subtitle tracks, and container format. Fast `Probe` path for quick checks; full `Analyze` for deep inspection.

### FileWatcher (filewatcher.go)

```go
type FileWatcher interface {
    Watch(ctx context.Context, path string, patterns []string) (<-chan FileEvent, error)
    Unwatch(ctx context.Context, path string) error
}
```

Watches directories for new, modified, or deleted files matching glob patterns. Media libraries and transcoders subscribe to auto-import or auto-process incoming files.

### BackupProvider + Backupable (backup.go)

```go
type BackupProvider interface {
    CreateBackup(ctx context.Context) (BackupInfo, error)
    Restore(ctx context.Context, backupID string) error
    ListBackups(ctx context.Context) ([]BackupInfo, error)
    DeleteBackup(ctx context.Context, backupID string) error
}

type Backupable interface {
    ExportState(ctx context.Context) ([]byte, error)
    ImportState(ctx context.Context, data []byte) error
}
```

`BackupProvider` captures and restores system state. Modules implement `Backupable` to make their state backup-aware. Implementations: `backup-local`, `backup-s3`.

### TagProvider (tag.go)

```go
type TagProvider interface {
    Create(ctx context.Context, label string) (Tag, error)
    Delete(ctx context.Context, id string) error
    Get(ctx context.Context, id string) (Tag, error)
    Find(ctx context.Context, query string) ([]Tag, error)
    List(ctx context.Context) ([]Tag, error)
    Apply(ctx context.Context, tagID string, resources []TaggableResource) error
    Remove(ctx context.Context, tagID string, resources []TaggableResource) error
    Resources(ctx context.Context, tagID string) ([]TaggableResource, error)
    Tags(ctx context.Context, resource TaggableResource) ([]Tag, error)
}
```

Manages tags that can be applied to any resource (media objects, profiles, import lists) for filtering and organization. Follows the same pattern as the *arr stack tag system.

### SettingsProvider (settings.go)

```go
type SettingsProvider interface {
    Settings() []SettingDef
}
```

Optional interface modules implement to expose their configuration to the admin UI. Settings are auto-discovered and rendered without manual form building. Supported types: string, int, bool, select, secret.

### Quality + ReleaseDecider (quality.go)

```go
type ReleaseDecider interface {
    Decide(ctx context.Context, profile QualityProfile, candidate ReleaseCandidate) (QualityDecision, error)
}
```

Evaluates whether a candidate release matches a quality profile. Decisions are consumed by workflow engines to accept or reject downloads. Profiles define acceptable quality ranges, upgrade behavior, and cutoff points.

### CustomFormat + FormatMatcher (format.go)

```go
type FormatMatcher interface {
    Match(ctx context.Context, format CustomFormat, candidate ReleaseCandidate) (bool, error)
}
```

Evaluates custom format rules (codec preferences, release group scoring, keyword matching). Formats are combined with quality profiles in `ReleaseProfile` for composite scoring — prefer this codec, avoid that group, require a minimum score.

---

## Protobuf Contracts

Protobuf definitions planned for Phase 3 (language-agnostic module SDK).

---

## Contract Versioning

*(planned)* Contracts follow **semantic versioning**:

- **v1.0.0** → `Downloader/v1`
- **v1.1.0** → `Downloader/v1` (backwards compatible)
- **v2.0.0** → `Downloader/v2` (breaking change)

Compatibility enforcement is planned for the service registry.

## SDK

The **Go SDK** is the `pkg/contracts` package. Modules import it directly and call `contracts.Register()` in their `init()`. The `sdk/go/` directory is reserved for future higher-level SDK tooling (code generation, scaffolding).

Future SDKs planned for:
- TypeScript/JavaScript (UI plugins)
- Python (ML/data modules)
- Rust (performance-critical modules)
