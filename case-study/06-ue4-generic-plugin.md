# 06 — The "UE4 generic plugin" DLSS Indicator Label

> 中文：[中文版](../zh/case-study/06-ue4-generic-plugin.md)

## Observation

With the NVIDIA DLSS indicator enabled, a UE5.5.4 shipping build reported its DLSS integration as:

```text
Render Preset: F
DLSS v310.6.0
1314x756 -> 1920x1080
AppID: [redacted]
UE4 generic plugin
```

The application's own crash context identified the engine as UE5.5.4. The indicator label is therefore not an engine version string.

## What the label means

`UE4 generic plugin` is an NGX/DLSS application identity. It is emitted by the DLSS runtime to describe which integration path registered the DLSS feature. It can appear for:

- a generic Unreal Engine DLSS integration that reuses a legacy UE4 registration;
- a title that ported an older DLSS plugin into a newer engine but kept the original identity;
- a custom integration that registers under a generic Unreal path.

It is **not** proof that the engine is UE4, and it is **not** by itself a bug.

The AppID is redacted here because it is an application-specific identifier. The important technical question is not the number, but whether the integration path is appropriate for the engine version and whether it changes what remains loaded when DLSS is disabled.

## Why this matters for the hang

The DLSS indicator is a useful state probe:

- With **DLSS enabled**, the indicator appears, so DLSS super-resolution is executing.
- With **No AA**, the indicator disappears, so DLSS SR/RR/FG are not presenting frames.

However, the crash still occurs under No AA. That leaves one of the following:

1. the hang is unrelated to DLSS;
2. the hang is in a component shared by all rendering modes; or
3. a DLSS/Streamline plugin remains loaded and active even when its user-facing feature is disabled.

The third possibility is supported by a public Streamline issue: in a UE5.5.4 packaged build, the DLSS-G plugin could register a DXGI `PresentBefore` hook at startup even when all related CVars were set to zero. Disabling the feature did not necessarily unload the plugin or remove the hook.

## Relevant public reference

```text
NVIDIA-RTX/Streamline issue #77
[DLSS-G] Add runtime gating of IDXGISwapChainProvider to prevent early PresentBefore hook
https://github.com/NVIDIA-RTX/Streamline/issues/77
```

This is not proof that the same mechanism caused the crash in this case. It is a concrete, public example of the general problem: **a feature being "off" in the UI does not guarantee that its integration layer is absent from the process.**

## Questions for the engine/integration owner

1. Which DLSS/Streamline/NGX integration path is used, and is `UE4 generic plugin` expected for this engine version?
2. Does the DLSS-G/Streamline plugin still load and register hooks when the user selects No AA?
3. Can the application be built or configured with all Streamline/DLSS-G plugin loading disabled, as a diagnostic?
4. Does the internal shader in the crash dump change when that plugin loading is removed?
5. Is the integration using a current Streamline version and the recommended UE5.5 hook points?

## What not to conclude

- Do not conclude "the engine is actually UE4" from the indicator label.
- Do not conclude "DLSS is the root cause" merely because the label mentions a DLSS plugin.
- Do not conclude "No AA disables all NVIDIA features." The indicator only shows whether DLSS is presenting; it does not enumerate loaded modules or hooks.

The label is a lead, not a verdict.
