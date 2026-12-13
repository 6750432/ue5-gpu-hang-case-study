# 03 — 超分 / 抗锯齿矩阵

## 问题

挂起是否由某个特定的超分或抗锯齿路径导致？

## 测试

在同一大厅场景中依次测试七种配置：

1. DLSS
2. FSR
3. TSR
4. TAA
5. FXAA
6. XeSS 2
7. No AA

启动参数保持相同的 Aftermath 采集开关，其余画质设置尽量保持不变。

## 结果

七种配置产生了相同的崩溃特征。其中六份崩溃上下文被写入磁盘用于分析。

| 指标 | 结果 |
|---|---|
| 测试配置数 | 7 |
| 崩溃配置数 | 7 |
| 采集到的崩溃上下文 | 6 |
| `CrashType` | 6/6 为 `GPUCrash` |
| `PCallStackHash` | 6/6 一致 |
| 着色器 | 6/6 为 `compute_01` |
| 着色器哈希 | 6/6 为 `N/A` |
| 设备状态 | 6/6 为 `Hung` |
| 引擎复位 | 6/6 为 `true` |
| Page fault | 6/6 为 `false` |
| `.nvdbg` | 6/6 缺失 |

从进程启动到崩溃的时间在 **114 秒到 679 秒**之间：

```text
114, 140, 204, 281, 540, 679 秒
```

离散度很大，但崩溃特征没有变化。

## Breadcrumb 形状

| 崩溃数 | 最后完成的标记 | 未完成的尾部 |
|---|---|---|
| 6 次中的 4 次 | `DrawIndexedInstanced` | 约 250–286 个 `ExecuteIndirect`、约 50 个 `Dispatch`、约 42–44 个 `ResourceBarrier`、9 个 draw、6 个 UAV clear、2 个 DSV clear |
| 6 次中的 2 次 | `Dispatch` | 约 289 个 `ExecuteIndirect`、约 49 个 `Dispatch`、约 42 个 `ResourceBarrier`、9 个 draw、6 个 UAV clear、2 个 DSV clear |

具体计数随已完成标记的数量略有变化，但未完成尾部的构成几乎一致。

## 解读

- 崩溃**不是** DLSS、FSR、XeSS、TSR、TAA、FXAA 或 No AA 中某一种特有的。
- 因为 No AA 也会崩溃，触发点要么：
  - 在这些模式共享的渲染路径中，要么
  - 在某个即使关闭可见的抗锯齿/超分选项也仍然活跃的组件中。
- 各模式下相同的着色器与 breadcrumb 形状，指向同一个 GPU-driven / indirect 工作负载，而不是七个独立的 bug。

存活时间跨度大，可以用大厅状态、加载进度、GPU 频率/加速行为与后台负载解释。它不是不同根因的证据。

## 注意

这个矩阵只改变用户可见的抗锯齿/超分设置，不能证明所有相关库、钩子或后台功能都已卸载。特别是帧生成或 Streamline 插件，可能在功能关闭后仍然保持加载；见 [`06-ue4-generic-plugin.md`](06-ue4-generic-plugin.md)。

---

[English](../../case-study/03-upscaler-matrix.md)
