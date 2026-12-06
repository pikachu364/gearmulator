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
2. **The Xcode/default-generator job has the longest total duration, but that duration must not be attributed to compilation alone.** A later step-level investigation found that most of its extra time occurs in CPack's preinstall phase; see the fourth investigation below.
3. **Do not increase parallelism blindly.** The current value is 3. Higher values may improve throughput, but can also increase memory pressure or cause instability. Benchmark before changing it.

## Recommended next investigation

1. Inspect the generated Ninja build commands and Xcode build settings to determine why compiler calls are not reaching `sccache`.
2. For Ninja, verify the generated `build.ninja` compile rules actually contain the `sccache` launcher and inspect the resolved executable path.
3. For Xcode, verify whether the generated project/build settings actually apply a compiler launcher; do not assume that setting a `CMAKE_XCODE_ATTRIBUTE_*` variable makes Xcode invoke `sccache`.
4. Run comparable builds with cache statistics and elapsed times recorded. Compare cold and warm runs before changing the workflow.
5. Only after cache invocation is confirmed, evaluate parallelism and other build-time changes independently.

## Scope and limitations

This investigation reviewed the workflow YAML on `docs/github-actions-cache-settings`, the run summary, both macOS job step summaries, and the complete macOS job logs. The follow-up confirmed the exact zero-request statistics and the installed `sccache` executable, but did not inspect generated build files or project settings inside the runner. It did not modify build settings or establish a controlled before/after performance result. No claim is made that a proposed change will reduce build time until measured.


## Second investigation: CMake configuration and macOS build cost

The repository CMake files and the same two macOS job logs were inspected further.

### Confirmed configuration

- `CMakeLists.txt` sets `CMAKE_OSX_ARCHITECTURES` to `arm64;x86_64` for all Apple builds. The macOS runner is Apple Silicon, but the configured output is a universal binary containing both architectures.
- `source/cmake/base.cmake` adds `-funroll-loops -Ofast -flto -fno-stack-protector` to Apple Release C and C++ flags.
- For the Xcode generator, the same file additionally adds `-g` to Release C and C++ flags and configures `DEBUG_INFORMATION_FORMAT[variant=Release]` as `dwarf-with-dsym`.
- The source comment explains that the Xcode path intentionally produces dSYM files for symbolication. It also records that applying `-g` to Make/Ninja builds with LTO caused plugin-bundle links to grow to roughly 30 minutes in the project's previous experience. This is a project comment, not a measurement from the current run.
- The Ninja workflow configure command explicitly passes `CMAKE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_CXX_COMPILER_LAUNCHER=sccache`.
- The Xcode workflow configure command explicitly passes `CMAKE_XCODE_ATTRIBUTE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_XCODE_ATTRIBUTE_CXX_COMPILER_LAUNCHER=sccache`, and also sets `CLANG_ENABLE_MODULES=NO`, `COMPILER_INDEX_STORE_ENABLE=NO`, and `CLANG_USE_RESPONSE_FILE=NO`.
- Both builds use `cmake --build ... --config Release --parallel 3`.
- Despite these explicit settings, both logs still report zero sccache compile requests.

### What this establishes

The earlier hypothesis that the workflow simply forgot to pass a compiler launcher is not supported: the actual logged configure commands do pass launcher settings for both generators.

The Xcode generator has a documented limitation: CMake's normal `<LANG>_COMPILER_LAUNCHER` property is implemented for Makefile and Ninja generators, not Xcode. The Xcode-specific route relies on Xcode build settings. The sccache Xcode integration guidance documents a dedicated `C_COMPILER_LAUNCHER` setting and disables modules, index-store generation, and response files. The workflow already disables those three features, so the next question is whether the generated Xcode project actually contains and uses the launcher setting.

For Ninja, the configure command uses the documented supported launcher mechanism. Zero requests therefore requires inspecting the generated Ninja compile rules or verbose compiler commands; the log evidence alone does not show why the launcher was bypassed.

### macOS build-time factors

The universal-binary setting means both arm64 and x86_64 slices are built even though the hosted runner is Apple Silicon. That is an intentional product-compatibility choice unless the CI job only needs a native-architecture test build.

The Xcode Release path also includes LTO and dSYM generation. These can add significant link and symbol-processing work. The observed Xcode job duration (about 3 h 57 min) is consistent with investigating those stages, but this single run does not prove which stage consumed the time.

### Updated next steps

1. Inspect generated Ninja compile rules (for example, the generated `build.ninja` command lines) to confirm whether `sccache` prefixes each C/C++ compiler invocation.
2. Inspect the generated Xcode project build settings for `C_COMPILER_LAUNCHER` and `CXX_COMPILER_LAUNCHER`; confirm from verbose `xcodebuild` output whether the compiler invocation is actually wrapped.
3. Separate compile, link, and dSYM time from the job logs before changing build flags.
4. Determine whether the macOS CI job must validate a universal binary. If not, benchmark a native arm64-only CI configuration as a separate non-release test path; do not change the shipping universal-binary configuration without confirming compatibility requirements.
5. Keep LTO and dSYM settings unchanged until timing data shows which stage is the bottleneck.

No build configuration was changed and no workflow was run or rerun during this investigation.


## Third investigation: duplicated macOS architecture workload in the CI matrix

The workflow matrix and both macOS job logs were inspected to determine whether the two macOS generator jobs perform overlapping work.

### Confirmed facts

- The workflow matrix creates two macOS jobs from the same source revision: `macos-15 (Ninja)` and `macos-15 (default)`.
- Both jobs use the same Release configuration and `cmake --build ... --parallel 3`.
- The root `CMakeLists.txt` sets `CMAKE_OSX_ARCHITECTURES` to `arm64;x86_64` for Apple builds.
- Neither macOS configure command overrides that architecture list.
- Therefore, both CI jobs are configured to build both macOS architectures. The same source revision is compiled in both jobs using different generators.
- The Ninja build command began at approximately 05:15:19 UTC. The job reached post-job cleanup at approximately 06:47:14 UTC.
- The Xcode/default build command began at approximately 05:15:38 UTC. Its compiler-cache statistics were printed at approximately 09:12:32 UTC.
- Both jobs again reported zero sccache compile requests. Their logs do not provide a controlled per-architecture timing breakdown.

### Interpretation

The CI matrix intentionally checks two build generators, but it also repeats the universal arm64 + x86_64 build in each job. This is confirmed configuration overlap, not proof that the duplicated work is unnecessary: the two generators may be validating different build paths.

A possible CI-only optimization is to keep the Xcode job as the universal-binary validation and make the Ninja job arm64-only, provided the Ninja job is intended as a native macOS smoke test rather than a second universal-binary validation. This would reduce the Ninja job's architecture workload, but the expected time saving has not been measured.

Do not change the root universal-binary setting: it affects the shipped macOS build configuration. Any architecture reduction should be scoped explicitly to the CI Ninja configure command and only after confirming the intended test coverage.

### Recommended next investigation

1. Confirm whether both macOS CI jobs are required to validate both architectures, or whether only the Xcode job needs to validate the universal binary.
2. If Ninja is allowed to be a native-only smoke test, assess a CI-command-line override of `CMAKE_OSX_ARCHITECTURES=arm64`; do not alter the project-wide setting.
3. Before adopting the change, compare equivalent Ninja builds and verify that the produced CI artifact is not used as a shipping universal binary.

### Scope and limitations

This investigation read the workflow matrix, root CMake architecture setting, both macOS job summaries, and their logs. It did not change the workflow or CMake configuration, did not run or rerun Actions, and did not measure a native-only build. The recommendation is conditional on the required CI coverage.


## Fourth investigation: default-generator preinstall and packaging time

The workflow step timestamps and the complete macOS job logs were inspected to separate compilation from packaging. The relevant workflow step is `Pack`, which runs `cmake -P scripts/pack.cmake`.

### Confirmed step timings

All times below are from the same workflow run (2026-12-05 UTC).

| macOS job | Build step | Pack step | Total job |
|---|---:|---:|---:|
| Ninja | 1 h 30 min 21 sec | 1 min 33 sec | about 1 h 34 min |
| Xcode/default | 1 h 43 min 02 sec | 2 h 13 min 50 sec | about 3 h 59 min |

The Xcode build step itself was about 12 min 41 sec longer than the Ninja build step in this run. The much larger difference is in the Pack step.

### What the Xcode Pack log shows

- The workflow invokes `cmake -P scripts/pack.cmake`.
- `scripts/pack.cmake` removes old package files and invokes `cpack -G ZIP` on macOS.
- At approximately 06:58:41 UTC, CPack reports: `Run preinstall target for: gearmulator`.
- The next CPack progress message, `Install project: gearmulator`, does not appear until approximately 09:10:59 UTC. This is a gap of about 2 h 12 min.
- CPack then installs the listed product components and creates the ZIP packages. The package-creation phase begins at approximately 09:11:00 UTC and completes at approximately 09:12:31 UTC (about 1 min 31 sec).
- In the Ninja job, the CPack log proceeds to `Install project` without a comparable long preinstall-target interval; the complete Pack step takes about 1 min 33 sec.

### Interpretation

The main newly identified delay is **the Xcode CPack preinstall-target phase**, not ZIP compression itself. The Xcode job's total duration of roughly four hours therefore overstates the time spent in its explicit Build step.

The logs establish when the preinstall phase starts and how long it takes, but they do not show what work consumes the approximately 2 h 12 min inside that phase. It may involve generator-specific build work, but that is not confirmed by the available log output. Do not assume that removing ZIP compression or changing compiler-cache settings will address this delay.

This also changes the priority of the earlier performance investigation: understanding the Xcode preinstall target is now a higher-value next step than increasing compiler parallelism.

### Recommended next investigation

1. Inspect the generated Xcode project's `preinstall` target and its dependencies to determine exactly what it builds or invokes.
2. Compare the Xcode `preinstall` target's dependency graph with the already completed `Build` step; determine whether expensive work is being repeated.
3. Check whether the CI job genuinely needs to create all distributable ZIP packages. If the job is only intended as a compile/smoke test, evaluate separating package production from build validation, but first confirm which downstream jobs or users consume these packages.
4. Keep the shipping Xcode dSYM and universal-binary requirements unchanged until their purpose and consumers are confirmed.

### Scope and limitations

This investigation inspected the workflow YAML, job-step timestamps, the full Xcode and Ninja job logs, and `scripts/pack.cmake`. It identified the long Xcode preinstall interval but did not inspect the generated Xcode project inside the hosted runner, identify the internal operation responsible for the delay, or measure a proposed fix. No build settings were changed, and no GitHub Actions workflow was run or rerun.



## Fifth investigation: visibility into the preinstall phase

The full Xcode job log was checked around the long CPack interval, including a scan for build, generation, install, dSYM, and helper-tool messages.

### Confirmed observations

- The Xcode build log reaches its final 100% build progress at approximately 06:51:58 UTC.
- CPack starts its preinstall phase at approximately 06:58:41 UTC.
- The full job log contains no intermediate progress output from CPack between that preinstall-start message and the next message, `Install project: gearmulator`, at approximately 09:10:59 UTC.
- The same log therefore provides no evidence of which individual targets, commands, or processes account for the approximately 2 h 12 min interval.
- The repository's `scripts/pack.cmake` invokes CPack directly with `cpack -G ZIP`; it does not explicitly invoke a second build command itself.

### Interpretation

The previous finding is now more precisely bounded: the delay is inside the CPack-triggered preinstall operation, but the available hosted-runner log is silent while that operation runs. The fact that the normal Build step had already reached 100% does not, by itself, prove that preinstall repeats the same work; CPack may invoke additional generator-specific work needed before installation.

There is not enough evidence to attribute the delay to a particular target, dSYM generation, VST3 helper, or duplicate compilation. Those remain unverified possibilities. Changing build flags or skipping preinstall based on the current log would be premature.

### Next diagnostic needed

