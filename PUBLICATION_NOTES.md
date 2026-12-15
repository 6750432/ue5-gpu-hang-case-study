# Publication Notes / 脱敏说明

> 中文版：[zh/PUBLICATION_NOTES.md](zh/PUBLICATION_NOTES.md)

**Date: 2026-12-14**

This is the public, generic version of a private technical investigation. It is intentionally less specific than the private evidence package.

## Removed or redacted

### Game/product/company identifiers

- game title and Chinese/English product names;
- publisher, developer, platform, and security vendor names;
- build numbers, local version strings, and application IDs;
- exact install paths and developer build paths.

### Personal / machine identifiers

- names, roles, handles, and contact details of any person;
- email addresses and account identifiers;
- Windows user names, machine names, and desktop paths;
- full CrashGUIDs and stack hashes.

### Raw evidence

- `.nv-gpudmp` files;
- `CrashContext.runtime-xml`;
- game logs;
- minidumps;
- registry exports and driver-profile databases;
- shader caches and saved-game backups;
- screenshots containing desktop or personal information.

### Security-component details

- component names, versions, logs, and behavior details;
- any material that could be read as bypass, evasion, or tampering guidance.

## Kept

- the generic crash signature (`GPUCrash`, `compute_01`, `[NVIDIA Internal]`, `Device Hung`);
- GPC/TPC/PC-level active-warp observations;
- the 14/14 crash matrix, with CrashGUIDs removed;
- generic AA/upscaler test results;
- generic cache/saved-data experiment results;
- public NVIDIA/Epic/Streamline references;
- methodology and limitations.

## Why

The goal is to publish the reusable technical lesson without identifying a specific commercial product, a specific person, or a specific installation, and without publishing raw crash data or security-component details.

## Corrections

If a rights holder or reader believes something in this repository is inaccurate, improperly attributed, or should be removed, please open an issue or contact the repository owner. Reasonable correction or removal requests will be handled in good faith.
