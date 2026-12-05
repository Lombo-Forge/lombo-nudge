<p align="center"><img src="assets/banner.svg" alt="LomboNudge" width="100%"></p>

<p align="center">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/github/license/Lombo-Forge/lombo-nudge"></a>
  <a href="https://github.com/Lombo-Forge/lombo-nudge/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Lombo-Forge/lombo-nudge/ci.yml?branch=main&label=CI"></a>
  <a href="https://github.com/Lombo-Forge/lombo-nudge/actions/workflows/codeql.yml"><img alt="CodeQL" src="https://img.shields.io/github/actions/workflow/status/Lombo-Forge/lombo-nudge/codeql.yml?branch=main&label=CodeQL"></a>
  <a href="https://github.com/Lombo-Forge/lombo-nudge/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Lombo-Forge/lombo-nudge?include_prereleases"></a>
  <img alt="Python 3.12+" src="https://img.shields.io/badge/python-3.12%2B-blue">
  <a href="https://ko-fi.com/datlombardo"><img alt="Support on Ko-fi" src="https://img.shields.io/badge/Ko--fi-support-FF5E5B?logo=ko-fi&logoColor=white"></a>
</p>

# LomboNudge

Finds Seerr requests that were approved but never showed up in your library, tells you why (nothing found, download failed or stalled, import blocked, not in Jellyfin, and more), and sends a webhook alert.

```text
$ lombo-nudge plan
#41 Example Movie (for Sam, 3 d) [not_found] Approved a while ago, nothing queued and no files: the indexers found nothing.
#57 Example Show (for Alex, 5 d) [download_failed] A queued download failed or is flagged with a warning or error.
```

## Contents

