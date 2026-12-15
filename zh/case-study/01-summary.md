# 01 — 概述

## 环境

- GPU：NVIDIA GeForce RTX 2060（TU106-A），6 GB
- 驱动：NVIDIA 621.47
- 系统：Windows 10 19045
- 引擎：UE5.5.4 发行版构建
- 图形 API：D3D12
- 采集：引擎自带的 Aftermath 集成（`-nvaftermath -nvaftermathall`）

不包含游戏名、发行商、构建号、应用 ID 或 CrashGUID。

## 观察到的现象

大厅场景中出现可复现的 GPU 挂起。崩溃特征在不同场次之间保持稳定：

- `CrashType=GPUCrash`
- `Device state=Hung`
- `Engine reset=true`
- `DREDHasPageFaultData=false`
- 没有 `.nvdbg`（内部着色器下属于预期）
- `compute_01` / `[NVIDIA Internal]`

## 测试过的项

1. 清理 NVIDIA `.nvph` 着色器缓存；
2. DLSS / FSR / TSR / TAA / FXAA / XeSS 2 / No AA 矩阵；
3. 重置游戏存档数据；
4. 干净重装驱动；
5. NVIDIA App / Overlay / Nsight 进程隔离；
6. 电源管理与显示模式的 A/B；
7. 重复采集崩溃，统计 GPC/TPC/PC 分布。

## 结果

- 清缓存、重置存档、切换全部抗锯齿/超分模式，都没有消除崩溃。
- NVIDIA App、Overlay、Nsight 全部为零进程时，仍然崩溃。
- 干净重装驱动暂时改变了行为（稳定 30 分钟以上），但同样的崩溃后来在 100–132 秒时再次出现。
- 六轮 Instant Replay 开/关交叉测试中 3/6 复现，签名一致；Instant Replay 不是必要或充分因素。
- 14/14 份可分析崩溃定位在 **GPC 2 / TPC 3**，`0xe10` 固定。
- 停止模式与「TPC 局部的同步等待 / 停止模式」一致，但没有内部映射或厂商侧采集时，`0xe10` 处的指令仍然未知。

## 当前状态

`.nvdbg` 缺失与 Aftermath 的内部着色器路径一致：内部着色器在 shader-info 收集阶段被跳过，因此没有可嵌入的 hash/location。这不是单纯的「缺少符号」问题。

下一步是让厂商侧映射 `0xe10`，或用开发构建抓取；不建议玩家侧再做更多设置调整。

---

[English](../../case-study/01-summary.md)
