# Porting status

Last updated: 2026-12-12

## Current phase: source and Android feasibility investigation

No source has been ported, no Android build has been produced, and no device gameplay test has been performed. Do not describe this project as a working Android port until those gates pass.

## Confirmed so far

- Candidate: Speed Dreams, a native C/C++ racing simulator using CMake.
- The official downloads page inspected during candidate selection listed desktop releases; no official Android package was found there.
- The engine and game data are maintained separately upstream.
- The inspected build configuration references SDL2, OpenAL/SDL2_mixer, OpenSceneGraph and legacy PLIB-related components.
- The Android NDK, GLES renderer compatibility, touch input, lifecycle integration and M15 performance remain unverified.
- Upstream engine code and data/assets have separate licensing requirements. Every redistributed component needs a provenance/licence audit.

## TODO

- [ ] Pin and record an authoritative upstream commit and release version.
- [ ] Inspect upstream CMake options and platform-specific code.
- [ ] Inventory dependencies and identify Android-compatible versions.
- [ ] Verify OpenSceneGraph and renderer feasibility on Android/GLES.
- [ ] Build a minimal native Android library/app using the NDK before attempting the full game.
- [ ] Verify SDL2 Android input, app lifecycle, audio focus and storage paths.
- [ ] Add touch controls and Android UI.
- [ ] Audit licences and attribution for every included asset and dependency.
- [ ] Build a debug APK and install it on the target phone.
- [ ] Test launch, driving, audio, suspend/resume, stability, frame pacing and thermal behaviour.
- [ ] Add reproducible build instructions and release provenance.

## Changelog

- 2026-12-12: Created project repository documentation and initial engineering profile.

## Risk log

| Risk | Status | Mitigation |
|---|---|---|
| Upstream version/commit not pinned | Open | Verify against official Forgejo |
| Native dependencies may not build for Android | High / unverified | Dependency-by-dependency NDK feasibility test |
| Renderer may require desktop OpenGL | High / unverified | Audit renderer APIs; prototype GLES path |
| Touch and Android lifecycle absent | Open | Integrate SDL Android support after native build |
| Performance on target phone unknown | Open | Profile on device; scale quality based on measurements |
| Asset licensing differs by repository/file | High / unverified | Create a file-level provenance and licence manifest |

## Test log

- Repository metadata: verified public repository and write permission.
- Initial repository state: empty before initialization.
- Android compilation: not run.
- APK installation/device gameplay: not run.
- Automated tests: not yet available.
