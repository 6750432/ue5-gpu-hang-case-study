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

## What the label actually is

According to the NGX/DLSS integration mapping, the indicator string is assembled from:

- an engine family;
- a version matcher;
- a generic CMS/profile slot.

For Unreal Engine integrations, the family key is `ue4`. That is a **family identifier**, not a version number. The version component is matched generically, so UE5 titles can also map to the `ue4` family slot.

Consequences:

- `UE4 generic plugin` is a normal Unreal-family generic slot label.
- It is **not** evidence that the engine is UE4.
- It is **not** evidence that the integration was modified, misconfigured, or tampered with.

The numeric CMS/application ID is redacted in this public version.

## The old-slot clue

The generic slot used by this build appears to be an old profile: it is no longer present in the current public OTA manifest, and the last available snapshot corresponds to a very old slot version.

This is a compatibility clue, not a verdict. An old generic slot can mean:

- the integration was built against an older NGX/DLSS profile;
- the application relies on a generic fallback instead of a title-specific slot;
- the runtime still works, but may not receive title-specific tuning.

It does not prove a bug, and it does not explain the hang by itself.

## Why this still matters

The DLSS indicator is a useful state probe:

- With **DLSS enabled**, the indicator appears, so DLSS super-resolution is executing.
- With **No AA**, the indicator disappears, so DLSS SR/RR/FG are not presenting frames.

However, the crash still occurs under No AA. That means one of the following must be true:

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

1. Which Streamline/DLSS/NGX version and integration path is used?
2. Does the DLSS-G/Streamline plugin still load and register hooks when the user selects No AA?
3. Can the application be built or configured with all Streamline/DLSS-G plugin loading disabled, as a diagnostic?
4. Does the internal shader in the crash dump change when that plugin loading is removed?
5. Is the old generic slot intentional, or should the title move to a current title-specific slot?

## What not to conclude

- Do not conclude "the engine is actually UE4" from the indicator label.
- Do not conclude "the DLSS integration is tampered with" from the label.
- Do not conclude "DLSS is the root cause" merely because the label mentions a DLSS plugin.
- Do not conclude "No AA disables all NVIDIA features." The indicator only shows whether DLSS is presenting; it does not enumerate loaded modules or hooks.

The label is a normal family-slot artifact, not a smoking gun. The plugin-loading question remains open.