- [Install in a minute](#install-in-a-minute)
- [Commands](#commands)
- [Settings](#settings)
- [What stays the same in 1.x](#what-stays-the-same-in-1x)
- [What is not verified](#what-is-not-verified)
- [FAQ](#faq)
- [Go further](#go-further)
- [Contributing and licence](#contributing-and-licence)

## Install in a minute

1. Find the API keys: Seerr, Sonarr and Radarr under Settings > General (Jellyfin is optional: Dashboard > API Keys).
2. Copy `.env.example` to `.env` and fill in the URLs and keys (at least Seerr and one of Sonarr or Radarr).
3. Start it:
   ```sh
   mkdir data && sudo chown 999 data
   docker compose -f compose.example.yaml up -d
   docker compose -f compose.example.yaml exec lombo-nudge lombo-nudge doctor
   ```

It starts in dry-run mode and sends nothing. Run `lombo-nudge plan` to see what it finds, then set `LOMBO_NUDGE_DRY_RUN=false` to get alerts.

## Commands

| Command | What it does |
|---|---|
| `lombo-nudge doctor` | Checks your settings and that every service answers with its key. Exit code 1 if anything fails. |
| `lombo-nudge plan [--all]` | Lists stuck requests and the reason for each (`--all` shows the fine ones too). Never changes anything. Alias: `check`. |
| `lombo-nudge plan --json` | The same as a versioned JSON document for other programs ([docs/contracts.md](docs/contracts.md)). |
| `lombo-nudge run [--loop]` | The same, then sends alerts (only when `DRY_RUN=false`). `--loop` repeats every `LOMBO_NUDGE_INTERVAL_SECONDS`. |
| `lombo-nudge retry ID` | Shows what a retry of one request would do: remove and blocklist failed downloads and search again, or just search. Applies it only when `DRY_RUN=false`. |
| `lombo-nudge serve` | A small HTTP API for a page or another tool: read the findings, preview or trigger a retry. Needs `LOMBO_NUDGE_API_TOKEN`. See [docs/contracts.md](docs/contracts.md) and [docs/security.md](docs/security.md). |

`run` also writes `findings.json` next to the state file after every round (also in dry run), so a page can just read that file.

Every reason code is explained in [docs/how-it-works.md](docs/how-it-works.md).

## Settings

Everything is an environment variable, listed with defaults in [.env.example](.env.example). Thresholds (hours before "nothing found", "partly here", "stalled"), the re-alert wait and the retry cooldown, the decline wait and the fallback tag (`LOMBO_NUDGE_FALLBACK_TAG`, see [how it works](docs/how-it-works.md#fallback-tag)) are settings too. More in [docs/setup.md](docs/setup.md).

| Setting | Default | What it does |
|---|---|---|
| `LOMBO_NUDGE_API_TOKEN` | empty | The token `serve` requires on every request. Empty means `serve` refuses to start. At least 24 visible characters, no spaces (`openssl rand -hex 32`). |
| `LOMBO_NUDGE_API_BIND` | `127.0.0.1:8095` | Where `serve` listens: an IP address and a port. `doctor` warns when it is not loopback. |

## What stays the same in 1.x

The command names and their options, the `LOMBO_NUDGE_*` setting names and what they mean, and the findings document and the retry calls in [docs/contracts.md](docs/contracts.md) will not change in
1.x. New commands, settings and fields can be added, and a new setting has a default that keeps the old behaviour.
Something that has to go is named in the release notes of the release before it is removed.

## What is not verified

Be aware before you rely on it:

- **It has run on one real server only** (Seerr, Sonarr and Radarr, including a 4K Radarr). Everything else is tested with fake servers that return the shapes the code expects. Newer or older versions may differ.
- **The fallback tag** has not yet been followed end to end on a real server. **Removing a request that never arrives** has run on a throwaway Seerr (a movie missing from Radarr), not yet on a server in use.
- **The Jellyfin lookup is the least certain part.** It asks `/Items` with `AnyProviderIdEquals=tmdb.<id>` (or `tvdb.<id>`); that filter format was not confirmed against a live server. If it misbehaves, remove the Jellyfin settings: the reason then falls back to `seerr_not_updated`.
- **"Quality blocked" is a guess from message text** ("quality" or "not an upgrade" in the queue message). A release rejected earlier by the quality profile appears as `not_found`.
- **4K movies** are checked when you set `LOMBO_NUDGE_RADARR_4K_URL` and its key; without them they are skipped
  (`not_checked`). **4K shows are skipped**: a separate 4K Sonarr is not supported.
- **Stalls need two rounds** to be noticed, and the state file must survive restarts (mount `/data`).
- **`retry` removes and blocklists downloads.** The delete and search calls were copied unchanged from an earlier private script this app was rewritten from, but have not been run against a real instance here. Read the dry-run plan first.
- Webhook delivery was tested only against a fake receiver, not Discord or Slack.

## FAQ

**Is it safe to try?** Yes. Dry run is the default: no alerts, no retries, and `plan` never changes anything.

**Will an outage cause a flood of alerts?** No. If Seerr, Sonarr or Radarr cannot be read, the round is skipped.

**Does it change anything?** It never touches your files, and by default it only reads. With `DRY_RUN=false`, three things change something:
`retry` removes and blocklists a failed download and searches again; `DECLINE_AFTER_DAYS` (off by default) deletes requests
from Seerr; `FALLBACK_TAG` (off by default) adds and removes a tag in Sonarr or Radarr and searches.

**Can I get ntfy, Gotify or email?** Point the webhook at a bridge such as Apprise. The message is sent as JSON with the text under `content` and `text`.

**Why no web page?** It is a small program that watches and speaks up. The list is `lombo-nudge plan`.

## Go further

The quick start above is the whole app; nothing here is needed to use it. When you want more:

- **Tune it:** every setting is in [Settings](#settings) and [.env.example](.env.example).
- **Build it into your own dashboard:** [docs/contracts.md](docs/contracts.md#how-a-page-or-panel-uses-this): the stuck requests with a Retry button.
- **Change what it does:** open this repository in a coding agent and ask for the change; its `adapt` skill
  (`.claude/skills/adapt/`) keeps the safety checks in place. How the code is laid out: [docs/architecture.md](docs/architecture.md).
- **Wire it into a whole server**, next to the other Lombo-Forge apps, the way the author's is:
  [the map](https://github.com/Lombo-Forge/lombo/blob/main/docs/integrate.md).

## Contributing and licence

Contribution, security and conduct rules come from the [Lombo-Forge organisation](https://github.com/Lombo-Forge/.github). Licensed under [GPL-3.0](LICENSE). Credits are in [NOTICE.md](NOTICE.md). Not affiliated with or endorsed by the Jellyfin, Seerr, Sonarr or Radarr projects.
