# Shield AI Gallery Android architecture

## Original application

The original Gradle build exposed only the :app module. It contained the Java Android client, resource sets, Room databases, WorkManager jobs and on-device inference using LiteRT, ML Kit and Tesseract. Package boundaries separated many responsibilities, but they did not prevent dependencies between navigation, persistence, models and workers. The original source inventory is in [docs/BASELINE_FEATURE_INVENTORY.md](docs/BASELINE_FEATURE_INVENTORY.md).

## Implemented architecture

The app is the composition layer. Two core Android libraries provide device and media primitives. Eight feature libraries own authenticity, OCR, people, duplicates, assistant data, library operations, vault persistence, and wallpaper runtime. Gradle builds standard Android libraries into a single APK, keeping on-device features available without a module download.

Activities, shared UI resources, existing routes and cross-feature orchestration stay together in the app. The unified scanner coordinates AI classification, encrypted grouping and assistant indexing over the same photo. Separating those entry points would require a separate navigation and orchestration migration. The libraries expose the existing domain interfaces, repositories and Room accessors. No app dependency is required by any library. See [module dependencies](MODULE_DEPENDENCIES.md) for the exact edges.

## Migration and preservation

1. Inventory the baseline and create a Git checkpoint independent of the workspace's absent Git metadata.
2. Move compatibility, shared media types and OCR into libraries. Restore the app's original AndroidX dependency alignment for library compilation.
3. Move authenticity, People & Pets and duplicates. Pass pet classifier output through a callback to preserve reuse without coupling pet inference to the app scanner.
4. Move the assistant index and chat data, gallery infrastructure, vault persistence and wallpaper runtime. Validate the project graph, then run the final build and regression checks.

The source comparison found all 405 baseline source-set files, including assets and tests. See [moved file map](docs/MODULAR_MIGRATION_FILES.tsv) and [current inventory](docs/FEATURE_INVENTORY.generated.md). The small source edits adapt two generated resource/config imports and two cross-module interfaces. Java package names, the application ID, manifest registrations, Room versions and migration SQL, encryption and preferences contracts, and asset lookup names retain their baseline definitions.

## Rollback

The isolated local repository at `build/modular-checkpoint.git` contains source checkpoint `ce268ea` and has no signing files or keystore contents. Keep it outside any automated build cleanup if you need a durable copy. To inspect or restore a rollback separately, run the following from the workspace in PowerShell.

```powershell
git clone --no-hardlinks build/modular-checkpoint.git ../gallery-before-modules
```

Recreate machine-local Android SDK and signing configuration in that separate checkout from the existing secure configuration. Use an APK signed by the same key to test any update. Preserve the active workspace and user media during rollback.

## Verification record

| Check | Observed result |
|---|---|
| Baseline Gradle build, tests, lint and test APK | Passed |
| Core and OCR stage | Debug and test APKs built, unit tests and lint passed |
| Authenticity, people and duplicates stage | Debug and test APKs built, unit tests passed |
| Final declared module graph | Passed the cycle and dependency-direction checks |
| Final Android build and unit tests | Debug, debug test and signed testing APKs built. 91 unit tests passed |
| Final lint | Module lint checks passed. App report has 0 errors and 635 warnings |
| Packaging preservation | APK permission sets match. All 48 asset and native library entries in the baseline debug APK match in path, content CRC, size and compression |
| Emulator instrumentation comparison | Android 16 baseline and all three migration stages had 6 passes, 2 failures and 2 guard-based skips. Both failures reproduce before migration. They are AssistantRoomTest.roomSearchAndLatency for “camera 2025” and DocumentSearchTest.evidenceAndNoiseInRealRoomFts for a Hindi Aadhaar query. |
| Signed APK smoke test | Installed as an update on Android 16 and launched from Splash to Home. Gallery thumbnails and the prior four-photo group opened successfully. |

The runtime checks cover one x86_64 emulator. Wall-clock performance across real devices, OEM-specific speech, biometrics, and physical-device wallpaper behavior need device coverage. The existing failures prevent an all-green instrumentation claim. The unchanged first-party asset bytes, Android permission set, existing Room schemas, and retained encrypted group provide bounded compatibility evidence.
## Changes beyond file moves

- The authenticity library uses its generated BuildConfig, and the wallpaper widgets use their library-generated R class.
- AnalysisRepository exposes a read-only URI query for the gallery results. PetDetectorEngine passes its current visual output through a callback owned by the scan coordinator.
- The wallpaper library declares its existing platform permission. The app APK permission set remains identical in the comparison.
- UnifiedScanTest checks all four documented FTS status tokens. Its previous assertion expected the raw detector constant even though the baseline IndexWorker already persisted search tokens. OCR, classifier and search runtime logic are untouched by this test correction.


## Disposable package checks

The final `.scancheck` APK ran the two tests skipped by the standard package. Both passed after correcting the FTS token assertion. They exercised shared AI/people/assistant indexing, face data and visual tag integration, repeat-scan cache reuse, and inclusion of an AI image and a suspected AI video in gallery results. The OCR engine itself also passed the standard emulator smoke coverage.

