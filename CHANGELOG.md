# Changelog

> 中文版：[zh/CHANGELOG.md](zh/CHANGELOG.md)

## 2026-12-15 — v1.2 fourteen-run dataset, cross-over test, 0x8000, GitHub research

- Expanded the analyzable crash matrix from 9 to 14 dumps; all 14 have the same signature.
- Added a six-run Instant Replay ON/OFF cross-over test: 3/6 crashes overall; ON 2/3, OFF 1/3. No evidence that Instant Replay is a necessary or sufficient factor.
- Added an explanation of `Unhandled Exception: 0x00008000` as Unreal Engine's `ReportGPUCrash` wrapper.
- Added GitHub/open-source research references: Sentry Teapot, unreal-tower, NVIDIA Aftermath samples, slang-rhi, Streamline, and FidelityFX.
- No game, company, or application-specific identifiers were added.

## 2026-12-14 — v1.1 findings reconciliation

- Clarified that `UE4 generic plugin` is a normal Unreal-family NGX generic slot label, not evidence that the engine is UE4 or that the integration was tampered with.
- Documented the old generic slot as a compatibility clue rather than a bug indicator.
- Explained why `.nvdbg` is absent for `[NVIDIA Internal]` shaders: internal shaders are skipped during shader-info collection.
- Added a public-search comparability note: `compute_01` is a fallback label, so matching labels do not imply the same failure.
- No game, company, or application-specific identifiers were added.

## 2026-12-14 — v1.0 public generic case study

- Initial public, sanitized release.
- Added generic crash signature, 9-run GPC/TPC/PC matrix, AA/upscaler matrix, cache/saved-data tests, internal-shader stop-pattern analysis, UE4 generic plugin note, and public research references.
- Removed all game/product/company identifiers, build numbers, AppIDs, CrashGUIDs, install paths, personal data, raw dumps, logs, minidumps, registry snapshots, and security-component details.
- Added disclaimer, security policy, publication notes, and license.
