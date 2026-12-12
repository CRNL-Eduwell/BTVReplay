# BTVReplay (BrainTV Replay) — Claude Code Instructions

Unity desktop app for synchronized replay of intracranial EEG (SEEG) + patient video for
epilepsy monitoring review (CHUV). Loads patient databases, draws EEG traces, renders a 3D
brain (MNI or patient meshes) with electrode activity, computes time-frequency maps and
correlations, all synchronized to a video clock.

This file covers **how to work in this repo**. Product documentation (what BTVReplay and its live
sibling BrainTV are, what they must do and why, specs and open work) lives in the maintainers'
knowledge hub, `BTV-knowledge-hub`, a private repository. In the maintainers' workspace this repo
sits next to it, so the hub is at `../BTV-knowledge-hub/`; start from its `AGENTS.md`. Without
access to the hub, this file and `README.md` are enough to build, test and change the code.
Because this repository is public and the hub is not, nothing from the hub that is internal, and
nothing patient-identifying, goes into this repo's commits, PRs, docs or fixtures.

- Unity **6.4 (6000.4.10f1)**, C#, uGUI 2.0 (no UI Toolkit, no TMP usage). Upgraded from
  2021.3.16f1 in June 2026.
- Single scene: `Assets/_main.unity`, YAML (Force Text serialization since June 2026).
- No asmdefs. Edit-mode tests live in `Assets/Scripts/Editor/Tests/` (run via the Unity Test
  Runner or headless, see *Building, testing and opening a pull request*); with no asmdefs they compile into
  the predefined `Assembly-CSharp-Editor`. There is no CI gate and no play-mode coverage.
- Comments and commit messages are a French/English mix; UI strings English.

## Layout

- `Assets/Scripts/Data/` — persistence: subject DBs (`.txt`→`.dbtv`→`.dbtv2` JSON, migration
  chain in `Data/Factory/SubjectsFactory.cs`), EEG file infos (Elan/Micromed/BrainVision/EDF),
  workspaces, events (`.pos`/`.btv`), protocols (`.prov`). EEG samples stay on disk:
  `Data/IEegDataContainer.cs` reads a file's header, events and notes through `EEGFormat`
  (`Data/Files/EEG/File.cs`), then hands a `NativeRangeSampleSource` (range reads over a
  `SafeHandle`) to the `BtvProgram` that owns it. Every consumer reads through `ISampleSource`:
  montages are `DerivedSampleSource`s over their base file's channels, audio is an
  `InMemorySampleSource`, and each file and montage has a `BlockCache` filled on a worker.
  `Session.Dispose` closes the sources.
- `Assets/Scripts/Services/` — `Session.Current` owns mutable state for the loaded patient;
  existing static services are compatibility facades over it (`EegFileService` with 6 EEG
  slots, `EventsService`, `TracesService`, `AnatomicalDataService`, `VideoService`, etc.).
  `CalculationManager` handles FFT/STFT/correlation, `SubjectLoaderService` orchestrates loads,
  and `SubjectRepository` owns DB load/save + `*BU` backup. A patient switch replaces and
  disposes the Session in `SubjectLoaderService` before loading the replacement scene;
  `ApplicationState.ResetAllServices()` then initializes state and publishes UI resets. Runtime
  modules receive that same Session through toolbar initialization, the `BTV3DModule` composition
  root, or `LoaderMessage.PatientSession`. Modules treat Session as an opaque lifetime identity:
  use explicit-session service APIs rather than reading its internal patient-state properties.
  Edit-mode source gates enforce both rules without runtime exceptions.
- `Assets/Scripts/Messenger/` — typed pub/sub singleton. One handler per (recipient,
  MessageContext enum); messages carry typed `TaskToExecute` enum op-codes. Register in
  Awake/Start, Unregister in OnDestroy. Dispatch is registration-order, allocation-free,
  per-handler exception-isolated; duplicate registrations are rejected with a console error.
