# 06 — 「UE4 generic plugin」DLSS 指示标签

## 观察

在启用 NVIDIA DLSS 指示器的情况下，某个 UE5.5.4 发行版构建报告的 DLSS 集成信息为：

```text
Render Preset: F
DLSS v310.6.0
1314x756 -> 1920x1080
AppID: [redacted]
UE4 generic plugin
```

应用自身的崩溃上下文把引擎标识为 UE5.5.4。因此这个指示标签不是引擎版本字符串。

## 这个标签意味着什么

`UE4 generic plugin` 是一个 NGX/DLSS 应用身份标识。它由 DLSS 运行时发出，用来描述是哪条集成路径注册了 DLSS 特性。它可能出现在：

- 复用了旧 UE4 注册方式的通用 Unreal 引擎 DLSS 集成；
- 把旧版 DLSS 插件移植到新引擎、但保留了原始身份的项目；
- 以通用 Unreal 路径注册的自定义集成。

它**不是**「引擎其实是 UE4」的证据，本身也**不是** bug。

这里的 AppID 被隐去，因为它是应用特定的标识。重要的技术问题不是那个数字，而是这条集成路径是否适配该引擎版本，以及它是否改变了关闭 DLSS 后仍然加载的内容。

## 为什么这对挂起有意义

DLSS 指示器是一个有用的状态探针：

- **开启 DLSS** 时指示器出现，说明 DLSS 超分正在执行。
- **No AA** 时指示器消失，说明 DLSS SR/RR/FG 没有在呈现帧。

然而崩溃在 No AA 下仍然发生。这意味着以下之一必然成立：

1. 挂起与 DLSS 无关；
2. 挂起发生在所有渲染模式共享的组件里；
3. 即使关闭了用户可见功能，某个 DLSS/Streamline 插件仍然被加载并处于活动状态。

第三种可能有一个公开的 Streamline issue 支持：在一个 UE5.5.4 打包构建中，即使所有相关 CVar 都设为 0，DLSS-G 插件仍可能在启动时注册 DXGI `PresentBefore` 钩子。关闭功能不一定卸载插件或移除钩子。

## 相关公开引用

```text
NVIDIA-RTX/Streamline issue #77
[DLSS-G] Add runtime gating of IDXGISwapChainProvider to prevent early PresentBefore hook
https://github.com/NVIDIA-RTX/Streamline/issues/77
```

这不是「同一机制导致了本案例崩溃」的证明，而是「UI 上关闭功能，不等于集成层从进程中消失」这一普遍问题的一个具体公开例子。

## 给引擎/集成方的问题

1. 使用的是哪条 DLSS/Streamline/NGX 集成路径？对该引擎版本来说，`UE4 generic plugin` 是预期结果吗？
2. 当用户选择 No AA 时，DLSS-G/Streamline 插件是否仍然加载并注册钩子？
3. 能否以禁用所有 Streamline/DLSS-G 插件加载的方式构建或配置应用，作为诊断？
4. 移除该插件加载后，崩溃 dump 中的内部着色器是否会改变？
5. 集成是否使用了当前的 Streamline 版本与推荐的 UE5.5 钩子点？

## 不应得出的结论

- 不要因为指示标签就断定「引擎其实是 UE4」。
- 不要因为标签提到 DLSS 插件就断定「DLSS 是根因」。
- 不要断定「No AA 会关闭所有 NVIDIA 功能」。指示器只显示 DLSS 是否在呈现，它不会枚举已加载的模块或钩子。

这个标签是线索，不是判决。

---

[English](../../case-study/06-ue4-generic-plugin.md)
