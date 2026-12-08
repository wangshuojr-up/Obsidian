---
type: 经验
project: 跨项目方法
date: 2026-12-08
status: 有效
source:
  - D:\AI工作区\Antigravity\西门子 agent\yinduolan_s7400_project\HANDOFF_YDL_LAD.md
  - D:\AI工作区\Antigravity\西门子 agent\yipinhong_s7400_project\HANDOFF_YPH_LAD.md
tags: [STEP7, S7-400, 纯LAD, PCS7, 批编译]
---

# STEP 7 Classic / PCS 7 纯 LAD 源码（.awl）编写与批编译铁律

## 场景

用 Python 生成 `.awl` / `.sdf` 源码并经 32 位 `Simatic.Simatic.1` COM 推送至 STEP 7 Classic V5.7 / PCS 7 V10 编译 S7-300/400 程序，且要求在编辑器按 `Ctrl+1` 100% 转为原生梯形图（LAD）时。

## 结论

1. **纯 LAD 语法硬约束（违反任意一条即退回 STL 无法转梯形图）**：
   - 每个 `NETWORK` 仅放 **1 条梯级** 或 **1 个 `CALL`**（`CALL` 结尾必须加 `NOP 0;`）。
   - **严禁使用**：`JCN`、`JC`、`JU`、`BEU`、`CLR`、`SET`、以及短加 `+ 1`（加 1 必须写 `L #X; L 1; +I; T #X;`）。
   - 有条件方框统一用 **`JNB _001;` + 单条 `MOVE`/算术指令 + `_001: NOP 0;`**。**标签必须以下划线 `_` 开头（`_001~_999`）**；字母开头标签（如 `Q001`）会被 STEP 7 判为手写 STL 而拒绝转 LAD。
   - `RND` 输出目标必须先存 `DINT`，再在下一网络 `MOVE` 到 `INT`。
   - 常 0 / 常 1 分别用 `A x; AN x; = x;` 与 `A x; ON x; = x;` 实现（禁 `CLR/SET`）。
2. **固化块 LAD 属性**：`.awl` 编译后的块初始标记为 `STL`；在 SIMATIC Manager 打开块按 **`Ctrl+1`（视图 → LAD）** 验证后按 **`Ctrl+S`** 保存一次，块属性即永久转为 `LAD`。
3. **批编译提速与时间戳同步**：
   - 任何涉及 `FB` 接口/代码重编时，**必须按序同步重编对应背景 DB → 调用它们的工段 FC → `OB1`**，否则报时间戳冲突。
   - 将多个 `.awl` 合并为单个批编译源文件（参考 `scripts\push_ydl_lad_fix.py`）可避免 COM 逐源往返开销，将 42 块编译时间从 ~18 分钟压至 ~4 分钟；大规模工程（如 259 块）按依赖分层拆批（全局 DB → 通用/汇总 FC → 核心 FB → 参数 DB → 背景 DB → 工段 FC 与 OB）。
4. **本地门禁命令**（推送前必过 `error_count = 0`）：

```powershell
.\.venv\Scripts\siemens-plc-cli.exe validate-step7 <step7_bundle_dir>
```

## 依据

- 新疆银朵兰 `YDL`（118 块、1,150 网络、0 违规、42 块批编译 18m→4m）与一品红 `YPH_400`（259 块、13 批次、3,468 网络、4,066 符号、`error_count = 0`）双项目在 PCS 7 V10 / STEP 7 Classic V5.7 SP2 HF2 虚拟机实机验证通过。

## 失效条件

- 切换到 TIA Portal（S7-1200/1500 使用 SimaticML XML，不走 `.awl`）或客户允许交付 STL/SCL 源码时。

## 相关

- [[项目/银朵兰/S7-400纯LAD重构与118块编译交付]]
- [[项目/一品红/S7-400硬件组态与VTUG14阀岛地址规划]]
- [[项目/西门子自控自动化/TIA与WinCC一体化工程总纲与红线]]
