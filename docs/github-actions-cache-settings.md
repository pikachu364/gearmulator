# GitHub Actions macOS build investigation

Date: 2026-12-05  
Repository: `pikachu364/gearmulator`  
Workflow run: [47482727946](https://github.com/pikachu364/gearmulator/actions/runs/47482727946)  
Branch inspected: `docs/github-actions-cache-settings`

## Summary

All 8 matrix jobs completed successfully. Both macOS 15 jobs (Apple Silicon) built successfully, but the run does **not** demonstrate that `sccache` is accelerating compilation: the final statistics in both macOS jobs report zero compile requests, zero cache hits, and zero cache misses.

## Confirmed facts

- The workflow uses `Release` builds and `cmake --build ... --parallel 3` on macOS.
- The workflow sets `SCCACHE_GHA_ENABLED: "true"` and runs `mozilla-actions/sccache-action@v0.0.11` on non-Windows runners.
- The macOS Ninja configuration passes `-DCMAKE_C_COMPILER_LAUNCHER=sccache` and `-DCMAKE_CXX_COMPILER_LAUNCHER=sccache`.
- The macOS default-generator configuration passes `CMAKE_XCODE_ATTRIBUTE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_XCODE_ATTRIBUTE_CXX_COMPILER_LAUNCHER=sccache`.
- In both macOS job logs, `sccache --show-stats` reports:
  - Compile requests: 0
  - Cache hits: 0
  - Cache misses: 0
- The macOS Ninja job ran from approximately 05:15 to 06:47 UTC (about 1 h 32 min).
- The macOS default/Xcode job ran from approximately 05:15 to 09:12 UTC (about 3 h 57 min).
- The workflow run page reports 8 successful jobs, 68 warnings, and 6 notices.

## Follow-up investigation: raw macOS job logs

The raw logs for both macOS jobs were inspected after the initial summary.

- The Ninja job installed and invoked `sccache` 0.21.0 from the hosted tool cache at `/Users/runner/hostedtoolcache/sccache/0.21.0/arm64/sccache`.
- The default/Xcode job invoked the same `sccache` 0.21.0 executable.
- Both jobs ran the human-readable and JSON statistics commands after the build.
- Both JSON reports independently confirm `compile_requests: 0`, `requests_executed: 0`, `compilations: 0`, and empty hit/miss counters.
- The configured cache backend is shown as `ghac` in both reports. This confirms that the client selected the GitHub Actions cache backend; it does **not** demonstrate that any compiler data was read or written.
- There are no cache errors in either report. The problem indicated by these statistics is absence of requests, not a reported cache read/write failure.

### Interpretation

The executable is installed and the statistics command works, but neither build sent a compile request through this `sccache` client. Therefore, enabling the cache backend alone has not established compiler-cache use.

The logs alone do not identify the exact reason. Possible areas to verify are whether the generated build rules actually invoke the launcher, whether Xcode applies the configured compiler-launcher attributes, and whether compilation is performed through another wrapper or build path. These remain hypotheses, not confirmed causes.

## Assessment

1. **Compiler-cache setup exists, but cache effectiveness is unproven.** Zero compile requests means these runs did not send compiler invocations through the `sccache` process. This is stronger evidence than simply observing a low cache-hit rate.
2. **The Xcode/default-generator path is the largest measured macOS build-time concern.** It took roughly 3 h 57 min in this run, versus roughly 1 h 32 min for Ninja. These are single-run observations, not a controlled benchmark; runner load, build differences, and other factors may affect the comparison.
3. **Do not increase parallelism blindly.** The current value is 3. Higher values may improve throughput, but can also increase memory pressure or cause instability. Benchmark before changing it.

## Recommended next investigation

1. Inspect the generated Ninja build commands and Xcode build settings to determine why compiler calls are not reaching `sccache`.
2. For Ninja, verify the generated `build.ninja` compile rules actually contain the `sccache` launcher and inspect the resolved executable path.
3. For Xcode, verify whether the generated project/build settings actually apply a compiler launcher; do not assume that setting a `CMAKE_XCODE_ATTRIBUTE_*` variable makes Xcode invoke `sccache`.
4. Run comparable builds with cache statistics and elapsed times recorded. Compare cold and warm runs before changing the workflow.
5. Only after cache invocation is confirmed, evaluate parallelism and other build-time changes independently.

## Scope and limitations

This investigation reviewed the workflow YAML on `docs/github-actions-cache-settings`, the run summary, both macOS job step summaries, and the complete macOS job logs. The follow-up confirmed the exact zero-request statistics and the installed `sccache` executable, but did not inspect generated build files or project settings inside the runner. It did not modify build settings or establish a controlled before/after performance result. No claim is made that a proposed change will reduce build time until measured.
