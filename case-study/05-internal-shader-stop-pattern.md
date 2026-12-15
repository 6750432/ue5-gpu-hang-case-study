# 05 — `compute_01` / `[NVIDIA Internal]` and the TPC-Local Stop Pattern

> 中文：[中文版](../zh/case-study/05-internal-shader-stop-pattern.md)

## The shader label

Aftermath reported:

```text
Shader name:      compute_01
Shader type:      Compute
Shader size:      3,840 bytes
Shader hash:      N/A
Shader location:  N/A
```

Nsight Graphics, opening the same dump offline, additionally reported:

```text
Shader Type: [NVIDIA Internal]
```

`compute_01` is a generic fallback label. It is not a meaningful Unreal shader name such as a pass or material shader. When the hash and location are unavailable, the label alone should not be treated as the identity of the shader.

`[NVIDIA Internal]` is an Aftermath shader classification. It means the dump attributes the active warps to an NVIDIA-internal shader, not to a shader compiled from the application's own material or compute passes. It does not, by itself, prove a driver bug: an internal shader can also be doing very heavy or very long work on behalf of an application feature.

## Fourteen-run localization

Fourteen crash dumps were analyzed. All fourteen had the same GPC/TPC localization:

| Run | Time to crash (s) | GPC | TPC | Variable PC | Fixed PC | Warps per PC |
|---|---:|---:|---:|---|---|---:|
| 1 | 186 | 2 | 3 | `0xc80` | `0xe10` | 1 + 1 |
| 2 | 134 | 2 | 3 | `0xd50` | `0xe10` | 1 + 1 |
| 3 | 104 | 2 | 3 | `0xc40` | `0xe10` | 1 + 1 |
| 4 | 109 | 2 | 3 | `0xd40` | `0xe10` | 1 + 1 |
| 5 | 132 | 2 | 3 | `0xc90` | `0xe10` | 1 + 1 |
| 6 | 100 | 2 | 3 | `0xcc0` | `0xe10` | 1 + 1 |
| 7 | 121 | 2 | 3 | `0xb50` | `0xe10` | 1 + 1 |
| 8 | 109 | 2 | 3 | `0xd50` | `0xe10` | 1 + 1 |
| 9 | 131 | 2 | 3 | `0xd00` | `0xe10` | 1 + 1 |
| 10 | 114 | 2 | 3 | `0xb60` | `0xe10` | 1 + 1 |
| 11 | 112 | 2 | 3 | `0xcc0` | `0xe10` | 1 + 1 |
| 12 | 147 | 2 | 3 | `0xbf0` | `0xe10` | 1 + 1 |
| 13 | 118 | 2 | 3 | `0xc40` | `0xe10` | 1 + 1 |
| 14 | 143 | 2 | 3 | `0xbf0` | `0xe10` | 1 + 1 |

All addresses are offsets inside `compute_01`.

Key observations:

- **14/14** dumps localized the active warps to the same **GPC 2 / TPC 3**.
- **`0xe10` was present in 14/14** dumps.
- The other PC varied across ten distinct values: `0xb50`, `0xb60`, `0xbf0`, `0xc40`, `0xc80`, `0xc90`, `0xcc0`, `0xd00`, `0xd40`, `0xd50`.
- Each PC had exactly **one active warp**.
- There was **no page fault** and **no faulted warp**.
- The device state was `Hung`, with an engine reset but no adapter reset.

## Cross-over test: Instant Replay ON/OFF

On 2026-12-15, six lobby sessions were run in an alternating sequence: Instant Replay ON, OFF, ON, OFF, ON, OFF (three each).

| Run | Instant Replay | Session duration | Result | Peak GPU util | Event 153 |
|---|---|---:|---|---:|---|
| 1 | ON | 205 s | no crash | 70% | — |
| 2 | OFF | 171 s | GPUCrash at 147 s, variable PC `0xbf0` | 89% | 12:50:32 |
| 3 | ON | 142 s | GPUCrash at 118 s, variable PC `0xc40` | 100% | 12:52:58 |
| 4 | OFF | 511 s | no crash | 71% | — |
| 5 | ON | 174 s | GPUCrash at 143 s, variable PC `0xbf0` | 100% | 13:04:38 |
| 6 | OFF | 320 s | no crash | 81% | — |

