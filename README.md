# UltimatePhone-data

Data packs for the app UltimatePhone: business names by phone number (derived from OpenStreetMap) and prefix rules. They
are published as releases of this repository, signed, and the app downloads only the packs it needs. This repository
holds only the data; the program that builds it is kept somewhere else.

Stable manifest (always the latest release):
`https://github.com/alforjadigital/UltimatePhone-data/releases/latest/download/manifest.json`
(signature next to it: `.../manifest.json.sig`).

## What a release contains

Tag `data-<YYYY.MM.DD>` (`-2`, `-3`, ... if there is more than one release that day). Only the two newest data releases
are kept; older ones and their tags are deleted. **Every release is complete and self-contained**: packs that were
not rebuilt in that run are copied from the previous release, so no URL in a manifest points at a pruned release.

| Asset | What |
|---|---|
| `manifest.json` | List of packs: id, type, region, version, url, sha256, bytes, entries, license, attribution, dependsOn, compression, uncompressedBytes, uncompressedSha256 (+ `sourceId` for spam packs). |
| `manifest.json.sig` | Detached Ed25519 signature of `manifest.json` (see below) |
| `SHA256SUMS` | `sha256sum` format, every other asset |
| `businesses-<region>.db.xz` | SQLite pack of businesses (ES, DE, AT to start), XZ-compressed |
| `spam-<sourceId>.db.xz` | SQLite pack of one spam source, **only** for sources licensed for redistribution (none yet) |
| `rules-<country>.json` | Prefix rules, small, uncompressed JSON (`compression: "none"`) |

### Pack formats

`businesses-<region>.db` (SQLite):

- `numbers(e164 TEXT PRIMARY KEY, name, brand, category, osm_id, alt_names)`: `alt_names` is a JSON array with up to
  `max_alternatives` other names for the same number (best-quality name wins, ties by lowest OSM id).
- `numbers_fts`: FTS4 external-content table (Android's SQLite has no FTS5) over `numbers.name` (`unicode61 remove_diacritics=1`, so "cafe" finds
  "Café"). Join with `numbers` on `rowid`.
- `meta(key, value)`: `packId, schema, type, version, region, country, generatedAt, license, licenseUrl, attribution,
  sourceUrls, entries, entriesWithAlternatives, entriesByCategory, elementsBusiness, elementsWithPhone,
  coveragePercent, coverageByCategory, phonesRaw, phonesInvalidDropped, skippedNoName, categories` (category to icon).
- **Coverage is partial.** `coveragePercent` is the share of named, business-like OSM elements that have a mapped
  phone, measured per region and meant to be shown in the app. Do not promise full coverage.

`spam-<sourceId>.db`: `numbers(e164 PRIMARY KEY, label, category, source_id)`, `prefix_rules(prefix PRIMARY KEY, label,
source_id)` (prefix as `+<country code><digits>`), `meta`. `source_id` keeps the origin for "why was this flagged".

`rules-<country>.json`: `{"schema":1,"version":"<date>","rules":[{"id","country","prefix","level":"RULE","kind",
"source","sourceUrl"?,"note"}]}`. `prefix` is the leading digits of the
national number. The Spanish `400` rule is informational ("commercial call", BOE-A-2026-8409): a 400 caller is a
legitimate commercial call that identifies itself, **not spam**.

## How a client verifies a release

1. Download `manifest.json` and `manifest.json.sig` from the same release (or from `releases/latest/download/`).
2. **Algorithm**: Ed25519 (RFC 8032, pure Ed25519, no prehash, no context).
3. **Public key**: 32 raw bytes, base64: `93NQ1gRJSj3HNkz7IqVhq+BMDCbpiKuKNdFothEGvEk=` (also in
   `keys/manifest-public-key.txt`). Embed it in the app. On the JVM, wrap the raw key in an X.509 SubjectPublicKeyInfo
   by prefixing the bytes `30 2a 30 05 06 03 2b 65 70 03 21 00`, or use a library that takes raw keys.
4. **What is signed**: the exact bytes of `manifest.json` as downloaded (no re-serialisation, no newline changes).
5. **Signature encoding**: `manifest.json.sig` is the standard base64 (RFC 4648, with padding) of the 64-byte
   signature, followed by one `\n`. Trim whitespace, base64-decode, require exactly 64 bytes, verify.
6. Reject the manifest if verification fails. Only then parse it (UTF-8 JSON, `schema` must be `1`).
7. For each pack to install: download `url`, check `bytes` and `sha256` (hex, lower-case, of the file as served, i.e. the
   compressed file for `compression: "xz"`), then decompress.
8. **Compression** `xz`: standard `.xz` container, LZMA2, CRC64 check, dictionary of at most 8 MiB (a pure-Java reader
   such as `org.tukaani:xz` is enough). After decompression check `uncompressedBytes` and `uncompressedSha256`
   (hex SHA-256 of the `.db`). `compression: "none"` packs (rules) are used as downloaded.
9. Installing a pack means replacing its file. Compare `version` (`YYYY.MM.DD`) per pack id to decide what to download.

## Licences

- **Business packs:** a derivative database of OpenStreetMap, under the **Open Database License 1.0**, "© OpenStreetMap
  contributors" (https://www.openstreetmap.org/copyright). Each pack is a complete copy of that database.
- **Rules:** GPL-3.0-or-later; they cite public legal sources.

See `LICENSES/`. No warranty: OpenStreetMap data can contain errors and coverage is partial.