- `Assets/Scripts/Brain/` — runtime meshes from `.tri`/`.gii`, electrode spheres (`Site`),
  rendered by a dedicated camera at x=-10000 into a RenderTexture shown via `BrainWarden`.
- `Assets/Scripts/Traces/` — LineRenderer-based EEG traces, full redraw on every video tick from
  the block cache; a window still loading keeps the previous frame, dimmed.
- `Assets/Scripts/VideoPlayer/` — `IVideoPlayer`: `UnityVideoPlayer` (default),
  `GhostVideoPlayer` (fake clock when no video). **The video clock is the master**:
  `CustomVideoPlayer.Update` broadcasts time every frame; all modules redraw from it.
  (`VideoService` additionally drives a system-installed VLC executable for audio
  extraction/recording — an external-tool dependency, not a bundled library.)
- `Assets/Scripts/UI/` — toolbar system (`ToolbarSelector` → `Toolbar` subclasses → `Tool`
  components), windows spawned by name via `Tools/WindowsManager.cs`, dock/drag system in
  `Assets/Scripts/Tools/Window/`. Parts vendored from HiBoP (virtualized list, tooltips,
  resizable-grid handlers) and Unity UI Extensions (`RangeSlider`), credited in
  `THIRD-PARTY-NOTICES.md`.
