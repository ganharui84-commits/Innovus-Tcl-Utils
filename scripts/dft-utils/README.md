# 在 Innovus 中配对扫描链端口

[返回项目首页](../../README.md) · [查看 auto_scan_Reorder.tcl](auto_scan_Reorder.tcl)

运行环境为已载入设计的 Innovus 会话。以下路径以仓库根目录为当前工作目录，文件名中的大写 `R` 需要保留。

## 1. 先检查顶层端口

```tcl
dbGet top.terms.name BG_scan_in*
dbGet top.terms.name BG_scan_out*
```

脚本把单独返回的 `0x0` 视为没有匹配项。先将查询结果与设计的 DFT 清单对照。

- 第 1 条链使用无后缀端口 `BG_scan_in` 和 `BG_scan_out`。当前逻辑会跳过 `BG_scan_in_1` 和 `BG_scan_out_1`。
- 从第 2 条开始，脚本用相同编号构造 `BG_scan_in_N` 和 `BG_scan_out_N`，只处理两端都存在的编号。
- 枚举上限为 `max(输入匹配数, 输出匹配数) + 10`。例如，若只有一对端口且编号为 32，脚本只检查到 11。遇到这种情况，先根据实际编号调整工作副本中的上限或枚举逻辑。

## 2. 从检查点载入脚本

保留可恢复的设计检查点。如果已有扫描链定义，先检查名称和端口是否冲突。下列命令会修改当前会话的链定义。

```tcl
source ./scripts/dft-utils/auto_scan_Reorder.tcl
```

例如，设计里有完整的无后缀端口对、单独的 `BG_scan_in_2` 和完整的 `_4` 端口对。可以预期脚本发出以下两条声明，无需手动再执行一遍。

```tcl
specifyScanChain chain_1 -start BG_scan_in -stop BG_scan_out
specifyScanChain chain_4 -start BG_scan_in_4 -stop BG_scan_out_4
```

这时应看到 3 个输入、2 个输出、上限 13 和 2 条已配对的链。第 2 条缺少输出。若它在预期清单内，先查端口命名或网表版本，再继续布局。

## 3. 接入原项目的布局流程

以下是原项目在端口声明之后使用的命令。`-place_global_ignore_scan true` 是该实验的布局选项。复用前请核对本项目的扫描链约束和当前 Innovus 版本的命令说明。

```tcl
setPlaceMode -place_global_ignore_scan true
place_opt_design
scanReorder
```

重排后检查每条链的起点、终点、链长和未纳入链的扫描单元，再对照 DFT 检查结果。若配对数异常，先排查端口清单、编号上限和已有链定义。

## 示例的验证范围

用 Tcl 替身模拟 `dbGet` 的端口查找和 `specifyScanChain` 的调用记录，核对了七组输入。下表中的编号表示预期发出声明的链。

| 输入 | 预期结果 |
| --- | --- |
| 两端均无匹配 | 0 条，打印缺少端口提示 |
| 仅无后缀的一对 | `chain_1` |
| 无后缀、`_4` 成对，`_2` 只有输入 | `chain_1`、`chain_4` |
| `_1`、`_2` 均成对 | 仅 `chain_2` |
| 仅 `_32` 成对 | 0 条，编号超出上限 |
| 仅无后缀输入 | 0 条，缺少输出 |
| 仅 `_11` 成对 | `chain_11`，恰好位于上限 |

这组测试覆盖名称配对和循环边界。实际的链定义、物理重排及其时序影响需要在 Innovus 设计数据库中验证。
