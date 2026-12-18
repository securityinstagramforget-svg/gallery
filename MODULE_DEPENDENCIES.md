# Module dependencies

All feature libraries ship in the base APK and are available offline. Arrows indicate direct Gradle project dependencies. External dependency versions still come from the existing version catalog. Library constraints align selected transitive AndroidX and Google libraries with the baseline app graph.

| Module | Depends on | Responsibility |
|---|---|---|
| app | All core and feature libraries | Activities, fragments, styles, navigation, app lifecycle, signing, notifications, WorkManager entry points that coordinate multiple features, security prompts, cross-feature scan orchestration, and integration tests |
| core-android | No project dependencies | Android compatibility, media permissions, device capabilities and shared executors |
| core-media | No project dependencies | Media models, shared Room media entity, and EXIF-aware decode |
| feature-authenticity | core-android, core-media | Image and video forensic analysis, LiteRT model, result contracts and Room persistence |
| feature-people | core-media | Face and pet inference, encrypted embeddings, grouping logic, quality checks, grouping preferences and Room persistence |
| feature-duplicates | core-android, core-media | Duplicate worker, analysis, review data, scan history and Room persistence |
| feature-ocr | core-android | OCR processing and language packs, download and cache logic, and OCR link checking |
| feature-assistant | core-android | Local query matching, offline help, assistant/label/chat databases and search rules |
| feature-library | core-android, core-media, feature-authenticity | MediaStore/SAF retrieval, Photos paging, folders, editing primitives and scheduled trash cleanup |
| feature-vault | core-android | Vault encryption and storage, PIN stores, preferences and vault session |
| feature-wallpaper | No project dependencies | Wallpaper service, scheduling, persisted choices and widget resources |

Gallery result loading uses the read-only URI list from the authenticity repository. Pet inference passes visual model output to the scan through a synchronous callback so People & Pets does not depend on the scan coordinator. The app owns that callback and the lifetime of the shared photo. App-level authentication coordinates the activity UI and the vault library.

Run `gradlew.bat checkModuleBoundaries` to print and validate the declared Gradle edges. The check rejects cycles and feature-to-feature edges outside the documented gallery read dependency. If a later feature needs an additional edge, review the interface and update the rule and this document together.
