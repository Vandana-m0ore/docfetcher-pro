<h1 align="center">Docfetcher Pro - Local Document Search Engine for Windows 10/11</h1>

<p align="center"><i>Docfetcher Pro indexes local drives and network shares so administrators, paralegals and power users can locate contracts, invoices and notes by filename, full text or metadata. This page covers the search engine internals, indexing modes, configuration paths, CLI flags and known Windows troubleshooting cases.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Docfetcher Pro on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://vandana-m0ore.github.io/docfetcher-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Docfetcher Pro is a desktop indexer and search client for Windows that builds a persistent inverted index over local and network volumes, then answers name, content and metadata queries against it without touching the disk per keystroke.

### What It Does

Docfetcher Pro crawls selected roots on a schedule, extracts plain text from supported document formats, and stores term postings plus file metadata in a local index store. Queries run against the index, with an optional live-search mode that walks the file system directly for uncrawled paths.

### Who It Is For

It is built for users who manage large document corpora on Windows: legal and finance staff chasing contracts and invoices, sysadmins searching file shares, and researchers maintaining note archives. No server component is required; the index is portable between machines.

### What Ships in the Build

The installer deploys the search GUI, the `dfp-cli.exe` helper binary, the index service, and the format parser pack. A Portable ZIP variant omits the service and runs the index only while the GUI is open.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 1809 (x64) | Windows 11 23H2 or later |
| CPU | 2 cores, SSE4.2 | 4+ cores for parallel crawling |
| RAM | 4 GB | 8 GB or more for 1M+ file indexes |
| Display | 1280x720 | 1920x1080 for split preview pane |
| Storage | 500 MB for binaries | SSD with 2x index size free for temp merge |
| Index size | 1 GB per 100k files, text only | Dedicated volume for index store |

## Key Features

* **Inverted Index Search** , resolves name, full-text and metadata queries in milliseconds against the persistent index.
* **Bulk Crawler** , walks selected drive roots and UNC shares with configurable thread count and ignore masks.
* **Format Parsers** , extracts text from PDF, DOCX, XLSX, PPTX, ODT, RTF, TXT, HTML and MSG files.
* **Metadata Filters** , narrows results by modified date, size range, author field and file extension.
* **Preview Pane** , renders matched documents with term highlighting before opening the source file.
* **Live Search Mode** , bypasses the index and scans the file system directly for uncrawled folders.
* **Index Scheduler** , triggers incremental reindex on interval or on file system change notification.
* **Export and Saved Queries** , writes result sets to CSV or JSON and persists named query presets.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\DocfetcherPro\index\` | Primary inverted index store and posting files |
| `%LOCALAPPDATA%\DocfetcherPro\logs\` | Rotating application and crawler logs |
| `%APPDATA%\DocfetcherPro\settings.json` | User settings, saved queries, window layout |
| `%APPDATA%\DocfetcherPro\parsers\` | User-installed format parser overrides |
| `%PROGRAMDATA%\DocfetcherPro\service\` | Index service config and service-scoped roots |
| `%PROGRAMDATA%\DocfetcherPro\crawl\` | Shared crawl manifests for network share indexing |

| Setting | Default | Notes |
|---|---|---|
| `index.threads` | 4 | Crawler worker count, cap at physical core count |
| `index.autostart` | false | Registers index service at user logon |
| `update.channel` | stable | Options: `stable`, `beta`, `pinned` |
| `log.level` | info | Options: `error`, `warn`, `info`, `debug`, `trace` |
| `search.liveFallback` | true | Fall back to live scan when no index hit |
| `telemetry.enabled` | false | Off by default, opt-in only |
| `preview.maxSizeMB` | 20 | Preview refuses files above this size |

## Engine Comparison

| Mode | Query Latency (100k files) | CPU During Crawl | Disk Writes | Best For |
|---|---|---|---|---|
| Indexed Search | 8 to 40 ms | Moderate, bursty | High on first crawl | Daily repeated queries, large corpora |
| Incremental Reindex | 40 to 120 ms during merge | Low | Low, delta only | Scheduled maintenance windows |
| Live Search | 400 ms to 6 s | High, sustained | None | One-off searches on uncrawled shares |
| Network Share Index | 15 to 90 ms | Moderate, network bound | High on first crawl | UNC shares with stable connectivity |
| Portable Mode | 8 to 40 ms | Moderate | High on session start | Removable drives, no service rights |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Focus search box | `Ctrl+F` |
| Execute search | `Enter` |
| Toggle live search mode | `Ctrl+L` |
| Open preview pane | `Ctrl+P` |
| Open selected file | `Enter` in result list |
| Reveal in Explorer | `Ctrl+Shift+E` |
| Copy full path to clipboard | `Ctrl+Shift+C` |
| Save current query preset | `Ctrl+S` |
| Clear all filters | `Ctrl+Shift+X` |
| Send window to system tray | `Ctrl+W` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--index` | `<path>` | Crawl and index a root path immediately |
| `--query` | `<terms>` | Run a query and print results to stdout |
| `--format` | `csv\|json\|tsv` | Output format for `--query` results |
| `--live` | none | Force live search, skip the index |
| `--reindex` | `full\|delta` | Trigger a full or incremental reindex |
| `--purge` | `<root>` | Remove a root from the index store |
| `--config` | `<file>` | Load alternate `settings.json` |
| `--log-level` | `error..trace` | Override log verbosity for this run |

