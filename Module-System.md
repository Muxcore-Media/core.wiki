# Module System

## Overview

Every capability in MuxCore is a **module** behind a **contract**. The core provides only orchestration — modules provide all functionality. Core defines **zero domain concepts**.

## Module Lifecycle

```
Register -> Init -> Start -> Running -> Stopping -> Stopped
                           |
                        Degraded
```

### Lifecycle Hooks

```go
type Module interface {
    Info() ModuleInfo
    Init(ctx context.Context) error
    Start(ctx context.Context) error
    Stop(ctx context.Context) error
    Health(ctx context.Context) error
}
```

## Auto-Registration

Modules register themselves at init time via `contracts.Register()`:

```go
package mymodule

import "github.com/Muxcore-Media/core/pkg/contracts"

func init() {
    contracts.Register(func(deps contracts.ModuleDeps) contracts.Module {
        return NewModule(deps.EventBus, deps.Registry, deps.Storage)
    })
}
```

## ModuleDeps — What Core Gives You

Core provides **eight** fabric services to every module. Domain services are discovered at runtime via the registry.

| Service | Interface | Purpose |
|---------|-----------|---------|
| `Registry` | `ServiceRegistry` | Discover other modules at runtime |
| `EventBus` | `EventBus` | Publish and subscribe to events |
| `Routes` | `RouteRegistrar` | Register HTTP handlers |
| `Cluster` | `Cluster` | Cluster membership (nil if standalone) |
| `Storage` | `StorageOrchestrator` | Object storage via IDs, not paths |
| `WorkerPool` | `WorkerPool` | Distributed task scheduling |
| `Audit` | `AuditLogger` | System-wide audit logging |
| `Mesh` | `ModuleMeshClient` | Cross-module gRPC calls |

**NOT in ModuleDeps** — discover these via `Registry.FindByCapability()`:
- `SecretsProvider` (capability: `"secrets"`)
- `DatabaseProvider` (capability: `"database"`)
- `CacheProvider` (capability: `"cache"`)
- `CacheLayer` (capability: `"cache.local"`)
- `MetricsProvider` (capability: `"metrics"`)

## Module Discovery

Modules find each other via the `ServiceRegistry`. Kind strings are conventions defined by contract repos, not typed constants.

```go
// Find all downloader modules
entries := deps.Registry.FindByKind("downloader")
for _, entry := range entries {
    // Type-assert to the domain contract from the appropriate contract repo
    if dl, ok := entry.Module.(dl.Downloader); ok {
        dl.Add(ctx, task)
    }
}

// Find by fine-grained capability
entries := deps.Registry.FindByCapability("playback.jellyfin")

// Direct lookup by ID
entry, err := deps.Registry.Resolve("downloader-qbittorrent")

// List all modules
all := deps.Registry.ListAll()
```

## Contract Declarations

Modules declare which contracts they implement for compatibility checking:

```go
func (m *Module) Info() contracts.ModuleInfo {
    return contracts.ModuleInfo{
        ID:   "my-downloader",
        Name: "My Downloader",
        Kinds: []string{"downloader"},
        Contracts: []contracts.ContractDeclaration{
            {Repo: "github.com/Muxcore-Media/contracts-downloader", Version: "v1.0.0", Interface: "Downloader"},
        },
    }
}
```

The marketplace uses `Contracts` to verify compatibility. Consumer modules use it to check before type-asserting.

## Route Registration

Modules that serve HTTP endpoints register them during `Start()`:

```go
func (m *Module) Start(ctx context.Context) error {
    m.routes.HandleFunc("/api/v1/modules", m.handleModules)
    return nil
}
```

## Module Kinds (Conventions)

Core defines no kind taxonomy. These strings are conventions:

| Kind string | Convention |
|-------------|------------|
| `"auth"` | Authentication providers |
| `"downloader"` | Download clients |
| `"indexer"` | Search indexers |
| `"media_manager"` | Media library management |
| `"playback"` | Media servers and streaming sources |
| `"processor"` | Transcoding, analysis, tagging |
| `"workflow"` | Pipeline orchestration |
| `"storage"` | Storage backends |
| `"ui"` | Web interfaces |
| `"api"` | API endpoints |
| `"eventbus"` | Distributed messaging |
| `"scheduler"` | Task scheduling |
| `"discovery"` | Content discovery/recommendation |

Modules declare one or more kinds. Consumers find them by kind string. Modules may define additional kinds — core does not validate or restrict them.

## Multi-Kind Modules

A single module can declare multiple kinds:

```go
func (m *Module) Info() contracts.ModuleInfo {
    return contracts.ModuleInfo{
        ID: "jellyfin",
        Kinds: []string{"playback", "provider", "auth"},
        Capabilities: []string{
            "playback.jellyfin", "playback.session",
            "provider.metadata", "provider.movie-images",
            "auth.jellyfin-credentials",
        },
    }
}
```

The registry indexes under all declared kinds. `FindByKind("playback")` returns Jellyfin. `FindByCapability("playback.jellyfin")` also returns it.

## How It All Fits Together

1. Module authors import `core/pkg/contracts` for fabric interfaces AND the relevant `contracts-*` repos for domain interfaces
2. Module calls `contracts.Register()` in `init()` — auto-discovered at build time
3. Core creates modules via `ModuleFactory`, injecting `ModuleDeps`
4. Module discovers other modules via `reg.FindByKind("downloader")` or `FindByCapability("cap")` 
5. Module type-asserts `entry.Module` to the domain interface from the appropriate contract repo
6. Module publishes events with types defined in contract repos
7. Marketplace checks `Contracts` declarations for compatibility