- `Assets/Plugins/` — per-platform natives: in-house `EEGFormat`, `BTVReplayLibraryC++`,
  `AudioFormat`, `Framework` (FFTW and, on macOS, libomp linked in statically; built by the
  Framework repo's `native.yml`; ships `libgomp.so` on Linux), plus the MSVC runtime and `vcomp140`
  on Windows. Layout is honest:
  `Windows-x86_64/`, `Linux-x86_64/`, `macOS-arm64/` (no Intel-Mac libs exist), `Managed/`
  (Json.NET). Each native's .meta enables only its own platform + matching editor OS.
- `Assets/Config/` — atlases, MNI meshes, sounds, `.prov` protocols, and test patient bases in
  `PatientBase/` (contain machine-absolute paths; treat as fixtures, never real patient data).
- `Assets/Scripts/Editor/BTVReplayBuilderWindow.cs` — build menu (Win/Linux/macOS-arm64);
  copies `Assets/Config` next to the build. The user picks the output folder; the window remembers
  it in EditorPrefs (default `<project>/Builds/`).

## Gotchas

- **Data safety**: the patient base, events, preferences, workspaces and montages are written
  through `AtomicFile`, the base's `*BU` backup is taken before the write, readers throw instead
  of substituting empty data, and a file that failed to load refuses to be saved
  (`DataSafetyTests`, `DataFileSafetyTests`). Keep it that way: never "fix" a load failure by
  saving over the input file. Nothing guards against two machines writing one shared base. The
  history is in `Docs/code-review-2026-06.md` §1.2–1.3, §2.
- DB JSON uses Json.NET `TypeNameHandling.Auto` — class/namespace renames in
  `Data/EegFileInfo/` **break existing .dbtv2 files** (they embed `Assembly-CSharp` type names).
- Any change to serialization settings, converters or persisted types needs a round-trip test on a
  file written by the previous version before merging: load it, save it, reload it, compare. The
  June 2026 JSON hardening dropped the Unity struct converters, and old workspaces silently
  loaded as defaults until the September fix, because no such test existed.
- Number parsing/writing is culture-sensitive in places (fr locale bugs historically);
  target `CultureInfo.InvariantCulture` for all new persistence code.
- Threading: background work uses async/await — gather inputs on the main thread, compute in
  `Task.Run` returning a result, publish after the `await` (the continuation resumes on the
  Unity main thread). Capture `Session.Current` before starting patient-specific work and
  require `Session.IsCurrent(capturedSession)` before publishing. Never mutate session state
  from inside a `Task.Run` worker; report progress via `IProgress` (see `LoadingManager.Load`).
- Sample reads: on the main thread, read samples only through `BtvChannel.TryReadWindow` /
  `TryGetSample` (the block cache; false while a block is loading, so keep the previous frame).
  `ReadWindow`, `MinMax` and `ISampleSource.ReadRange` block on disk I/O, which can take seconds on
  a network share; call them inside `Task.Run` (`OverviewBaseline` is the pattern for a value the
  UI waits on: start the read, keep drawing, redraw when it lands).
- Messenger: one handler per (recipient, context) — a duplicate registration is rejected and
  logged as an error; always pair Register/Unregister with the **same** context.
- Many GameObject lookups are by scene-object name string (`GameObject.Find`) — renaming
  scene objects breaks runtime behavior.
- Never add `using UnityEditor;` to runtime scripts without an `#if UNITY_EDITOR` guard —
  it breaks standalone player builds (a whole batch of these was removed in phase 0).
- **Logging**: use `BtvLog.Log(...)` for informational logs (it's `[Conditional]` — compiled
  out of release builds, kept in editor/dev). Keep `Debug.LogWarning/LogError/LogException`
  for things that must always be visible. A caught exception the user has already been shown
  goes through `BtvLog.Handled`: `LogException` opens the bug reporter.
- Vendored code: anything copied from another project gets an entry in `THIRD-PARTY-NOTICES.md`
  (origin, licence, text) and a credit line at the top of each adapted file. `ThirdPartyNoticesTests`
  fails when a listed file is missing or uncredited, or when a folder under `Assets/Tools/` or a
  plugin binary is not named there.
- Before deleting a MonoBehaviour script, GUID-check scenes and prefabs and remove its serialized
  components in the same change; edit-mode coverage verifies retained legacy prefabs have no
  missing scripts.

## Git & GitHub rules

- **No Co-Authored-By** in commit messages, and **no "Generated with Claude Code" / tool
  attribution** in commit messages or PR bodies.
- **PR/branch target**: work happens on feature branches off `develop`; PRs target `develop`.
  `master` is the release branch, only updated by merging `develop` (historical flow of this
  repo, kept as-is).
- **Commit style**: `type: short description` (e.g. `feat:`, `fix:`, `docs:`, `chore:`,
  `refactor:`, `build:`, `perf:`).

## Building, testing and opening a pull request

These steps need only this repository and the Unity editor named in `ProjectSettings/ProjectVersion.txt`.

- **Build**: open the project in Unity Hub, then use the build menu (`Assets/Scripts/Editor/BTVReplayBuilderWindow.cs`). CI builds the release players with `.github/workflows/build.yml`; `.github/workflows/README.md` explains it.
- **Test**: run the edit-mode suite in the Unity Test Runner, or headless with the editor closed on that checkout (exit code 0 means every test passed, 2 means at least one failed, anything else means the run did not complete, so read the log):

  ```sh
  <Unity editor binary> -batchmode -nographics -projectPath . \
    -runTests -testPlatform EditMode -testResults editmode-results.xml -logFile unity.log
  ```

  There is no play-mode coverage, so also try the change in the editor against the test bases in `Assets/Config/PatientBase/`.
- **Open a pull request** from a feature branch against `develop`. Title it `type: short description`. In the body, say what the change does and why, name the old behaviour it fixes, list any tests added with the full-suite total, and describe what you tried in the editor (or say that a docs-only change needs no editor check). No tool attribution, and never anything patient-identifying.

## Current modernization effort

Full review with file:line findings: `Docs/code-review-2026-06.md`.
Plan (phased): security triage → repo hygiene → data-safety fixes → Unity LTS upgrade →
perf/architecture cleanup → tests. Keep changes incremental; edit-mode tests now cover parts
of the data/services layer (`Assets/Scripts/Editor/Tests/`) but there's no CI gate and no
play-mode coverage, so also verify in-editor with the test bases in `Assets/Config/PatientBase/`
after each step.
