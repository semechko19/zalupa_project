# Roadmap

## Phase 0 — Repository bootstrap
- [x] Define project scope and legal boundaries
- [x] Add build documentation and CI skeleton
- [ ] Import/fork OpenRW source with all submodules
- [ ] Verify upstream license and third-party notices in the complete tree

## Phase 1 — Reproducible Linux builds
- [ ] Build on x86_64
- [ ] Build on ARM64
- [ ] Record compiler, CMake, dependency and OS versions
- [ ] Fix build failures without removing upstream attribution

## Phase 2 — Runtime validation
- [ ] Launch with user-provided legitimate game data
- [ ] Verify rendering, audio, input and save/load
- [ ] Test a representative gameplay session on both architectures

## Phase 3 — Releases
- [ ] Package only project binaries and required redistributable libraries
- [ ] Publish checksums and build instructions
- [ ] Document known limitations
