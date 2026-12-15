# 07 — Public Research and Related Cases

> 中文：[中文版](../zh/case-study/07-public-research.md)

This is a short list of public references that shaped the test plan. None of them is a confirmed match for this case, and none replaces instruction-level analysis of the local dump.

## 1. NVIDIA forum — `Internal - Ray Tracing` shader hang

```text
https://forums.developer.nvidia.com/t/shader-type-in-gpu-hang-is-reported-as-internal-ray-tracing/244377
```

Reported behavior:

- a Vulkan ray-tracing workload hung the GPU;
- Aftermath showed many active warps classified as `Internal - Ray Tracing`;
- the cause was too many ray-tracing calls submitted in a single command buffer, exceeding the TDR delay;
- splitting the calls across multiple command buffers resolved or avoided the hang.

Relevance:

- `[NVIDIA Internal]` does not automatically mean "driver bug";
- an internal shader can hang because the work submitted to it is too large or too long;
- the fix may be at the submission/command-buffer level rather than inside the shader.

## 2. NVIDIA forum — UE5.6 + RTXDI `[NVIDIA Internal]` GPU crash

```text
https://forums.developer.nvidia.com/t/gpu-crash-with-nvidia-internal-shader/347653
```

Reported behavior:

- a UE5.6 + RTXDI 5.6 project crashed randomly;
- Aftermath attributed the crash to an `[NVIDIA Internal]` shader;
- a community workaround restricted `EvaluateLightSample()` to `SHADINGMODELID_DEFAULT_LIT`, avoiding `EvaluateBxDF()` for other shading models.

Relevance:

- `[NVIDIA Internal]` crashes are a known class in UE5 projects;
- the path can involve lighting/material shader permutations;
- the workaround is project-specific and should not be applied blindly.

## 3. Epic issue UE-230827 — `NodeAndClusterCull` GPU crash

```text
https://issues.unrealengine.com/issue/UE-230827
```

Reported behavior:

- GPU crash in `NodeAndClusterCull`;
- affects multiple UE5.5+ releases;
- typical path involves virtual shadow maps / Nanite geometry and a no-occlusion pass;
- community workarounds include disabling Lumen diffuse-indirect async compute, disabling RDG async compute during load, limiting Nanite instance-hierarchy workgroups, disabling VSM or Nanite tessellation, and reducing overdraw.

Relevance:

- this case's shader label is not `NodeAndClusterCull`, so the two should not be equated;
- however, both sit in the broader space of UE5 GPU-driven rendering, async compute, Nanite, and virtual shadow maps;
- the workarounds are reasonable diagnostic A/B tests for an engine-side owner.

## 4. Streamline issue #77 — early `PresentBefore` hook

```text
https://github.com/NVIDIA-RTX/Streamline/issues/77
```

Reported behavior:

- a UE5.5.4 packaged build with the DLSS-G plugin enabled;
- even with all related CVars set to zero, Streamline still registered a DXGI `PresentBefore` hook at startup;
- the build experienced a GPU hang.

Relevance:

- this is the closest public match to the engine version and integration stack in this case;
- it demonstrates that "feature disabled" does not necessarily mean "plugin unloaded" or "hook removed";
- it suggests a concrete diagnostic: build or configure the application with the DLSS-G/Streamline plugin loading disabled, then compare the crash signature.

## 5. UE5 + DLSS crash reports

```text
https://forums.developer.nvidia.com/t/ue5-dlss-enable-instant-crash/247686
https://forums.developer.nvidia.com/t/dlss-crashes-occasionally-on-ue5-editor/310704
https://forums.developer.nvidia.com/t/dlss-4-5-ue5-plugin-causes-crash-on-startup/366794
```

These are not the same crash. They are useful only as evidence that UE5 + DLSS integration has a history of startup and runtime crashes, and that plugin/engine version compatibility matters.

## Search strategy and comparability

`compute_01` is a fallback label, not a unique crash ID. Public reports that mention it often include a real shader hash; those are not necessarily the same failure.

The investigation's targeted public search found very few reports combining `compute_01`, `[NVIDIA Internal]`, and `Hash N/A`. Those were page-fault cases rather than hangs. No public report matched all of the local criteria:

- hung device;
- no faulted warps;
- no page fault;
- one active warp per PC;
- fixed `0xe10`.

This supports treating the local signature as a new case rather than a known issue. It also means the useful search terms are the signature, not the fallback name:

```text
[NVIDIA Internal] + Hung
no faulted warps
no page fault
GPC / TPC localization
```

## GitHub / open-source research

- [getsentry/sentry PR #129684](https://github.com/getsentry/sentry/pull/129684): Aftermath dumps identify the running shader only by a 64-bit hash; without a matching name, the decoder shows a placeholder such as `compute_01`. Naming requires uploading DXIL binaries keyed by the Aftermath hash. This explains the placeholder, but cannot name a shader whose hash is `N/A`.
- [getsentry/unreal-tower PR #50](https://github.com/getsentry/unreal-tower/pull/50): a GPU hang does not produce `Faulted Warps`; a page fault does. A shader outside the cooked shader library keeps `compute_01` unless its DXIL binary is uploaded separately.
- [NVIDIA/nsight-aftermath-samples](https://github.com/NVIDIA/nsight-aftermath-samples): official samples look up shader binaries by hash; they do not provide a naming path for internal shaders.
- [shader-slang/slang-rhi `aftermath.cpp`](https://github.com/shader-slang/slang-rhi/blob/main/src/aftermath.cpp): public integration with `if (shaderInfo.isInternal) continue;`, consistent with the missing hash/location and `.nvdbg`.
- [NVIDIA-RTX/Streamline issue #119](https://github.com/NVIDIA-RTX/Streamline/issues/119): DLSS Ray Reconstruction on Vulkan can deterministically lose the device; adjacent NGX/Streamline research, not this D3D12 internal compute path.
- [GPUOpen FidelityFX-SDK issue #129](https://github.com/GPUOpen-LibrariesAndSDKs/FidelityFX-SDK/issues/129): UE5.5.3 packaged shipping GPU crashes with FSR; adjacent UE5.5 GPU crash, not the same signature.

No public repository or issue was found matching `compute_01` + `[NVIDIA Internal]` + `Hash N/A` + `Hung` + fixed `0xe10`.

## What public research explains

- `[NVIDIA Internal]` is a legitimate Aftermath classification, not a corrupted name.
- Internal shaders can hang when the submitted work is too heavy or too long.
- UE5.5+ has known GPU hangs in async-compute, Nanite, and virtual-shadow-map paths.
- Streamline/DLSS-G can register hooks even when the feature is disabled.

## What public research does not explain

- why all fourteen local dumps localized to the same GPC/TPC;
- why `0xe10` was fixed across fourteen runs;
- whether the stop is a barrier, fence, memory wait, or loop;
- whether the trigger is the application, the driver, an NVIDIA library, or the GPU itself.

Those questions require NVIDIA's internal shader mapping, an internal build, or a vendor-side capture.
