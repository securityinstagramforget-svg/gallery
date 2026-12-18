# Android regression checklist

- Record the baseline and run the same available checks after each related set of changes.
- Run `./gradlew verifyAndroidArchitecture` for project edges, module unit tests, lint and the debug APK and test APK. Use `gradlew.bat` on Windows.
- Refresh and check `python scripts/feature_registry.py` and `python scripts/feature_registry.py --check` after source, manifest or resource changes.
- On an isolated emulator or test phone, exercise onboarding, full and selected media permissions, Home, Albums, Collections, search by filename and emoji, and filters.
- Exercise image and video viewer navigation, zoom/playback, edit/export, favorites, share, folders, batch actions, trash and restore.
- Run offline AI scan, verify image/video results and restart behavior, and test a repeat scan with no changed media. Check OCR, link checking, assistant search and the device-dependent voice path.
- Check People & Pets scanning, settings, grouping, naming and an existing database upgrade. Check duplicate detection, review and safe trash.
- Check PIN/biometric gates, Private Vault import and restore, app integrity handling, and wallpaper setup, wallpaper scheduling and widgets. Use disposable fixtures for destructive flows.
- Run existing instrumentation on a matching test target. Some fixtures require a disposable `.scancheck` package, and benchmark runners require their corresponding Gradle properties and assets.
- Test release APK install and launch, and an update from the prior supported build when signatures and an upgrade fixture are available. Verify the resulting APK signature locally.
- For touched hot paths, compare representative cold/warm runs and large libraries. Record unverified behaviors, unavailable hardware or OEM services, and what the numbers actually measure.
