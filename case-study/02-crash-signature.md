# 02 — Crash Signature

> 中文：[中文版](../zh/case-study/02-crash-signature.md)

## Stable fields

Every analyzable crash in this case study shared the following fields:

| Field | Value |
|---|---|
| `CrashType` | `GPUCrash` |
| `ErrorMessage` | `GPU Crash dump Triggered` |
| `RHI.Aftermath` | `true` |
| `RHI.HasAftermathCrashDump` | `true` |
| `RHI.DRED` | `true` |
| `RHI.DREDHasBreadcrumbData` | `true` |
| `RHI.DREDHasPageFaultData` | `false` |
| Aftermath `Device state` | `Hung` |
| Aftermath `Engine reset occurred` | `true` |
| Aftermath `Adapter reset occurred` | `false` |
| Shader name | `compute_01` |
| Shader type | `Compute` (Aftermath) |
| Nsight `Shader Type` | `[NVIDIA Internal]` |
| Shader hash | `N/A` (internal shader) |
| Shader location | `N/A` (internal shader) |
| Shader size | `3,840` bytes |
| `.nvdbg` | not generated (expected) |

The engine's `PCallStackHash` was identical in every non-debug-layer crash. The exact value is withheld from this public version because it is a build-specific fingerprint. It is not a stack trace and cannot be reversed without the matching binaries and symbols.

## Nsight Active Warps

Opening a `.nv-gpudmp` offline in Nsight Graphics showed two active-warp rows:

```text
compute_01 @ 0x00000d50 | 1 warp | [NVIDIA Internal] | hash N/A | location N/A
compute_01 @ 0x00000e10 | 1 warp | [NVIDIA Internal] | hash N/A | location N/A
```

The exact variable address changes between runs; `0xe10` does not. See [`crash-pc-matrix.csv`](crash-pc-matrix.csv).

## Outer `Hang` vs inner `GPUCrash`

A run with the D3D12 debug layer enabled produced an outer `CrashType=Hang`:

```text
GameThread timed out waiting for RenderThread after 120.00 seconds
```

The Aftermath dump embedded in the same crash directory still reported:

```text
CrashType = GPUCrash
Shader = compute_01
Shader hash = N/A
Device state = Hung
Engine reset = true
```

The outer `Hang` is best interpreted as a secondary symptom: the render thread did not return after the GPU stopped. It is not a second root cause. Its different `PCallStackHash` should not be used as an independent signature.

## The `Unhandled Exception: 0x00008000` dialog

Some runs display an outer dialog such as:

```text
Unhandled Exception: 0x00008000
```

This is not a standalone Windows/NTSTATUS exception code. It is Unreal Engine's `ReportGPUCrash` wrapper: after a GPU crash or device removal, the engine calls `RaiseException` with an application-defined code. Epic forum crash reports show the stack `RaiseException` → `ReportGPUCrash (WindowsPlatformCrashContext.cpp)` → `TerminateOnDeviceRemoved`, and Sentry's Unreal SDK documentation states that Windows GPU crashes are reported in `ReportGPUCrash`.

The same crash folder still has `CrashType=GPUCrash` in its `CrashContext.runtime-xml`, and its `PCallStack` matches the dialog's addresses line by line. Treat `0x8000` as an outer wrapper, not a separate CPU crash.

Public references:

```text
https://forums.unrealengine.com/t/crash-on-win-fatal-error-unknown-0x00008000-0x7ffb833b01dc/2556284
https://docs.sentry.io/platforms/unreal/configuration/gpu-crashes/
https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-raiseexception
```

## Breadcrumbs

DRED breadcrumbs consistently ended with a long tail of unfinished GPU work:

- hundreds of `ExecuteIndirect` markers;
- a smaller number of `Dispatch` and `ResourceBarrier` markers;
- a fixed small tail of `DrawIndexedInstanced`, `ClearUnorderedAccessView`, and `ClearDepthStencilView`.

In the six upscaler-matrix crashes, the last completed marker was either `DrawIndexedInstanced` or `Dispatch`, followed by roughly 250–290 `ExecuteIndirect`, ~50 `Dispatch`, ~42–44 `ResourceBarrier`, 9 `DrawIndexedInstanced`, 6 `ClearUnorderedAccessView`, and 2 `ClearDepthStencilView` markers that never completed.

This pattern says the GPU stopped making forward progress while a GPU-driven/indirect workload was in flight. It does not, by itself, identify which draw or dispatch caused the stop.

## What is absent

- No page fault.
- No faulted warps.
- No adapter reset (engine reset only).
- No D3D12 validation error in the debug-layer run.
- No `.nvdbg` (see below).
- No shader hash or shader location (the internal-shader path does not provide them).

The absence of a page fault makes a classic out-of-bounds access less likely, but it does not exclude a synchronization bug, an infinite loop, or a hardware/driver scheduling issue.

## Why `.nvdbg` is absent

The missing `.nvdbg` is not simply a missing-symbols problem. Public Aftermath integrations contain an internal-shader branch: when a shader is classified as internal, shader-info collection is skipped. If no shader hash or location is recorded, there is no shader identity to attach to a debug blob.

Modern drivers can embed crash-relevant shader debug information in the dump when such information exists. The driver version in this case satisfies that capability. The limiting factor is the internal-shader classification, not the driver's ability to embed debug data.

This is consistent with the observed combination:

- `Shader Type = [NVIDIA Internal]`;
- `Shader Hash = N/A`;
- `Shader Location = N/A`;
- no `.nvdbg`.

The practical consequence: asking the application owner for "a build with shader symbols" may not be sufficient. The shader identity has to come from NVIDIA's internal mapping or a vendor-side capture. This mechanism should be confirmed against the exact Aftermath SDK and driver version.
