---
type: 经验
project: 西门子自控自动化
date: 2026-12-08
status: 有效
source:
  - D:\AI工作区\Antigravity\西门子 agent\AGENTS.md
  - D:\AI工作区\Antigravity\西门子 agent\yinduolan_s7400_project\HANDOFF_YDL_LAD.md
tags: [西门子, TIA-V18, WinCC8.1, 工程规范]
---

# 西门子 TIA V18 + WinCC 8.1 一体化工具链红线与母体复刻铁律

## 场景

在 `D:\AI工作区\Antigravity\西门子 agent` 仓库开展任何西门子 S7-1500（TIA V18）、S7-400（STEP 7 Classic / PCS 7）或 WinCC Classic 8.1 自动化生成、远端编译与画面开发前。

## 结论

1. **四大不可违背安全与工程红线**：
   - **严禁自动下载至物理运行 PLC**：自动化止步于离线工程导入/编译/保存，以及 WinCC 离线与 PLCSIM Advanced 仿真联调。
   - **严禁无故重编 `TiaV18Cli.exe`**：现有二进制已完备，重编会改变签名哈希并重新触发博途 Openness 防火墙授权弹窗。
   - **严禁修改 WinCC 既有基线**：不动 `Internal Tag`（`CONNECTIONID = 0`）、无关外部连接及参考母版（`cTQG_ws.Pdl`、`P01_FT.pdl`）。
   - **严禁硬编码远端凭据**：统一从本地 `.env.local` 或环境变量读取。
2. **`DTYY_V18` 经典软手动与 1s 脉冲铁律**：
   - 必须采用「底层通用 FC (`FC2/3/4/5`) + 四大输出汇总 FC (`FC10/11/12/7`) + 非优化标准集中 DB (`optimized_access=False`, `DB1/3/4/5/6/7`)」，禁止用嵌套重型 FB 堆砌软手动。
   - 1s 脉冲在 `Main [OB1]` 网络 1 取 CPU 系统时钟 `Clock_1Hz`（`%M0.5`，**勿在自定义变量表重定义 `%M0.5`**）经 `Contact + PBox` 生成 `DB1_STD.NP`；所有计时/累计均用 `NP + ADD 1 + GE` 实现，暂停天然保值。
3. **生产级母体 FB 1:1 复刻与工艺次数改造法**：
   - `agent-hub/templates/dtyy_std/` 中标准工艺 FB（`FB3_TQ`/`FB2_STQ`/`FB8_CTQ`/`FB6_SSX`/`FB5_DX`/`FB18_CIP_STQ`/`FB1_PID` 等）**严禁擅自精简删段**。
   - 增减煎煮次数（如 6 次↔5 次）时，**不删母体内部 LAD 程序段**，统一将多余次数对外管脚降级为 `Static`（初值 0），同步重生成 FB + 非优化参数 DB + 背景 DB + 工段 FC，编过 0 Error 后重导 WinCC 变量表并 `HMIGO.CommitTag()` 刷新偏移量。
4. **推送前必跑静态门禁与变量导出命令**：

```powershell
Set-Location "D:\AI工作区\Antigravity\西门子 agent"
.\.venv\Scripts\siemens-plc-cli.exe validate-bundle <bundle_dir>
.\.venv\Scripts\siemens-plc-cli.exe export-wincc-tags <bundle_dir> --dbs 3-33
```

验收铁律：博途/PCS 7 实机 `error_count == 0`；WinCC 侧 `HMIGO + Fresh Reopen` `allOk == True` 且 32 位 Runtime 质量码 `qc == 0x80`。

## 依据

- `D:\AI工作区\Antigravity\西门子 agent\AGENTS.md` §1~§7（已整合原独立子智能体规则，全局停用冗余 `siemens-plc-engineer` / `siemens-tia-engineer`）。
- 配套按需加载技能：`tia-v18-hw-valve-island`、`tia-v18-process-lad`、`tia-v18-ssv01-bridge`、`step7-s7400-classic`、`wincc-classic-scada-v8`。

## 失效条件

- 博途升级至 V19+（需重新评估 Openness DLL 与 SimaticML schema）或客户强制要求使用 S7-1500 优化块访问时。

## 相关

- [[方法/STEP7-Classic纯LAD源码编写与批编译铁律]]
- [[方法/WinCC8.1-OMS+绝对地址与TagPrefix排障]]
- [[项目/昆仑山/TIA-V18阀岛直驱与WinCC融合联调]]