A future diagnostic run would need to preserve and inspect the generated Xcode build directory and capture the actual commands/process activity invoked for the `preinstall` target (for example, the generated target dependency information and verbose Xcode build output). This investigation did not run Actions, so those generated runner-side files are not available through the repository source.

The next practical decision is whether a diagnostic workflow change is acceptable under the no-run constraint. Until then, keep the build and packaging configuration unchanged.

### Scope and limitations

This was a read-only reinspection of the existing Xcode job log and repository `scripts/pack.cmake`. It confirms the lack of intermediate log output, but cannot identify the underlying process or quantify repeated work. No source/build configuration was changed and no GitHub Actions workflow was run or rerun.



## Sixth investigation: identify the actual macOS default generator

The previous investigations referred to the `macos-15 (default)` job as an Xcode build. Rechecking the configure output shows that this was incorrect. The actual generator is **Unix Makefiles**, not Xcode. This correction supersedes the Xcode-specific interpretation in the second, fourth, and fifth investigations below.

### Confirmed facts from the existing run

- The workflow job is named `macos-15 (default)`, and its configure command does not specify `-G`.
- The configure log explicitly prints `CMAKE_GENERATOR: Unix Makefiles`.
- The log also prints `Identified Xcode Version: 16.4`. This only identifies the installed Xcode toolchain; it does not mean CMake selected the Xcode generator.
- The configure command passes several `CMAKE_XCODE_ATTRIBUTE_*` variables, but CMake lists those variables as unused in its configure output. They therefore did not configure Xcode build settings for this job.
- In `source/cmake/base.cmake`, the extra Release `-g` flags are explicitly conditional on `CMAKE_GENERATOR STREQUAL "Xcode"`. That condition is false for this job. The Xcode-specific dSYM path described in the source comment was therefore not enabled by this job.
- The other macOS job explicitly uses the Ninja generator. Its log goes directly to `CPack: - Install project` and has no `Run preinstall target` message.
- The default/Unix Makefiles job logs `Run preinstall target for: gearmulator`, then has the approximately 2 h 12 min silent interval before `Install project`.

### Meaning for the long delay

This changes the diagnosis substantially. The long interval is not an Xcode-specific preinstall problem. It is associated with CPack invoking the `preinstall` target in the Unix Makefiles build.

Kitware's CMake maintainer explains that CPack invokes `preinstall` when the selected generator provides that target, and that the Makefile generators provide it; the target is intended for installation-related preparation such as relinking binaries for install-tree runtime paths. See the [CMake maintainer discussion](https://discourse.cmake.org/t/cpack-run-preinstall-target/10187).

The Ninja job's lack of a preinstall phase, combined with the default job's long preinstall interval, is strong evidence that the generator-specific preinstall step is the relevant difference. It does not yet identify which target or dependency is being rebuilt, nor prove that the entire project is rebuilt.

### Corrected interpretation of the earlier investigations

- The job previously called the Xcode/default job should be called the **default/Unix Makefiles job**.
- The Xcode-specific compiler-launcher attributes passed by the workflow are unused in that job. Therefore, the earlier statement that this job was testing the Xcode sccache integration was incorrect.
- The Xcode-only `-g` and dSYM configuration in `source/cmake/base.cmake` does not apply to this job. Do not attribute its duration to Xcode dSYM generation.
- The universal `arm64;x86_64` architecture setting still applies to both macOS jobs; that finding is unchanged.
- The confirmed long interval remains in CPack's preinstall phase, but its likely area of investigation is now the Makefiles preinstall dependency graph, not an Xcode project target.

### Recommended next investigation

1. Inspect the generated Makefiles' `preinstall` target and its dependencies in the existing run's build directory, if those files can be retrieved without starting a new workflow.
2. Determine whether the `preinstall` target rebuilds targets already built by the preceding `cmake --build ... --parallel 3` step, and identify the first out-of-date dependency.
3. Compare the generated `preinstall` rules and install-related dependencies with the Ninja job's generated build graph.
4. Do not change the generator, skip preinstall, or set a different `CPACK_CMAKE_GENERATOR` as a workaround until install-tree runtime-path correctness and package contents are verified.

### Scope and limitations

This correction was based on the existing default and Ninja job logs, `source/cmake/base.cmake`, the workflow YAML, and the CMake maintainer discussion linked above. It corrects the generator identification but does not expose the runner's generated Makefiles or identify the exact dependency responsible for the delay. No build settings were changed, and no GitHub Actions workflow was run or rerun.


## Seventh investigation: CPack preinstall dependencies in the repository's CMake configuration

The existing macOS job logs, the root and source CMake files, the JUCE packaging helper, and `scripts/pack.cmake` were inspected. No workflow was started.

### Confirmed facts

- The macOS default-generator job uses **Unix Makefiles**, as confirmed by its configure log.
- Its `Pack` step runs `cmake -P scripts/pack.cmake`. The script invokes `cpack -G ZIP`; it does not explicitly run a second `cmake --build` command.
- The root `CMakeLists.txt` enables the product subdirectories and includes CPack after collecting the package components.
- The source configuration enables JUCE plugin building by default. On macOS, `source/cmake/juce.cmake` selects AU and VST3 formats, and CLAP is also enabled by the root option by default.
- The JUCE helper contains many `install(TARGETS ...)` rules for plugin formats and product components. These include VST3, AU, and CLAP targets; VST2 is conditional on the SDK, and LV2 is disabled by default.
- The CPack preinstall message appears only in the Unix Makefiles job in this run. That job spends about 2 h 12 min between the preinstall-start and install-project messages. The Ninja job has no corresponding preinstall interval.

### Interpretation

The repository's packaging configuration describes a substantial set of per-product plugin install components. This gives a concrete area to inspect in the generated Makefiles: the dependencies of `preinstall` and the generated install scripts for those components.

However, the source-level `install(TARGETS ...)` declarations do **not** establish which targets are rebuilt by the generated `preinstall` target, nor do they explain the observed duration. It would be premature to conclude that CPack rebuilds every plugin or that a particular plugin target is responsible.

The `pack.cmake` script itself does not contain an explicit duplicate build command. The delay is triggered by CPack's generator-specific preinstall operation, whose generated rules are not present in the repository source.

### Recommended next investigation

1. Obtain the generated Unix Makefiles build directory from the existing run, if it was preserved as an artifact; inspect `Makefile`, `CMakeFiles/Makefile2`, `CMakeFiles/Makefile.cmake`, and the generated `cmake_install.cmake` files.
2. Trace the `preinstall` target dependencies to identify the exact target or command consuming the time.
3. Compare the generated Unix Makefiles rules with the Ninja build graph for the same source revision.
4. Do not skip `preinstall` or alter packaging targets until package completeness and install-tree runtime paths are verified.

### Scope and limitations

This investigation was read-only. It inspected repository CMake source and the existing workflow logs, but the generated runner-side Makefiles were not available in the checked-in source. It therefore narrows the next diagnostic target without identifying the specific slow dependency. No build configuration was changed, and no GitHub Actions workflow was run or rerun.



## Eighth investigation: availability of the generated preinstall dependency graph

The artifact list for the exact workflow run and the workflow definition at the run's source commit were checked to determine whether the runner-generated Makefiles could be recovered without starting another workflow.

### Confirmed facts

- The run-specific GitHub Actions artifacts endpoint for run `47482727946` returns `total_count: 0` and an empty artifact list.
- The repository-wide artifact list contains three artifacts, but all three belong to a different run (`43197272221`). None belongs to run `47482727946`.
- The workflow file `.github/workflows/cmake.yml` at source commit `9f9a0dd700411f74b828a7654b7c0c12af9faff4` contains no `actions/upload-artifact` step. Its only cache actions are Windows build-directory caches; the macOS build directory is not preserved by an artifact-upload step.
- The workflow's `Pack` step invokes `cmake -P scripts/pack.cmake` after the normal build. The generated Makefiles and generated `cmake_install.cmake` files are runner-side build outputs, not repository source files.

### Result

The generated Unix Makefiles dependency graph from the target run cannot be retrieved from GitHub Actions artifacts. Consequently, this investigation cannot trace the `preinstall` target to its concrete dependencies or identify the operation responsible for the approximately 2 h 12 min delay.

This is an evidence limitation, not evidence that the preinstall target has no dependencies or that the build directory was never generated. The existing logs and source-level `install(TARGETS ...)` declarations remain insufficient to identify which targets were rebuilt.

### Next diagnostic needed

To identify the dependency chain, a future workflow revision would need to preserve diagnostic outputs from the macOS default-generator job, at minimum the generated top-level `Makefile`, `CMakeFiles/Makefile2`, relevant `CMakeFiles/*/build.make` files, and generated `cmake_install.cmake` files. A focused diagnostic log of the `preinstall` target would also help. Such a workflow change has **not** been made in this investigation and would require explicit approval. Under the current no-run constraint, there is no way to generate those runner-side files retroactively for run 85.

Do not skip `preinstall`, change the packaging generator, or alter install rules based on the currently available evidence. First obtain the generated dependency graph and verify package contents and install-tree runtime paths.

### Scope and limitations

This was a read-only check of the run-specific artifact endpoint, repository artifact metadata, and the workflow YAML at the exact source commit. No artifact was downloaded because none belongs to the target run. No workflow or build configuration was changed, and no GitHub Actions workflow was started or rerun.



## Ninth investigation: project-defined dependencies reachable from preinstall

The CMake source was inspected for a project-defined `preinstall` target, install rules, runtime-path overrides, and custom targets that are dependencies of installed plugin targets. The existing Unix Makefiles job log was also checked for the timing of the changelog-generation command.

### Confirmed facts

- No project-defined `add_custom_target(preinstall ...)` or equivalent `preinstall` rule appears in the inspected project CMake files. The `preinstall` message is emitted by CPack for the Unix Makefiles generator.
- On Apple platforms, `source/cmake/juce.cmake` contains install rules for per-product VST3, AU, and CLAP plugin targets. VST2 is conditional on the SDK; LV2 is disabled by default in the inspected configuration. These rules make the plugin targets relevant to the generated install/preinstall machinery, but do not reveal the generated dependency graph.
- `source/cmake/macsetup.cmake` installs generated setup scripts as files; it does not define a build target named `preinstall`.
- `source/cmake/changelog.cmake` defines a custom command that runs `changelogGenerator` to create `doc/changelog_split/changelog_Osirus.txt`, and a `tus_genChangelogs` target depending on that output. `tus_registerChangelog()` attaches that target as a dependency of registered product targets.
- The existing default/Unix Makefiles log shows `changelogGenerator` built at approximately 05:22:34 UTC and `Generating per-product changelogs` at approximately 05:23:36 UTC. CPack does not begin its preinstall phase until approximately 06:58:41 UTC.
- The inspected root CMake file and helper files do not set an explicit `CMAKE_INSTALL_RPATH`, `CMAKE_BUILD_WITH_INSTALL_RPATH`, or `CMAKE_SKIP_RPATH` override. This statement is limited to the files inspected; it is not a repository-wide proof that no dependency sets such properties.
- Kitware's CMake maintainer explains that CPack invokes `preinstall` when the selected generator provides it; for Makefile generators it is intended for installation-related relinking to install-tree runtime paths. The maintainer also notes that an up-to-date build should not trigger a full rebuild through this target. See [the CMake maintainer explanation](https://discourse.cmake.org/t/cpack-run-preinstall-target/10187). The [CMake CPack documentation](https://cmake.org/cmake/help/latest/module/CPack.html) describes packaging from files installed through `install()`.

### Interpretation

The source confirms that the generated preinstall machinery can be associated with numerous plugin install targets. It also exposes one shared custom dependency, `tus_genChangelogs`, reachable from registered product targets.

However, the changelog-generation step already appears in the normal Build log roughly 95 minutes before CPack starts preinstall. That makes it an unlikely explanation for the full 2 h 12 min interval, although the available log does not prove whether it was revisited or skipped during preinstall.

