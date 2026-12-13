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

## What public research explains

- `[NVIDIA Internal]` is a legitimate Aftermath classification, not a corrupted name.
- Internal shaders can hang when the submitted work is too heavy or too long.
- UE5.5+ has known GPU hangs in async-compute, Nanite, and virtual-shadow-map paths.
- Streamline/DLSS-G can register hooks even when the feature is disabled.

## What public research does not explain

- why all nine local dumps localized to the same GPC/TPC;
- why `0xe10` was fixed across nine runs;
- whether the stop is a barrier, fence, memory wait, or loop;
- whether the trigger is the application, the driver, an NVIDIA library, or the GPU itself.

Those questions require symbols, an internal build, or a vendor-side capture.
