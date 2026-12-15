# Building zalupa_project

## Current state

OpenRW already supports Linux upstream. This fork is intended to make Linux builds reproducible and validate both x86_64 and ARM64. Do not treat the ARM64 target as supported until a successful build and runtime test have been recorded.

## Dependencies

The upstream build guide lists a C/C++ toolchain, Git, CMake, and development packages for Bullet, SDL2, FFmpeg, GLM, OpenAL, and Boost. Exact package names vary by distribution.

For Debian/Ubuntu, start with:

```bash
sudo apt update
sudo apt install -y build-essential cmake git pkg-config \
  libbullet-dev libsdl2-dev libavcodec-dev libavformat-dev \
  libglm-dev libopenal-dev libboost-dev \
  libboost-filesystem-dev libboost-system-dev \
  libboost-program-options-dev
```

Check the upstream build guide if a dependency has been renamed or removed:
https://github.com/rwengine/openrw/wiki/Building

## Clone

Clone this repository with submodules:

```bash
git clone --recursive https://github.com/OWNER/zalupa_project.git
cd zalupa_project
```

Replace `OWNER` with the GitHub username or organization that owns the repository.

## Configure and build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

If configuration fails, save the complete CMake output and compiler version in the issue report.

## Architecture checks

```bash
uname -m
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

Expected architecture identifiers are commonly `x86_64` and `aarch64`. A successful compile alone does not prove that the game runs correctly; runtime testing on real hardware or a suitable emulator is also required.

## Game data

OpenRW requires data from a legitimate copy of the original PC game. Keep that data outside Git and never upload it to this repository.
