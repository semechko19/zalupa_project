# zalupa_project

A community development fork of [OpenRW](https://github.com/rwengine/openrw), an open-source reimplementation of the Grand Theft Auto III game executable.

**This repository is intended for engine code and build tooling only.** It does not contain GTA III game data, proprietary Rockstar code, or copyrighted game assets. A legitimate copy of the original PC game is required to run OpenRW.

## Project goals

- Maintain a reproducible Linux build.
- Validate builds on `x86_64` and `aarch64` (ARM64).
- Improve developer documentation and CI.
- Keep upstream OpenRW attribution and comply with GPL-3.0-or-later.

## Important status

This is a repository bootstrap, not a completed GTA III port. OpenRW already has Linux support upstream. ARM64 compatibility and runtime behavior must be tested before being advertised as supported.

## Build on Linux

See [docs/BUILDING.md](docs/BUILDING.md). The upstream source and its submodules must be present in this repository.

## Legal

OpenRW is distributed under GPL-3.0-or-later. Read [LICENSE](LICENSE) and preserve upstream copyright notices. Third-party dependencies have their own licenses. Do not upload original game archives, executable files, music, textures, models, or other proprietary game data.

## Upstream

- https://github.com/rwengine/openrw
- https://github.com/rwengine/openrw/wiki/Building
