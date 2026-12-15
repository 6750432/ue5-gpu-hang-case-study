# UE5.5.4 D3D12 GPU Hang Case Study

> 中文版：[zh/README.md](zh/README.md)

An independent, sanitized technical case study of a reproducible D3D12 GPU hang in a UE5.5.4 shipping build.

> This repository is not an official document and is not affiliated with any product publisher, platform provider, NVIDIA, or Epic Games.
>
> Read [`DISCLAIMER.md`](DISCLAIMER.md) before using, copying, or citing this repository.

## Why this case study exists

A UE5.5.4 title could reproducibly hang the GPU in a lobby. The crash signature was stable, but the exact shader/pass could not be resolved from the shipping build: the shader is classified as `[NVIDIA Internal]`, and Aftermath skips shader-info collection for internal shaders.

This repository records:

- the crash signature and Aftermath findings;
- the AA/upscaler test matrix;
- the cache and saved-data experiments;
- the `compute_01 / [NVIDIA Internal]` finding;
- the TPC-local warp stop pattern;
- the public research that was used to narrow the direction.

No game name, company name, build number, AppID, CrashGUID, raw dump, application log, minidump, registry snapshot, or security-component detail is included.

## Key findings

- 14/14 analyzable crashes stopped in `compute_01`;
- the shader type was `[NVIDIA Internal]`;
- all active warps were localized to **GPC 2 / TPC 3**;
- `0xe10` was fixed in all 14 dumps; the other PC varied;
- each PC had one active warp;
- no page fault, no faulted warps;
- `Device state=Hung`, `Engine reset=true`;
- no `.nvdbg` is expected: internal shaders are skipped during shader-info collection;
- `UE4 generic plugin` is a normal Unreal-family NGX slot label, not evidence of UE4 or tampering;
- the crash still occurred with NVIDIA App, Overlay, and Nsight all at zero processes;
- a six-run Instant Replay ON/OFF cross-over reproduced 3/6 crashes with the same signature;
- a clean driver install was only a temporary change, not a permanent fix;
- the stop pattern is consistent with a TPC-local synchronization wait, but an instruction-level confirmation is still required.

## Structure

```text
.
├── README.md
├── DISCLAIMER.md
├── SECURITY.md
├── PUBLICATION_NOTES.md
├── CHANGELOG.md
├── LICENSE
├── zh/                        # Chinese translation (same layout)
└── case-study/
    ├── README.md
    ├── 01-summary.md
    ├── 02-crash-signature.md
    ├── 03-upscaler-matrix.md
    ├── 04-cache-and-saved-tests.md
    ├── 05-internal-shader-stop-pattern.md
    ├── 06-ue4-generic-plugin.md
    ├── 07-public-research.md
    ├── crash-pc-matrix.csv
    └── evidence-and-methods.md
```

## Scope and boundaries

- Static analysis and offline dump analysis only;
- no game files were modified;
- no DLL was injected;
- no live graphics debugger was attached to the running game;
- raw crash evidence is not published;
- no game-specific or company-specific identifiers are included;
- no bypass, cheat, or tampering instructions are provided.

See [`DISCLAIMER.md`](DISCLAIMER.md) and [`PUBLICATION_NOTES.md`](PUBLICATION_NOTES.md).

## License

MIT — see [`LICENSE`](LICENSE).
