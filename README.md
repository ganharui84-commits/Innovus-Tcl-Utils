# Innovus Tcl Utils · 扫描链端口配对

[使用步骤与示例](scripts/dft-utils/README.md) · [Tcl 源码](scripts/dft-utils/auto_scan_Reorder.tcl) · [LEON 物理设计流程](https://github.com/ganharui84-commits/physical-design-flow)

在 LEON 的布局实验中，扫描链的输入和输出按编号命名。手工逐条写 `specifyScanChain` 容易在编号不连续时配错端口。这个 Tcl 脚本在已载入设计的 Innovus 会话里查询顶层端口，按编号核对两端，并为找到的端口对声明扫描链。

## 脚本做了什么

| 顶层端口 | 处理结果 |
| --- | --- |
| `BG_scan_in` 和 `BG_scan_out` | 声明 `chain_1` |
| 只有 `BG_scan_in_2` | 跳过第 2 条，继续检查后续编号 |
| `BG_scan_in_4` 和 `BG_scan_out_4` | 在枚举范围内声明 `chain_4` |

脚本用 `dbGet` 查端口，用 `specifyScanChain` 定义起止点。物理重排由后续流程调用 `scanReorder` 完成。日志里的配对数只统计已发出的声明，链内触发器的顺序和连通性需要另行核查。

## 在自己的设计上使用

1. 对照 [端口命名和编号上限](scripts/dft-utils/README.md) 核对输入，尤其留意 `_1` 后缀和跳号。
2. 从干净的设计检查点开始。只想清点端口时，先运行说明里的两条查询命令。
3. 在布局前载入脚本，将输出与 DFT 端口清单逐一比对，确认后再进行布局和重排。

## 项目背景

开发环境为 Cadence Innovus，原始实验对象为 LEON 处理器。仓库保留了端口配对脚本和用法，复现实验需自行准备设计数据库及 DFT 约束。

## 作者

Li Yihao（李艺浩） · 南京邮电大学通达学院 · 集成电路设计与集成系统

[GitHub](https://github.com/ganharui84-commits) · [联系作者](mailto:ganharui84@gmail.com)
