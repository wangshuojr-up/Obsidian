---
type: 经验
project: 昆仑山
date: 2026-12-08
status: 有效
source:
  - D:\AI工作区\Antigravity\西门子 agent\docs\wincc_tia_fusion_handoff.md
  - D:\AI工作区\Antigravity\西门子 agent\kunlunshan_v18_bundle\阀岛箱总线IO分配总表.md
tags: [TIA-V18, WinCC8.1, Festo阀岛, 昆仑山]
---

# 昆仑山 TIA V18 总线阀岛直驱与 WinCC 8.1 融合联调基线

## 场景

继续开发昆仑山 S7-1500（TIA V18）与上位机 WinCC Classic 8.1 画面（`TQG_5304B~G`、`5222`、`R2401`、`5305A~G`）或重导外部变量时。

## 结论

1. **PLC 侧（12 套 Festo CPX-FB43 总线阀岛直驱）**：
   - `VB01 ~ VB12`（PROFINET IP `192.168.0.11 ~ .22`），共 **658** 点（AI 69 / DI 256 / DO 333），按箱分 12 张变量表 `TagTable_VB01 ~ TagTable_VB12`，全局 0 冲突。
   - **已删除所有冗余中间块**（`DB_VB01_IO ~ DB_VB12_IO`、`FC1`、`FC13`），`FC10_模拟量变换` 与 `FC11_阀门输出汇总` 直接读写物理 `%IW / %Q` 地址；总线阀岛 AI 注释保留 `[VBxx]` 前缀，控制柜 AI 去 `[控制柜]` 前缀。
   - 源包位置：`D:\AI工作区\Antigravity\西门子 agent\kunlunshan_v18_bundle\`（含官方 `GSDML-V2.34-Festo-CPX-20250531.xml`）。
2. **WinCC 侧（`ssv01` 工程与已验收模板）**：
   - 工程位置：`ssv01` (`192.168.1.91`) 上 `C:\test_kls\test_kls\test_kls.mcp`，目标 `OMS+` 连接 **`kls`**（`CONNECTIONID = 129`），已连 PLCSIM Advanced (`192.168.0.1`) 绿灯。
   - 外部变量：3,416 个无 `DBx_` 前缀变量已导入 19 个 ASCII 分组（`DB3~DB33`，导出源 `kunlunshan_v18_bundle_WinCC通信变量表_3-33.csv`），`Internal Tag`（1,495 个）与其他连接零改动。
   - 黄金模板画面：`TQG_5304A.pdl` + 专用流量计子画面 `P01_FT_5304.pdl` / `P01_FT_5304A.pdl`（生成器 `scripts\deploy_tqg_5304a.py`，3D 提取罐素材用 Python Pillow 2× 超采样采样 `过滤器_5202.png` 材质以统一色温）。
3. **待办收尾**：
   - `TQG_5304A.pdl` 拍板后参数化 `deploy_tqg_5304a.py` 批量生成 `TQG_5304B~G`（同步替换 `_A`→`_B.._G` 与公用溶媒流量计 `FT01/02/03_5304`）。
   - `SXNS_5206.pdl` 仍残留旧版 `DBx_` 前缀绑定（`TQG_5201.pdl` 已清），需按新规则重绑。

## 依据

- `docs\wincc_tia_fusion_handoff.md` §1、§3、§4 实测：`TQG_5304A.pdl` 经 HMIGO + Fresh Reopen 校验 `allOk = True`；`src/siemens_wincc_mcp/` 单测 `uv run pytest -v` 29/29 通过。
- 远端桥接脚本实际位于 `ssv01` 的 `D:\Codex\wincc-engineering-probe\` **根目录**（非 `\scripts\`）。

## 失效条件

- 昆仑山 PLC `DB3~DB33` 结构改动（如煎煮次数调整）后，必须重导通信变量表并用 `HMIGO.CommitTag()` 全量刷新偏移量。

## 相关

- [[项目/昆仑山/决策-WinCC外部变量去DB前缀与专用流量计子画面]]
- [[方法/WinCC8.1-OMS+绝对地址与TagPrefix排障]]
- [[项目/西门子自控自动化/TIA与WinCC一体化工程总纲与红线]]
