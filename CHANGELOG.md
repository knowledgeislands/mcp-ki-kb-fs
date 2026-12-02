# Changelog

All notable changes are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Declared filesystem knowledge bases with listing and per-base configuration.
- Note read, write, add, and delete within a scoped base.
- Folder creation, rename, and deletion.
- Read, write, list, and delete across a declared base, gated by access level.

### Added

- Optional `kb_search` with explicit per-KB registry binding, canonical custom zones, current local citations, strict bounded retrieval and privacy-preserving search audits in modern/legacy sessions. Reads never provision models, indexes or daemons.

### Changed

- `kb_search` drops `Streams` from its zones, as Repository shapes (11) retires it: `zone: "Streams"` is refused, and a search mapping holds only `Calendar`, `Pillars`, `Resources`, `Admin`, `inbound` and `outbound`. The file tools still reach a `Streams/` folder until the one-time migration moves it.
- `kb_search` reads a note's mirror fields under their `ki-` names, `ki-mirrors`, `ki-mirror-type` and `ki-mirror-sha256`; an old form, such as `mirrors` or `ki-mirror_type`, labels the note `unknown`, naming its `ki-` form. The source-mirror helper is now vendored from its canonical copy in ki-agent-backpack's `ki-repo-kb`, at `5aad7b65b`, and the search contract from tools-ki at `ace814f6`.
- `kb_search` results label source mirrors from `mirrors`, `mirror_type` and `mirror_sha256`, which replace the `source_path` and `source_sha256` result fields; that provenance no longer makes a note a mirror.
- `kb_search` labels a mirror `extract` from its non-`indexed` `mirror_type` whenever the body has content, replacing the 40-word extract minimum; an empty body is a `pointer`.
