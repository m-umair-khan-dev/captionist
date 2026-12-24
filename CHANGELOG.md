# Changelog

All notable changes to Captionist are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/). From 0.1.0 on, entries are
generated from commit messages by release-please (see [CONTRIBUTING.md](CONTRIBUTING.md)).

## [1.0.2](https://github.com/m-umair-khan-dev/captionist/compare/v1.0.1...v1.0.2) (2026-12-19)


### Bug Fixes

* update serde_json to 1.0.157 for RUSTSEC-2026-0650 ([#31](https://github.com/m-umair-khan-dev/captionist/issues/31)) ([841ba28](https://github.com/m-umair-khan-dev/captionist/commit/841ba28bedc50fa380e9d7fbb4bfd0b8dc763fd1))

## [1.0.1](https://github.com/m-umair-khan-dev/captionist/compare/v1.0.0...v1.0.1) (2026-11-23)


### Bug Fixes

* keep caption overlay visible over fullscreen windows on Wayland ([#21](https://github.com/m-umair-khan-dev/captionist/issues/21)) ([3887b65](https://github.com/m-umair-khan-dev/captionist/commit/3887b65d77461c2ea77e41909d0aed94f7ec59e0))
* update url to 2.5.9 for RUSTSEC-2026-0592 ([#24](https://github.com/m-umair-khan-dev/captionist/issues/24)) ([e2a6f01](https://github.com/m-umair-khan-dev/captionist/commit/e2a6f016442eff7832bae1c24944fce8bea4c099))

## [1.0.0](https://github.com/m-umair-khan-dev/captionist/compare/v0.1.4...v1.0.0) (2026-11-15)


### Bug Fixes

* settings window bugs found by end-to-end testing ([#18](https://github.com/m-umair-khan-dev/captionist/issues/18)) ([6d064de](https://github.com/m-umair-khan-dev/captionist/commit/6d064de4643a9ccb130d4596af6b2fbb299dba49))

## [0.1.4](https://github.com/m-umair-khan-dev/captionist/compare/v0.1.3...v0.1.4) (2026-11-12)


### Bug Fixes

* make NVIDIA GPU acceleration work with CUDA 13 and use the GPU as soon as it passes its test ([#16](https://github.com/m-umair-khan-dev/captionist/issues/16)) ([f079b02](https://github.com/m-umair-khan-dev/captionist/commit/f079b02cf14dc9fe1ac2a8406cc14844de3649a6))

## [0.1.3](https://github.com/m-umair-khan-dev/captionist/compare/v0.1.2...v0.1.3) (2026-11-12)


### Bug Fixes

* support Ubuntu 24.04 LTS (GNOME 46) alongside the latest Ubuntu ([#14](https://github.com/m-umair-khan-dev/captionist/issues/14)) ([6bd141d](https://github.com/m-umair-khan-dev/captionist/commit/6bd141d69f4e1b88bb27d75d8aaef53af1311f28))

## [0.1.2](https://github.com/m-umair-khan-dev/captionist/compare/v0.1.1...v0.1.2) (2026-11-12)


### Bug Fixes

* keep the caption box clear of the dock & add gnome 50 support ([#12](https://github.com/m-umair-khan-dev/captionist/issues/12)) ([bba939d](https://github.com/m-umair-khan-dev/captionist/commit/bba939dd44dba4109bb567d6d4ee804837d0b7ff))

## [0.1.1](https://github.com/m-umair-khan-dev/captionist/compare/v0.1.0...v0.1.1) (2026-11-11)


### Bug Fixes

* serve the caption service over GIO D-Bus instead of zbus ([#9](https://github.com/m-umair-khan-dev/captionist/issues/9)) ([c846523](https://github.com/m-umair-khan-dev/captionist/commit/c84652399edf6df101c5f9d337a2913675595d78))

## 0.1.0 (2026-11-11)

First public preview.

### Features

- Live captions for speakers, microphone, both, or a single app, fully offline.
- Two-pass recognition: instant draft text (Kroko), each sentence then corrected (NVIDIA Parakeet TDT 0.6B v2).
- Hardware check that estimates every model's speed on the PC and recommends the best set; models download on request.
- Floating caption box: drag to move, resize from any edge, snap to top or bottom, ⋮ quick menu (colours, opacity, size, lines), × to turn off.
- Top-bar menu, Quick Settings toggle and Super + Ctrl + L shortcut.
- Settings window: audio source, models (sortable, colour-coded fit), appearance, accuracy, history.
- Custom vocabulary with sound-alike matching, and "always write X as Y" replacements.
- Caption history with .txt, .srt and .vtt export.
- Optional hardware acceleration (NVIDIA CUDA, Intel OpenVINO GPU/NPU) that is measured before it's recommended.
- Profanity filter.
- Opt-in crash reports (off unless turned on) and "Report a problem" with a reviewable diagnostics summary.
- Signed APT repository: installing the .deb once enables automatic updates.

### Security

- Updated `zip` to 9.x, resolving four advisories in the archive reader used for acceleration packs.
