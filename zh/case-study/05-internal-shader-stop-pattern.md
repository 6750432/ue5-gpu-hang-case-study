# 05 — `compute_01` / `[NVIDIA Internal]` 与 TPC 局部停止模式

## 着色器标签

Aftermath 报告：

```text
Shader name:      compute_01
Shader type:      Compute
Shader size:      3,840 bytes
Shader hash:      N/A
Shader location:  N/A
```

Nsight Graphics 离线打开同一份 dump 时，额外报告：

```text
Shader Type: [NVIDIA Internal]
```

`compute_01` 是一个通用兜底名称，不是有意义的 Unreal 着色器名（例如某个 pass 或材质着色器）。当哈希与位置都不可用时，不应把标签本身当作着色器的身份。

`[NVIDIA Internal]` 是 Aftermath 的着色器分类。它表示 dump 把活跃 warp 归因于一个 NVIDIA 内部着色器，而不是应用自己材质或计算通道编译出的着色器。它本身不能证明驱动 bug：内部着色器也可能正在为某个应用功能执行非常重或非常长的工作。

## 九次运行的定位

分析了九份崩溃 dump。九份的 GPC/TPC 定位完全相同：

| 运行 | 到崩溃时间（秒） | GPC | TPC | 变化的 PC | 固定的 PC | 每个 PC 的 warp 数 |
|---|---:|---:|---:|---|---|---:|
| 1 | 186 | 2 | 3 | `0xc80` | `0xe10` | 1 + 1 |
| 2 | 134 | 2 | 3 | `0xd50` | `0xe10` | 1 + 1 |
| 3 | 104 | 2 | 3 | `0xc40` | `0xe10` | 1 + 1 |
| 4 | 109 | 2 | 3 | `0xd40` | `0xe10` | 1 + 1 |
| 5 | 132 | 2 | 3 | `0xc90` | `0xe10` | 1 + 1 |
| 6 | 100 | 2 | 3 | `0xcc0` | `0xe10` | 1 + 1 |
| 7 | 121 | 2 | 3 | `0xb50` | `0xe10` | 1 + 1 |
| 8 | 109 | 2 | 3 | `0xd50` | `0xe10` | 1 + 1 |
| 9 | 131 | 2 | 3 | `0xd00` | `0xe10` | 1 + 1 |

所有地址都是 `compute_01` 内部的偏移。

关键观察：

- **9/9** 份 dump 的活跃 warp 都定位在同一 **GPC 2 / TPC 3**。
- **9/9** 份 dump 都出现 `0xe10`。
- 另一个 PC 在八种取值之间变化：`0xb50`、`0xc40`、`0xc80`、`0xc90`、`0xcc0`、`0xd00`、`0xd40`、`0xd50`。
- 每个 PC 上恰好有 **一个活跃 warp**。
- 没有 page fault，也**没有 faulted warp**。
- 设备状态为 `Hung`，发生了引擎复位，但没有适配器复位。

## 为什么看起来像同步等待

随机的内存破坏通常会把活跃 warp 分散在多个 TPC 和多个 PC 上。这里的每个 warp 都在同一个 TPC 上，而且有一个 PC 固定不变。

这个模式更符合：

- 一个永远得不到满足的 workgroup/CTA barrier 或 fence；
- 一个 warp 在等另一个 warp 永远不会写入的数据；
- 着色器内部的 spin/wait 循环。

以上是假设，不是结论。没有 SASS/HLSL 就无法确认 `0xe10` 处是什么指令。

## 还需要什么

- `compute_01` 的内部符号，或厂商侧的采集；
- 把 `0xe10` 映射到具体指令；
- 在同一 GPU 上复现，确认 GPC 2 / TPC 3 的定位是否稳定；
- 检查在 No AA 下仍然加载的 NVIDIA 库（见 [`06-ue4-generic-plugin.md`](06-ue4-generic-plugin.md)）。

## 不应得出的结论

- 不要因为 `[NVIDIA Internal]` 就断定「一定是驱动 bug」。
- 不要因为 9/9 定位在同一 TPC 就断定「一定是硬件缺陷」。
- 不要把 `compute_01` 当成真实的着色器名去搜索。

这是一个强线索，不是定论。

---

[English](../../case-study/05-internal-shader-stop-pattern.md)
