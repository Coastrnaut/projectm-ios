# ProjectM-iOS — agent guide

iPhone/iPad audio visualizer built on the ProjectM engine. Work follows GitHub Spec Kit:
the governing documents are `.specify/memory/constitution.md` and
`specs/001-ios-projectm-visualizer/` (spec, plan, research, data-model, contracts, quickstart,
tasks). `docs/design-guide.md` (formerly the README) is background guidance; the constitution and spec win when they differ.

## Rules that are easy to break

- **Public Apple APIs only.** No private APIs, `dlsym`/`dlopen`, ReplayKit, or capture workarounds.
  `python3 scripts/check_compliance.py` enforces this and runs in CI on every push.
- **No compatibility claims without evidence.** A source "works" only with a CaptureLab diagnostics
  export from a physical device showing non-silent audio (FR-031). Simulator results and
  screenshots are never evidence. Never write that Spotify, Apple Music, etc. work.
- **Signing is manual.** Never commit or change signing teams, certificates, or profiles.
- **Keep the iPad A16 (D3) on iPadOS 26.5.** It is the only device covering the iOS 26 path.
- **Report honestly.** If a build or test could not run on this host, say so ("pending macOS",
  "pending device"). Mark a task `[X]` in tasks.md only when its acceptance criterion was verified,
  and say how.
- `Vendor/projectM` is pinned to the owner's fork (`Coastrnaut/projectm`, branch `ios`; Constitution
  VIII v1.1.0). Engine changes are made on that branch only as upstream-ready commits, each logged
  in `docs/projectm-patches.md` and meant for an upstream PR; then the pin moves (ADR-0004).
- `Vendor/angle` is the owner's fork of ANGLE (`Coastrnaut/angle`, branch `ios`, shallow; ADR-0004).
  `gclient sync` puts about 12 GB of dependencies inside it (gitignored). Never delete or move it;
  scripts write only to `Build/ANGLEFrameworks` (macOS volumes are case-insensitive).

## Working with agents (owner preference, 2026-11-08)

- **No multi-agent requirement.** Use agents only when they clearly help, and run **at most 10
  agents at once** in total (all workflows and background subagents together).
- **Limits:**
  - One writer per repo file. Agents write to scratch files, copies, or worktrees; the main session
    applies their output (especially tasks.md, spec.md, project.yml, and the contracts).
  - An agent's report is not evidence. Verify it (build, test, read the diff) before marking a task
    `[X]`.
  - Builds and simulator runs share one Mac: agents read, review, and type-check; only a few lanes
    build or run tests.
  - CI minutes on GitHub's standard runners are free since the repo went public (2026-11-09); still
    push finished work, not every step.
  - Agents cannot do device tasks or owner decisions, and no agent may start work that the Stage 1
    gate blocks.

## Where things stand (2026-11-08)

- **Stage 1 is complete: T056 recorded "go" on 2026-11-09** (`docs/test-reports/compatibility-report.md`,
  Stage Decision). No source is claimed to work (none rated; Gates 1-2 waived).
- **Plan Phase B is complete; the owner accepted the Plan B exit on 2026-11-09.** T057-T061
  (Normalizer, normalized ring, `CaptureManager.normalizedOutput`), T062 (signposts; points
  accepted for delivery and residency, residency trace moved to T114), T063 on D1 (no allocations
  or lock-wait syscalls in any audio callback; CPU 7.4%, 3-minute run by owner ruling). Next is
  Plan Phase C (engine build and render proof, T064-T079 plus T114).
- **Plan Phase C is complete and Gate 3 passed on 2026-11-09** (T079): ADR-0003 accepts Option B,
  the engine on ANGLE's Metal backend (`Packages/ANGLERendering`, `Vendor/angle` = the owner's
  ANGLE fork). Engine: `Vendor/projectM` at the owner's fork commit `c88894e` (four iOS patches,
  `docs/projectm-patches.md`). Device evidence from RendererLab sweeps on D1-D3
  (`docs/test-reports/performance.md`, `docs/test-reports/exports/rendererlab/`); owner rulings: no
  10-minute sessions, no quality tiers or flash-limiter measurement for Gate 3. Next: Phase D (US4,
  T080 onward); T114 done with projectM-iOS.
