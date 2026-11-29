# Igel 3.9.0 Android ARM64 NEON / DotProd adaptation

## Merge direction

Base: the supplied new upstream Igel 3.9.0 source tree (`src/uci.cpp` declares version 3.9.0).
The Android-specific changes from the supplied 3.8.10 Android fork were adapted onto this tree. The upstream 3.9.0 search, history, move ordering, network-loading, NUMA, and network-format changes were not replaced with older fork files.

## Android target

- ABI: `arm64-v8a`
- Android API: 24
- NDK: r27c (`27.2.12479018`)
- Baseline: ARMv8-A NEON (`-march=armv8-a+simd`)
- Optimized: ARMv8.2-A DotProd (`-march=armv8.2-a+dotprod`)
- CPU tuning: Cortex-A76
- C++ runtime: static libc++ (`ANDROID_STL=c++_static`)
- ELF load segments: 16 KiB alignment
- NNUE: upstream 3.9.0 universal network from `networks.txt`, downloaded and embedded by the workflow

## Ported compatibility changes

1. `CMakeLists.txt`: add a dedicated Android build branch; keep upstream network resolution and all non-Android branches intact; prevent x86 `-march=native`, AVX2, LTO, and BMI2 flags from reaching Android.
2. `src/main.cpp`: allow the optimized NEON backend as a valid Android compile-time backend.
3. `src/nnue.h`: include ARM NEON intrinsics for `USE_NEON`, preserving x86 headers for other builds.
4. `src/nnue.cpp`: add ARM NEON paths for accumulator / threat / PSQT deltas, transformer activation output, NNUE dense affine propagation, clipped activations, and square activation. Keep the upstream AVX2 sparse transformation and propagation paths intact and x86-only.
5. `src/nnue.cpp`: use `posix_memalign` on Android because the API-24 baseline does not provide `aligned_alloc`.
6. `src/uci.cpp`: preserve version `3.9.0` and report `ARM64 NEON` / `DOTPROD` for Android instead of POPCNT/BMI2/AVX labels.
7. `.github/workflows/android.yml`: manual workflow builds baseline NEON and DotProd binaries, verifies actual compiler flags, embedded network, ELF ABI and alignment, and generated instructions.
8. `README.md`: document the Android build targets.

## Intentionally not copied from the old Android fork

- Old 3.8.10 `history.cpp` / `history.h` tuning changes.
- Old `moveeval.cpp`, `search.cpp`, and `search.h` changes.
- Old `src/makefile` network hard-coding; upstream `networks.txt` and makefile logic remain authoritative.
- Old README/history text and the old pinned source checkout.
- The old 3.8.10 UCI version string.

## Validation boundaries

The package is an Android port source adaptation, not a released Android binary. The desktop AVX2/PURE_HCE host build and UCI handshake were verified locally. ARM NEON and DotProd intrinsics were separately cross-compiled with Clang 17 for the Android API-24 AArch64 target and emitted expected NEON / SDOT instructions. A full Android NDK r27c compile/link and runtime with the real network on an Android device must still be confirmed by GitHub Actions and device testing.