All three crashes had the same signature: `GPUCrash`, `compute_01`, `[NVIDIA Internal]`, `GPC 2 / TPC 3`, fixed `0xe10`, no page fault. Event 153 occurred exactly three times, matching the three crashes.

Results:

- overall: 3/6 sessions crashed;
- Instant Replay ON: 2/3 crashed;
- Instant Replay OFF: 1/3 crashed.

This does not show that Instant Replay is a necessary or sufficient factor: both modes crashed, and both modes also survived. The sample is small. The earlier observation of a 7-minute session without a crash while recording is therefore within normal run-to-run variance.

The three crash runs reached 89–100% GPU utilization at the exact Event 153 timestamps; the non-crash runs peaked at 70–81%. This may indicate a workload spike, but the 100% reading may also be the stuck GPU after the hang, so it is not causal proof.

The crash rate in this post-reboot series (3/6) was lower than in the earlier series (11/11). This is consistent with the hang being state/timing dependent, not deterministic in every session.

## Why this looks like a synchronization wait

A random memory-corruption bug would normally scatter active warps across multiple TPCs and multiple PCs. Here, every observed warp is on one TPC, and one PC is fixed.

The pattern is more consistent with:

- a workgroup/CTA barrier or fence that is never satisfied;
- one warp waiting for data another warp never writes;
- a spin/wait loop inside the shader;
- a driver-level scheduling or synchronization issue localized to that TPC;
- a hardware issue that only manifests on that TPC under this workload.

It is **not** sufficient to call it a race. Aftermath does not report whether the two warps belong to the same workgroup, and without symbols the instruction at `0xe10` cannot be classified as a barrier, fence, load, store, branch, or loop.

## Alternative explanations that remain open

1. **Internal shader does too much work in one submission.** A public NVIDIA case found that too many ray-tracing calls in one command buffer could exceed the TDR delay and appear as an internal-shader hang. The fix there was to split the work across command buffers.
2. **A GPU-driven/indirect rendering path stalls.** The unfinished breadcrumb tail is dominated by `ExecuteIndirect`, `Dispatch`, and `ResourceBarrier`, which is consistent with a large indirect workload that stops progressing.
3. **An integration layer remains active.** A DLSS/Streamline/NGX plugin can be loaded even when the user-facing feature is disabled, and a known Streamline issue involves an early `PresentBefore` hook in a UE5.5.4 packaged build.
4. **Driver or hardware behavior on one TPC.** The fixed GPC/TPC localization could reflect scheduling, power management, or a hardware boundary rather than the application's command stream.

## Why `.nvdbg` does not solve this

Public Aftermath integrations skip shader-info collection for internal shaders. That is why this dump has no hash/location and no `.nvdbg`, even though the driver is capable of embedding shader debug information. A normal symbol build may therefore not produce a usable mapping; the identity has to come from NVIDIA's internal mapping or a vendor-side capture.

## What would strengthen the diagnosis

In descending order of value:

1. Map `compute_01 @ 0xe10` to SASS/HLSL and identify the instruction type and its synchronization dependency.
2. Obtain NVIDIA's internal mapping for the shader, or an internal build/capture that can expose its identity. A normal symbol build alone may not help because Aftermath skips internal shaders.
3. Capture the pipeline and warp state with Nsight Graphics or PIX on a development build.
4. Test a configuration that disables all NGX/Streamline features and, separately, all plugin loading, to see whether the internal shader disappears from the dump.
5. Test whether the same workload reproduces on a different GPU/TPC configuration. If it follows the workload rather than the physical TPC, that argues against a hardware-unit-specific fault.

Until one of these is done, the correct statement is: **the crash is localized and highly reproducible, but the instruction-level cause is unknown.**