The reviewed source does not identify a custom command that would explain a two-hour operation, and it does not show that every installed plugin is rebuilt. The Kitware explanation describes the purpose of the generator-provided target, not proof of which commands ran in this particular job. The generated Makefiles remain necessary to resolve the actual dependency chain.

### Next diagnostic needed

The next useful evidence is still the runner-generated Unix Makefiles dependency graph and command output for `preinstall`. In particular, it must show which targets are prerequisites, whether any target is considered out of date, and whether any link or custom command is executed again. If a future diagnostic build is approved, preserve the generated Makefiles and relevant `CMakeFiles/*/build.make` files and capture a verbose `preinstall` invocation. No such workflow change is made here.

Do not skip `preinstall` or alter plugin install rules based on the source-level findings alone. Verify package contents and install-tree runtime paths before considering a packaging change.

### Scope and limitations

This investigation read the root CMake configuration, source CMake configuration, JUCE install helper, export helper, base settings, macOS setup helper, changelog helper, packaging script, and the existing default-generator job log. It found source-level install relationships but did not have access to the generated Makefiles or execute the `preinstall` target. No build configuration was changed, and no GitHub Actions workflow was started or rerun.



## Tenth investigation: isolate the macOS packaging delay by comparing generators in the same run

The two macOS jobs from run `47482727946` were compared directly: the default-generator job (job `145557205064`) and the Ninja job (job `145557204976`). Their logs expose the timing around CPack's preinstall, install, and ZIP creation phases.

### Confirmed facts

- The default-generator job reports `CMAKE_GENERATOR: Unix Makefiles` in its configure output. The workflow step label says "macOS Xcode", but that label is stale/misleading; the actual configured generator is Unix Makefiles.
- In the default-generator job, CPack starts ZIP packaging at `06:58:41.138 UTC`, logs `Run preinstall target` at `06:58:41.259 UTC`, and does not log `Install project` until `09:10:59.330 UTC`. The silent preinstall interval is therefore approximately **2 h 12 min 18 s**.
- In the macOS Ninja job, CPack starts ZIP packaging at `06:45:41.273 UTC` and logs `Install project` at `06:45:41.498 UTC`, about **0.2 s** later. There is no preinstall phase in that log.
- Both jobs then install the listed components and create the ZIP packages. In both logs, the package-generation phase takes approximately **1 min 30 s**.
- The project packaging script invokes `cpack -G ZIP`; it does not explicitly invoke a second `cmake --build`.
- The CPack component-install log is short and begins immediately after the preinstall interval. This rules out the visible component-install and ZIP-creation phases as explanations for the 2 h 12 min gap.

### Interpretation

The same-run generator comparison isolates the major delay to the generator-specific CPack `preinstall` invocation used by Unix Makefiles. It is not a general ZIP compression or component-install bottleneck: the Ninja job packages the same macOS product set without that interval.

This is strong evidence about **where** the time is spent, but it does not identify **what** the preinstall process is doing during the silent interval. The log contains no intermediate output between the preinstall and install messages. It remains possible that Make is evaluating or rebuilding generated prerequisites, waiting on a command, or performing another generator-specific operation. The actual command/dependency trace is still unavailable.

The workflow step's "Xcode" name is not reliable evidence of the generator. The configure log's explicit `CMAKE_GENERATOR: Unix Makefiles` value is authoritative for this job.

CMake's maintainer describes `preinstall` as a Makefile-generator step that can be used for installation-related relinking, and says an up-to-date build should not trigger a full rebuild through it. This supports investigating the generated Make dependency graph, but does not establish that relinking is what happened in this run. See [CMake maintainer discussion](https://discourse.cmake.org/t/cpack-run-preinstall-target/10187) and [CMake INSTALL_RPATH documentation](https://cmake.org/cmake/help/latest/prop_tgt/INSTALL_RPATH.html).

### Next diagnostic needed

The next diagnostic must capture the exact `preinstall` command execution and its dependency traversal on a future approved Unix Makefiles build. Useful evidence includes verbose Make output, timestamps for each invoked command, and the generated `Makefile` / `CMakeFiles/Makefile2` / relevant `build.make` files. Compare this with the Ninja job from the same source revision.

Do not disable or bypass `preinstall` based only on this timing comparison. First establish what the target does and verify package contents and install-tree runtime paths.

### Scope and limitations

This was a read-only comparison of the two existing macOS job logs from the same run, plus the workflow YAML and project packaging script at the run's source commit. No workflow or build configuration was changed, and no GitHub Actions workflow was started or rerun.


## Eleventh investigation: source-level review of install rules and runtime-path settings

The CMake source files at the workflow run's source commit `9f9a0dd700411f74b828a7654b7c0c12af9faff4` were reviewed for explicit install-runtime-path configuration and macOS plugin install rules. The workflow file was also rechecked.

### Confirmed facts

- The inspected files were the root `CMakeLists.txt`, `source/cmake/base.cmake`, `source/cmake/juce.cmake`, `source/cmake/macsetup.cmake`, and `scripts/pack.cmake`.
- No explicit `CMAKE_INSTALL_RPATH`, `CMAKE_BUILD_WITH_INSTALL_RPATH`, `CMAKE_SKIP_RPATH`, or target-level `INSTALL_RPATH` assignment appears in those inspected files.
- The Apple plugin configuration adds install rules for VST3 and AU targets, and for CLAP when enabled. The project defaults CLAP and AU on; LV2 defaults off. These install rules make plugin targets part of the install/package operation.
- The root project sets `CMAKE_OSX_ARCHITECTURES` to `arm64;x86_64`, so each macOS job builds universal binaries unless overridden.
- The workflow step is named `Configure CMake with default generator (macOS Xcode)`, but it does not pass `-G Xcode`. The actual generator in run 85 is `Unix Makefiles`, as already confirmed by the configure log. The step name is misleading, not evidence of Xcode generator use.
- `scripts/pack.cmake` runs `cpack -G ZIP`; it does not explicitly invoke another CMake build command.

### Interpretation

The inspected project files do not reveal a project-authored install-RPATH override that directly explains the long preinstall interval. The install rules do show that CPack's install operation covers many plugin targets, but they do not reveal which targets or commands the generated Makefiles execute during `preinstall`.

This does not rule out RPATH-related behavior supplied by CMake, JUCE, or other included dependency code, nor does it establish that the plugin targets are rebuilt. GitHub code-search queries for the RPATH identifiers returned no matches, but search-index coverage is not sufficient to treat that as proof that the entire repository or all dependencies contain no such settings.

### Next diagnostic needed

The decisive evidence remains the generated Unix Makefiles and verbose `preinstall` execution from the runner. Capture the exact target prerequisites and commands, then identify whether plugin targets are relinked or another operation is consuming the time. Do not disable `preinstall`, alter install rules, or change RPATH settings until that trace and the resulting package contents are verified.

### Scope and limitations

This was a read-only inspection of the listed source files and the workflow definition at the run's source commit. It did not inspect dependency source exhaustively, access the runner's generated Makefiles, execute a build, change build configuration, or start/rerun GitHub Actions. No performance improvement is claimed.


## Twelfth investigation: macOS build-cache coverage in the workflow

The macOS job steps from workflow run `47482727946` were reviewed to determine which cache mechanisms are actually available to the macOS builds.

### Confirmed facts

- Both macOS jobs run on fresh GitHub-hosted `macos-15-arm64` runners and check out the repository into a newly prepared workspace.
- Both macOS jobs execute `Set up compiler cache` successfully through `mozilla-actions/sccache-action@v0.0.11`.
- The macOS jobs do not execute either of the workflow's named build-directory cache steps: `Cache Visual Studio build directory` and `Cache Windows Ninja build directory`. Those steps are skipped on macOS.
- The macOS jobs have no separate build-directory cache restore/save step in the recorded job-step list. Their configured cache mechanism is the sccache GitHub Actions cache backend.
- The existing logs report zero sccache compile requests, zero executed requests, zero cache hits, and zero cache misses for both macOS jobs. The backend is identified as `ghac`, but no compiler data was requested or stored through sccache in these jobs.
- The Windows build-directory cache steps are used by the relevant Windows jobs; this does not mean that the same build-directory cache is available to macOS.

### Interpretation

The current macOS workflow has no demonstrated effective build cache. The sccache backend is configured, but the compiler launcher path is not sending compilation requests to it. In addition, the macOS jobs do not restore a previously generated CMake build directory through the workflow's Windows-specific build-directory cache steps.

Therefore, repeated macOS runs should not be assumed to benefit from either compiler-object reuse or a restored CMake build tree. This is consistent with the zero-request sccache statistics, but the logs do not quantify how much time a correctly functioning cache would save.

Adding a broad build-directory cache immediately is not yet justified. CMake build trees can contain absolute paths, generator-specific state, and toolchain-dependent outputs; restoring them across incompatible runner or configuration changes can produce incorrect or fragile builds. Compiler caching should be made operational and measured first.

### Recommended next steps

1. Continue investigating why the generated macOS compile commands do not invoke sccache. This remains the first cache-related priority.
2. Once nonzero compile requests are confirmed, compare cold and warm builds and record cache hits, misses, and elapsed build time.
3. Only then evaluate a macOS-specific build-directory cache as a separate experiment, with cache keys scoped to the runner image, generator, architecture, compiler/toolchain, and relevant CMake configuration.
4. Keep the Windows cache configuration separate; do not reuse Windows build-directory cache keys or contents for macOS.

### Scope and limitations

This was a read-only review of the recorded job-step summaries and complete logs for the two macOS jobs in run `47482727946`. It did not modify the workflow, change cache settings, run a build, or start/rerun GitHub Actions. No performance improvement is claimed.


## Thirteenth investigation: why macOS sccache records zero compiler requests

The two macOS job logs and the CMake configuration at the run's source commit were compared. This investigation separates a confirmed generator-specific configuration error from the still-unexplained zero-request result in the Ninja job.

### Confirmed facts

- The Unix Makefiles configure command passes `CMAKE_XCODE_ATTRIBUTE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_XCODE_ATTRIBUTE_CXX_COMPILER_LAUNCHER=sccache`. These are Xcode generator attributes, while the configure log confirms that the actual generator is `Unix Makefiles`. They do not configure the Makefiles generator's compiler launcher.
- The Ninja configure command passes the generator-independent variables `CMAKE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_CXX_COMPILER_LAUNCHER=sccache`. This is the appropriate CMake configuration form for Ninja.
- Despite those Ninja launcher arguments, the Ninja job reports zero sccache compile requests, zero executed requests, zero cache hits, and zero cache misses.
- The Ninja build log shows a large build with 2,916 steps. The tail of the log includes many expensive plugin-bundle and executable link steps. sccache is a compiler cache; it does not cache the linker or make link-time optimization itself disappear.
- The inspected Apple Release configuration appends `-Ofast -flto -fno-stack-protector` to both C and C++ Release flags. The source comments specifically warn that Makefile/Ninja Release builds with inline DWARF and LTO can make plugin-bundle linking very expensive. The `-g` addition is gated to the Xcode generator.
- The build log's zero-request statistics alone do not prove that no compilation occurred: the Ninja output contains build steps, but the available log does not expose the generated compile command lines or the final target-level launcher properties.

### Interpretation

There are two separate findings:

1. **Unix Makefiles:** the workflow supplies Xcode-only launcher attributes to a non-Xcode generator. This is a confirmed configuration mismatch and explains why that job cannot rely on those arguments to activate sccache.
2. **Ninja:** the workflow supplies the correct CMake launcher variables, but sccache still sees no compile requests. The available evidence does not yet identify why. Possibilities include a target-level override, a compile rule that does not inherit the launcher property, or the logged build steps being dominated by link actions after compilation. These remain hypotheses until the generated Ninja rules or actual compiler command lines are inspected.

Separately, the Ninja log demonstrates that link steps are a substantial part of the workload. Even a functioning sccache would only accelerate cacheable compilation; it would not directly cache the many plugin links or eliminate the cost of `-flto`. Therefore, sccache alone should not be presented as a solution to the overall macOS build duration.

