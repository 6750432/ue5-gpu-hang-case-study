# 03 — Upscaler / Anti-Aliasing Matrix

> 中文：[中文版](../zh/case-study/03-upscaler-matrix.md)

## Question

Is the hang caused by a specific upscaler or anti-aliasing path?

## Test

Seven configurations were tested in sequence in the same lobby:

1. DLSS
2. FSR
3. TSR
4. TAA
5. FXAA
6. XeSS 2
7. No AA

Launch arguments kept the same Aftermath capture flags. Other graphics settings were held as constant as practical.

## Result

All seven configurations produced the same crash signature. Six crash contexts were written to disk for analysis.

| Metric | Result |
|---|---|
| Configurations tested | 7 |
| Configurations that crashed | 7 |
| Crash contexts collected | 6 |
| `CrashType` | `GPUCrash` in 6/6 |
| `PCallStackHash` | identical in 6/6 |
| Shader | `compute_01` in 6/6 |
| Shader hash | `N/A` in 6/6 |
| Device state | `Hung` in 6/6 |
| Engine reset | `true` in 6/6 |
| Page fault | `false` in 6/6 |
| `.nvdbg` | absent in 6/6 |

Time from process start to crash ranged from **114 s to 679 s**:

```text
114, 140, 204, 281, 540, 679 seconds
```

The spread is wide, but the signature did not change.

## Breadcrumb shape

| Crashes | Last completed marker | Unfinished tail |
|---|---|---|
| 4 of 6 | `DrawIndexedInstanced` | ~250–286 `ExecuteIndirect`, ~50 `Dispatch`, ~42–44 `ResourceBarrier`, 9 draws, 6 UAV clears, 2 DSV clears |
| 2 of 6 | `Dispatch` | ~289 `ExecuteIndirect`, ~49 `Dispatch`, ~42 `ResourceBarrier`, 9 draws, 6 UAV clears, 2 DSV clears |

The exact counts varied slightly with the number of completed markers, but the composition of the unfinished tail was nearly identical.

## Interpretation

- The crash is **not specific to DLSS, FSR, XeSS, TSR, TAA, FXAA, or No AA**.
- Because "No AA" also crashed, the trigger is either:
  - in a rendering path shared by all of these modes, or
  - in a component that remains active even when the visible AA/upscaler option is disabled.
- The identical shader and breadcrumb shape across modes point to one common GPU-driven/indirect workload, not seven independent bugs.

The wide survival-time range can be explained by lobby state, loading progress, GPU clock/boost behavior, and background load. It is not evidence of different root causes.

## Caveat

This matrix changes the user-facing AA/upscaler setting only. It does not prove that every related library, hook, or background feature was unloaded. In particular, a frame-generation or Streamline plugin may remain loaded even when its feature is disabled; see [`06-ue4-generic-plugin.md`](06-ue4-generic-plugin.md).
