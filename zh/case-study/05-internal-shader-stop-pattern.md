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

## 十四次运行的定位

分析了十四份崩溃 dump。十四份的 GPC/TPC 定位完全相同：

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
| 10 | 114 | 2 | 3 | `0xb60` | `0xe10` | 1 + 1 |
| 11 | 112 | 2 | 3 | `0xcc0` | `0xe10` | 1 + 1 |
| 12 | 147 | 2 | 3 | `0xbf0` | `0xe10` | 1 + 1 |
| 13 | 118 | 2 | 3 | `0xc40` | `0xe10` | 1 + 1 |
| 14 | 143 | 2 | 3 | `0xbf0` | `0xe10` | 1 + 1 |

所有地址都是 `compute_01` 内部的偏移。

关键观察：

- **14/14** 份 dump 的活跃 warp 都定位在同一 **GPC 2 / TPC 3**。
- **14/14** 份 dump 都出现 `0xe10`。
- 另一个 PC 在十种不同取值之间变化：`0xb50`、`0xb60`、`0xbf0`、`0xc40`、`0xc80`、`0xc90`、`0xcc0`、`0xd00`、`0xd40`、`0xd50`。
- 每个 PC 上恰好有 **一个活跃 warp**。
- 没有 page fault，也**没有 faulted warp**。
- 设备状态为 `Hung`，发生了引擎复位，但没有适配器复位。

## Instant Replay 开/关交叉测试

2026-12-15 进行了六轮大厅会话，按 Instant Replay 开、关、开、关、开、关交替（各三次）。

| 轮次 | Instant Replay | 会话时长 | 结果 | GPU 利用率峰值 | Event 153 |
|---|---|---:|---|---:|---|
| 1 | 开 | 205 秒 | 未崩 | 70% | — |
| 2 | 关 | 171 秒 | 147 秒时 GPUCrash，变化 PC `0xbf0` | 89% | 12:50:32 |
| 3 | 开 | 142 秒 | 118 秒时 GPUCrash，变化 PC `0xc40` | 100% | 12:52:58 |
| 4 | 关 | 511 秒 | 未崩 | 71% | — |
| 5 | 开 | 174 秒 | 143 秒时 GPUCrash，变化 PC `0xbf0` | 100% | 13:04:38 |
| 6 | 关 | 320 秒 | 未崩 | 81% | — |

三次崩溃签名相同：`GPUCrash`、`compute_01`、`[NVIDIA Internal]`、`GPC 2 / TPC 3`、`0xe10` 固定、无 page fault。Event 153 正好出现三次，与三次崩溃对应。

结果：

- 总体：3/6 个会话崩溃；
- 开 Instant Replay：2/3 崩溃；
- 关 Instant Replay：1/3 崩溃。

这不能说明 Instant Replay 是必要或充分因素：两种模式都崩，也都有没崩的轮次。样本量很小。之前录制时 7 分钟未崩，属于轮间正常波动。

三次崩溃轮次在 Event 153 的精确时刻 GPU 利用率达到 89–100%；未崩轮次峰值 70–81%。这可能提示负载尖峰，但 100% 也可能是挂起后 GPU 卡住的读数，不能当因果证明。

这次重启后的系列（3/6）低于之前的系列（11/11）。这与挂起依赖状态/时序、并非每个会话必然发生是一致的。

## 为什么看起来像同步等待

随机的内存破坏通常会把活跃 warp 分散在多个 TPC 和多个 PC 上。这里的每个 warp 都在同一个 TPC 上，而且有一个 PC 固定不变。

这个模式更符合：

- 一个永远得不到满足的 workgroup/CTA barrier 或 fence；
- 一个 warp 在等另一个 warp 永远不会写入的数据；
- 着色器内部的 spin/wait 循环。

以上是假设，不是结论。没有 SASS/HLSL 就无法确认 `0xe10` 处是什么指令。

## 为什么 `.nvdbg` 不能解决这个问题

公开的 Aftermath 集成会对内部着色器跳过 shader-info 收集。因此，即使驱动有能力嵌入着色器调试信息，这份 dump 仍然没有 hash/location，也没有 `.nvdbg`。普通符号构建未必能提供可用的映射；身份必须来自 NVIDIA 的内部映射或厂商侧采集。

## 还需要什么

- NVIDIA 对该内部着色器的映射，或能暴露其身份的内部构建/采集；普通符号构建可能不够，因为 Aftermath 会跳过内部着色器；
- 把 `0xe10` 映射到具体指令；
- 在同一 GPU 上复现，确认 GPC 2 / TPC 3 的定位是否稳定；
- 检查在 No AA 下仍然加载的 NVIDIA 库（见 [`06-ue4-generic-plugin.md`](06-ue4-generic-plugin.md)）。

## 不应得出的结论

- 不要因为 `[NVIDIA Internal]` 就断定「一定是驱动 bug」。
- 不要因为 14/14 定位在同一 TPC 就断定「一定是硬件缺陷」。
- 不要把 `compute_01` 当成真实的着色器名去搜索。

这是一个强线索，不是定论。

---

[English](../../case-study/05-internal-shader-stop-pattern.md)
