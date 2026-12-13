# 02 — 崩溃特征

## 稳定字段

本案例中每份可分析的崩溃都包含以下字段：

| 字段 | 值 |
|---|---|
| `CrashType` | `GPUCrash` |
| `ErrorMessage` | `GPU Crash dump Triggered` |
| `RHI.Aftermath` | `true` |
| `RHI.HasAftermathCrashDump` | `true` |
| `RHI.DRED` | `true` |
| `RHI.DREDHasBreadcrumbData` | `true` |
| `RHI.DREDHasPageFaultData` | `false` |
| Aftermath `Device state` | `Hung` |
| Aftermath `Engine reset occurred` | `true` |
| Aftermath `Adapter reset occurred` | `false` |
| 着色器名 | `compute_01` |
| 着色器类型 | `Compute`（Aftermath） |
| Nsight `Shader Type` | `[NVIDIA Internal]` |
| 着色器哈希 | `N/A` |
| 着色器位置 | `N/A` |
| 着色器大小 | `3,840` 字节 |
| `.nvdbg` | 未生成 |

引擎的 `PCallStackHash` 在所有非调试层崩溃中完全一致。具体值不在公开版本中给出，因为它是与构建绑定的指纹。它不是调用栈，没有对应的二进制与符号也无法还原。

## Nsight 活跃 warp

在 Nsight Graphics 中离线打开 `.nv-gpudmp`，可以看到两行活跃 warp：

```text
compute_01 @ 0x00000d50 | 1 warp | [NVIDIA Internal] | hash N/A | location N/A
compute_01 @ 0x00000e10 | 1 warp | [NVIDIA Internal] | hash N/A | location N/A
```

每次运行变化的地址不同，`0xe10` 不变。见 [`crash-pc-matrix.csv`](../../case-study/crash-pc-matrix.csv)。

## 外层 `Hang` 与内层 `GPUCrash`

开启 D3D12 调试层的一次运行产生了外层 `CrashType=Hang`：

```text
GameThread timed out waiting for RenderThread after 120.00 seconds
```

同一崩溃目录中嵌入的 Aftermath dump 仍然报告：

```text
CrashType = GPUCrash
Shader = compute_01
Shader hash = N/A
Device state = Hung
Engine reset = true
```

外层的 `Hang` 更适合理解为次生症状：GPU 停止后渲染线程没有返回。它不是第二个根因。它不同的 `PCallStackHash` 不应被当作独立特征使用。

## Breadcrumb

DRED breadcrumb 稳定地以一批未完成的 GPU 工作结尾：

- 数百个 `ExecuteIndirect` 标记；
- 较少数量的 `Dispatch` 与 `ResourceBarrier` 标记；
- 固定的一小段 `DrawIndexedInstanced`、`ClearUnorderedAccessView`、`ClearDepthStencilView`。

在六次超分矩阵崩溃中，最后完成的标记要么是 `DrawIndexedInstanced`，要么是 `Dispatch`，其后大约有 250–290 个 `ExecuteIndirect`、约 50 个 `Dispatch`、约 42–44 个 `ResourceBarrier`、9 个 `DrawIndexedInstanced`、6 个 `ClearUnorderedAccessView`、2 个 `ClearDepthStencilView` 从未完成。

这个模式说明：GPU 在一批 GPU-driven / indirect 工作尚未完成时停止了前进。它本身不能指出是哪一次 draw 或 dispatch 导致的停止。

## 缺失项

- 没有 page fault。
- 没有 faulted warp。
- 没有适配器复位（只有引擎复位）。
- 调试层运行中没有 D3D12 校验错误。
- 没有 `.nvdbg`。
- 没有着色器哈希或着色器位置。

没有 page fault，使经典的越界访问可能性降低，但不能排除同步问题、死循环，或硬件/驱动调度问题。

---

[English](../../case-study/02-crash-signature.md)
