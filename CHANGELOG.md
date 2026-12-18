# Changelog

All notable changes to Container Layer Explorer are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Releases are source only: there are no binary downloads.

## [Unreleased]

## [0.1.0] - 2026-11-22

First public release. Container Layer Explorer is a local web app that shows what each layer of a Docker or OCI image adds, changes or deletes, and which files a container gets in the end.

### Added

- **Matrix view:** one column per layer and one row per path, with added, changed and deleted files and a Result column.
- **Stack view:** the layers drawn as a stack, with the details of each layer and what the image config and manifest reveal.
- **Live update:** the page follows its tag and reloads when you rebuild the image. Layers with new content get a NEW badge.
- **A small sample image** in `samples/busybox-basics`.

Requires Windows with Docker Desktop and the .NET 10 SDK. Other operating systems and container engines are not tested yet.

[Unreleased]: https://github.com/tndata/ContainerLayerExplorer/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/tndata/ContainerLayerExplorer/releases/tag/v0.1.0
