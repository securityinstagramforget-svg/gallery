# Feature registry

This registry describes the behavior discovered in Shield AI Gallery. The generated inventory records every Java source file, manifest component, resource, asset, test file, and inferred project source edge. Regenerate it from the current tree and update the matching feature entry when behavior changes.

| Feature | Entry points and contracts | Scope and data | State |
|---|---|---|---|
| App shell and permissions | Splash, Onboarding, Main and Collections | Home, Photos, Albums, Search, device permissions, selected media access, responsive layouts, shared dark translucent glass theme, viewer controls and navigation | Existing production paths |
| Gallery and viewers | Photos, Album Details, photo and video viewers | MediaStore and granted folders, stacked view, zoom, playback, progress, favorites, rename including emoji, sharing and safe edits | Existing production paths |
| Organize and share | Album creation, folder access, selection menus, sharing UI | DCIM albums, move and copy, batch actions, share intents, external share targets | Existing production paths |
| Search and labels | Search screen, GallerySearchEntry, SmartLabelRepository | Filename, emoji, custom name, aliases, tags, dates, categories, AI indicators, suggestions, filters and saved labels | Existing production paths |
| Image and video authenticity | AI Scan and viewer reports, ForensicImageDetector, ForensicVideoDetector | Metadata, provenance signals, pixel and temporal evidence, offline inference, square-crop inference and high-precision trained three-view review, resumable background scan, versioned likely-only AI results, dates and failed-image records, confidence settings and saved results in authenticity.db | Existing production paths. Probabilistic results |
| Library scanning | AnalysisScheduler, LibraryScanWorker, UnifiedScan | MediaStore watcher, resumable cache, shared photo decoding, manual and background scans, notifications | Existing production paths |
| People | People and detail screens, PeopleDatabase and face inference | Human-only offline grouping, genuine-photo and document screening, encrypted embeddings, 15 ranked visible groups, saved identity archive, manual corrections and story previews | Pet scan retired; legacy database records retained |
| Duplicate Cleaner | Duplicate Cleaner and comparison screens, DuplicateScanScheduler | Local similarity, grouping, ignore recommendations, scan history, compare and guarded trash | Existing production paths |
| OCR | OCR settings, language setup and results screens, OCRManager and AssistantOcr | English/Hindi packs, selected regions, copy/export, OCR link checking and text searchable by assistant | Existing production paths |
| Photo Assistant | Assistant screen, Chat and search shortcuts, ChatRouter and SmartLabelDatabase | Local index, visual tags, OCR, FTS, similarity, chat history, device speech services, navigation to people and gallery actions | Existing production paths. Speech depends on device services |
| Private Vault and app lock | Vault, Lock, EyeLock, UnifiedAuthManager and VaultStore | PIN/biometric gates, encrypted media, session and delete authentication, secure settings and app integrity checks | Existing production paths |
| Recycle bin | Trash and gallery delete flows, RecycleBinCleanupScheduler | Restore, permanent deletion confirmation, periodic cleanup | Existing production paths |
| Dynamic wallpaper | Wallpaper picker, service, worker and home/lock widgets | Selected media, wallpaper fit and rotation, persistence and widget navigation | Existing production paths |
| Distribution and support | App shortcuts, privacy-policy screen and Play Store helper | Update/display information, hosted policy link and distribution metadata | Existing source and configuration |
| Labs and compatibility | detector_lab, ocr_lab, legacy analysis records and compatibility helpers | Offline experiments, benchmark runners, legacy schema retention and API-level handling | Mixed. Research tools and persisted legacy schemas are retained without claiming runtime availability |

| Auto Enhance | Photo viewer toolbar, AutoEnhanceDialog, AutoEnhanceEngine, AutoEnhanceExporter | Adaptive offline preview with intensity, comparison, undo and full-resolution copy or confirmed original export | New viewer entry point using shared photo processor |

See [the generated inventory](docs/FEATURE_INVENTORY.generated.md) for exact paths and [the original inventory](docs/BASELINE_FEATURE_INVENTORY.md) for the pre-migration source and package map. See [verification and rollback](ARCHITECTURE.md) for checks run and known limits.




