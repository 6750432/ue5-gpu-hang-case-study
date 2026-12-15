# 案例索引

某 UE5.5.4 发行版构建中可复现 D3D12 GPU 挂起的通用技术记录。不包含游戏或公司相关标识。

## 阅读顺序

1. [`01-summary.md`](01-summary.md) — 时间线与测试范围。
2. [`02-crash-signature.md`](02-crash-signature.md) — 稳定的崩溃特征。
3. [`03-upscaler-matrix.md`](03-upscaler-matrix.md) — 抗锯齿 / 超分矩阵。
4. [`04-cache-and-saved-tests.md`](04-cache-and-saved-tests.md) — 缓存与存档实验。
5. [`05-internal-shader-stop-pattern.md`](05-internal-shader-stop-pattern.md) — `compute_01` / `[NVIDIA Internal]` 与 TPC 局部停止模式。
6. [`06-ue4-generic-plugin.md`](06-ue4-generic-plugin.md) — DLSS 指示标签与 Streamline 钩子问题。
7. [`07-public-research.md`](07-public-research.md) — 相关公开资料。
8. [`crash-pc-matrix.csv`](../../case-study/crash-pc-matrix.csv) — 14 次运行的 GPC/TPC/PC 矩阵。
9. [`evidence-and-methods.md`](evidence-and-methods.md) — 方法与局限。

## 核心结果

- 14/14 份可分析崩溃：`compute_01` / `[NVIDIA Internal]`；
- 14/14：活跃 warp 定位在 GPC 2 / TPC 3；
- `0xe10` 在 14 份中固定，另一个 PC 每次不同；
- 每个 PC 上一个活跃 warp；
- 没有 page fault，没有 faulted warp；
- `Device state=Hung`，引擎复位；
- `.nvdbg` 缺失是预期结果：内部着色器在 shader-info 收集阶段被跳过；
- `UE4 generic plugin` 是 Unreal 家族通用档位标签，不是引擎为 UE4 或遭篡改的证据；
- 在 NVIDIA App、Overlay、Nsight 全部为零进程时仍然崩溃；
- 干净重装驱动只是暂时改变，不是永久修复。

停止模式与「TPC 局部的同步等待 / 停止模式」一致。指令级确认需要把 `0xe10` 映射到 SASS/HLSL。

---

[English](../../case-study/README.md)
