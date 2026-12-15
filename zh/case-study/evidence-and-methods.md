# 证据与方法

## 范围

这是单机、单 GPU 的案例研究。它记录观察到了什么、排除了什么；它不是受控基准测试，也不是厂商认证的诊断。

## 环境

| 项 | 值 |
|---|---|
| GPU | NVIDIA GeForce RTX 2060（TU106-A），6 GB |
| 驱动 | NVIDIA 621.47 |
| 系统 | Windows 10 19045 |
| 引擎 | UE5.5.4 发行版构建 |
| 图形 API | D3D12 |
| 采集 | 应用自带的 Aftermath 集成 |

游戏名、发行商、构建号、应用 ID、安装路径、用户名与崩溃 GUID 均已有意省略。

## 崩溃采集

应用以如下参数启动：

```text
-nvaftermath -nvaftermathall -gpucrashdebugging
```

每次崩溃产生：

- `CrashContext.runtime-xml`；
- `.nv-gpudmp`；
- 应用日志；
- minidump；
- 可用的 DRED breadcrumb 数据。

另一次诊断运行还使用了：

```text
-d3dlogwarnings -gpuvalidation -d3ddebug
```

该次运行确认 D3D12 调试层已启用，但没有产生可读的校验错误。

## Dump 分析

1. 用 `nv-aftermath-format -j` 把 `.nv-gpudmp` 解码为结构化 JSON。
2. 解析 `GPU state` 部分，提取：
   - 设备状态；
   - 引擎/适配器复位标志；
   - 着色器名、类型、哈希、位置、大小；
   - GPC/TPC 定位；
   - 活跃 warp 的 PC。
3. 仅**离线**使用 Nsight Graphics 2026.4.1 打开 dump，读取 `Crash Info → Active Warps`。
4. 把十四份 dump 汇总为 [`crash-pc-matrix.csv`](../../case-study/crash-pc-matrix.csv)。

没有对发行版进程附加实时调试器。因此分析依赖崩溃后的 GPU 状态，而不是抓取的帧或着色器 trace。

## DRED breadcrumb

解析引擎的 DRED 输出，提取：

- 标记总数；
- 已完成（`F`）与未完成（`N`）的标记数；
- 最后完成的标记类型；
- 未完成尾部的构成。

Breadcrumb 计数会随帧时序与调试层开销变化。它们只用于描述停滞负载的形状，不作为精确的命令计数。

## 监控

一个 PowerShell 监控脚本按固定间隔采样：

- 已用显存；
- GPU 利用率；
- 温度；
- 核心与显存频率；
- 板卡功耗；
- 应用进程是否存在；
- Windows 显示驱动复位事件。

用于检验显存耗尽与过热假设。

## A/B 方法

测试尽量一次只改变一个高层变量：

1. 着色器缓存状态；
2. 存档/PSO 状态；
3. 抗锯齿/超分模式；
4. NVIDIA App/overlay/调试器进程是否存在；
5. 驱动安装状态；
6. 电源管理模式；
7. 显示模式。

有些测试无法完全隔离。例如干净重装驱动同时移除或重置了驱动配置，之后的稳定期可能反映不止一个变量。相关混淆因素在各节中已说明。

## 局限

- **单 GPU、单机器。** 固定的 GPC/TPC 定位可能特定于这块 GPU 的配置，或特定于负载在它上面的映射。
- **没有着色器符号。** `compute_01`、`[NVIDIA Internal]`、哈希/位置为 `N/A`，无法做指令级归因。
- **没有 `.nvdbg`。** 发行版构建没有生成 NVIDIA 的着色器调试信息。
- **没有实时采集。** 分析无法展示挂起瞬间的完整管线状态。
- **时序不受控。** 大厅状态、加载、频率行为与后台进程都会改变存活时间。
- **部分测试是自报的。** 显示模式与电源模式的运行时间较短，并非全部有完整的监控 CSV。
- **证据缺失不等于证明。** 缓存、存档或 overlay 的阴性结果只能排除它们在测试条件下作为唯一充分原因，不能证明它们永远不影响时序。

## 数据处理

本仓库不发布原始崩溃 dump、日志、minidump、注册表导出与应用文件。它们可能包含账号标识、机器路径、内存内容与专有着色器数据。只发布派生的、聚合后的观察。

没有修改任何应用文件，没有注入 DLL，没有绕过任何保护或完整性机制。调试器只用于离线 dump 文件。

## 可复现性

拥有相同应用构建的第三方可以尝试复现：

1. 启用应用的 Aftermath 采集参数；
2. 复现大厅挂起；
3. 用 `nv-aftermath-format` 解码生成的 `.nv-gpudmp`；
4. 检查活跃 warp 是否报告为 `compute_01` / `[NVIDIA Internal]`；
5. 记录 GPC/TPC 与 PC 偏移。

具体时间会不同。有意义的比较是特征：着色器标签、着色器类型、设备状态、page fault 状态，以及 GPC/TPC/PC 模式。

---

[English](../../case-study/evidence-and-methods.md)
