# intel

Every public list [bebbanburg](https://github.com/bebbanburg/bebbanburg) uses, downloaded,
parsed and signed every six hours. An install fetches one verified bundle instead of
contacting each source: a first update takes under two minutes instead of four, and the lists'
servers see one download every six hours instead of one per install.

Only public data: nothing behind a login, an API key or a paid plan.

## What's in it

[SOURCES.md](SOURCES.md) lists every feed with its record count, license and source:
cloud and datacenter ranges, verified crawler ranges, proxy, VPN and Tor exits, abuse lists,
ASN and geo databases, timezones, TLS and HTTP/2 fingerprints, TCP signatures and crawler
catalogues. It is refreshed once a day; the release notes carry the current numbers.

## How an install uses it

bebbanburg reads `releases/latest/download/manifest.json`, checks its Ed25519 signature
against the key in its `feeds_source_key` setting, then downloads only the feeds whose hash
changed and checks each file's SHA-256 before using it. When the manifest is missing, does not
verify, or is more than three days old, it fetches every source directly, as it would with
`feeds_source` set to `direct`. Feeds you add yourself are always fetched directly.

Signing key:

```
ke3eUuJtphPXUWmc+MqL9rHYFdAcOxxwmaVSmbflNpY=
```

## Format

Each release is tagged `data-YYYYMMDD-HHMM` and holds:

| File | |
|---|---|
| `manifest.json` | build time, and per feed: file, SHA-256 of the uncompressed JSON, record count, fetch time, kind, format, source URL, license |
| `manifest.json.sig` | base64 Ed25519 signature of the exact bytes of `manifest.json` |
| `<feed>.json.gz` | the parsed records, the same structure bebbanburg writes to its database; IP ranges are CIDRs, or `lo-hi` when a range is not one |

A feed whose source fails keeps its previous copy for up to a week, with its original fetch
time in the manifest. Releases older than a week are deleted.

## Build your own

```sh
git clone https://github.com/bebbanburg/bebbanburg && cd bebbanburg
INTEL_SIGNING_KEY=<base64 Ed25519 seed> go run ./cmd/bebbanburg feeds export -dir out
```

Serve `out` anywhere, or use the folder as is, and set `feeds_source` to it and
`feeds_source_key` to your public key.

## Licenses

Every list keeps its own license, shown per feed in [SOURCES.md](SOURCES.md) and in the
manifest, with a link to its source. The lists are converted to one format, not changed in
substance. If you maintain one of them and want it left out, open an issue and it is dropped
from the next build.

The workflow in this repository is MIT licensed.