```bash
dfp-cli.exe --query "invoice 2024 vendor:acme" --format csv --log-level warn
```

| Exit Code | Meaning |
|---|---|
| 0 | Success, results written to stdout |
| 1 | Query parsed but index missing for root |
| 2 | Invalid flag or argument syntax |
| 3 | Index locked by running service |
| 4 | Unsupported file or parser failure |

## Troubleshooting

### Index stays at "Crawling" for hours on a network share

The crawler is blocked on SMB latency or permission failures on nested folders.

1. Open `%LOCALAPPDATA%\DocfetcherPro\logs\crawler.log` and look for `ACCESS_DENIED` entries.
2. Lower `index.threads` to 2 and rerun with `--reindex delta`.
3. Confirm the service account has traverse rights on every nested folder.
4. Exclude slow or loopback junctions with an ignore mask in `settings.json`.
5. Re-run `dfp-cli.exe --reindex full` once the log shows no denials.

### Preview pane renders blank for PDF files

Parser pack failed to load or the file exceeds `preview.maxSizeMB`.

1. Check that the PDF parser is present under `%APPDATA%\DocfetcherPro\parsers\`.
2. Raise `preview.maxSizeMB` to 50 in `settings.json` and restart the GUI.
3. Run `dfp-cli.exe --query "filename.pdf" --log-level debug` and inspect parser errors.
4. Reinstall the format parser pack if `parsers\` is empty.

### Index locked after a crash

The service still holds a lock file in the index store.

1. Stop the Docfetcher Pro index service from `services.msc`.
2. Delete `%LOCALAPPDATA%\DocfetcherPro\index\*.lock`.
3. Restart the service and verify with `dfp-cli.exe --query test`.
4. If the lock recurs, check `log.level trace` output for a stuck writer thread.

### Search returns stale results after deleting files

The incremental reindex has not reconciled deletions yet.

1. Confirm `index.autostart` is enabled so the service is running.
2. Run `dfp-cli.exe --reindex delta` and wait for completion.
3. If stale paths persist, run `dfp-cli.exe --purge <root>` then `--reindex full`.

## FAQ

### Does Docfetcher Pro read file contents on network shares, or only filenames?

Content extraction runs on UNC shares whenever the service account has read access. If reads are blocked, the crawler indexes filenames and metadata only, and queries against content will not match those paths. Set the ignore mask to skip content parsing for sensitive shares.

### Can the index store live on an external or network drive?

Yes. Point `index.path` at any NTFS volume or mapped share with write access. Network-hosted index stores work but add per-query latency; benchmark with `dfp-cli.exe --query` before relying on them.

### How does Docfetcher Pro handle encrypted or password-protected documents?

PDF, DOCX and XLSX parsers detect encryption and record the file as `LOCKED` in the metadata index. The file remains findable by name, size and date but not by content. There is no password prompt during crawl and no key material is stored.

## Notes

Docfetcher Pro is an independent Windows application. Windows, NTFS and Explorer are trademarks of Microsoft Corporation. PDF, DOCX and related format names belong to their respective owners. Feature availability may differ between stable and beta update channels.