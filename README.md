# Speed Dreams — Android Port

An independent community effort to investigate and develop an Android port of the open-source Speed Dreams racing simulator.

## Project status

**Pre-port investigation. No Android APK exists yet.** The first milestone is to establish whether the upstream C/C++ engine and its rendering, input, audio, and platform dependencies can be built and run reliably on Android.

## Scope

- Preserve attribution and upstream licensing.
- Keep Android-specific work separate from the upstream project.
- Investigate Android NDK/CMake compatibility and OpenGL ES support.
- Add touch controls and Android lifecycle handling only after the native build path is proven.
- Profile and optimize for mid-range Android hardware before setting quality targets.

## Upstream project

- Website: https://www.speed-dreams.net/
- Downloads: https://www.speed-dreams.net/en/downloads
- Source: https://forge.a-lec.org/speed-dreams/speed-dreams-code

## Important

This repository is not affiliated with or endorsed by the Speed Dreams developers. Do not redistribute upstream source or game assets until each component's licence and attribution requirements have been checked. The engine code and game data have separate licensing/provenance considerations.

See [PORTING_STATUS.md](PORTING_STATUS.md) and [engine-profile.yaml](engine-profile.yaml) for current findings and unresolved risks.
