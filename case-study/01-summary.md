# 01 — Summary

> 中文：[中文版](../zh/case-study/01-summary.md)

## Environment

- GPU: NVIDIA GeForce RTX 2060 (TU106-A), 6 GB
- Driver: NVIDIA 621.47
- OS: Windows 10 19045
- Engine: UE5.5.4 shipping build
- Graphics API: D3D12
- Capture: engine's Aftermath integration (`-nvaftermath -nvaftermathall`)

No game title, publisher, build number, application ID, or CrashGUID is included.

## What was observed

A reproducible GPU hang occurred in the lobby. The crash signature remained stable across sessions:

- `CrashType=GPUCrash`
- `Device state=Hung`
- `Engine reset=true`
- `DREDHasPageFaultData=false`
- no `.nvdbg` (expected for an internal shader)
- `compute_01` / `[NVIDIA Internal]`

## What was tested

1. NVIDIA `.nvph` shader cache clear;
2. DLSS / FSR / TSR / TAA / FXAA / XeSS 2 / No AA matrix;
3. game saved-data reset;
4. driver clean install;
5. NVIDIA App / Overlay / Nsight process isolation;
6. power-management and display-mode A/B;
7. repeated crash collection for GPC/TPC/PC distribution.

## Results

- Cache clear, saved-data reset and all AA/upscaler modes did not remove the crash.
- The crash still occurred with NVIDIA App, Overlay and Nsight all at zero processes.
- A clean driver install temporarily changed behavior (30+ minutes stable), but the same crash returned later at 100–132 seconds.
- A six-run Instant Replay ON/OFF cross-over reproduced 3/6 crashes with the same signature; Instant Replay is not a necessary or sufficient factor.
- 14/14 analyzable crashes were localized to **GPC 2 / TPC 3**, with `0xe10` fixed.
- The stop pattern is consistent with a TPC-local synchronization wait / stop pattern, but the instruction at `0xe10` is unknown without shader symbols.

## Current status

The missing `.nvdbg` is consistent with Aftermath's internal-shader path: internal shaders are skipped during shader-info collection, so there is no hash/location to embed. This is not simply a missing-symbols problem.

The next step is a vendor-side mapping of `0xe10` or a development-build capture, not another player-side setting change.