### Next diagnostic needed

Before changing the workflow, inspect the generated `build.ninja` compile rules and CMake target properties for representative C and C++ targets. Verify whether the actual compile command begins with the sccache executable. If the launcher is present, capture a verbose compile invocation and the corresponding sccache statistics; if it is absent, trace where the launcher property is lost or overridden. In parallel, measure compile time and link time separately to quantify the benefit ceiling of compiler caching.

Do not change the workflow, remove `-flto`, or bypass packaging based on this investigation alone. No configuration change is proposed as part of this read-only step.

### Scope and limitations

This investigation used the complete logs for the two macOS jobs in run `47482727946` and inspected `CMakeLists.txt` and `source/cmake/base.cmake` at source commit `9f9a0dd700411f74b828a7654b7c0c12af9faff4`. The runner's generated `build.ninja`, compile commands, and live target properties are not available from the logs. No workflow or source configuration was changed, and no GitHub Actions workflow was started or rerun.


## Fourteenth investigation: trace the Ninja sccache zero-request result from repository configuration

The Ninja macOS job log, the workflow configuration, and the project's CMake source at run commit `9f9a0dd700411f74b828a7654b7c0c12af9faff4` were reviewed. The purpose was to determine whether the zero-request result can already be explained by a repository-level launcher override.

### Confirmed facts

- The macOS Ninja configure command passes both `-DCMAKE_C_COMPILER_LAUNCHER=sccache` and `-DCMAKE_CXX_COMPILER_LAUNCHER=sccache`.
- The job log confirms that the `sccache` executable is installed and that the build runs with `SCCACHE_GHA_ENABLED=true`.
- The Ninja build reports 2,916 build steps, including many C and C++ compilation steps. The normal Ninja progress output names source files and object targets, but does not print the complete compiler command lines.
- The final sccache statistics for this job report zero compile requests, zero executed requests, zero cache hits, and zero cache misses.
- The top-level `CMakeLists.txt`, `source/CMakeLists.txt`, and the inspected project CMake helper files do not contain an explicit assignment that clears or replaces `CMAKE_C_COMPILER_LAUNCHER` or `CMAKE_CXX_COMPILER_LAUNCHER`.
- GitHub code search returned no matches for the launcher variable names in the indexed repository content. This is supporting evidence only; code-search indexing does not prove that every submodule or generated configuration was searched.
- The Ninja build log does not contain enough detail to establish whether the actual generated compile rules prefix compiler invocations with sccache.

### Interpretation

The workflow passes the documented CMake launcher variables to the Ninja configure step, and the inspected first-party CMake files do not reveal an obvious later reset. However, the zero-request statistics remain unexplained.

The available log output cannot distinguish among a launcher missing from generated rules, a launcher property being changed in a subdirectory or dependency not covered by the source inspection, or another build/configuration detail. The build-step count proves that compilation work occurred, but it does not prove that those compiler processes were launched through sccache.

The current evidence is therefore insufficient to recommend changing the Ninja launcher arguments. In particular, changing cache backend settings or adding a build-directory cache would not address the unverified question of whether compiler invocations reach sccache.

### Next diagnostic needed

The decisive read-only evidence is the generated Ninja command data from the runner: inspect representative C and C++ compile rules in `build.ninja` (or the output of `ninja -t commands`) and verify whether the command begins with the sccache executable. Also inspect the resolved CMake target property for a representative target if the generated rule does not contain the launcher.

This requires access to the generated build directory from a future run or a separately approved diagnostic environment. No new workflow run is authorized under the current instruction, so do not add a diagnostic step or start/rerun Actions now.

### Scope and limitations

This investigation reviewed the existing Ninja job log, the workflow YAML, and the listed first-party CMake files at the run's source commit. It did not inspect the runner's generated `build.ninja`, exhaustively inspect all vendored/submodule CMake files, modify build settings, or run/rerun GitHub Actions. No performance improvement is claimed.


## Fifteenth investigation: compare macOS and Linux sccache behavior in the same workflow run

The complete logs and job-step summaries for all four Linux/macOS jobs in workflow run `47482727946` were compared. This checks whether the zero-request result is specific to Ninja or instead follows the macOS runner/configuration.

### Confirmed facts

- Both macOS jobs report zero sccache compile requests:
  - `macos-15 (Ninja)`: zero requests, zero executions, zero hits, and zero misses.
  - `macos-15 (default/Xcode)`: zero requests, zero executions, zero hits, and zero misses.
- The Linux Ninja job successfully sent 2,351 compile requests to sccache. It recorded 1,013 cache hits (43.09%), 1,338 misses, zero compilation failures, and zero cache timeouts. It also recorded 92 cache write errors; these should be investigated separately before assuming every miss was reusable.
- The Linux default-generator job successfully sent 2,354 compile requests. It recorded 1,050 hits (44.60%) and 1,304 misses, with zero compilation failures.
- Both Linux jobs and both macOS jobs use the same workflow-level `SCCACHE_GHA_ENABLED=true` setting and the same `mozilla-actions/sccache-action@v0.0.11` action.
- The Linux Ninja and Linux default-generator jobs pass the generator-independent CMake launcher variables. The macOS Ninja job passes those same variables. The macOS default/Xcode job instead passes `CMAKE_XCODE_ATTRIBUTE_C_COMPILER_LAUNCHER` and `CMAKE_XCODE_ATTRIBUTE_CXX_COMPILER_LAUNCHER`.
- The job logs contain an initial sccache statistics report after the build and later zeroed statistics during/after cache-action cleanup. For this comparison, the initial post-build report is the meaningful one. In the macOS jobs, that initial report is already zero; this is not merely the later cleanup report.
- The workflow job-step list shows that both macOS build steps completed successfully. The absence of sccache requests is therefore not explained by a skipped macOS build.

### Interpretation

The evidence changes the scope of the investigation:

1. **It is not a Ninja-only failure.** Both macOS generators show zero requests.
2. **sccache and the workflow cache backend can work in this repository.** Both Linux generators produce real compiler requests and cache hits in the same workflow run.
3. **The failure is correlated with the macOS runner/configuration.** The common macOS factor is now more significant than the Ninja generator itself.

This does not yet identify the precise macOS cause. Candidate areas include the actual compiler selected by CMake, how the CMake-generated build rules invoke that compiler on macOS, and runner environment differences. These are hypotheses, not confirmed causes.

The Linux cache write errors (92 on Linux Ninja) are a separate finding. They did not prevent sccache from receiving requests or recording hits, but their cause and effect on cache population remain unverified.

### Next diagnostic needed

The next read-only comparison should establish the actual compiler identity and generated launcher commands for macOS versus Linux. The existing logs do not expose the generated `build.ninja` or Xcode project build rules, and the workflow run has no uploaded artifacts containing those files.

A future diagnostic would need to preserve the generated build metadata (or print representative compile commands and resolved compiler paths) before the build directory is discarded. This must not be added or run without explicit authorization because it changes the workflow and would execute Actions.

Until that evidence exists, do not change the macOS compiler, replace AppleClang, alter the cache backend, or modify optimization flags based only on the zero-request statistics.

### Scope and limitations

This was a read-only comparison of the four Linux/macOS job logs and their step summaries in run `47482727946`. It did not inspect runner-local generated build files, modify the workflow, run a build, or start/rerun GitHub Actions. The Linux and macOS elapsed times are not treated as a controlled performance benchmark because the runner environments differ.


## Sixteenth investigation: identify the actual C/C++ compiler on macOS and Linux

The configure sections and build output of the macOS Ninja job and Linux Ninja job in run `47482727946` were compared. The aim was to narrow the macOS-only zero-request result to a compiler/toolchain difference.

### Confirmed facts

- macOS Ninja identifies both compilers as **AppleClang 17.0.0.17000013**.
- Linux Ninja identifies both compilers as **GNU 15.2.0**.
- CMake's compiler checks report `/usr/bin/cc` and `/usr/bin/c++` on both operating systems. These are the compiler driver paths CMake selected; the logs do not resolve their symlink targets.
- The macOS Ninja configure command passes `CMAKE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_CXX_COMPILER_LAUNCHER=sccache`. The job log also shows `SCCACHE_GHA_ENABLED=true` and the installed sccache 0.21.0 path.
- The macOS Ninja build output contains AppleClang diagnostic messages (for example, warnings emitted by `clang++`) while the post-build sccache report still shows zero compile requests.
- In contrast, the Linux Ninja job using GNU 15.2.0 records 2,351 sccache compile requests and a 43.09% cache-hit rate.
- The project sets `CMAKE_OSX_ARCHITECTURES` to `arm64;x86_64` on Apple platforms, so its macOS build is configured as a universal/fat build. The macOS Release C and C++ flags also include `-flto`. These are confirmed build characteristics, not proven causes of the zero-request result.
- The existing logs do not print the generated Ninja compile commands, resolve `/usr/bin/cc` and `/usr/bin/c++` to their underlying binaries, or show the value of the launcher target property after all CMake subdirectories have been processed.

### Interpretation

The confirmed difference is now more specific: the affected jobs use AppleClang 17, while the working Linux jobs use GNU 15.2. This makes the compiler/toolchain path a reasonable next area to investigate.

However, the evidence does **not** establish that sccache 0.21.0 is incompatible with AppleClang 17, universal builds, or `-flto`. If sccache were invoked but rejected a compiler argument, its request/error statistics or diagnostic output would need to show that. The current zero-request statistics instead leave open the possibility that the generated compile rules never invoke the launcher at all.

The Xcode job is also not decisive evidence about AppleClang support: it uses a different generator and passes Xcode build attributes rather than the generator-independent CMake launcher variables. The macOS Ninja job is the cleaner comparison, but its generated compile commands are unavailable.

### Next diagnostic needed

A decisive read-only check requires the generated Ninja command for one C++ target and one C target, plus the resolved launcher property and compiler path. Specifically, verify whether the generated command begins with sccache, and whether the compiler path resolves to Apple's Clang driver. If it does invoke sccache, capture the first request's diagnostic/error details; if it does not, trace the CMake target property and rule generation.

The existing workflow run did not retain these generated files as artifacts. Do not add a diagnostic step or run/rerun Actions without explicit authorization.

### Scope and limitations

This investigation compared existing configure/build logs for macOS Ninja job `145557204976` and Linux Ninja job `145557205095`, and inspected the repository's top-level CMake configuration. It did not access runner-local generated build files, run compiler probes, change compiler selection, alter optimization/LTO settings, or execute GitHub Actions. No cause or performance improvement is claimed.

## Seventeenth investigation: verify whether AppleClang itself is unsupported by sccache

The upstream sccache documentation and CMake compiler-launcher documentation were compared with the existing macOS/Linux workflow logs. The purpose was to determine whether AppleClang 17 is an unsupported compiler, or whether the current evidence points more strongly to the launcher not being invoked.

### Confirmed facts

