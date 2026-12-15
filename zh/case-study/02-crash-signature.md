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
| 着色器哈希 | `N/A`（内部着色器） |
| 着色器位置 | `N/A`（内部着色器） |
| 着色器大小 | `3,840` 字节 |
| `.nvdbg` | 未生成（预期） |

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

## `Unhandled Exception: 0x00008000` 弹窗

有些轮次会显示外层弹窗，例如：

```text
Unhandled Exception: 0x00008000
```

这不是独立的 Windows/NTSTATUS 异常码，而是 Unreal Engine 的 `ReportGPUCrash` 包装：GPU crash 或 device removal 后，引擎用 `RaiseException` 抛出应用自定义异常码。Epic 论坛的崩溃报告里可以看到调用栈 `RaiseException` → `ReportGPUCrash (WindowsPlatformCrashContext.cpp)` → `TerminateOnDeviceRemoved`，Sentry 的 Unreal SDK 文档也说明 Windows 上的 GPU crash 在 `ReportGPUCrash` 中上报。

同一崩溃目录的 `CrashContext.runtime-xml` 里仍然是 `CrashType=GPUCrash`，`PCallStack` 与弹窗地址逐行一致。把 `0x8000` 当作外层包装，不要当作独立的 CPU 崩溃。

公开引用：

```text
https://forums.unrealengine.com/t/crash-on-win-fatal-error-unknown-0x00008000-0x7ffb833b01dc/2556284
https://docs.sentry.io/platforms/unreal/configuration/gpu-crashes/
https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-raiseexception
```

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
- 没有 `.nvdbg`（见下文）。
- 没有着色器哈希或着色器位置（内部着色器路径不提供这些信息）。

没有 page fault，使经典的越界访问可能性降低，但不能排除同步问题、死循环，或硬件/驱动调度问题。

## 为什么没有 `.nvdbg`

`.nvdbg` 缺失不是单纯的「缺少符号」问题。公开的 Aftermath 集成中包含内部着色器分支：当着色器被归类为 internal 时，shader-info 收集会被跳过。如果没有记录着色器哈希或位置，就没有可附加到调试 blob 的着色器身份。

当这些信息存在时，现代驱动可以把与崩溃相关的着色器调试信息嵌入 dump。本案例的驱动版本满足这一能力。限制因素是内部着色器分类，而不是驱动嵌入调试数据的能力。

这与观察到的组合一致：

- `Shader Type = [NVIDIA Internal]`；
- `Shader Hash = N/A`；
- `Shader Location = N/A`；
- 没有 `.nvdbg`。

实际后果：向应用方要「带着色器符号的构建」可能不够。着色器身份必须来自 NVIDIA 的内部映射或厂商侧采集。该机制应结合具体 Aftermath SDK 与驱动版本确认。

---

[English](../../case-study/02-crash-signature.md)
