# PlexMediaManager Releases

Find out what's new in PlexMediaManager (PMM) and which version is the latest.

This repository publishes **release information** for PMM. The application's source code is private for now. The feed is
public so that every install can see which version is the latest.

- [`releases.json`](releases.json): machine-readable feed, read by PMM's **System → Updates** page.
- [`notes/`](notes/): release notes per version, in Markdown.

## Versions

[![Latest release](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FCodyRWhite%2FPlexMediaManager-releases%2Fmain%2Freleases.json&query=%24.channels.release.latest&label=latest%20release)](releases.json)

PMM uses four-part versions: **MAJOR.MINOR.RELEASE.BUGFIX**

| Part | Increases when |
|---|---|
| MAJOR | Breaking changes (database or worker protocol), with a migration |
| MINOR | A feature release |
| RELEASE | A release without new features (refactors, performance, packaging) |
| BUGFIX | Fixes only |

Channels: **release** (stable, deployed) and **develop** (preview builds, never auto-deployed).

## Feed Format

```json
{
  "schema": 1,
  "updated": "2026-11-22T00:00:00Z",
  "channels": {
    "release": { "latest": "0.2.0.0" },
    "develop": { "latest": null }
  },
  "releases": [
    {
      "version": "0.2.0.0",
      "channel": "release",
      "date": "2026-11-22",
      "notes": "notes/0.2.0.0.md",
      "docker": "ghcr.io/codyrwhite/plexmediamanager:0.2.0.0",
      "worker_flatpak": "0.2.0.0",
      "min_worker": "0.2.0.0",
      "highlights": { "new": [], "fixed": [], "changed": [] }
    }
  ]
}
```
## License and Security

[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

The [MIT license](LICENSE) covers this feed only. PMM itself is GPL-3.0-or-later.

Found a security problem in the feed or in PMM? [SECURITY.md](SECURITY.md) says how to report it in private. For
everything else, see [CONTRIBUTING.md](CONTRIBUTING.md).

## How This Repository Is Updated

The application's release pipeline updates this repository automatically.
