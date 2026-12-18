# Truepic Gallery – Phase 5 to Phase 10 Report

## Scope and architecture decision

The project remains a Java + XML MVVM Android application with one `app` Gradle module. The existing code is already separated by stable package boundaries (`core`, `media`, `security`, `analysis`, `ocr`, `filesecurity`, `labels`, `duplicate`, `repositories`, `fragments`, and `viewmodels`). A Gradle multi-module split was not introduced because the feature activities, resources, Room databases, and existing navigation are still coupled to the app module; splitting them now would create circular dependencies and migration risk without reducing the shipped dependency graph.

## Phase 5 – Modular architecture

- Centralized all app dependency versions in `gradle/libs.versions.toml`.
- Removed unused Compose/Kotlin catalog entries that were not part of this Java/XML build.
- Kept existing package boundaries and application ID/branding unchanged.
- Preserved Room migrations, WorkManager workers, R8 rules, signing configuration, and build variants.
- Shared concurrency is provided by `core.concurrent.AppExecutors`.

## Phase 6 – AI/OCR assets

- The LiteRT model is already loaded lazily from `VisualAiModel`; application startup does not initialize it.
- The model asset is `24,450,168` bytes. It remains bundled because no verified replacement/quantization accuracy report is available; removing it would disable the existing offline AI feature.
- `VisualAiModel.release()` is called under Android memory pressure through `Application.onTrimMemory`.
- OCR language packs remain user-controlled, HTTPS-only, checksum-verified, resumable downloads in app-private storage.
- No arbitrary downloaded code is executed.

## Phase 7 – Offline security

- Added `OfflineMediaScanner` using the existing signature and hash engine.
- Checks are bounded and streaming: magic bytes, supported media type, declared MIME mismatch, SHA-256, and verified signature definitions.
- Statuses are `SAFE`, `SUSPICIOUS`, `MALICIOUS`, or `UNKNOWN`; EICAR is explicitly a harmless test finding.
- The scanner never modifies, extracts, executes, or deletes source media.
- The scanner reports limitations and does not claim system-wide antivirus or zero-day protection.

## Phase 8 – Privacy and hardening audit

- Core data remains local: Room, SharedPreferences, Android Keystore, and app-private vault files.
- Vault uses AES-GCM with an Android Keystore key; lock codes use salted PBKDF2 verifiers.
- Backup is disabled and vault/security databases are excluded from backup rules.
- Activities are non-exported except the launcher; cleartext network traffic is disabled in release configuration.
- Existing HTTPS model/definition downloads remain checksum/signature verified.
- No Firebase, analytics, advertising SDK, cloud database, or private-photo upload was added.

## Phase 9 – Performance

- Existing pagination, lazy loading, Glide thumbnail sizing, incremental MediaStore scanning, metadata-aware fingerprints, and shared executors are preserved.
- AI/OCR/video work remains off the UI thread; WorkManager remains the durable owner for persistent analysis/scanning.
- No full-resolution bitmap is used for gallery thumbnails.

## Phase 10 – Release

- Release signing, R8/resource shrinking, target SDK 36, and existing application ID are preserved.
- Final release APK: `78,802,634` bytes (`app/build/outputs/apk/release/app-release.apk`).
- Final release AAB: `50,500,543` bytes (`app/build/outputs/bundle/release/app-release.aab`).
- Previous recorded APK baseline: `78,802,640` bytes; previous recorded AAB baseline: `50,478,701` bytes. The catalog and scanner changes did not produce a meaningful APK reduction; the AAB variation is build/resource metadata and is not presented as an optimization.
- Bundled AI model: `24,450,168` bytes. OCR packs are optional downloads: English `4,113,088` bytes and Hindi `1,122,751` bytes.
- APK/AAB and runtime measurements must be read from the final device run; no profiler or physical-device result is fabricated here.

## Known limitations

- No physical Android test device or populated 1,000–100,000 item gallery was attached to this workspace, so battery, CPU, RAM, cold-start, and scroll-frame measurements remain pending.
- Offline static media scanning cannot guarantee safety against unknown decoder vulnerabilities or zero-day threats.
- Softonic/direct APK distribution cannot use Google Play dynamic delivery; the bundled AI model is therefore retained for offline feature availability.
