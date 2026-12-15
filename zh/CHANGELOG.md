# 更新记录

## 2026-12-15 — v1.2 十四次数据、交叉测试、0x8000 与 GitHub 研究

- 可分析崩溃矩阵从 9 份扩展到 14 份；14/14 同签名。
- 新增六轮 Instant Replay 开/关交叉测试：总体 3/6 崩溃；开 2/3，关 1/3。没有证据表明 Instant Replay 是必要或充分因素。
- 补充 `Unhandled Exception: 0x00008000` 是 Unreal Engine `ReportGPUCrash` 外层包装的说明。
- 新增 GitHub/开源研究引用：Sentry Teapot、unreal-tower、NVIDIA Aftermath samples、slang-rhi、Streamline、FidelityFX。
- 未加入任何游戏、公司或应用特定标识。

## 2026-12-14 — v1.1 中性措辞、中文版、MIT、发现修订

- 05 从 `internal-shader-deadlock` 更名为 `internal-shader-stop-pattern`；正文只支持同步等待假设。
- 两处 `bug` 断言改为 `issue`，弱化两处强断言。
- 新增 `zh/` 完整中文版（14 篇，双向互链）。
- 仓库许可改为 MIT。
- 明确 `UE4 generic plugin` 是 Unreal 家族通用 NGX 档位标签，不是引擎为 UE4 或遭篡改的证据。
- 将旧通用档位记录为兼容性线索，而不是 bug 指标。
- 补充 `.nvdbg` 缺失的机制：内部着色器在 shader-info 收集阶段被跳过。
- 增加公开检索可比性说明：`compute_01` 是兜底标签，标签相同不代表同一故障。
- 未加入任何游戏、公司或应用特定标识。

## 2026-12-14 — v1.0 公开通用案例

- 首次公开发布脱敏版本。
- 加入通用崩溃特征、9 次运行的 GPC/TPC/PC 矩阵、抗锯齿/超分矩阵、缓存/存档测试、内部着色器停止模式分析、UE4 generic plugin 说明与公开研究引用。
- 移除所有游戏/产品/公司标识、构建号、AppID、CrashGUID、安装路径、个人数据、原始 dump、日志、minidump、注册表快照与安全组件细节。
- 加入免责声明、安全政策、发布说明与许可证。

---

[English](../CHANGELOG.md)
