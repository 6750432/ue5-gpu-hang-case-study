# UE5.5.4 D3D12 GPU 挂起案例研究

> English：[README.md](../README.md)

一份独立、已脱敏的技术案例记录：某 UE5.5.4 发行版构建中出现可复现的 D3D12 GPU 挂起。

> 本仓库不是官方文档，与任何产品发行商、平台方、NVIDIA 或 Epic Games 均无隶属关系。
>
> 使用、复制或引用前，请阅读[免责声明](DISCLAIMER.md)。

## 为什么写这份记录

某个 UE5.5.4 项目在大厅场景中可复现地挂起 GPU。崩溃特征稳定，但无法直接定位到具体的着色器或渲染通道：着色器被归类为 `[NVIDIA Internal]`，而 Aftermath 会对内部着色器跳过 shader-info 收集。

本仓库记录：

- 崩溃特征与 Aftermath 发现；
- 抗锯齿 / 超分测试矩阵；
- 缓存与存档数据实验；
- `compute_01 / [NVIDIA Internal]` 这一发现；
- TPC 局部的 warp 停止模式；
- 用于缩小排查方向的公开资料。

不包含：游戏名、公司名、构建号、AppID、CrashGUID、原始 dump、应用日志、minidump、注册表快照或安全组件细节。

## 主要发现

- 14/14 份可分析的崩溃都停在 `compute_01`；
- 着色器类型为 `[NVIDIA Internal]`；
- 所有活跃 warp 都定位在 **GPC 2 / TPC 3**；
- 14 份 dump 中 `0xe10` 固定不变，另一个 PC 每次不同；
- 每个 PC 上只有一个活跃 warp；
- 没有 page fault，没有 faulted warp；
- `Device state=Hung`，`Engine reset=true`；
- `.nvdbg` 缺失是预期结果：内部着色器在 shader-info 收集阶段被跳过；
- `UE4 generic plugin` 是 Unreal 家族通用档位标签，不是引擎为 UE4 或遭篡改的证据；
- 在 NVIDIA App、Overlay、Nsight 全部为零进程时仍然崩溃；
- 六轮 Instant Replay 开/关交叉测试中 3/6 复现，签名一致；
- 干净重装驱动只是暂时改变，不是永久修复；
- 停止模式与「TPC 局部的同步等待」一致，但指令级确认仍需要 NVIDIA 内部映射或厂商侧采集。

## 目录结构

```text
.
├── README.md                  # 英文版
├── zh/                        # 中文版（本目录）
├── DISCLAIMER.md
├── SECURITY.md
├── PUBLICATION_NOTES.md
├── CHANGELOG.md
├── LICENSE
└── case-study/
    ├── README.md
    ├── 01-summary.md
    ├── 02-crash-signature.md
    ├── 03-upscaler-matrix.md
    ├── 04-cache-and-saved-tests.md
    ├── 05-internal-shader-stop-pattern.md
    ├── 06-ue4-generic-plugin.md
    ├── 07-public-research.md
    ├── crash-pc-matrix.csv
    └── evidence-and-methods.md
```

中文版只翻译文档，数据文件（`crash-pc-matrix.csv`）与英文版共用。

## 范围与边界

- 只做静态分析与离线 dump 分析；
- 没有修改任何游戏文件；
- 没有注入任何 DLL；
- 没有对运行中的游戏附加实时图形调试器；
- 不公开原始崩溃证据；
- 不包含游戏或公司相关标识；
- 不提供绕过、作弊或篡改指引。

详见 [免责声明](DISCLAIMER.md) 与 [发布说明](PUBLICATION_NOTES.md)；英文版见 [`DISCLAIMER.md`](../DISCLAIMER.md)。

## 许可

MIT，见 [`LICENSE`](../LICENSE)。