- Phase D started 2026-11-09: `projectM-iOS` (project.yml) runs notice → chooser → full-screen ANGLE
  visualizer with controls; T080, T082, T083, T085, T086, US5 T088-T091, US6 T094-T096 and US7 T098-T100 done (T081, T093: red run not recorded); T081 (red run not recorded) and T084
  (FR-089 on D1/D2) open; T087 needs the devices and a 240 fps camera. The app's signing team is set
  by hand in Xcode (or in the gitignored `Configs/Signing.local.xcconfig`). 2026-11-10: T101 done
  (SC-009 on D1 and D3), SC-007 and SC-015 measured; T102 not required, Gate 4 waived (owner
  ruling). Phase E (2026-11-10): T103, T104 (Reduce flashing on D1: median 1.21 ms, max 1.55 ms),
  T106, T107, T108 (privacy review on D1, zero violations), T109 (ADR-0005 final "go", owner
  approved), T110, T111 done; T105 code done, its SC-012 audit not required (owner ruling); T112 done: 1.0 (1) uploaded (app ID 6833037520, store name
  "projectM-iOS"; "projectM" and "projectM Visualizer" were taken), listing complete with
  screenshots (`docs/release/screenshots/`) and two silent previews (not in the repo); not yet submitted to App Review
  (waiting on Apple's media processing; automatic release after approval chosen). 2026-11-12:
  1.0 approved, Ready for Distribution. Mac and Vision Pro
  availability unchecked. Release log: `docs/test-reports/release-report.md`. Build the binaries first:
  `python3 scripts/build_projectm_xcframework.py` and `python3 scripts/build_angle_xcframework.py`.
- **Feature 002 (full preset library, $1.99 unlock) implemented 2026-11-10**:
  `specs/002-preset-library-unlock/`, ADR-0007, report `docs/test-reports/preset-library.md`.
  - The packs are submodules under `Vendor/presets/`. A build phase indexes and archives them into
    the app (12,847 presets after 94 load-sweep exclusions), so run
    `git submodule update --init --depth 1 Vendor/presets/*` before building the app.
  - The `PresetLibrary` package and StoreKit 2 `LibraryStore` are tested with `SKTestSession`.
  - The app target, scheme and product were renamed `projectM-iOS` (Swift module `projectM_iOS`);
    the bundle ID stays `org.projectmios.ProjectMiOS`.
  - T238 measured on D1-D3 2026-11-10 (`docs/test-reports/performance.md`):
    - all criteria pass;
    - SC-104 looked borderline because the test switched too fast, and shader compiles delayed a
      preset's first frame. Now it passes on D1 at an 8 s dwell: 96-98%, median 103 ms with the
      background warm-up (`PresetPrewarmer`, started 2.5 s after a switch; no frame-rate cost).
  - T239 and T241 done on D1 2026-11-11: the sandbox product appeared overnight. Purchase,
    relaunch, offline relaunch and reinstall all keep the library unlocked, and the privacy review
    with the purchase found zero violations.
  - T242: the in-app purchase was created in App Store Connect on 2026-11-10 (Apple ID 6833245609,
    $1.99, all countries, status Prepare for Submission).
  - 2026-11-10, App Store Connect business setup:
    - Paid Apps Agreement Active; bank account and W-9 Active.
    - EU Digital Services Act: trader, In Review.
    - Remaining: submit the purchase together with the 1.1 version.
  - 1.1 (2) uploaded 2026-11-11 (`xcodebuild -exportArchive`, destination upload). Open: create
    version 1.1 in App Store Connect, attach build 2 and submit it with the in-app purchase
    (T242). 1.0 was approved and is Ready for Distribution (released, 2026-11-12); build 1.1 (2)
    is processed. 2026-11-12: version 1.1 (build 2) and the in-app purchase were submitted for App
    Review, with automatic release after approval. Every feature 002 task is done. Version 1.1 (2); T232's VoiceOver check is not required.
- Phase B verified on the project Mac 2026-11-09: AudioCore 76, CaptureKit 80, Diagnostics 8 tests
  on the host and the iOS 27.2 and 26.5 simulators; CaptureLab UI tests (3) on iOS 27.2; device
  builds with no warnings. The Linux path (no AVFAudio: linear resampler fallback) is tested on
  the Mac with `swift test -Xswiftc -DAUDIOCORE_NO_AVFAUDIO`.
- Verified: 84 Swift package tests pass on Linux (AudioCore 40, CaptureKit 33, Diagnostics 7,
  CaptureUI 4) and 15 Python script tests pass.
- CI is green (run 42552713447, 2026-11-09). The main job runs on `macos-26` with the image's
  newest Xcode 26 (iOS SDK 26.5, no ScreenCaptureKit): package tests on the macOS host and an iOS 26
  simulator, generic-iOS builds with the capture driver compiled out. `build-ios27` runs on GitHub's
  `xcode-27` preview image with Xcode 27.2 (27B52; it warns on any other build): it compiles the
  driver and CaptureLab for devices and runs the package tests on an iOS 27.2 simulator (about
  4.5 min). CI does not run the CaptureLab UI tests.
  - Since 2026-11-14 the package tests run in matrix jobs per package group (`PKGS_AUDIO`,
    `PKGS_LIBRARY`, `PKGS_VISUAL`, `PKGS_COMPOSITOR` (Compositor alone since 2026-11-16), `PKGS_SHOW` (ShowControl, LibraryBackup, ImportFuzz since 2026-11-20) in the workflow env): `apple-package-tests` (host + iOS 26
    simulator) and `build-ios27` (iOS 27.2 simulator), 45-minute limits each;
    `build-and-test-apple` only builds. A new package must be added to exactly one group (the docs
    job checks it). The single job had hit its 90-minute limit (run 43606196231).
- Project Mac = build machine of record: Xcode 27.2 / iOS SDK 27.2 / Swift 6.4.2, XcodeGen 2.46.0,
  CMake 4.4.5 (ADR-0002, T010). Simulators iOS 27.2 and 26.5 (23F77 only). Verified here
  2026-11-08 (after the owner review): package tests (AudioCore 50, CaptureKit 74, Diagnostics 8,
  CaptureUI 10) on the host and both simulators; CaptureLab UI tests (3) on both simulators; 54
  script tests; device builds of everything, including `SCKStreamDriver`, with no compiler
  warnings; Debug and Release device builds load ScreenCaptureKit as `LC_LOAD_WEAK_DYLIB`.
- Gate 0 met: research done (T035, `docs/platform-research/screencapturekit-ios.md`), and the
  owner accepted ADR-0001 and ADR-0002 on 2026-11-08 (owner review). The Screen Recording
  entitlement that Apple's iOS sample declares was added (ADR-0001 Decision 6), then removed on
  2026-11-09: it is offered only to organization accounts (ruling 16). CaptureLab declares no
  entitlement; T040 shows whether capture works without it (-3803 would mean it does not).
  The review's rulings and their status are in each ADR's "Owner review" section.
  First device run (2026-11-09): on D1, System/App Capture without the entitlement received
  non-silent Spotify audio (20.8 s), and so did D2 (22.4 s; first audio after 1.5 s, one ~1 s gap);
  exports in `docs/test-reports/exports/`. D3 (iPadOS 26.5): the Debug build launches (weak link
  works), System/App Capture shows "Requires a newer iOS version", In-App Playback is non-silent.
  Not rated yet (FR-031 needs 10 min). T040 complete 2026-11-09 (`docs/test-reports/t040-us1.md`). The iOS Simulator SDK has no
  ScreenCaptureKit, so System/App Capture can only be tested on D1/D2.
- Owner rulings 2026-11-08 (research doc, "Owner decisions"): `screen-capture` background mode
  added on 2026-11-09 after T041 on D1 (ADR-0001 ruling 17; a lock still ends capture, -3817); the export carries `session.stopDetail`; new StopReason
  `screenRecordingNotAllowed` for -3801 and `isAvailable` false; RI-003 is checked at Gate 2, not
  Gate 0; a compile-only CI job runs on the `xcode-27` image.
- Test devices (final, recorded by T017 in `docs/test-reports/devices.md`; all paired, Developer
  Mode on): D1 iPhone 15 `iPhone15,4` iOS 27.0.1 (reference), D2 iPad Pro M5 `iPad17,3`
  iPadOS 27.2, D3 iPad A16 `iPad15,7` iPadOS 26.5.

## Autonomous roadmap run: status (2026-11-15)

- **Every implementation row of `docs/FEATURE_ROADMAP_AUTONOMOUS.md` is integrated** (324 integrated, 1 skipped as
  existing); `scripts/autonomous/orchestrator.py next` reports the run finished. QA-011 is `awaiting_final_device`.
- **Open, owner present:** the final device stage. Run the scripted matrix on D1, D2 and D3
  (`python3 scripts/run_device_matrix.py --device D1`, then `verify` the record; same for D2, D3), then the 13
  sessions B01-B13 in `docs/test-reports/qa-011/owner-checklist.md` (247 open `{device}`/`{owner}` tasks, about
  28 h of hands-on time). Watch `autorun-sc009` first: on the simulator it stalls at "In-App Playback ·
  Interrupted" and writes no report (cause not found; `docs/test-reports/final-device-matrix.md`).
- **Release evidence:** `python3 scripts/release_manifest.py build` writes `docs/release/evidence-manifest.json`
  for HEAD; `verify` rechecks every hash. Committed for commit a59818dd: release not ready (no device records yet).
  Rebuild it after the device records are committed (QA-012-T08).
- Since 2026-11-15 the fault-injection tests are `#if DEBUG`, so the Compositor and ANGLERendering test bundles
  build in Release for the GPU benches.

## Moving to the Mac Studio (2026-11-12)

Development is moving from the first project Mac to the owner's Mac Studio. `SETUP.md` is the
procedure; `python3 scripts/setup_mac.py` does the scripted part (submodules, the Spec Kit feature
pointer, Claude's memory, the engine xcframework, optionally ANGLE, `xcodegen`).

- **Not in git, so not on a fresh clone:** `Configs/Signing.local.xcconfig` (owner creates it),
  `Build/` (xcframeworks, depot_tools), the 12 GB of ANGLE dependencies inside `Vendor/angle`,
  the generated `.xcodeproj` folders, `.specify/feature.json`, Claude's memory and session history,
  and the two App Store preview videos.
- **Owner rulings 2026-11-12:** the Mac Studio builds ANGLE from source
  (`setup_mac.py --angle build`); Claude's session history is not copied; the local branch
  `backup/before-license-rewrite` (pre-rewrite history, never pushed) was deleted.
- **The Mac Studio is the build machine of record since 2026-11-12** (ADR-0002; owner ruling:
  Mac Studio only). It passed `SETUP.md` step 7 that day: `verify_environment.py` exit 0, 88
  script tests, docs and compliance OK, AudioCore 77 tests on the host, an unsigned simulator
  build of `projectM-iOS`, and `run_device_tests.py devices` listing D1-D3. The first Mac is
  retired from the project. "Project Mac" in older notes means the first Mac.
  - Not run on the Mac Studio yet: the other packages' tests, simulator test runs, and any
    install or run on a device.
  - Simulator runtimes match the pin since 2026-11-12: iOS 27.2 and iOS 26.5 (23F77 only; 23F73
    was removed on the owner's go-ahead). A booted iOS 26.5 simulator reports build 23F77.
- The owner does by hand: Xcode sign-in (Apple ID), the signing file, pairing D1-D3, `gh auth
  login`, and signing in to App Store Connect.
- **Mac Studio progress, 2026-11-12 (SETUP.md step 6):** `Configs/Signing.local.xcconfig` exists
  there. On the owner's request Claude read the team from Xcode's signed-in account and created
  it (a one-time request; the setup script still never writes it), and both generated projects
  resolve the team. D1-D3 are paired with the Mac Studio. A signed Debug device build of
  `projectM-iOS` (`generic/platform=iOS`, `-allowProvisioningUpdates`) succeeded there on
  2026-11-12: Xcode created the Mac's "Apple Development" certificate and a team profile for the
  bundle ID, and `codesign --verify` passes. Not installed or run on a device.

## Next tasks on the Mac, in order

1. Done 2026-11-08: T010, T017, T033 (previews checked in Xcode's canvas), T035 (Gate 0 research),
   T037, the Mac-verifiable Phase A tasks, and the owner-review rulings that need no device (see
   the ADRs' "Owner review" sections).
2. Before each work session: `python3 scripts/verify_environment.py` must exit 0 (it also checks
   the Xcode build, 27B52).
3. Before any TestFlight upload, follow `docs/release/capturelab-distribution.md` (Release
   `otool` check, D3 launch).
4. `xcodegen generate`, set the signing team by hand, and run CaptureLab on D1, D2 and D3. If the
   first System/App Capture start fails with -3803, the entitlement is needed: enroll as an
   organization or ask Apple (`docs/platform-research/apple-question-screen-recording-entitlement.md`),
   then restore ADR-0001 Decision 6.
5. Close Stage 1: T054 (thresholds), T055 (LGPL preliminary conclusion), then the owner's T056
   go/no-go. T049-T053 and T113 are not required and Gates 1-2 are waived (ADR-0001 rulings 18,
   19); no source is claimed to work. Device procedures:
   `specs/001-ios-projectm-visualizer/quickstart.md` (Scenario A rules: start playback first, stay
   in CaptureLab, fill the tester note).

## Commands

```bash
python3 scripts/test_scripts.py          # script tests (any OS)
python3 scripts/validate_docs.py         # spec cross-references
python3 scripts/check_compliance.py      # constitution rules
python3 scripts/verify_environment.py    # toolchain pins (macOS)
python3 scripts/check_capturelab_export.py --json <export> --expect none   # check a device export
python3 scripts/make_diagnostic_project.py no-usage-key   # temporary diagnostic build (9002)
python3 scripts/run_device_tests.py devices   # feature 002 device runs (T238/T239/T241; quickstart D, E)
swift test --package-path Packages/AudioCore
xcodegen generate && open ProjectM-iOS.xcodeproj
python3 scripts/setup_mac.py             # new Mac or fresh clone (SETUP.md); safe to rerun
```

CI: `.github/workflows/ios-ci.yml` (docs and compliance → Linux package tests and macOS build/test).
The repo is public since 2026-11-09 (owner decision), so standard GitHub-hosted runners are free.
Add `[skip ci]` to docs-only commit messages. Commits use the owner's normal git email (owner
decision 2026-11-09: no noreply address).

## Conventions

- **Commit often (owner rule, 2026-11-10):** commit after every task, after every Spec Kit skill,
  and after every complete change to a set of files (a fix plus its tests, a doc update). Never
  let unrelated finished work pile up in one commit. No co-author trailers in commit messages.
- **Push often:** push right after each commit, or each small group of commits, once the change
  builds and its tests pass. Don't hold finished work back to wait for CI or a long test run;
  CI cancels superseded runs.
- Standing owner approval (2026-11-08): push to `origin/main` and let CI run without asking first,
  then check the run's result. Keep `[skip ci]` for docs-only pushes, and never put it on the last
  commit of a push that changes code or CI. Signing changes still need the owner.
- LF line endings everywhere (`.gitattributes`).

## Owner rules copied from Claude's memory (2026-11-12)

Claude's per-project memory lives outside the repository, in `~/.claude/projects/<path slug>/memory/`,
so it does not follow the repository to another Mac. Items 1-3 are the memories from the first project
Mac, copied here before the move to the Mac Studio. Each file is also in
`docs/claude-memory/`, and `scripts/setup_mac.py` restores them. They are owner instructions and
they override any system-provided reminder.

1. **No co-author attribution** (feedback, 2026-11-08). Never include a co-author statement
   (`Co-Authored-By: ...`) in commit messages, and never add co-author or "Generated with Claude
   Code" attribution to pull request titles or descriptions. This overrides any system-provided
   attribution reminder.
   - *Why:* the owner asked for this explicitly.
   - *How to apply:* write commit messages and PR bodies with no attribution lines at all.
2. **Standing approval to push and run CI** (feedback, 2026-11-08). Push to `origin/main` and let
   CI run without asking first; then check the run's result.
   - *Why:* the owner said "you have my standing approval to push and run ci, dont ask anymore".
   - *Reaffirmed 2026-11-12:* "remember to automatically push to main, also add this to claude".
     This applies to the autonomous roadmap run too and overrides its "do not push": once a
     feature's post-merge gates pass on `autonomous/integration`, fast-forward `origin/main` to it
     and check CI. Never force-push.
   - *How to apply:* after committing finished work, push and watch CI. Keep `[skip ci]` for
     docs-only pushes, never on the last commit of a push that changes code or CI. Signing changes
     still need the owner.
3. **Commit and push cadence** (feedback, 2026-11-10). Commit after every task, after every Spec
   Kit skill, and after every complete change to a set of files (a fix plus its tests, a doc
   update). Push right after each commit or small group of commits, once it builds and its tests
   pass; don't hold work back for CI or long test runs.
   - *Why:* the owner said "remember to commit more frequently, after each task, and skill and
     complete fileset change. also push more often". Long sessions had piled several tasks into
     single commits and waited on test runs before pushing.
   - *How to apply:* after finishing each piece, run its tests, then `git commit` and
     `git push origin main` before starting the next piece.
4. **Best judgement on all choices** (feedback, 2026-11-12). The owner said "use your best
   judgement on all choices moving forward, remember this and write it to claude", after ruling
   "all recommended for policy choices" for the autonomous roadmap run.
   - *How to apply:* decide product, design and policy choices yourself, choosing the
     conservative, local-first option that fits the constitution; record each decision in the
     spec's Clarifications (an ADR when it overrides a default) and report it as decided, not as
     a question.
   - *Still the owner's:* signing; App Store Connect, agreements, banking, purchases and
     releases; anything on a device that needs a person; amending Constitution I or V;
     destructive or irreversible git actions.

5. **Monitor PosterBoard crashes** (feedback, 2026-11-13). The owner said "remember to monitor
   for posterboard crashes and fix as required" after many "PosterBoard quit unexpectedly"
   dialogs. PosterBoard is the simulator's lock-screen process; reports land in
   `~/Library/Logs/DiagnosticReports/PosterBoard-*.ips` (parent `launchd_sim`).
   - *How to apply:* after simulator runs, count new reports and per-simulator PosterBoard exits;
     when they recur, find the simulator and runtime and apply the least intrusive fix (shut down
     unneeded simulators, erase a corrupted one, avoid a bad runtime build), logging each attempt
     in `docs/test-reports/simulator-posterboard.md`. Never treat simulator crashes as app
     evidence, and do not turn off macOS crash reporting globally without asking.

6. **Never stop work waiting on CI** (feedback, 2026-11-13). The owner asked "is something hung,
   check and fix it, remember the lesson learned from this and write it to claude", then added
   "remember not to stop work waiting on ci, keep working wihile ci runs and monitor it in the
   background, when its complete fix any issues". Nothing was hung, but the run had stalled: one
   CI read was scheduled 50 minutes after a push, the Linux job had already failed at minute 5
   (`fflush(stdout)`, rejected by Swift 6 on Linux), integrated work was held back for that run,
   and an agent slot stood empty.
   - *How to apply:* after every push, run `python3 scripts/autonomous/ci_prune.py` (cancels superseded
     queued runs on `main`, never a running one; 2026-11-14), then start
     `python3 scripts/autonomous/ci_monitor.py --sha <sha>`
     in the background (one `gh` call per 5 minutes; prints each job as it finishes; exits when
     the run completes) and keep working: never end a turn or wait just for CI, never use
     `gh run watch`. When it reports a failure, read that job's log once and fix the cause and its
     whole class, then push and monitor again. Push verified work at once (each push to `main` has its
     own concurrency group since 2026-11-14, so no push cancels another push's run), and start the next feature as soon as an
     agent slot frees.

7. **Short tests** (feedback, 2026-11-13). The owner said "dont run any more 30 minute tests,
   tests should be short and concise to generate evidence, remember this and commit it to claude".
   Post-merge checks had bundled many UI suites (15-30 minutes per feature), analysis acceptance
   tests swept every FFT size × hop × rate × backend (15-67 s each), and two UI tests took 2 minutes.
   - *How to apply:* budgets on the host (Debug): a unit test about 1-2 s and at most 10 s, a package
     suite under 1 minute, a UI test under 30 s, any single check (gate or post-merge) under 10
     minutes. Acceptance tests use a few representative cases per rule, not the full cross-product;
     full sweeps live in a bench or script run on demand. Post-merge checks run only the touched
     packages and the feature's own UI tests. Agent briefs carry these budgets.
8. **No Simulator panel prompts** (feedback, 2026-11-13). The owner asked whether they had to keep
   clicking "attach" and "allow" on simulator prompts during the autonomous run, then said
   "remember this". They do not: feature agents had called the iOS Simulator panel tool
   (`mcp__Claude_Code_iOS_Simulator__control`), which asks the owner for access each time, while all
   evidence comes from headless `xcodebuild`, `xcrun simctl` and XCUITest.
   - *How to apply:* never call the Simulator panel tool (no attach, screenshot or launch through
     it) unless the owner asks to watch the app; use `xcrun simctl io <udid> screenshot` for a
     picture. Every agent brief says so.
9. **Never stop** (feedback, 2026-11-14). The owner said "keep going, remember not to stop under
   any circumstances, write this to claude" while an integration test batch was running.
   - *How to apply:* during the autonomous roadmap run, every turn ends with work in flight: agent
     slots filled (scheduler concurrency, at most 10 agents), the next integration or test batch
     running, CI monitored in the background. When one thing blocks (a long test batch, a merge,
     CI), start the next independent thing instead of waiting; never end a turn just to report.
     Fix failures, budget overruns and conflicts, or hand them to an agent; don't leave them for
     the owner. Owner-only items (signing, App Store Connect, device steps that need a person,
     destructive git) stay the owner's: note them and carry on with everything else.
10. **Remove worktrees after merge** (feedback, 2026-11-14). On 2026-11-14 the disk showed 660 GB
    used: `.autonomous/worktrees` held 263 feature checkouts (207 GB) although 241 of 243 feature
    branches were already merged into `autonomous/integration`. Nothing ever called
    `Worktrees.remove`. The owner asked to remember to remove worktrees after merge.
    - *How to apply:* as soon as a feature is integrated (merged and the integration gates pass),
      remove its worktree with `Worktrees.remove(<id>)` (`git worktree remove`, never `--force`).
      Keep the branch (its commits stay) and keep any worktree with uncommitted work, but report
      it. Before each new batch, remove any leftover worktree whose branch
      `git merge-base --is-ancestor` shows as merged and that no running agent uses, then
      `git worktree prune`. Shut down and delete simulators that agents created for a finished
      feature (`xcrun simctl delete`), and keep at most the concurrency limit of feature worktrees
      on disk.

11. **Device runs: never idle without saying why** (feedback, 2026-11-15). The owner saw D1 and D2 doing nothing
    during the QA-011 device stage and asked why they had stalled. Nothing had hung: each device's queued cases had
    finished, but some were still short of a pass (`thresholds` waiting for a PERF-012 report, `xctest-angle-layer`
    without a device host), and I had neither started the next fix nor said plainly that the devices were idle. The
    owner said "do not start d3 until d1 and d2 have passed successfully … learn the lesson … commit it to claude".
    - *How to apply:* a device is done only when every case passes or is blocked on something only the owner can
      do (named as such); don't start the next device before that. When a device goes idle, the first line of the
      update says so ("D1 idle: N passed; X not passing because …; next: …") and the next action starts at once.
      When asked whether something stalled, check first (`xcrun devicectl device info processes`, `pgrep -fl
      "run_device_matrix|xcodebuild test"`, the run logs) and report what is actually running. Automate a case's
      missing input rather than leaving it to a hand step where the constitution allows it.
    - *Amended 2026-11-23:* the owner saw D1 and D3 "hung up on a test": D3's run had been silent for 15 minutes and
      D1's queue had ended 15 minutes earlier, and my waiters reported only at the end of a queue. Run
      `python3 scripts/device_watch.py --devices <running devices>` in the background with every device run: it exits
      when a device's log is silent for 5 minutes or a device has no test running. Then check, say which device hung
      or went idle, fix or restart it, and start the watcher again. Queue each device's next run before the current
      one ends.

12. **Unattended and fully autonomous** (feedback, 2026-11-15). Asked how to handle three QA-011 threshold
    failures, the owner said "investigate then recommend, and select using your best judgment, operate unattended
    and fully autonomous remember this and commit it to claude".
    - *How to apply:* investigate, decide, record the decision with its evidence (Clarifications; an ADR for a
      budget or default change), act, and report it as decided; never end a turn on a question I can settle myself.
      Test and budget policy is included when measurement justifies the change and it is recorded, never to turn a
      real failure green. Run the device matrix unattended (next device as soon as the previous passes).
    - *Still the owner's:* signing; App Store Connect, agreements, banking, purchases, releases; device steps that
      need a person; amending Constitution I or V; destructive git. Batch those and carry on.

13. **Maintain `docs/autotester.md`** (feedback, 2026-11-15). The owner asked to document every lesson learned and
    how device testing is automated, "for steering other repos and future work on this repo", and to "build this
    file and keep it updated docs/autotester.md … manage that file and update it … commit to claude".
    - *How to apply:* `docs/autotester.md` is the single maintained guide. Update it in the same commit as any change
      to device automation (`DeviceTests.yml`, `Apps/projectM-iOS/DeviceUITests`, `scripts/run_device_matrix.py`,
      AutomationRunner modes, fixtures) and whenever a run teaches something new; keep its pieces table, commands,
      lessons, person-only list and guide for other repositories current.

14. **Prompting tests are human tests** (feedback, 2026-11-16). The camera device tests stopped on D1 at an iOS camera
    permission prompt mid-run; the owner said "put all tests that will prompt for something together as part of the
    human testing, not the automated testing … commit it to autotester.md".
    - *How to apply:* every test that can raise a prompt needing a person (camera, microphone, Local Network, photo
      library, notifications, pickers, purchase or share sheets, Siri) runs in one human-testing group with the owner
      present and told first (`PermissionPrimerDeviceTests`: it waits and never taps). Automated batches run only
      tests whose prompts are already answered; never let a prompt appear mid-batch. `docs/autotester.md` keeps the
      group's list.
    - *Amended 2026-11-18:* the owner said "automate everything all tests, reanalyze each test that you think requires a
      human and find a way to automate it". Prompting tests are now automated: they answer the system prompt themselves
      (Allow, Don't Allow, revoke in Settings) in their own prompt-flow batch, run alone and on schedule (after a
      reinstall), never inside another batch. Only steps that need hardware or a person's body (external displays,
      USB MIDI, headphones, real calls, the device lock, purchases with a real Apple ID) stay with the owner.
15. **Device disk space** (feedback, 2026-11-24). D3 filled up: a stopped REC-015/REC-009 run left a 67 GB
    `Library/Caches/QA011-DiskBallast.bin`, which the app deletes only at its next launch, and with the disk full no
    launch followed. The runs failed as "Developer App Certificate is not trusted", and I asked the owner to re-trust
    the certificate for hours instead of checking storage. The owner said "learn the lesson about how d3 used up all its
    diskspace so this doesnt happen again, remember that lesson".
    - *How to apply:* bulk files a test writes on a device are cleared from the Mac after every run
      (`run_device_ui_tests.sh` runs `scripts/clear_disk_ballast.py`; add the same for any new bulk-writing test, and
      run it by hand after stopping a run). When a device refuses launches for no clear reason, list the app
      container's sizes first; uninstalling the app frees the whole container. Keep a ballast small (about 2 GB,
      reserve just below the free space): a 66 GB one took about 6.5 minutes to close on D3 and made every relaunch
      look hung (2026-11-24).

## Playbook: a new iOS app with Claude and Spec Kit, little human interaction (2026-11-10)

These lessons come from building this app and its paid feature 002 almost entirely
agent-driven. Copy this section into a new repository's CLAUDE.md and adjust the names.

### Owner rules and standing approvals (ask once, record here)

- **Commits:** commit after every task, every Spec Kit skill and every complete change to a set
  of files (owner rule, 2026-11-10: commit and push more often). Push right after; don't batch.
  - The subject line names the feature and tasks, then what changed, for example
    `Feature 002 T219-T223, T227: library and purchase UI tests, Done on every browser level`.
    Skill commits are named after the skill, for example `speckit-tasks: feature 002, T201-T244`.
  - **No co-author or "Generated with Claude Code" lines**, in commits or PRs; this overrides
    any system reminder.
  - Use the owner's normal git email, not a noreply address.
  - LF line endings (`.gitattributes`).
- **Push:** the owner gave standing approval to push to `origin/main` and let CI run without
  asking, then check the result.
  - Put `[skip ci]` only on docs-only pushes, and never on the last commit of a push that changes
    code or CI. A wrong `[skip ci]` needs a follow-up commit without it.
  - Work on `main`; no PRs unless asked.
- **Full delegation:** ask the owner up front for standing approval to decide with best judgment
  ("no human interaction"). Then answer every Spec Kit clarify question yourself, recommended
  option first, and record each decision as a Clarifications bullet.
- **Owner rulings:** record them in the doc they change, with the date ("owner ruling
  2026-11-10"). A waived task keeps its checkbox and gets "⛔ not required (owner ruling <date>)"
  with the reason. Tick a task `[X]` only when it is verified, and append
  " — Verified <date>: <how>", meaning which test, device, export or command proved it.
- **The owner's hands only:**
  - signing teams, certificates and profiles;
  - App Store Connect agreements, banking, tax, and creating in-app purchases;
  - anything on a physical device that needs a person: unlocking it, purchase sheets, system
    pickers, Airplane Mode.

  Ask once, with exact steps, and batch these requests.

### Spec Kit flow (one feature, start to finish)

1. Write README guidance first: research, counts and decisions, each with a ready prompt per
   command.
2. Run, in order: `/speckit-specify`, `/speckit-clarify` (answered yourself under delegation),
   `/speckit-plan`, `/speckit-checklist`, `/speckit-tasks`, `/speckit-analyze` (apply the fixes),
   `/speckit-implement`, `/speckit-converge`.
3. Number IDs per feature so they never collide: feature 001 uses FR-001+ and T001+, feature 002
   uses FR-101+, SC-101+, R-21+ and T201+. `scripts/validate_docs.py` checks references across
   all features.
4. Tag tasks `{device}` or `{owner}` when the Mac cannot finish them. Close them honestly as
   "automation ready", "blocked on T242" or "not required".
5. An agent's report is not evidence. Rebuild, rerun the tests or read the diff before ticking.

### Project setup that keeps humans out

- **Project files:**
  - Use XcodeGen (`project.yml`, pinned version); the generated `.xcodeproj` is gitignored.
    Separate specs for harness apps (`RendererLab.yml`).
  - Logic lives in SwiftPM packages under `Packages/`, testable on Linux where possible. App
    targets live under `Apps/<Name>/`.
- **Signing without committing it:** commit `Configs/Signing.xcconfig` containing only
  `#include? "Signing.local.xcconfig"`, and point `configFiles:` in `project.yml` at it for
  Debug and Release.
  - The owner creates the gitignored `Configs/Signing.local.xcconfig` with
    `DEVELOPMENT_TEAM = <team ID>`. The team ID is the OU field of their
    "Apple Development" certificate.
  - CI and simulators build unsigned (`CODE_SIGNING_ALLOWED=NO`).
  - Device builds and on-device UI tests use `-allowProvisioningUpdates`.
- **Names:**
  - Settle the App Store name before the bundle ID. The **bundle ID is permanent** once uploaded:
    App Store Connect and in-app purchase IDs hang off it.
  - Renaming later changes only the target, scheme and `PRODUCT_NAME`. Set
    `PRODUCT_MODULE_NAME` explicitly when the name has a hyphen (`projectM-iOS` →
    `projectM_iOS`).
  - Keep the home-screen name in `CFBundleDisplayName`.
- **Versions:** `CFBundleShortVersionString` and `CFBundleVersion` live in `project.yml` and the
  app's Info.plist. Raise them before every upload. Prebuilt frameworks need their own
  `CFBundleShortVersionString` and `MinimumOSVersion`, or App Store Connect validation rejects
  the upload.
- **Repository size:**
  - Third-party content (preset packs) goes in shallow, pinned git submodules; never copy it.
  - Generate bundles at build time (an index plus a compressed archive from a build phase) and
    never commit generated output.
  - Keep screenshots at their final upload size and keep videos out of git. Removing big files
    later means rewriting history (`rebase --autosquash`, `reflog expire`, `gc`).
  - Submodules: `git submodule update --init --depth 1 <paths>`. Set `ignore = untracked` in
    `.gitmodules` so Finder's `.DS_Store` files do not dirty them.
- **Compliance as code:** `scripts/check_compliance.py` enforces the constitution: public APIs
  only, no `dlopen`/`dlsym`, no networking APIs in the app (even `NWPathMonitor` trips it). Run
  it in CI and before every commit.

### CI (GitHub Actions, `.github/workflows/ios-ci.yml`)

- **Runners:** a public repository gets free standard runners. Use `concurrency` with
  `cancel-in-progress` and `timeout-minutes` on every job.
- **Jobs:**
  1. Docs and compliance on Linux (fast gate).
  2. Linux package tests.
  3. Engine and ANGLE xcframework builds on macOS, cached by Xcode build and pin, passed on as
     artifacts.
  4. The main macOS job: package tests on the host and a simulator, generic-iOS builds of every
     app.
  5. A job on the newest-Xcode preview image (`xcode-27`) for the newest SDK path.
- **XcodeGen:** install it from the GitHub release with a pinned SHA-256.
- **Picking a simulator:** choose by runtime in a small Python step; never hard-code a device
  name.
- **Fetch only what each job needs:** for example the preset submodules in the job that builds
  the app, plus an index-builds check.
- **After pushing:** run `gh run list` for the run, then `gh run watch <id> --exit-status` in the
  background. A cancelled upstream job skips its dependents, so check why before blaming the
  code.

### Testing on the Mac (simulators)

- **xcodebuild output:** write it to a log file and grep that. Never pipe it through `sort` or
  `tail` to watch progress: the output buffers until the end and a hang looks like silence.
- **Time limits:** always pass `-test-timeouts-enabled YES -default-test-execution-time-allowance
  180`.
- **Checking for a hang:**
  1. How old is the app process (`ps -o etime`)? UI tests relaunch the app for every test.
  2. Take a screenshot: `xcrun simctl io <udid> screenshot x.png`.
  3. Which test started last (grep "Test Case .* started")?
- **StoreKit:**
  - `SKTestSession` with a local `.storekit` file. The file must not carry a synced
    `_applicationInternalID`.
  - The **host app must not touch StoreKit while hosting unit tests**: detect
    `XCTestConfigurationFilePath` and use a fake store. Otherwise its launch-time product request
    runs before the test's session exists, and every product request returns nothing.
  - **UI tests that don't test purchases** launch with a fixed fake entitlement
    (`-uitestUnlocked NO`). Otherwise the real store shows a "Sign in to Apple Account" alert
    and the run hangs forever.
  - **Never make a real Ask to Buy purchase in a test**: it also asks for a sign-in. Instead,
    split purchase-result handling out (`handle(.pending)`) and deliver the approval with
    `session.buyProduct`.
- **Simulator state:**
  - Reset permissions between runs (`simctl privacy <udid> reset microphone <bundle>`).
  - When a simulator's state looks wrong, `simctl erase` it.
  - Run tests on a different simulator from one a background job is using.
- **XCUITest details:**
  - Lazy lists build rows only near the screen, so scroll until a row exists.
  - Accessibility labels show formatted numbers ("9,728").
  - Toolbar items exist only on the view that declares them.
  - Read `XCUIElement.label` for values.
- **Simulator results are never evidence** for performance or compatibility. Keep simulator
  exports gitignored.

### Automated device testing (devicectl, no Xcode UI)

- **In-app runner:** an `AutomationRunner` compiled only under `DEBUG || PROJECTM_AUTOMATION`,
  started by the environment variable `PROJECTM_AUTORUN=<mode>`.
  - The measurement build is Release with
    `SWIFT_ACTIVE_COMPILATION_CONDITIONS=PROJECTM_AUTOMATION`.
  - Confirm with `nm -U` that the shipping Release build has zero automation symbols.
  - Each mode writes a JSON report to Documents, then **exits**. A mode that keeps running
    leaves the device busy.
  - Launch-timing modes append one sample per launch and are run repeatedly. The first launch
    after install only dismisses onboarding.
- **devicectl commands** (`scripts/run_device_tests.py` wraps them all; `--dry-run` prints them,
  `--simulator <udid>` rehearses on a simulator):
  - `xcrun devicectl list devices --json-output f`: map `hardwareProperties.productType` to
    D1/D2/D3.
  - `devicectl device install app --device <id> <app>`; uninstall the same way for a fresh
    container.
  - `devicectl device process launch --device <id> --terminate-existing --environment-variables
    '{"PROJECTM_AUTORUN":"sc101"}' <bundle>`.
  - `devicectl device info files --domain-type appDataContainer --domain-identifier <bundle>
    [--subdirectory Documents] --json-output f`, then `devicectl device copy from --source
    Documents/x.json --destination ...`.
  - `devicectl device info processes` plus `device process terminate --pid` to stop the app.
  - On-device UI tests: `xcodebuild test -destination 'platform=iOS,id=<hardware UDID>'`. The
    UDID is `hardwareProperties.udid`, not the devicectl identifier.
- **Devices:** a launch fails with "Locked" when the device is locked. Ask the owner to unlock
  each device and set Auto-Lock to Never for the session.
- **Measurements:**
  - Percentage criteria need at least 200 samples; 50 picks swung by 4 points between runs.
  - Record per-sample IDs and a timing breakdown so failures can be traced.
  - Scrolling: an in-app `CADisplayLink` frame meter (on-time frames and missed refresh slots),
    shown with a launch flag and read by a UI test that swipes for 10 s.
  - Installed size: export the old and new archives with
    `thinning = <thin-for-all-variants>` and compare the "App Thinning Size Report.txt" files
    per device model.
  - Privacy: list the whole app container and compare the app's own UserDefaults domain keys
    with the allowed list. StoreKit itself writes `SKTransactionUpdatesLastChecked`, and Metal
    caches contain `.pcm` files that are not audio.
- **What cannot be automated:** purchase sheets, system pickers, Airplane Mode and the first
  microphone permission. The script stops at each with exact instructions and waits for Return.

### App Store Connect and release

- Check name availability early: "projectM" and "projectM Visualizer" were taken.
- **Before the first upload:**
  - an app icon (asset catalog);
  - `ITSAppUsesNonExemptEncryption`;
  - a privacy manifest backed by a scan of the built app (`check_privacy_manifest.py`);
  - a privacy policy URL;
  - an EULA;
  - review notes.
- **Screenshots and previews:** take screenshots from simulators at the exact sizes required.
  Previews must be silent if they have no audio, and Apple processes them slowly.
- **In-app purchases:**
  - Need the Paid Apps agreement and banking first (owner).
  - Use StoreKit 2: `Transaction.currentEntitlements` and `Transaction.updates`. Store no
    unlock flag.
  - Keep the network product request out of any launch-time critical path.
- **Uploading without Xcode's UI:** `xcodebuild archive`, then `xcodebuild -exportArchive` with an
  options plist (`method` app-store-connect, `destination` upload, `signingStyle` automatic) and
  `-allowProvisioningUpdates`. It uses the account signed in to Xcode; no credentials are typed.
- **Driving App Store Connect:** the owner must authorize it (computer use or the browser), and
  the owner signs in. Never type credentials.
- **Sandbox products:** they appear only once the Paid Apps Agreement, banking and tax are Active,
  and can take hours or more to propagate. Finish the business setup on day one, well before the
  purchase test.
  - Fetching products doesn't use the sandbox account, so an empty product list is never the
    account's fault.
  - Compare two devices on different iOS versions before suspecting the OS.
  - Here the product appeared overnight: nothing on day one for 2 hours, there the next day.
  - devicectl reaches a device in Airplane Mode only over the USB cable; "unavailable" means the
    cable is unplugged.

### Moving development to another Mac

- Keep a `SETUP.md` and an idempotent setup script from day one, and test them in a fresh clone
  (`git clone` into a temporary folder, run the script, build). A clone is the only honest list of
  what git does not carry.
- **Git does not carry:** the signing file, build output, generated projects, gclient
  dependencies, Spec Kit's `.specify/feature.json`, Claude's memory (keyed by the checkout's
  absolute path) and unpushed local branches. Copy every memory into CLAUDE.md, which does travel.
- Prebuilt binaries: download them from a green CI run (`gh run download <id> --name <artifact>`)
  to start quickly, and rebuild them on the pinned Xcode before a store upload.
- The owner signs in again on the new Mac: Xcode account, `gh`, the browser's App Store Connect
  session, and device pairing (trust prompt on each device).

### Performance lessons from feature 002

- Readiness means what the user needs: browsing needed the local entitlement, not the price. The
  network product request moved off the path.
- Run independent startup work in parallel (`async let`).
- Write build-time data already in display order: Swift's sort is a timsort, so already-sorted
  input costs about one comparison per item. Index load on D1 went from 157 ms to 106 ms.
- Engine-heavy work (shader compiles on a preset's first frame) dominates preset switch times.
  Measure the load and the first frame separately, with realistic gaps between switches.
- ANGLE on Metal creates pipelines synchronously on first draw. To hide that:
  1. Choose the next picks in advance (keep Random uniform and never a repeat).
  2. Render them once on a background thread with its own unshared EGL context and engine, into
     a target of the window's pixel format.
  3. Metal's caches then make the visible switch cheap: the median switch fell from 191 ms to
     about 105 ms.
  4. Start the warm-up only after the switch's blend (2.5 s later). Warming immediately cut D1's
     frame rate from 43 to 29 fps in the 3 s after each switch. Delayed, it costs nothing:
     53.5 fps with it, 51.1 without.
  5. Always measure the frame-rate cost of background GPU work, and use a realistic gap between
     switches: 0.3 s gaps made SC-104 look like a failure.
- Script device runs to survive locks: devicectl reports "Locked" only in its `--json-output`, so
  retry launches for a while and tell the owner to set Auto-Lock to Never.
