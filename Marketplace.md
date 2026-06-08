# Marketplace

Modules are discovered through marketplace catalogs. A marketplace is a git repo with a `catalog.json` file listing module repo URLs.

## Official Marketplace

The official MuxCore marketplace is at `https://github.com/Muxcore-Media/marketplace-catalog`.

## catalog.json Format

```json
{
  "name": "Marketplace Name",
  "description": "Description",
  "modules": [
    "https://github.com/Muxcore-Media/admin-ui",
    "https://github.com/Muxcore-Media/downloader-qbittorrent",
    "https://github.com/thirdparty/custom-module"
  ]
}
```

## muxcore.json Format

Each module repo must have a `muxcore.json` at its root:

```json
{
  "name": "Module Name",
  "description": "What the module does",
  "version": "1.0.0",
  "icon": "https://example.com/icon.png",
  "author": "Author Name",
  "kind": "downloader",
  "capabilities": ["downloader.torrent"],
  "contracts": [
    {"repo": "github.com/Muxcore-Media/contracts-downloader", "version": "v1.0.0", "interface": "Downloader"}
  ],
  "expects": [
    {"repo": "github.com/Muxcore-Media/contracts-secrets", "version": "v1.0.0", "interface": "SecretsProvider"}
  ],
  "dependencies": [],
  "homepage": "https://github.com/org/repo"
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Display name |
| `description` | Yes | What the module does |
| `version` | Yes | Semantic version |
| `icon` | No | URL to icon |
| `author` | Yes | Author name |
| `kind` | Yes | Primary kind string (e.g., `"downloader"`) |
| `capabilities` | Yes | Array of capability strings |
| `contracts` | Yes | Contracts this module implements |
| `expects` | No | Contracts this module needs from others |
| `dependencies` | No | Module IDs this depends on |
| `homepage` | No | URL to repo |

## Compatibility Checking

The marketplace cross-references a module's `expects` against installed modules' `contracts`:

- If a prospective module expects `SecretsProvider` and no installed module provides it — warning
- If a prospective module is listed in an installed module's `incompatibleWith` — hard block
- The `contracts` field is runtime-verified via `ModuleInfo.Contracts`

## Official vs Third-Party

Modules from `github.com/Muxcore-Media` get an Official badge. Third-party modules are from any other org or user. The org check is purely presentational — no verification key or approval process.
