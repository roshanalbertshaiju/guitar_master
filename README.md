# Guitar Master

Scaffold for an AI guitar-coaching app. Started as a **base only** —
folder structure, dependencies, navigable stub screens, clearly-marked
seams — and has been filled in module by module. Every module now has a
real implementation (see "Known gaps / TODOs per module" below for exact
caveats and what's still rough); the main thing left is UI polish — see
"What's left" at the bottom.

## Project structure

```
lib/
  app/                    Root MaterialApp widget (app.dart)
  audio_capture/          Mic input, behind an AudioCaptureService interface
  pitch_detection/        Hz estimation from raw audio, behind a PitchDetector interface
  note_mapping/           Hz <-> note name/octave, note <-> string/fret (NoteMapper)
  storage/                Local persistence for accuracy tracking (Hive-backed)
  state/                  Riverpod providers wiring the above together
    audio_pipeline_config.dart        Shared sample-rate/window-size constants
    listen_identify_controller.dart   Listen & Identify's mic->pitch->note pipeline
    quiz_controller.dart              Quiz Me's question/answer/scoring pipeline
  ui/
    screens/
      home/                Home screen (links to both modes)
      listen_identify/     "Listen & Identify" mode screen — wired end-to-end
      quiz/                "Quiz Me" mode screen — wired end-to-end
    widgets/               Shared/reusable widgets (empty for now)
  main.dart                Entry point (ProviderScope + runApp, Hive.initFlutter())
test/
  widget_test.dart          Smoke test: app boots, both mode buttons present
```

**Why this split:** each top-level module under `lib/` is a layer that can
be built out independently and tested in isolation — `pitch_detection`
doesn't know `audio_capture` exists beyond "a list of samples," and
`note_mapping` is pure logic with no Flutter/audio dependencies at all
(it's plain Dart — easy to unit test without a widget test harness). The
`state/` layer is the only place that wires concrete implementations
together, via Riverpod providers, so swapping any one module's
implementation later doesn't ripple into UI code.

## Packages chosen (and why)

| Purpose | Package | Why |
|---|---|---|
| Mic capture | [`record`](https://pub.dev/packages/record) | Actively maintained, stream-based API purpose-built for recording (incl. raw PCM streaming, which pitch detection needs), smaller surface than `flutter_sound`. Chosen over `flutter_sound` after you confirmed this tradeoff. |
| Audio playback | [`just_audio`](https://pub.dev/packages/just_audio) | Well-maintained, widely used, good gapless/streaming support — will be used later for reference-tone generation (e.g. playing a target note in Quiz Me). Not wired up yet. |
| Local storage | [`hive`](https://pub.dev/packages/hive) + [`hive_flutter`](https://pub.dev/packages/hive_flutter) | Accuracy tracking means storing a growing list of attempt records (timestamp, expected/detected note, correctness) — a better fit for Hive's lightweight NoSQL box model than flat key-value `shared_preferences`. Kept schema-free for now (Map-based box, see `storage/storage_service.dart`) to avoid pulling in `hive_generator`/`build_runner` codegen until it's actually worth it. |
| State management | [`flutter_riverpod`](https://pub.dev/packages/flutter_riverpod) | Chosen over Provider/Bloc (you confirmed). Compile-safe DI without `BuildContext`, straightforward to override providers with fakes in tests (e.g. a scripted `PitchDetector`), and its `Stream`/`AsyncNotifier` providers fit a mic → pitch → note pipeline naturally. |
| (support) | `path_provider` | Added alongside Hive — typically needed to resolve a writable directory for `Hive.initFlutter()` on some platforms. Not wired up yet. |

## Pitch detection: what was evaluated, and what's implemented

`pitch_detection/pitch_detector.dart` defines the `PitchDetector`
interface. `pitch_detection/yin_pitch_detector.dart` implements it with a
**hand-rolled, pure-Dart port of the YIN algorithm** (de Cheveigné &
Kawahara, 2002) — difference function → cumulative mean normalized
difference → absolute threshold → parabolic interpolation for sub-sample
lag precision. This was the confirmed choice over the alternatives
evaluated:

- **A pub.dev package** (e.g.
  [`pitch_detector_dart`](https://pub.dev/packages/pitch_detector_dart))
  — fastest to integrate, but these are generally thin, low-activity,
  single-maintainer packages (sparse releases; check current activity
  before trusting one long-term). Passed on this for the MVP in favor of
  owning the algorithm directly.
- **Native platform-channel approach** (e.g. wrapping
  [Aubio](https://aubio.org/) via platform channels, or Android's/iOS's
  own DSP APIs) — best accuracy/latency, but real implementation cost:
  separate native code per platform, harder to maintain and test. Ruled
  too large a lift for this build-out pace; revisit if the pure-Dart
  version's real-world accuracy doesn't hold up.

**Real-device validation status:** unit tests only cover synthetic sine
waves (`yin_pitch_detector_test.dart` — all open strings + fret-5 A4,
within 1%). On an actual phone with a real guitar, all six open strings
(E2/A2/D3/G3/B3/E4), fretted notes, and Quiz Me's answer-detection all
correctly identified what was played — the full
capture→detect→map→score→log pipeline works end-to-end on at least one
real device/guitar/mic combination, not just in unit tests. **Still
unvalidated:** sustained-note behavior under varied playing dynamics
(vibrato, palm muting, pick vs. finger attack) beyond what the
miss-hysteresis smoothing in `listen_identify_controller.dart` already
covers, and behavior under different hardware/background noise/guitars.
Because `PitchDetector` stays an interface, a native implementation is
still a drop-in swap later if pure-Dart
accuracy doesn't hold up outside this
validated range (see `state/providers.dart`'s `pitchDetectorProvider`).

## Known gaps / TODOs per module

- **`audio_capture/audio_capture_service.dart`** — implemented.
  `hasPermission`/`startCapture`/`stopCapture`/`dispose` are wired to a
  real `record` `AudioRecorder`, streaming mono PCM16 at a configurable
  sample rate and converting it to normalized `-1.0..1.0` doubles
  (`pcm16BytesToNormalizedSamples`, unit tested). Mic permission is
  declared in `AndroidManifest.xml` (`RECORD_AUDIO`) and `Info.plist`
  (`NSMicrophoneUsageDescription`).
- **`pitch_detection/yin_pitch_detector.dart`** — implemented (see
  above). Real YIN algorithm, unit tested against synthetic sine waves
  for all standard-tuning open strings + fret-5 A4, silence rejection,
  short-buffer handling, and invalid-input errors. **Not yet validated
  against real guitar audio or on-device performance** — treat as a
  first pass to retune once real signal is available.
- **`note_mapping/note_mapper.dart`** — implemented. `frequencyToNote`,
  `noteToFrequency`, `stringFretToNote`, `suggestPositionsForNote`, and
  `formatNoteName` all have real logic and unit test coverage against
  known reference points (open strings, A4=440Hz, octave-boundary
  cases). Only frets 0-5 in standard tuning are in scope for this MVP
  (see doc comment at the top of the file for the full tuning table and
  why the fret range is capped).
- **`storage/storage_service.dart`** + **`accuracy_record.dart`** —
  implemented. `HiveStorageService` opens a single `accuracy_records`
  box and implements `init`/`saveRecord`/`getAllRecords`/
  `clearAllRecords` against it; `AccuracyRecord` has hand-rolled
  `toMap`/`fromMap` (no `hive_generator`/`build_runner` codegen needed —
  see the file's doc comment for why). Global `Hive.initFlutter()` lives
  in `main.dart` (must run once, before any box opens), so
  `HiveStorageService` itself only opens its box and stays testable with
  plain `Hive.init(tempDir)` — no platform channel needed (see
  `storage_service_test.dart`). Calling any method before `init()`
  throws a clear `StateError` rather than silently no-op'ing.
  Quiz Me now calls `saveRecord` on every answer (see
  `quiz_controller.dart` below). Listen & Identify still doesn't log
  anything — there's no "was this correct" concept there, just live
  identification, so nothing to log against.
- **`state/providers.dart`** — service providers wire real
  implementations. `storageServiceProvider` is a `FutureProvider` (not
  plain `Provider`) since opening the Hive box is itself async — see the
  provider's doc comment.
- **`state/audio_pipeline_config.dart`** — the sample rate and
  pitch-detection analysis-window size are shared constants here rather
  than duplicated between `listen_identify_controller.dart` and
  `quiz_controller.dart`, which both need the same values.
- **`state/listen_identify_controller.dart`** — implemented. Owns the
  full pipeline for the Listen & Identify screen: permission check →
  `AudioCaptureService.startCapture` → buffers incoming samples into
  fixed-size analysis windows (~93ms each at 44.1kHz) → runs each window
  through `YinPitchDetector` → maps a detected frequency to a note via
  `NoteMapper` → exposes it all as `ListenIdentifyState` (listening
  state, formatted note label, raw Hz, cents offset, confidence,
  permission-denied/error states). `.autoDispose`d so the mic stream
  stops when the screen isn't being watched. Unit tested with scripted
  fakes for both services (no real mic/audio needed) covering the
  permission-denied path, note detection, silence, sub-window buffering,
  stream errors, and stop/cleanup.
- **`state/quiz_controller.dart`** — implemented. Owns the full Quiz Me
  pipeline: picks a random target note (via `NoteMapper.stringFretToNote`
  on a random string/fret 0-5, then discards the position — a question
  only ever targets a *note*, since pitch detection can tell what pitch
  was played but not which physical string, so a specific-position
  question wouldn't be verifiable from audio alone; see the file's doc
  comment) → same capture/detection pipeline as Listen & Identify →
  compares the detected note to the target → updates score → logs an
  `AccuracyRecord` via `storageServiceProvider`. A storage failure
  surfaces via `QuizState.errorMessage` without discarding the
  already-computed right/wrong result. `.autoDispose`d like the listen
  controller. Unit tested with scripted fakes for all three dependencies
  (audio, pitch detector, storage) covering permission-denied, a correct
  answer (scored + saved), a wrong answer (scored + saved), a storage
  failure, `nextQuestion` preserving score, and `stopQuiz` resetting it.
- **UI screens** — **both Listen & Identify and Quiz Me are wired
  end-to-end.** Both screens' current UI is intentionally
  minimal/debug-ish (see `TODO`s in each screen file) and due for a real
  design pass — none of the pipeline wiring depends on that. Home screen
  navigation is real and working.

## What's left

Every module has a real implementation now, and the full pipeline is
validated end-to-end on a real device (open strings, fretted notes, and
Quiz Me's answer detection all correctly identified real playing — see
the pitch-detection section above). What's left is genuinely just
UI polish: both screens function end-to-end but render
bare-bones/debug-ish layouts (raw Hz/cents, plain text feedback) — see
the `TODO`s in each screen file. A real design pass is independent of
all the pipeline work above. Still worth keeping in mind: behavior under
varied playing dynamics (vibrato, palm muting), different
hardware/guitars, and background noise remains untested beyond this one
device/guitar combination.

Smaller, lower-priority gaps: no accuracy-history/stats screen reading
back what `storage` has collected; no reference-tone playback via
`just_audio` (added as a dependency, unused); Quiz Me only ever asks for
a *note*, never a specific string/fret (see `quiz_controller.dart`'s doc
comment for why); and the fret 0-5 scope is a deliberate MVP cut
documented in `note_mapper.dart`.

## Running it

```bash
flutter pub get
flutter run
```

`flutter analyze` and `flutter test` both currently pass clean against
this scaffold.
#   g u i t a r _ m a s t e r  
 