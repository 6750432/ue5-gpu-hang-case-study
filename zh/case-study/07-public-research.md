# 07 — 公开研究与相关案例

这里列出的是影响测试计划的公开资料。没有一条被确认与本案例完全匹配，也不能替代对本地 dump 的指令级分析。

## 1. NVIDIA 论坛 —— `Internal - Ray Tracing` 着色器挂起

```text
https://forums.developer.nvidia.com/t/shader-type-in-gpu-hang-is-reported-as-internal-ray-tracing/244377
```

报告的行为：

- 一个 Vulkan 光线追踪负载挂起了 GPU；
- Aftermath 显示大量活跃 warp 被归类为 `Internal - Ray Tracing`；
- 原因是单个 command buffer 里提交了过多光线追踪调用，超过 TDR 延迟；
- 把调用拆分到多个 command buffer 后解决或规避了挂起。

相关性：

- `[NVIDIA Internal]` 不自动等于「驱动 bug」；
- 内部着色器可能因为提交的工作过大或过长而挂起；
- 修复点可能在提交/command buffer 层，而不是着色器内部。

## 2. NVIDIA 论坛 —— UE5.6 + RTXDI `[NVIDIA Internal]` GPU 崩溃

```text
https://forums.developer.nvidia.com/t/gpu-crash-with-nvidia-internal-shader/347653
```

报告的行为：

- 一个 UE5.6 + RTXDI 5.6 项目随机崩溃；
- Aftermath 把崩溃归因于 `[NVIDIA Internal]` 着色器；
- 社区规避方案把 `EvaluateLightSample()` 限制到 `SHADINGMODELID_DEFAULT_LIT`，避免其他 shading model 走 `EvaluateBxDF()`。

相关性：

- `[NVIDIA Internal]` 崩溃在 UE5 项目中是一类已知问题；
- 路径可能涉及光照/材质着色器排列；
- 该规避方案是项目特定的，不应盲目套用。

## 3. Epic issue UE-230827 —— `NodeAndClusterCull` GPU 崩溃

```text
https://issues.unrealengine.com/issue/UE-230827
```

报告的行为：

- `NodeAndClusterCull` 中的 GPU 崩溃；
- 影响多个 UE5.5+ 版本；
- 典型路径涉及虚拟阴影贴图 / Nanite 几何与 no-occlusion pass；
- 社区规避方案包括：关闭 Lumen diffuse-indirect 异步计算、加载期间关闭 RDG 异步计算、限制 Nanite 实例层级 workgroup、关闭 VSM 或 Nanite 细分、降低 overdraw。

相关性：

- 本案例的着色器标签不是 `NodeAndClusterCull`，两者不应等同；
- 但两者都属于 UE5 GPU-driven 渲染、异步计算、Nanite、虚拟阴影贴图这一大类；
- 这些规避方案对引擎侧负责人来说是合理的诊断 A/B 测试。

## 4. Streamline issue #77 —— 过早的 `PresentBefore` 钩子

```text
https://github.com/NVIDIA-RTX/Streamline/issues/77
```

报告的行为：

- 一个启用 DLSS-G 插件的 UE5.5.4 打包构建；
- 即使所有相关 CVar 都设为 0，Streamline 仍在启动时注册 DXGI `PresentBefore` 钩子；
- 该构建出现了 GPU 挂起。

相关性：

- 这是与本案例引擎版本和集成栈最接近的公开匹配；
- 它说明「功能已关闭」不一定等于「插件已卸载」或「钩子已移除」；
- 它提示了一个具体诊断：以禁用 DLSS-G/Streamline 插件加载的方式构建或配置应用，然后比较崩溃特征。

## 5. UE5 + DLSS 崩溃报告

```text
https://forums.developer.nvidia.com/t/ue5-dlss-enable-instant-crash/247686
https://forums.developer.nvidia.com/t/dlss-crashes-occasionally-on-ue5-editor/310704
https://forums.developer.nvidia.com/t/dlss-4-5-ue5-plugin-causes-crash-on-startup/366794
```

这些不是同一个崩溃。它们只能说明 UE5 + DLSS 集成历史上存在启动与运行时崩溃，插件/引擎版本兼容性很重要。

## 公开研究能解释什么

- `[NVIDIA Internal]` 是合法的 Aftermath 分类，不是损坏的名称。
- 内部着色器可能因提交的工作过重或过长而挂起。
- UE5.5+ 在异步计算、Nanite、虚拟阴影贴图路径上有已知的 GPU 挂起。
- Streamline/DLSS-G 可以在功能关闭时仍然注册钩子。

## 公开研究不能解释什么

- 为什么本地九份 dump 都定位在同一 GPC/TPC；
- 为什么 `0xe10` 在九次运行中固定；
- 停止点是 barrier、fence、内存等待，还是循环；
- 触发者是应用、驱动、某个 NVIDIA 库，还是 GPU 本身。

这些问题需要符号、内部构建或厂商侧采集。

---

[English](../../case-study/07-public-research.md)
