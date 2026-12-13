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
- no `.nvdbg`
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
- 9/9 analyzable crashes were localized to **GPC 2 / TPC 3**, with `0xe10` fixed.
- The stop pattern is consistent with a TPC-local synchronization wait / stop pattern, but the instruction at `0xe10` is unknown without shader symbols.

## Current status

The issue needs internal shader symbols or a vendor-side capture to identify the instruction at `0xe10`. No further player-side setting changes are recommended.
