# Changelog

All notable changes to this package are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Breaking

- **Breaking:** Products and modules were renamed to `Anvyx*` (`AnvyxFileKit`) and the package now requires Swift 6.2 (Xcode 26). Update `.product(name:)` entries and `import` statements.

### Added

- Privacy manifest (`PrivacyInfo.xcprivacy`) declaring the required-reason APIs the package uses
- Finish 188 — directory monitor, favorites, undo, search index
- Security-scoped bookmarks + iCloud ubiquity container
- Off-main async FileStore + FilesModel (roadmap FileStore P0·M)

### Changed

- Rename module(s) -> Anvyx* (naming convention)

## [1.1.2] - 2026-07-04

### Changed

- Align search enumerator prefetch keys with FileItem to avoid per-match stat

## [1.1.1] - 2026-07-04

### Changed

- Collision naming reads directory once and reuses smallest free index (was O(k) fileExists syscalls)

## [1.1.0] - 2026-07-04

### Added

- Recursive search + FileClipboard (cut/copy/paste across folders) + searchText filter

## [1.0.0] - 2026-07-04

### Changed

- My Files base — FileStore port, DocumentFileStore, FilesModel, thumbnails
