# Evidence and Methods

> 中文：[中文版](../zh/case-study/evidence-and-methods.md)

## Scope

This is a single-machine, single-GPU case study. It documents what was observed and what was excluded; it is not a controlled benchmark or a vendor-certified diagnosis.

## Environment

| Item | Value |
|---|---|
| GPU | NVIDIA GeForce RTX 2060 (TU106-A), 6 GB |
| Driver | NVIDIA 621.47 |
| OS | Windows 10 19045 |
| Engine | UE5.5.4 shipping build |
| Graphics API | D3D12 |
| Capture | Application-provided Aftermath integration |

Game title, publisher, build number, application ID, install path, user name, and crash GUIDs are intentionally omitted.

## Crash capture

The application was launched with:

```text
-nvaftermath -nvaftermathall -gpucrashdebugging
```

This produced, per crash:

- `CrashContext.runtime-xml`;
- `.nv-gpudmp`;
- application log;
- minidump;
- DRED breadcrumb data where available.

A separate diagnostic run also used:

```text
-d3dlogwarnings -gpuvalidation -d3ddebug
```

That run confirmed the D3D12 debug layer was active but did not produce a readable validation error.

## Dump analysis

1. `nv-aftermath-format -j` was used to decode the `.nv-gpudmp` into structured JSON.
2. The `GPU state` section was parsed for:
   - device state;
   - engine/adapter reset flags;
   - shader name, type, hash, location, and size;
   - GPC/TPC localization;
   - active warp PCs.
3. Nsight Graphics 2026.4.1 was used only **offline** to open the dump and read `Crash Info → Active Warps`.
4. Fourteen dumps were aggregated into [`crash-pc-matrix.csv`](crash-pc-matrix.csv).

No live debugger was attached to the shipping process. The analysis therefore relies on post-mortem GPU state, not on a captured frame or shader trace.

## DRED breadcrumbs

The engine's DRED output was parsed for:

- total marker count;
- completed (`F`) vs not-completed (`N`) markers;
- the last completed marker type;
- the composition of the unfinished tail.

Breadcrumb counts vary with frame timing and debug-layer overhead. They are used only to describe the shape of the stalled workload, not as a precise command count.

## Monitoring

A PowerShell monitor sampled, at fixed intervals:

- GPU memory used;
- GPU utilization;
- temperature;
- core and memory clocks;
- board power;
- application process presence;
- Windows display-driver reset events.

This was used to test the VRAM-exhaustion and overheating hypotheses.

## A/B method

Tests changed one high-level variable at a time where practical:

1. shader cache state;
2. saved data/PSO state;
3. AA/upscaler mode;
4. NVIDIA App/overlay/debugger process presence;
5. driver installation state;
6. power management mode;
7. display mode.

Some tests could not be perfectly isolated. For example, the clean driver install also removed or reset driver profiles, and the stable period after it may reflect more than one changed variable. Those confounds are stated in the relevant sections.

## Limitations

- **One GPU and one machine.** The fixed GPC/TPC localization may be specific to this GPU's configuration or to the workload's mapping onto it.
- **No shader symbols.** `compute_01`, `[NVIDIA Internal]`, and `N/A` hash/location prevent instruction-level attribution.
- **No `.nvdbg`.** The shipping build did not generate NVIDIA's shader debug information.
- **No live capture.** The analysis cannot show the full pipeline state at the moment of the hang.
- **Timing is not controlled.** Lobby state, loading, clock behavior, and background processes can change survival time.
- **Some tests are self-reported.** Display-mode and power-mode runs were short and not all had complete monitor CSV coverage.
- **Absence of evidence is not proof.** A negative result for cache, saved data, or overlay rules out those as sole sufficient causes under the tested conditions; it does not prove they can never affect timing.

## Data handling

Raw crash dumps, logs, minidumps, registry exports, and application files are not published in this repository. They can contain account identifiers, machine paths, memory contents, and proprietary shader data. Only derived, aggregated observations are published.

No application files were modified. No DLL was injected. No protection or integrity mechanism was bypassed. The debugger was used only on offline dump files.

## Reproducibility

A third party with the same application build can attempt to reproduce the observation by:

1. enabling the application's Aftermath capture flags;
2. reproducing the lobby hang;
3. decoding the resulting `.nv-gpudmp` with `nv-aftermath-format`;
4. checking whether the active warps are reported as `compute_01` / `[NVIDIA Internal]`;
5. recording GPC/TPC and PC offsets.

Exact timings will differ. The meaningful comparison is the signature: shader label, shader type, device state, page-fault status, and GPC/TPC/PC pattern.