- The upstream [sccache README](https://github.com/mozilla/sccache/blob/main/README.md) lists Clang among the supported C/C++ compilers and provides prebuilt sccache binaries for macOS.
- The documentation does not explicitly list every AppleClang release or guarantee compatibility with AppleClang 17. Therefore, general Clang support does not by itself prove compatibility with this exact toolchain.
- CMake documents `<LANG>_COMPILER_LAUNCHER` as implemented for Makefile and Ninja generators. The launcher is initialized from `CMAKE_<LANG>_COMPILER_LAUNCHER` when a target is created. See the [CMake target property documentation](https://cmake.org/cmake/help/latest/prop_tgt/LANG_COMPILER_LAUNCHER.html).
- The macOS Ninja job passes the generic `CMAKE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_CXX_COMPILER_LAUNCHER=sccache` settings. Its final statistics nevertheless report zero compile requests.
- The macOS default-generator job passes `CMAKE_XCODE_ATTRIBUTE_*` settings. The recorded run identifies its generator as Unix Makefiles, not Xcode, so those Xcode attributes do not configure the Makefiles compiler launcher.
- The Linux Ninja job uses the same generic CMake launcher variables and records thousands of sccache requests and cache hits.
- In both macOS jobs, the zero-request count is present in the initial post-build statistics. It is not merely the later cleanup/reset statistics.

### Interpretation

The available upstream documentation does **not** support concluding that AppleClang is categorically unsupported by sccache. It supports Clang generally, while leaving exact AppleClang 17 compatibility to be verified.

More importantly, a zero compile-request count is consistent with the wrapper not being invoked. It is not the usual evidence of a compiler invocation being rejected after reaching sccache; that would need to be checked through request/error counters or debug logs.

The two macOS jobs have different launcher-configuration issues:

1. **Unix Makefiles/default job:** the workflow supplies Xcode-specific attributes to a Makefiles generator. The correct generic CMake launcher variables should be used for this generator.
2. **Ninja job:** the workflow already supplies the documented generic launcher variables. Its zero-request result remains unexplained and requires generated-rule or sccache debug evidence.

This narrows the investigation, but does not establish that changing the default job's launcher settings will fix the Ninja job or materially reduce total build time.

### Recommended next steps

1. For the default/Unix Makefiles macOS job, prepare a workflow-only correction using `CMAKE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_CXX_COMPILER_LAUNCHER=sccache` instead of the Xcode-only attributes. Do not apply it until separately authorized.
2. For Ninja, obtain the generated compile command for one C target and one C++ target, and verify whether each command is prefixed by sccache.
3. If the Ninja command is prefixed, collect sccache debug output around the first compiler invocation to identify any AppleClang-specific rejection or unsupported flags.
4. Do not replace AppleClang, change LTO/optimization flags, or alter cache backend settings based only on the current evidence.

### Scope and limitations

This was a read-only comparison of the recorded workflow configuration and job logs, plus the upstream sccache and CMake documentation. It did not run compiler tests, inspect runner-local generated build files, change build configuration, or execute/rerun GitHub Actions. No performance improvement is claimed.

## Eighteenth investigation: inspect macOS Ninja sccache counters and setup evidence

The complete log for macOS Ninja job `145557204976` in workflow run `47482727946` was re-examined, including the sccache setup, CMake configure step, build output, human-readable statistics, and JSON statistics.

### Confirmed facts from the job log

- The runner is an Apple Silicon macOS runner; the action downloads the `aarch64-apple-darwin` sccache 0.21.0 binary.
- `mozilla-actions/sccache-action@v0.0.11` completes successfully and exposes `SCCACHE_PATH`.
- The configure command explicitly passes both `-DCMAKE_C_COMPILER_LAUNCHER=sccache` and `-DCMAKE_CXX_COMPILER_LAUNCHER=sccache`.
- CMake identifies both the C and C++ compilers as AppleClang 17.0.0.17000013 and generates Ninja build files successfully.
- The build emits many AppleClang diagnostics, including the deprecation warning for `-Ofast`, and the build step succeeds.
- The final sccache JSON statistics report `compile_requests: 0`, `requests_unsupported_compiler: 0`, `requests_not_compile: 0`, `requests_not_cacheable: 0`, `cache_errors: {}`, and zero cache hits/misses.
- The human-readable statistics likewise show zero compile requests, zero unsupported compiler calls, zero cache errors, and zero compilations.
- The configured cache location is `ghac`; the statistics report sccache client version 0.21.0.
- The run has no uploaded artifacts containing the generated Ninja build files or compile commands.

### Interpretation

This evidence makes an AppleClang rejection by sccache less likely: the unsupported-compiler counter is also zero. It does not prove that AppleClang 17 is compatible, because no compiler request is recorded at all.

The setup action and cache backend are not showing an obvious initialization or backend error. The unresolved point remains whether Ninja's generated compile rules actually invoke sccache.

Compiler diagnostics alone do not answer that question: they can be emitted whether the compiler is invoked directly or through a launcher.

### Next diagnostic requirement

The next useful evidence must come from a build directory generated on the macOS Ninja runner:

1. Inspect `build/build.ninja` for representative C and C++ compile rules and determine whether the command contains the sccache executable.
2. Inspect the corresponding CMake target properties or generated rules to establish whether the launcher setting was propagated to those targets.
3. If the generated rules contain sccache, investigate why the requests are not reflected in the same sccache server's statistics; capture the executable path and server/log context.
4. If the generated rules omit sccache, trace the CMake target/property initialization path rather than changing compiler support or cache backend settings.

The existing run did not preserve these files, and the workflow was not modified to collect them. A future diagnostic run would be needed to obtain this evidence; it must be explicitly authorized before adding diagnostic steps or executing Actions.

### Scope and limitations

This was a read-only inspection of the existing workflow job log and current repository configuration. No workflow, compiler, optimization, LTO, or cache settings were changed. No Actions workflow was dispatched or rerun. No performance improvement is claimed.

## Nineteenth investigation: trace CMake launcher configuration into the macOS Ninja build

This investigation checked the exact workflow configure command, the top-level CMake ordering, the shared CMake settings, and the Ninja build output for job `145557204976` in run `47482727946`.

### Confirmed facts

- The workflow step runs:
  `cmake -G Ninja -B .../build -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER_LAUNCHER=sccache -DCMAKE_CXX_COMPILER_LAUNCHER=sccache`.
- The job log confirms `CMAKE_GENERATOR: Ninja`.
- The CMake configure step succeeds and identifies AppleClang 17.0.0.17000013 for both C and C++.
- The top-level `CMakeLists.txt` calls `project(gearmulator ...)`, then includes `source/cmake/base.cmake`, and later calls `add_subdirectory(source)`.
- The inspected `source/cmake/base.cmake` does not unset or replace `CMAKE_C_COMPILER_LAUNCHER` or `CMAKE_CXX_COMPILER_LAUNCHER`.
- The Ninja build log reports a total of 2,916 build steps and shows both C and C++ compilation tasks. The compiler diagnostics show `clang`/`clang++` output, but the non-verbose Ninja output does not reveal the full command line.
- The shared Apple Release flags include `-flto`, in addition to `-Ofast` and other options. This is a confirmed build configuration detail, not evidence that LTO causes the missing sccache requests.

### Interpretation

A workflow-level omission of the launcher arguments is now unlikely: both language launcher variables are explicitly passed to the same Ninja configure invocation, before the project's source subdirectories and their targets are created. The inspected common CMake file does not clear those variables.

This still does not prove that each generated target rule uses sccache. A target can set or override its own `C_COMPILER_LAUNCHER` or `CXX_COMPILER_LAUNCHER` property, and only the generated Ninja rules can establish the final command. The existing job log is not verbose enough to show those commands.

The presence of `-flto` is worth retaining as context for later tests, but it cannot explain a zero request count by itself. The counter indicates that sccache did not record compile requests; it does not identify why the launcher was not reached.

### Current conclusion

The remaining key distinction is:

- **Launcher absent from generated compile rules:** investigate target property overrides or how the CMake launcher properties are initialized.
- **Launcher present in generated compile rules:** investigate whether the command invokes a different sccache executable/server than the one whose statistics are printed, or whether the generated command bypasses the expected wrapper.

### Next evidence required

The existing workflow did not retain `build/build.ninja`, `CMakeCache.txt`, or verbose compile commands as artifacts. A future diagnostic run would need to inspect at least one generated C rule and one C++ rule, and record the resolved sccache executable path/server context. This requires a separately authorized workflow diagnostic change and run; neither was performed here.

### Scope and limitations

Read-only inspection only. No CMake, workflow, compiler, LTO, optimization, or cache configuration was changed. No Actions workflow was dispatched or rerun. No cache-performance improvement is claimed.

## Twentieth investigation: verify CMake launcher semantics and inspect the repository-side configuration

This pass continued with GitHub-hosted source and log inspection only. No workflow run was started.

### Confirmed facts

- The repository root calls `project(gearmulator ...)`, then includes `source/cmake/base.cmake`, and only afterwards adds `source/`. The CI command-line `-D` launcher variables therefore exist before the project's own build targets are declared.
- The inspected first-party CMake files include the root `CMakeLists.txt`, `source/CMakeLists.txt`, `source/cmake/base.cmake`, `source/3rdparty/CMakeLists.txt`, `source/framework/CMakeLists.txt`, `source/cpu/CMakeLists.txt`, the four product-level CMakeLists files, and selected JUCE/framework/product CMake files. No explicit `CMAKE_C_COMPILER_LAUNCHER`, `CMAKE_CXX_COMPILER_LAUNCHER`, `C_COMPILER_LAUNCHER`, or `CXX_COMPILER_LAUNCHER` assignment was found in those inspected files.
- The repository's `.gitmodules` identifies JUCE and several other dependencies as submodules. Their contents are not included in the parent repository's ordinary Git tree, so the first-party source inspection does not cover every dependency CMake file.
- The macOS Ninja log shows that `mozilla-actions/sccache-action@v0.0.11` downloaded and installed sccache 0.21.0 for `aarch64-apple-darwin`, and set `SCCACHE_PATH=/Users/runner/hostedtoolcache/sccache/0.21.0/arm64/sccache`.
- The configure command uses the bare command name `sccache` for both compiler launchers, while the statistics step invokes the absolute `SCCACHE_PATH`. The job log does not print the result of resolving `sccache` through `PATH`, so it does not prove that both forms resolve to the same executable.
- CMake's official documentation states that `CMAKE_<LANG>_COMPILER_LAUNCHER` initializes the corresponding target property when each target is created, and that the Ninja generator uses this property to run the launcher. The documented behavior matches the workflow's intended configuration.
- The upstream sccache README lists Clang among supported compilers and documents macOS installation. It does not explicitly certify AppleClang 17 as a separately tested compiler/version combination.

### Interpretation and remaining hypotheses

The first-party project CMake files inspected so far do not reveal a global launcher reset. The CMake command-line configuration and generator support are both consistent with sccache being used. This makes a simple workflow argument omission or a general lack of Ninja support unlikely.

A concrete, testable remaining possibility is an executable-resolution mismatch: the generated Ninja rule may invoke the first `sccache` found on `PATH`, while the statistics step queries the binary at `SCCACHE_PATH`. The current log does not establish whether these are the same file. This is only a hypothesis; the build's success does not identify which executable was invoked.

Another unresolved area is target-level configuration inside dependency submodules, especially JUCE. The parent repository's source tree does not contain those submodule files, and the available run did not preserve generated Ninja rules or a CMake trace. No submodule override has been established.

### Current conclusion

The evidence still points to a failure to reach the sccache instance whose statistics are printed, rather than to an established AppleClang incompatibility. The exact cause remains unproven.

### Next useful evidence

A diagnostic run would need to report, from the same shell environment used by the build:

- `command -v sccache` and the resolved executable's canonical path/version;
- `SCCACHE_PATH` and its canonical path/version;
- the generated C and C++ Ninja compile rules (or a small representative sample);
- optionally a CMake trace focused on launcher-related assignments.

These checks would distinguish executable mismatch from target-property or generated-rule issues. They require a workflow diagnostic change and a run, so they remain outside the read-only work completed here.

### Scope and limitations

No workflow or build configuration was changed. No Actions workflow was dispatched or rerun. No performance improvement is claimed.



## Twenty-first investigation: verify sccache PATH and executable consistency

The exact version of `mozilla-actions/sccache-action` used by run `47482727946` was inspected at the commit recorded in the job log (`fc920bf0ec8de6ee65d409111f7ec508035751ba`). Its setup implementation was compared with the macOS Ninja job log.

### Confirmed facts

- The action's setup implementation calls `addPath(<sccache install directory>)`, which adds the installed sccache directory to the workflow PATH.
- The same implementation exports `SCCACHE_PATH=<same install directory>/sccache`.
- The macOS Ninja log confirms that the installed binary is under `/Users/runner/hostedtoolcache/sccache/0.21.0/arm64/sccache`, and that `SCCACHE_PATH` points to that executable.
- The workflow configures CMake with the command name `sccache`, while the statistics step invokes the absolute `SCCACHE_PATH`.
- Therefore, the action is designed to make the bare `sccache` command resolve from the same installation directory used by the statistics command. A simple omission of the sccache directory from PATH is not supported by the action source.
- The existing job log does not include `command -v sccache`, the resolved real path, or the generated Ninja compile rules. It therefore does not prove which executable the generated build command actually invoked.
- The action README documents the same CMake launcher variables used by the macOS Ninja job.

### Interpretation

The earlier executable-resolution mismatch hypothesis is now less likely: the pinned action explicitly adds its install directory to PATH and exports the absolute path to the same installation. However, because the runner did not record the resolved command or generated build rules, this does not establish that the actual compiler invocations passed through that binary.

The next unresolved question remains whether the generated Ninja rules contain the launcher. If they do, the investigation should verify the resolved executable and sccache server context from the build shell. If they do not, inspect target-level CMake properties and dependency configuration.

The macOS default-generator issue remains separate: the recorded run selected Unix Makefiles, while its workflow configure step supplies Xcode-specific attributes. Those attributes are not a substitute for the generic CMake compiler-launcher variables for Makefiles.

### Recommended next step

For the next authorized diagnostic opportunity, record `command -v sccache`, its canonical path and version, `SCCACHE_PATH`, and one generated C and C++ Ninja compile rule in the same job. Do not infer the result from the post-build statistics alone.

### Scope and limitations

This was a read-only inspection of the pinned sccache-action source, its README, the existing macOS Ninja job log, and the repository workflow. No workflow or build configuration was changed. No GitHub Actions workflow was dispatched or rerun. No performance improvement is claimed.


## Twenty-second investigation: correct the macOS default-generator sccache configuration

The macOS default-generator job log was compared with the actual workflow configure command and the official CMake compiler-launcher documentation.

### Confirmed facts

- Job `145557205064` in workflow run `47482727946` reports `CMAKE_GENERATOR: Unix Makefiles`.
- Its configure command passes `CMAKE_XCODE_ATTRIBUTE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_XCODE_ATTRIBUTE_CXX_COMPILER_LAUNCHER=sccache`.
- The same job's final sccache statistics report zero compile requests, zero hits, and zero misses.
- The workflow did not specify `-G Xcode`; the observed generator was Unix Makefiles, not Xcode.
- CMake's official `<LANG>_COMPILER_LAUNCHER` documentation explicitly supports both Makefile and Ninja generators. The Xcode-specific attributes are not the generic launcher mechanism for Makefiles.
- The macOS Ninja job uses the generic `CMAKE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_CXX_COMPILER_LAUNCHER=sccache` arguments, but its sccache statistics also report zero compile requests.
- `CMakePresets.json` contains a `github-macOS-Ninja` preset that names `ccache`, whereas the checked-in workflow configures CMake directly and does not invoke that preset. The preset's launcher value therefore does not explain the observed workflow run.

### Conclusion

The macOS default-generator configuration had a confirmed mismatch: it used Xcode-specific launcher attributes while the actual generator was Unix Makefiles. This means the default job was not configured through CMake's documented generic compiler-launcher variables. This is a concrete configuration defect and a plausible reason that this job recorded no sccache requests.

This finding does not explain the separate Ninja job, which already passes the generic launcher variables but still records zero requests. That issue remains unresolved.

### Change made

The macOS default-generator workflow step was updated to use:

- `CMAKE_C_COMPILER_LAUNCHER=sccache`
- `CMAKE_CXX_COMPILER_LAUNCHER=sccache`

The step name was also corrected to avoid incorrectly describing the default generator as Xcode. The Xcode-only attributes were removed from this Makefiles job.

Workflow file: `.github/workflows/cmake.yml`

Commit: `f7ae3b9c442cdc1da81b0b03efe2b560cacf935d`

### Next investigation

For the Ninja job, the missing evidence is still the generated `build.ninja` compile rules. A future diagnostic change should preserve a small representative sample of C and C++ compile commands and record the resolved launcher path from the build environment. Do not treat the default-generator correction as a fix for Ninja.

### Scope and limitations

This pass inspected existing GitHub workflow files, the two macOS job logs, repository CMake configuration, and official CMake documentation. The macOS default-generator workflow configuration was corrected, but no build was run to validate the change. No GitHub Actions workflow was dispatched or rerun. No build-time improvement is claimed.

## Twenty-third investigation: macOS Ninja records real compile work but no sccache requests

The existing macOS Ninja job log was examined more closely, and the repository's GitHub macOS presets were compared with the workflow.

### Confirmed facts

- The macOS Ninja job (145557204976) reports a Ninja build of 2,916 steps, including C and C++ compilation.
- The build log contains normal compiler output, including AppleClang warnings, so compilation did take place.
- The final sccache statistics report zero compile requests, zero executed requests, zero cache hits, and zero cache misses. This is not merely a cold cache: a cold cache would still record requests and misses if compiler invocations passed through sccache.
- The workflow configures Ninja with the generic CMAKE_C_COMPILER_LAUNCHER=sccache and CMAKE_CXX_COMPILER_LAUNCHER=sccache variables.
- The repository's github-macOS and github-macOS-Ninja configure presets instead named ccache as their launcher. The checked-in GitHub Actions workflow does not invoke these presets; it configures CMake directly. The preset values were nevertheless stale/inconsistent with the workflow's sccache setup.
- The existing log does not contain expanded Ninja compile commands or the generated build.ninja launcher rules. The compiler warnings alone cannot establish whether sccache was in the command path.

### Interpretation

The evidence confirms that the macOS Ninja build performed substantial compilation while the sccache instance queried at the end saw no compile requests. This strongly indicates that the compiler invocations did not reach that sccache instance. It does not yet identify why.

The next diagnostic must distinguish among:
- generated Ninja rules missing the launcher;
- a launcher executable resolution mismatch;
- compiler commands using a different path or wrapper;
- another target-level or generator-specific configuration issue.

The stale preset values were corrected for consistency, but that change alone does not affect the existing workflow because the workflow does not use those presets.

### Changes made

1. Added a diagnostic step restricted to the macOS Ninja matrix job. It records:
   - the sccache executable resolved through PATH;
   - canonical paths, file metadata, and SHA-256 hashes for that executable and SCCACHE_PATH;
   - the installed sccache version;
   - matching launcher lines from build.ninja;
   - a small sample of expanded Ninja compile commands containing sccache, if present.
2. Updated both GitHub macOS configure presets to use sccache instead of ccache.

Files:
- .github/workflows/cmake.yml
- CMakePresets.json

### Next investigation

When an authorized future workflow run is available, compare the generated rule and expanded command samples with the executable-resolution output. If the generated commands contain no sccache launcher, inspect CMake target properties and dependency setup. If they do contain it, compare the actual executable path and hashes with SCCACHE_PATH, then inspect sccache's server/log context.

### Scope and limitations

This pass inspected the existing macOS Ninja job log, workflow configuration, CMake presets, and the parent repository's CMake files. Diagnostic instrumentation and preset consistency changes were committed, but the workflow was not run. No claim is made that the Ninja sccache issue is fixed or that build time has improved. No GitHub Actions workflow was dispatched or rerun.


## Twenty-fourth investigation: isolate the macOS Makefiles packaging bottleneck

The timestamps in the existing run's two macOS job logs were compared at the build and CPack step boundaries. The workflow definitions for CMake CI, Nightly, and Release were also inspected.

### Confirmed facts

- macOS Ninja job `145557204976`:
  - Build: 05:15:19–06:45:40 UTC, approximately 1 h 30 min.
  - CPack: 06:45:41–06:47:14 UTC, approximately 1 min 33 sec.
- macOS default-generator job `145557205064`:
  - Build: 05:15:38–06:58:40 UTC, approximately 1 h 43 min.
  - CPack: 06:58:41–09:12:31 UTC, approximately 2 h 14 min.
- The default-generator CPack log explicitly shows `CPack: - Run preinstall target for: gearmulator` at 06:58:41, followed only at 09:10:59 by `CPack: - Install project: gearmulator []`. The preinstall phase therefore accounts for approximately 2 h 12 min of that packaging step.
- The Ninja CPack step completes in approximately 1 min 33 sec. This is a major generator-specific difference in the existing run; it is not explained by the small difference in compilation time.
- The CMake CI workflow currently packages both macOS generator jobs. The Nightly and Release workflows use the macOS Ninja preset and package the macOS build there as well.
- The existing logs do not expose the internal commands or target-level work performed during the slow Makefiles `preinstall` phase. Its exact cause remains unconfirmed.

### Interpretation

The largest confirmed avoidable delay in the CMake CI matrix is not the compile phase: it is running CPack for the macOS default/Unix Makefiles job after the macOS Ninja job has already performed the packaging check. The Makefiles job's packaging phase adds roughly 2 h 12 min without adding a distinct packaging path that is absent from the Ninja job.

A narrow workflow change can preserve the Makefiles build-generator coverage while leaving macOS packaging coverage to the Ninja job. The Nightly and Release workflows also continue to package macOS using Ninja. This avoids weakening the actual macOS release packaging path.

This does not explain why Makefiles' generated `preinstall` target takes so long. A separate investigation of the generated Makefiles/install scripts would be needed to find the underlying reason.

### Change made

The CMake CI workflow's `Pack` step was restricted so that the macOS default-generator job skips packaging. All other matrix jobs still package, including macOS Ninja. No compile, optimization, architecture, or release packaging settings were changed.

File:
- `.github/workflows/cmake.yml`

### Expected effect and validation limits

Based on the recorded timings, this should remove approximately 2 h 12 min from the macOS default-generator job and make the macOS Ninja job, rather than the Makefiles packaging step, the longer of the two macOS paths. This is a log-based estimate, not a measured result from the changed workflow.

### Scope and limitations

This pass inspected the existing macOS job logs and the CMake, Nightly, and Release workflow definitions. The workflow condition was changed, but no Actions workflow was dispatched or rerun. The sccache launcher issue remains unresolved, and no measured build-time improvement is claimed.


## Twenty-fifth investigation: review the new macOS Ninja diagnostic command matching

The newly added read-only diagnostic step in `.github/workflows/cmake.yml` was compared with the compiler paths recorded in the existing macOS Ninja job log. The purpose was to check whether the diagnostic output can reliably show the generated launcher commands.

### Confirmed facts

- The existing macOS Ninja configure log identifies the C compiler path as `/usr/bin/cc` and the C++ compiler path as `/usr/bin/c++`.
- The current diagnostic step searches `build/build.ninja` with:
  `grep -n -m 10 -E 'command = .*sccache|sccache .*clang'`.
- It also expands commands with `ninja -C build -t commands` and samples them using:
  `grep -m 5 -E 'sccache.*clang'`.
- The first expression can find generated rule lines containing `command = ... sccache`, even when the compiler driver is named `cc` or `c++`.
- The expanded-command sample filters specifically for the text `clang`. The existing CMake log's selected compiler paths are `/usr/bin/cc` and `/usr/bin/c++`; the available evidence does not establish that Ninja's expanded command text spells out `clang` rather than retaining those driver paths.

### Interpretation

The generated-rule check is broad enough to detect a rule line containing sccache. However, the expanded-command sample can produce no output even if the command contains sccache followed by `/usr/bin/cc` or `/usr/bin/c++`.

That would be a diagnostic false negative, not proof that the launcher is absent. The current command's `|| true` also allows the step to complete when the filter finds no match, so an empty sample must not be interpreted as a failed build or a confirmed missing launcher.

### Recommendation

For a more reliable sample, filter the expanded command list for `sccache` itself rather than requiring the following compiler name to contain `clang`. For example:

```bash
grep -m 10 -E 'sccache' "$RUNNER_TEMP/ninja-commands.txt" || true
```

This is a recommendation only. The workflow file was not changed in this investigation.

### Scope and limitations

This was a read-only review of the current workflow diagnostic commands and the compiler paths recorded in the existing macOS Ninja log. The generated `build.ninja` file and expanded command list from the runner are still unavailable because the diagnostic step has not been run. No workflow or build configuration was changed, and no GitHub Actions workflow was started or rerun. No sccache fix or performance improvement is claimed.


## Twenty-sixth investigation: identify avoidable macOS CI architecture and optimization work

The existing macOS Ninja and Unix Makefiles job logs were compared with the root CMake configuration and the macOS build workflow. This pass focused on work that CI repeats even though it is not required to validate the native runner architecture.

### Confirmed facts

- Workflow run `47482727946` used the GitHub-hosted image `macos-15-arm64` for both macOS jobs.
- The root `CMakeLists.txt` sets the default `CMAKE_OSX_ARCHITECTURES` cache value to `arm64;x86_64` whenever `APPLE` is true.
- The macOS Ninja log contains separate precompiled-header build steps for both `x86_64` and `arm64`, confirming that this run generated work for both architectures on an ARM64 runner.
- The macOS Ninja job contains 2,916 build steps. The existing log shows both architecture variants among those steps.
- The root project applies the universal-architecture default before calling `project()`. The workflow does not override `CMAKE_OSX_ARCHITECTURES`, so the default remains in effect for its macOS configure commands.
- `source/cmake/base.cmake` appends `-funroll-loops -Ofast -flto -fno-stack-protector` to both C and C++ Release flags for all Apple builds, including the GitHub-hosted CI builds.
- The same source file gates the additional `-g` flag to the Xcode generator. Therefore, the documented Xcode/dSYM-specific link-time issue is not evidence that Ninja receives that same `-g` overhead.
- The existing Unix Makefiles log also identifies the host and system processor as `arm64`, and reports Release flags containing `-Ofast -flto`.
- The Nightly workflow and Release workflow both configure macOS through the `github-macOS-Ninja` preset. The Release workflow is the distribution path and must retain universal-binary coverage unless the release requirements are deliberately changed.

### Interpretation

There are two distinct sources of avoidable CI work worth separating:

1. **Universal architecture in native CI:** the ARM64 runner compiles both ARM64 and Intel x86_64 variants. This is confirmed by the generated build steps, not merely inferred from the CMake default.
2. **Release optimization flags in CI:** CI uses the same `-flto` Release setting as production builds. This may increase compilation and link time, but the existing logs do not isolate how much time LTO consumes. It is a performance hypothesis, not a measured cause.

The first item is the strongest immediate optimization candidate. A CI-only `CMAKE_OSX_ARCHITECTURES=arm64` override would avoid building the non-native architecture on this runner. However, doing so would remove routine x86_64 compile coverage from that CI job. The Release workflow should not inherit this override: its macOS artifact is expected to remain universal.

A more deliberate CI design would make the trade-off explicit:
- Native macOS smoke/validation jobs can build ARM64 only.
- If x86_64 compile coverage is required on every change, keep a separate x86_64-only compile job rather than compiling both architectures in every macOS generator job.
- The Release workflow should continue building `arm64;x86_64`.
- LTO should be considered separately through an explicit project option that disables it only for non-release CI builds. Do not assume that changing the build type or setting IPO off removes the explicit `-flto` appended in `base.cmake`.

### Recommendation

Prioritize a CI-only architecture decision before changing compiler optimization flags. Preserve universal architecture in Release. Before implementing the CI override, decide whether the existing macOS CI matrix is intended to validate both architectures on every commit or only the native ARM64 build.

No architecture or optimization setting was changed in this investigation.

### Scope and limitations

This was a read-only review of the existing workflow run logs, `.github/workflows/cmake.yml`, `.github/workflows/nightly.yml`, `.github/workflows/release.yml`, the root `CMakeLists.txt`, and `source/cmake/base.cmake`. The official CMake documentation confirms that `CMAKE_<LANG>_COMPILER_LAUNCHER` initializes the corresponding target property when targets are created, and that both Makefile and Ninja generators support the property:
- https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER_LAUNCHER.html
- https://cmake.org/cmake/help/latest/prop_tgt/LANG_COMPILER_LAUNCHER.html

The generated `build.ninja` rules and actual expanded compiler commands from the runner remain unavailable until the existing diagnostic step is run. No workflow was dispatched or rerun. No source, workflow, architecture, optimization, or cache configuration was changed. No performance improvement is claimed.


## Twenty-seventh investigation: make the Ninja expanded-command diagnostic compiler-name independent

The diagnostic false-negative identified in the twenty-fifth investigation was corrected in the macOS Ninja workflow step.

### Change made

- The expanded-command sample previously required the text `sccache.*clang`.
- The filter now matches `sccache` alone and prints up to ten matching expanded commands.
- This allows the diagnostic to show commands where the compiler driver is represented as `/usr/bin/cc`, `/usr/bin/c++`, or another path rather than a literal `clang` token.
- The generated `build.ninja` rule check was not changed.

Workflow file: `.github/workflows/cmake.yml`

### Expected diagnostic benefit

An empty expanded-command sample will be less likely to be caused solely by the compiler executable's spelling. It still does not prove that no launcher is present unless the actual generated commands are available for inspection.

### Scope and limitations

This is a diagnostic-only workflow edit. It does not change compiler flags, architectures, build targets, cache settings, or packaging. The workflow was not dispatched or rerun, so the revised diagnostic has not been validated on a runner. The commit message includes `[ci skip]`.

## Twenty-eighth investigation: assess whether the revised compiler-cache diagnostic is ready to run

The current `.github/workflows/cmake.yml` on `docs/github-actions-cache-settings` was reviewed against the findings and diagnostic changes recorded above. No workflow was executed.

### Confirmed facts

- Both macOS generator configure commands now pass `CMAKE_C_COMPILER_LAUNCHER=sccache` and `CMAKE_CXX_COMPILER_LAUNCHER=sccache`.
- The macOS Ninja job has a diagnostic step before compilation. It checks the resolved `sccache` executable, searches `build/build.ninja` for launcher-related rule text, and samples expanded Ninja commands containing `sccache`.
- The macOS default-generator job uses Unix Makefiles in the inspected run, but the current workflow has no equivalent generated-rule or expanded-command diagnostic for that job.
- The previous run reported zero sccache compile requests for both macOS jobs.
- The current diagnostic step is read-only with respect to the build configuration; it does not change compiler flags or cache settings.
- The workflow also skips the macOS Makefiles packaging step. The macOS Ninja job remains responsible for the packaging check.

### Interpretation

The revised Ninja command filter is ready to collect useful evidence, but the diagnostic coverage is incomplete across the macOS matrix. Running the workflow now would provide improved evidence for Ninja, while the Makefiles job could still report zero requests without showing whether its generated compile rules contain the launcher.

The Ninja rule search is also a sample, not a complete proof that every C and C++ compile rule uses sccache. The expanded command sample is limited to ten matching lines. Results should be interpreted as diagnostic evidence, not as a performance benchmark.

### Recommendation

Do not start a new Action run yet. First add a corresponding read-only diagnostic for the macOS Unix Makefiles job. It should inspect the generated Makefiles build rules and compiler command configuration for both C and C++ launcher use, without starting another build or changing the build settings.

After both generator diagnostics are present, one controlled CMake workflow run is justified. It can establish whether the generated Ninja and Makefiles commands actually invoke sccache and whether the statistics become non-zero. A separate cold/warm timing comparison would still be required before claiming a speed improvement.

### Scope and limitations

This was a read-only review of the current CMake workflow and the existing investigation record. No workflow, source file, or build setting was changed. No GitHub Actions run or rerun was started. The generated build files from a hosted runner remain unavailable, so the actual launcher invocation is still unverified.


## Twenty-ninth investigation: add read-only sccache diagnostics for macOS Unix Makefiles

The macOS default-generator job was reviewed to add the missing diagnostic coverage identified in the twenty-eighth investigation. In the inspected workflow run, the default generator resolves to Unix Makefiles. The diagnostic is placed after CMake configuration and before the build.

### Change made

Added a macOS-only step for the default-generator matrix job. It records:

- The C and C++ compiler and compiler-launcher cache entries from `build/CMakeCache.txt`.
- The number of generated `build.make` files that contain `sccache`, alongside the total number of generated `build.make` files.
- Up to ten representative generated Makefiles recipe lines containing `sccache`. These lines expose the compiler command text when the launcher is present.

The step only reads generated configuration and build-rule files. It does not invoke Make, start compilation, modify the build directory, or change compiler/cache settings. An absent match is reported as diagnostic output rather than treated as a workflow failure.

### Interpretation limits

The cache entries show what CMake was configured to use; they do not prove that every target's generated recipe uses the launcher. The sampled recipe lines are representative evidence, not an exhaustive audit of all compile rules. The count of Makefiles containing `sccache` helps quantify coverage, but it is not itself a count of compiler invocations or proof that those commands will execute.

The existing Ninja diagnostic remains unchanged. With this addition, both macOS generator jobs have pre-build diagnostics that can be compared in one authorized workflow run. The next run can establish whether the generated Makefiles and Ninja commands contain the launcher and whether the post-build sccache statistics become non-zero. It will not, by itself, establish a speed improvement; cold/warm timing comparisons remain necessary.

### Scope and limitations

Changed files:
- `.github/workflows/cmake.yml`
- `docs/github-actions-cache-settings.md`

The workflow edit is diagnostic-only. No build settings, source files, architecture settings, compiler flags, or packaging behavior were changed. The commit message includes `[skip ci]`. No GitHub Actions workflow was dispatched or rerun, and no runner-side generated Makefiles were available to inspect during this pass.


### Portability correction

A follow-up review caught that macOS ships BSD grep, which does not provide GNU grep's `--include` option. The diagnostic now enumerates generated `build.make` files with `find -print0` and passes them to `grep` through `xargs -0`. This preserves safe handling of paths containing spaces and avoids relying on a GNU-only grep option. The workflow and this note were committed with `[skip ci]`; no Action was run.


## Thirtieth investigation: measure the macOS packaging change and inspect sccache activity

Workflow run [47522956639](https://github.com/pikachu364/gearmulator/actions/runs/47522956639) (run #88) was inspected against the previous successful baseline [47482727946](https://github.com/pikachu364/gearmulator/actions/runs/47482727946) (run #85). Both runs completed all eight matrix jobs successfully.

### Measured elapsed-time change

- Previous workflow run #85: 05:13:40–09:12:40 UTC, approximately **3 h 59 min**.
- New workflow run #88: 13:03:58–15:48:37 UTC, approximately **2 h 45 min**.
- Overall workflow wall-clock time decreased by approximately **1 h 14 min**.
- macOS 15 default/Unix Makefiles job:
  - Previous: 05:13:43–09:12:39 UTC, approximately **3 h 59 min**.
  - New: 13:04:03–15:06:45 UTC, approximately **2 h 03 min**.
  - Job elapsed time decreased by approximately **1 h 56 min**.
- In run #88, the Unix Makefiles job's `Pack` step was skipped as intended. The macOS Ninja job still completed `Pack` successfully in approximately 1 min 40 sec.

The observed reduction is consistent with the earlier diagnosis: skipping CPack for the macOS Unix Makefiles job removed the roughly 2 h 12 min preinstall delay while retaining macOS packaging in the Ninja job. The comparison is between two real workflow runs, not a controlled benchmark; runner scheduling and other environmental variation may affect total elapsed time.

### New sccache diagnostic evidence

The new diagnostics also provide useful compiler-cache evidence:

- macOS Unix Makefiles generated 28 `build.make` files. Its final sccache JSON statistics report **2,574 compile requests**, of which **2,572 were not cacheable** because the command used multiple `-arch` values while `SCCACHE_CACHE_MULTIARCH` was not set. Two requests were executed and recorded as cache misses; no cache errors were reported.
- macOS Ninja's expanded command sample visibly contains `sccache /usr/bin/c++` commands, confirming that the generated commands include the launcher. However, its final sccache statistics still report **0 compile requests**. This discrepancy remains unresolved and should not be interpreted as successful cache use.
- The Makefiles result shows that sccache is now receiving requests in that generator, but the current universal `arm64;x86_64` compile arguments make almost all requests non-cacheable under the current configuration.

### Next investigation

1. Investigate whether enabling sccache multi-architecture caching is appropriate for the macOS Makefiles build, including its compatibility and cache-key implications. Do not change it without checking the sccache version's documented behavior.
2. Investigate why Ninja's expanded commands contain sccache while the queried sccache statistics remain at zero. Verify whether the build and statistics command address the same sccache client/server context.
3. Keep the packaging optimization: the Makefiles job continues to validate that generator's build, while the Ninja job retains macOS packaging coverage.
4. Compare another normal run before treating the measured wall-clock reduction as a stable long-term average.

### Scope and limitations

This review read the run summaries, all eight job summaries, and the two macOS job logs for run #88, and compared them with run #85. It did not rerun Actions, change build settings, enable multi-architecture caching, or claim that sccache is accelerating the macOS build. The documentation update is committed with `[skip ci]`.


## Thirty-first investigation: determine why Windows cache status is not visibly reported

Workflow run [47584050540](https://github.com/pikachu364/gearmulator/actions/runs/47584050540) (run #91) was inspected. The four Windows job logs were checked individually: Windows 2022 with the default Visual Studio generator, Windows 2022 with Ninja, Windows 11 ARM with the default Visual Studio generator, and Windows 11 ARM with Ninja.

### Confirmed facts

- All eight jobs in run #91 completed successfully.
- The current `.github/workflows/cmake.yml` defines two Windows build-directory cache steps using `actions/cache@v4`: one for the default Visual Studio generator and one for Ninja.
- Both cache steps use the build directory as the cached path. Their keys include the generator, runner OS, runner architecture, the CMake configuration hash, and `github.sha`; their restore prefixes omit only the commit SHA.
- Each of the four Windows jobs logged `Cache not found for input keys` during the restore phase.
- Each of the four Windows jobs subsequently logged `Cache saved with key` during post-job processing. Therefore, the cache actions did execute and successfully saved caches in this run.
- The cache messages are present in each job's detailed log, but the workflow does not have a separate Windows cache-status reporting step.
- The existing `Show compiler cache statistics` step explicitly runs only when `runner.os != 'Windows'`. This is intentional in the current design: Windows uses build-directory caching rather than sccache, because the Visual Studio generator does not support `CMAKE_<LANG>_COMPILER_LAUNCHER`.
- The four Windows jobs have separate cache namespaces because their generator, OS, and/or runner architecture differ.

### Interpretation

The Windows cache is not absent or disabled. In run #91, all four Windows jobs experienced a cache miss during restore and then saved a cache successfully. This explains why there is no cache-hit status to display for this run: the detailed action log reports the miss, while the save confirmation appears later in the post-job log.

The likely source of the apparent reporting gap is presentation, not cache execution. Unlike the non-Windows sccache statistics, the Windows `actions/cache@v4` steps do not currently expose their `cache-hit` output through a dedicated workflow step or job summary. Their restore/save messages are only visible in the detailed action logs.

A cache miss in this run does not establish whether the next run will hit. That depends on whether the next run's primary key or restore prefix matches an available cache and whether GitHub retains the saved cache.

### Recommendation

For clearer reporting, add an explicit step output for the Windows cache restore result. Give the applicable `actions/cache@v4` step an `id` and print its `steps.<id>.outputs.cache-hit` value in a subsequent Windows-only step. Interpret the output as follows:

- `true`: exact primary-key cache hit.
- `false`: a cache was restored using a restore key, rather than the exact primary key.
- Empty: no cache was restored.

The post-job `Cache saved with key` message should still be used to confirm that a new cache was saved; the restore output alone does not report the later save operation. This is a reporting improvement only and does not require changing the cache key, cache path, build configuration, or compiler settings.

### Scope and limitations

This was a read-only inspection of run #91's four Windows job logs and the current CMake workflow definition. No workflow was dispatched or rerun. No cache was deleted, restored manually, or modified. No workflow or build configuration was changed. The documentation update is committed with `[skip ci]`.


## Thirty-second investigation: implementation of Windows cache status reporting

The current workflow file was compared with the official `actions/cache@v4` action metadata and restore-action documentation.

### Confirmed facts

- The two Windows cache steps currently have no `id`, so later steps cannot reference their outputs.
- The combined `actions/cache@v4` action declares the `cache-hit` output. It indicates whether the exact primary key was found.
- The official `actions/cache/restore@v4` documentation additionally defines `cache-matched-key`, which identifies the key actually restored.
- `cache-hit` is not a three-state indicator. A value of `false` means there was no exact primary-key match; it can mean either a restore-key match or no cache restored. It must not be interpreted as proof that no cache was restored.
- The action's detailed log distinguishes these cases: `Cache restored from key: ...` indicates a restored entry, while `Cache not found for input keys: ...` indicates that no entry was restored.
- The combined `actions/cache@v4` metadata does not expose `cache-matched-key`; that additional output belongs to the separate `actions/cache/restore@v4` action.

### Correction to the previous investigation

The previous section suggested interpreting `cache-hit=false` as a restore-key hit and an empty value as a total miss. That distinction is not reliable for the current combined action. The official restore documentation explicitly states that `cache-hit=false` applies to both a partial restore and a cache miss. The earlier three-way interpretation is therefore withdrawn.

### Recommended minimal implementation

Keep the existing `actions/cache@v4` steps and cache behavior unchanged. Add a unique `id` to each Windows cache step, for example `windows-msvc-cache` and `windows-ninja-cache`. Add a Windows-only reporting step after the cache restore steps (and before CMake configuration/build) that writes the selected step's `cache-hit` value to `$GITHUB_STEP_SUMMARY`.

The summary should use accurate wording:
- `true`: exact cache key restored.
- `false`: exact key not restored; a restore-key match or total miss is possible. Check the cache action log to distinguish them.

This provides a visible, low-risk status without changing cache paths, keys, build steps, or save behavior. It deliberately does not claim to distinguish partial restore from total miss using `cache-hit` alone.

If a future requirement is to show the exact restored key in the summary, a separate `actions/cache/restore@v4` plus `actions/cache/save@v4` design can expose `cache-matched-key`. That is a larger workflow change and is not recommended as part of this minimal reporting change.

### Scope

This was a read-only review of the current workflow and the official `actions/cache@v4` documentation. No workflow was edited, no Action was dispatched or rerun, and no cache contents were changed. This investigation record is committed with `[skip ci]`.



## Thirty-third investigation: Windows Ninja cache miss in run #92

Investigated workflow run [#92](https://github.com/pikachu364/gearmulator/actions/runs/47598607161), which used commit `270467b85ebc182f4df11ec109d30596eba00bbb`. The Windows 2022 Ninja job log and the corresponding Windows Ninja job from run #91 were compared. The workflow run was inspected read-only; no job was dispatched or rerun as part of this investigation.

### Confirmed facts

- In run #92, the `windows-2022 (Ninja)` job completed successfully.
- Its cache key was `cmake-ninja-windows-windows-2022-X64-dd667ef27a71c48758458ea54953aeb79dfa2e478a1ccf9829a40feb48bd44c4-270467b85ebc182f4df11ec109d30596eba00bbb`.
- The restore prefix was the same key without the trailing commit SHA.
- The restore log explicitly reported `Cache not found for input keys`, listing both the primary key and restore prefix. This was a complete cache miss, not a restore-key hit.
- After the Windows build, the post-job log reported `Cache saved with key` using the run #92 primary key. Saving the new cache succeeded.
- In run #91, the corresponding Windows 2022 Ninja job also had a complete cache miss, then successfully saved its cache. Its CMake configuration hash was `02c694bbdca27e9bb927e24c1fb441ceee2265d66804202e6953387a4e9ddc05`, whereas run #92 used `dd667ef27a71c48758458ea54953aeb79dfa2e478a1ccf9829a40feb48bd44c4`.
- The comparison between the two run commits shows that `CMakePresets.json` changed. In that file, the GitHub macOS and macOS-Ninja compiler launcher settings changed from `ccache` to `sccache`. Because the cache key's configuration hash includes `CMakePresets.json`, this change altered the hash and therefore the restore prefix.
- The run #92 Windows 11 ARM Ninja job was still in progress when checked, and its log was not yet available. No conclusion about that job's restore result is recorded here.

### Interpretation

The run #92 Windows 2022 Ninja cache miss is explained by the changed CMake configuration hash. The prior run's cache used a different restore prefix, so it was not eligible for restoration under the current key. This is consistent with the current key design, which intentionally invalidates cached build directories when `CMakeLists.txt` or `CMakePresets.json` changes.

The current run then successfully saved a new cache under the new configuration hash. A subsequent run with the same configuration hash and a compatible cache scope should be able to restore it, subject to GitHub cache retention and availability.

### Scope

This was a read-only comparison of run #92 and run #91 job logs, commit differences, and the two versions of `CMakePresets.json`. No workflow was dispatched or rerun, no cache was modified or deleted, and no workflow or build configuration was changed. This investigation record is committed with `[skip ci]`.


## Thirty-fourth investigation: completed Windows cache checks in run #92

After run [#92](https://github.com/pikachu364/gearmulator/actions/runs/47598607161) completed, all four Windows job logs were inspected, including the previously unfinished Windows 11 ARM Ninja job. The run completed successfully (all eight matrix jobs succeeded).

### Confirmed facts

- All four Windows jobs completed their build and packaging steps successfully:
  - `windows-2022 (Ninja)`
  - `windows-11-arm (Ninja)`
  - `windows-2022 (default / Visual Studio)`
  - `windows-11-arm (default / Visual Studio)`
- All four Windows cache restore operations reported `Cache not found for input keys`, listing both the primary key and the restore prefix. These were complete cache misses, not restore-key matches.
- All four jobs subsequently reported `Cache saved with key` in post-job processing. Each job therefore successfully saved a new build-directory cache.
- The Windows 11 ARM Ninja job (job ID `145921385970`) used this primary key:
  `cmake-ninja-windows-windows-11-arm-ARM64-dd667ef27a71c48758458ea54953aeb79dfa2e478a1ccf9829a40feb48bd44c4-270467b85ebc182f4df11ec109d30596eba00bbb`
  Its restore prefix was the same key without the commit SHA. The log reported a complete miss, and the post-job log confirmed a successful save under the primary key.
- The other three Windows jobs also used the configuration hash `dd667ef27a71c48758458ea54953aeb79dfa2e478a1ccf9829a40feb48bd44c4`, with their respective generator/OS/architecture namespaces, and each saved its own cache.
- The Windows cache-status reporting step completed successfully in all four Windows jobs. Its `cache-hit` output indicates that the exact primary key was not restored; the detailed action logs establish that there was no restore-key fallback either.

### Interpretation

Run #92 confirms that the cache miss observed earlier was not limited to Windows 2022 Ninja. All four Windows cache namespaces were cold for this configuration hash in run #92. This is consistent with the configuration-hash change identified in the thirty-third investigation: the changed `CMakePresets.json` produced a new hash and therefore new restore prefixes.

The important positive result is that all four Windows jobs successfully populated their respective caches after building. A later run using the same configuration hash, OS, architecture, and generator should be able to restore these entries, subject to GitHub cache scope, retention, and availability. A future run is needed to verify an actual cache hit; no such hit is claimed here.

### Scope

This was a read-only inspection of run #92's workflow metadata, job summaries, and all four Windows job logs. No workflow was dispatched or rerun by this investigation, and no cache was modified or deleted. No workflow or build configuration was changed. This documentation update is committed with `[skip ci]`.
