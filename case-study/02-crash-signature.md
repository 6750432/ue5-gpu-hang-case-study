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
| Shader hash | `N/A` |
| Shader location | `N/A` |
| Shader size | `3,840` bytes |
| `.nvdbg` | not generated |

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
- No `.nvdbg`.
- No shader hash or shader location.

The absence of a page fault makes a classic out-of-bounds access less likely, but it does not exclude a synchronization bug, an infinite loop, or a hardware/driver scheduling issue.
