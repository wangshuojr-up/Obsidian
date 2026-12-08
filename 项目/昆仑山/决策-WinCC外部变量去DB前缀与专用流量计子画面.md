---
type: 决策
project: 昆仑山
date: 2026-12-08
status: 有效
source:
  - D:\AI工作区\Antigravity\西门子 agent\docs\wincc_tia_fusion_handoff.md
tags: [架构决策, WinCC8.1, SCADA, 昆仑山]
---

# 决策：昆仑山 WinCC 变量去 DBx 前缀、复制专用流量计子画面与直写 @NOTP::SSV

## 背景

昆仑山项目在现有 `test_kls.mcp`（已有 14,614 个存量变量与原版参考母版 `P01_FT.pdl` / `cTQG_ws.Pdl` / 全局 `BasicOp`）中接入新 S7-1500（`kls` 连接）的 3,416 个外部变量与 SCADA 工艺画面。约束：严禁改动母版与存量变量，必须无缝复用原版软手动弹窗与流量计复位交互。

## 备选方案

| 方案 | 优点 | 代价 | 放弃原因 |
|---|---|---|---|
| 外部变量保留 `DB3_M_*` 全前缀 | 自动防重名 | 画面表达式冗长，违背用户简洁要求 | 与存量 14,614 变量实测去前缀已 0 冲突 |
| 直接改 `P01_FT.pdl` 或用 `TagPrefix` 复用 | 少建子画面文件 | `P01_FT.pdl` 用后缀 `_ACC/_H/_AN_R`，而 `kls` 为前缀 `Sum_FT01_*/Clr_FT01_*` | 触发母版改动红线且命名结构不兼容 |
| 开关阀左键调用全局 `BasicOp` | 少写 VBS | 全局 `BasicOp` 硬编码 `OTag & "_M"`，与 `M_*`/`A_*` 前缀命名不兼容 | 无法驱动软手动变量 |
| **去 `DBx_` 前缀 + 复制专用 `P01_FT_*.pdl` + 左键直写 7 个 `@NOTP::SSV_*`** | 零侵入原母版、100% 保留原版弹窗与样式 | 需随设备批量生成对应 `P01_FT_*.pdl` | —（选定） |

## 选定

1. 外部变量去掉 `DBx_` 前缀（单设备 DB 统一加 `<设备位号无下划线>_` 前缀，如 `5304A_SpCs1T`）；
2. 流量计复制 `P01_FT.pdl` 为设备专用子画面（如 `P01_FT_5304A.pdl`）嵌入 `HMIPictureWindow`；
3. 开关阀/泵左键直写 7 个 `@NOTP::SSV_*` 内部变量触发原版软手动弹窗（调节阀仍调原生 `BasicOpCV`）。

## 理由

- 【事实】去 `DBx_` 前缀的 3,416 个变量导入 `test_kls` 后与原有 14,614 变量及 1,495 个 Internal Tag 实测 0 冲突。
- 【事实】`TQG_5304A.pdl` + `P01_FT_5304A.pdl` 经 HMIGO + Fresh Reopen 验证 `allOk = True`，且 PLCSIM 在线联调写值与弹窗均正常。

## 后果

- 历史旧画面（如 `SXNS_5206.pdl`）残留的 `DBx_` 前缀绑定需逐页回刷统一。
- 批量扩展 `TQG_5304B~G` 时，生成器脚本需同步复制并替换对应流量计子画面绑定。

## 复审条件

- 若后续新项目不沿用 `test_kls` 旧母版且 PLC 变量统一采用 `<设备>_<元件>_M/A/Out` 后缀风格，可重新评估是否直接用 `BasicOp` 与 `TagPrefix`。
