## Philosophy: The Core Must Never Change

MuxCore follows one iron rule:

> **If a new media paradigm requires a core change, the architecture is wrong.**

Every design decision flows from this. The patterns below ensure that any module — for any media type, any acquisition method, any streaming service — can be built without touching a single line of core.

### Pattern 1: `Extra map[string]any` — The Universal Escape Hatch

Core sends typed structs through the pipeline. But it can't predict every field a module will need. The `Extra` field on `SchedulerTask`, `WorkerTask`, `MediaFilter`, `TranscodeProfile`, and `DownloadTask` carries module-specific context that core never interprets.

**Concrete example — an Apple Music streaming module:**

The `DownloadTask` struct has `MagnetURI`, `TorrentURL`, and `NZBData` — all torrent/usenet fields. An Apple Music module has none of these. Instead of adding `AppleMusicTrackID` to core (which would violate the rule), the module uses `Extra`:

```go
task := dl.DownloadTask{
    DownloaderID: "apple-music-streamer",
    Label:        "Stream: Blinding Lights",
    Extra: map[string]any{
        "apple_music_track_id": "1495061978",
        "stream_mode":          true,
        "chunk_size_bytes":     262144,
    },
}
```

Core routes the task. The Apple Music downloader reads `Extra["apple_music_track_id"]`. Core never learns what Apple Music is. The same `Extra` field carries S3 presigned URLs for a debrid downloader, Spotify URIs for a Spotify module, and YouTube video IDs for a YouTube module.

**Same pattern, different use — audio-only transcoding:**

`TranscodeProfile` has `VideoCodec`, `Resolution`, `FrameRate` — video-centric fields. A music transcoding module that converts FLAC to Opus doesn't set these. It uses `Extra`:

```go
profile := transcoder.TranscodeProfile{
    AudioCodec: "opus",
    Container:  "ogg",
    Extra: map[string]any{
        "audio_only":    true,
        "sample_rate":   48000,
        "bitrate_kbps":  192,
        "apply_replaygain": true,
    },
}
```

The transcoder module checks `Extra["audio_only"]` to skip video processing. Core never learns what an audio-only transcode is.

**Same pattern — music library filtering:**

`MediaFilter` has `Genre`, `YearMin`, `Codec` — generic fields. A music module needs to filter by artist, album, BPM, and musical key:

```go
filter := media.MediaFilter{
    Genre:   "Jazz",
    YearMin: 1959,
    YearMax: 1959,
    Extra: map[string]any{
        "artist":  "Miles Davis",
        "album":   "Kind of Blue",
        "bpm_min": 60,
        "key":     "D minor",
    },
}
```

The music module reads `filter.Extra["artist"]`. Core never learns what an artist is.

### Pattern 2: Services via Discovery, Not Pre-Wired

`ModuleDeps` carries eight fabric services. Everything else is discovered at runtime:

```go
// In your module's Init():
entries := deps.Registry.FindByCapability("secrets")
if len(entries) > 0 {
    secrets = entries[0].Module.(contracts.SecretsProvider)
    apiKey, _ := secrets.Get(ctx, "apple_music_api_key")
}

entries = deps.Registry.FindByCapability("cache.local")
if len(entries) > 0 {
    ramCache = entries[0].Module.(contracts.CacheLayer)
    // Cache streamed audio chunks in RAM with a short TTL
}
```

Core doesn't wire `SecretsProvider` into `ModuleDeps` because not every module needs secrets. Core doesn't wire `CacheLayer` because not every module needs caching. Modules discover what they need. If a new service type is invented tomorrow, modules discover it via `FindByCapability` — no `ModuleDeps` change required.

### Pattern 3: Kind Strings, Not Enums

Core has no taxonomy of module kinds:

```go
// Before (v0): core defined every possible kind as a typed constant
Kinds: []contracts.ModuleKind{contracts.ModuleKindDownloader}

// After (v1): modules define their own kind strings
Kinds: []string{"downloader"}
```

A module can declare `Kinds: []string{"streaming_source", "music_provider", "cache_writer"}` — three kinds core has never heard of. Consumers find it via `FindByKind("streaming_source")`. No core constant to add. No registry enum to update.

### Pattern 4: Contract Repos — Domain Definitions Outside Core

Every domain concept lives in a versioned contract repo:

```
github.com/Muxcore-Media/contracts-downloader   → Downloader, DownloadTask
github.com/Muxcore-Media/contracts-playback     → Playback, StreamSource
github.com/Muxcore-Media/contracts-media        → MediaLibrary, MediaObject
```

When the downloader contract needs an `HTTPURL` field, `contracts-downloader` gets a PR. When playback needs a `StreamSource` interface for Apple Music direct streaming, `contracts-playback` gets a PR. Core's `go.mod` stays at 3 dependencies.

A module that wants to stream Apple Music imports:

```go
import (
    "github.com/Muxcore-Media/core/pkg/contracts"           // fabric: Module, EventBus, ServiceRegistry
    "github.com/Muxcore-Media/contracts-media"              // domain: MediaLibrary, MediaObject
    "github.com/Muxcore-Media/contracts-playback"            // domain: StreamSource, Playback
    "github.com/Muxcore-Media/contracts-discovery"           // domain: MediaDiscovery
)
```

Core imports none of these.

### Pattern 5: Contract Declarations — Compatibility Without Core

Modules declare what they implement. Consumers and the marketplace verify compatibility — core doesn't:

```go
func (m *Module) Info() contracts.ModuleInfo {
    return contracts.ModuleInfo{
        ID:   "apple-music",
        Name: "Apple Music Provider",
        Kinds: []string{"playback", "media_manager", "discovery"},
        Contracts: []contracts.ContractDeclaration{
            {Repo: "github.com/Muxcore-Media/contracts-playback", Version: "v1.0.0", Interface: "StreamSource"},
            {Repo: "github.com/Muxcore-Media/contracts-media", Version: "v1.0.0", Interface: "MediaLibrary"},
            {Repo: "github.com/Muxcore-Media/contracts-discovery", Version: "v1.0.0", Interface: "MediaDiscovery"},
        },
    }
}
```

A frontend module checks these declarations before type-asserting. The marketplace checks them before showing install buttons. Core stores them and returns them — nothing more.

### The Test: Can You Build It Without Changing Core?

Take any media paradigm that doesn't exist yet:

- **VR180 footage with spatial audio** — define `"vr180"` as a media type in `contracts-media`, write a VR media manager module, implement `StreamSource` for spatial streaming. Zero core changes.
- **Interactive fiction with choice tracking** — define `"interactive_fiction"` as a media type, write a parser module, implement `Playback` for choice-state reporting. Zero core changes.
- **Live TV with DVR and timeshift** — write a tuner module implementing `StreamSource`, a DVR module using `StorageOrchestrator`, a timeshift buffer using `CacheLayer`. Zero core changes.
- **Podcast RSS ingestion with per-episode artwork** — write an `ImportListProvider` for RSS feeds, use `ArtworkProvider` for episode artwork, `MediaLibrary` for catalog. Zero core changes.

Each of these uses only the fabric interfaces in core, plus domain contracts from the `contracts-*` repos. Core is the highway. The cars are entirely user-defined.
