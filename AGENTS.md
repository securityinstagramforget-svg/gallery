# Project change rules

- Strictly preserve every existing user-facing feature. Do not remove, disable, or replace a feature while fixing or adding another one.
- Prefer additive, backward-compatible fixes and keep existing flows working.
- Before delivery, compile and run Android lint. Mention any limitation honestly instead of presenting an unavailable detector or service as working....
- After app changes, build and verify an installable APK and link it in the handoff. Follow the user's instructions for signing and release builds.

## Architecture and feature verification

- Treat [FEATURE_PROTECTION_POLICY.md](FEATURE_PROTECTION_POLICY.md) as the project default. An explicit user request authorizes changes to the named scope.
- Consult [ARCHITECTURE.md](ARCHITECTURE.md) and the current source before choosing module boundaries. Keep app navigation and cross-feature orchestration in the composition layer. Add a module when it has an independent responsibility and a clear dependency direction.
- Update [FEATURE_REGISTRY.md](FEATURE_REGISTRY.md) and regenerate the source inventory with `python scripts/feature_registry.py` for changes to features, components, assets, or tests.
- Use [REGRESSION_TEST_CHECKLIST.md](REGRESSION_TEST_CHECKLIST.md) for verification. Report unrun checks plainly. Preserve unrelated user changes and keep signing credentials out of inventories and checkpoints.
