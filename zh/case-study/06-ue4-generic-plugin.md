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

## 这个标签实际上是什么

根据 NGX/DLSS 集成映射，指示字符串由以下部分组成：

- 引擎家族；
- 版本匹配器；
- 通用 CMS/profile 档位。

对 Unreal Engine 集成，家族键是 `ue4`。这是**家族标识**，不是版本号。版本部分按通用规则匹配，因此 UE5 项目也可以落到 `ue4` 家族档位。

结论：

- `UE4 generic plugin` 是正常的 Unreal 家族通用档位标签。
- 它**不是**「引擎其实是 UE4」的证据。
- 它**不是**「集成被修改、配置错误或篡改」的证据。

具体 CMS/应用 ID 在公开版本中隐去。

## 旧档位线索

本构建使用的通用档位看起来是一个旧 profile：它已不在当前公开 OTA 清单中，最后可用的快照对应一个很旧的档位版本。

这是兼容性线索，不是判决。旧通用档位可能意味着：

- 集成是基于较旧的 NGX/DLSS profile 构建的；
- 应用依赖通用兜底档位，而不是项目专用档位；
- 运行时仍然可用，但可能得不到项目专用的调优。

它不能证明 bug，也不能单独解释挂起。

## 为什么仍然重要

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

1. 使用的是哪个 Streamline/DLSS/NGX 版本和集成路径？
2. 当用户选择 No AA 时，DLSS-G/Streamline 插件是否仍然加载并注册钩子？
3. 能否以禁用所有 Streamline/DLSS-G 插件加载的方式构建或配置应用，作为诊断？
4. 移除该插件加载后，崩溃 dump 中的内部着色器是否会改变？
5. 旧通用档位是有意为之，还是应该迁移到当前的项目专用档位？

## 不应得出的结论

- 不要因为指示标签就断定「引擎其实是 UE4」。
- 不要因为标签就断定「DLSS 集成被篡改」。
- 不要因为标签提到 DLSS 插件就断定「DLSS 是根因」。
- 不要断定「No AA 会关闭所有 NVIDIA 功能」。指示器只显示 DLSS 是否在呈现，它不会枚举已加载的模块或钩子。

这个标签是正常的家族档位产物，不是冒烟的枪。插件加载问题仍然开放。

---

[English](../../case-study/06-ue4-generic-plugin.md)
