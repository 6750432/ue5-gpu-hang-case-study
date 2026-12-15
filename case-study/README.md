# Case Study Index

> 中文：[中文版](../zh/case-study/README.md)

Generic technical record of a reproducible D3D12 GPU hang in a UE5.5.4 shipping build. No game-specific or company-specific identifiers are included.

## Reading order

1. [`01-summary.md`](01-summary.md) — timeline and what was tested.
2. [`02-crash-signature.md`](02-crash-signature.md) — stable crash signature.
3. [`03-upscaler-matrix.md`](03-upscaler-matrix.md) — AA/upscaler matrix.
4. [`04-cache-and-saved-tests.md`](04-cache-and-saved-tests.md) — cache and saved-data experiments.
5. [`05-internal-shader-stop-pattern.md`](05-internal-shader-stop-pattern.md) — `compute_01` / `[NVIDIA Internal]` and TPC-local stop pattern.
6. [`06-ue4-generic-plugin.md`](06-ue4-generic-plugin.md) — DLSS indicator label and Streamline hook question.
7. [`07-public-research.md`](07-public-research.md) — related public NVIDIA/Epic references.
8. [`crash-pc-matrix.csv`](crash-pc-matrix.csv) — 14-run GPC/TPC/PC matrix.
9. [`evidence-and-methods.md`](evidence-and-methods.md) — methods and limitations.

## Key result

- 14/14 analyzable crashes: `compute_01` / `[NVIDIA Internal]`;
- 14/14: active warps localized to GPC 2 / TPC 3;
- `0xe10` fixed in all 14; the other PC varied;
- one active warp per PC;
- no page fault, no faulted warps;
- `Device state=Hung`, engine reset;
- no `.nvdbg` is expected: internal shaders are skipped during shader-info collection;
- `UE4 generic plugin` is a normal Unreal-family NGX slot label, not evidence of UE4 or tampering;
- the crash persisted with NVIDIA App, Overlay, and Nsight all at zero processes;
- clean driver install was temporary, not a permanent fix.

The stop pattern is consistent with a TPC-local synchronization wait. An instruction-level confirmation requires mapping `0xe10` to SASS/HLSL.
