# Redmi Turbo 4 Pro / Adreno 825 validation plan

Proposed test plan, not measured device performance. Preserve original game dump. Compatibility is release-specific: the historical Android README verifies CUSA00552 01.00. Upstream release notes state v0.2.0 requires game update 1.11 and blocks 1.00; v0.2.1 adds CUSA00557 (1.11) compatibility fixes. Use a compatible 1.11 personal PS4 dump for the public v0.2.1 APK baseline; do not treat the old README as current. The development branch Gradle file declares 0.2.0, so exact parity with public 0.2.1 is unverified. Source: https://github.com/erickmendes22/tlou-remastered-android/releases

## Baseline
- Record RAM capacity, free storage, Android build, GPU driver, APK version and executable hash.
- Retain Readback 1 and default-off experimental flags. Export logs after each run.
- Compare 720p at 30 FPS with bundled versus system driver if offered; then 540p with the better driver. Change one variable at a time. Repeat matched checkpoint and camera route three times, cold and warm shader caches separately. Include combat, traversal and cutscenes; check sustained performance for 20 minutes.
- Measure mean FPS, 1% lows and p95/p99 frame time when available, memory/PSS and peak, thermal status, crashes, visual artifacts, physics and save integrity. Mark missing metrics explicitly.
- Target stable 30 FPS (33.3 ms frame budget) before testing 60 FPS. No thermal-limit bypass or destructive game-file changes.

## Audit findings
PERFORMANCE_028_RESULT.md and PERFORMANCE_029_RESULT.md do not show sustained gains from compute waits/nested IB or SRT prefetch. Keep prior fixes. CPU_PHASES_030.md documents bounded CPU sampling. Prior GPU timestamps identify 22e6e19e and 61d67259 as costly shaders on another device; remeasure before changes. PERFORMANCE_031.md flags are experimental and default off. Validate true render targets rather than output size (PERFORMANCE_PATCHES.md).

## Build gates
Run preparation tests, runtime contracts, FPS tests, save tests and Gradle release unit tests/lint per android/README.md. Existing automatic workflow branch filter excludes turbo4pro-dev. Do not launch a native build for documentation-only changes. Audit payload reuse, signing and fork Actions access before first build. Device regression testing remains mandatory.
