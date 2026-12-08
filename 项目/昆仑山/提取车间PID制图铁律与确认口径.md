---
type: 经验
project: 昆仑山
date: 2026-12-08
status: 有效
source:
  - D:\项目\2026-昆仑山\HANDOFF_昆仑山PID.md
tags: [PID, CAD, ZWCAD, 703规范, 昆仑山]
---

# 昆仑山提取车间 P&ID (KLS.PI) 制图口径与 vN 递增交付流程

## 场景

继续修改或迭代 `D:\项目\2026-昆仑山\昆仑山提取车间PID自控流程图-vN.dwg`（当前最新为 `v5.dwg`，9 页、54,040 实体）时。

## 结论

1. **版本与清册红线**：
   - 严禁覆盖旧版，每次导出递增版本号（下次输出 `v6.dwg`）。
   - 与 `D:\项目\2026-昆仑山\昆仑山-IO清册20261015.xlsx` 保持 1:1 **零多配、零漏配**；凡涉清册变更必须先返回「新增/修改/删除」对照表确认。
2. **已确认的工艺与位号口径**（勿反复询问或改回原工艺图）：
   - 醇提 3T 提取罐位号按 IO 清册标为 **`R2401`**（原工艺图标 `5201`）；P3/P6 过滤器已 1:1 还原昆仑山原生单联提取液过滤器图块 `A$C57d87317`。
   - 原工艺图中的前处理、MVR `5104a-d`、醇沉罐 `5301ab`、乙醇回收塔 `5208`、乙醇罐区 `5211~5214` 均不在 IO 清册内，**不画**。
   - 已落地口径备注：`5304A~G` 的 `CS03` 改 `DN50`；`5222` 的 `QS07/QS10` 改 `DN50`、`DS01` 改 `DN100`、`DS03` 改 `DN200`；`R2401` 取消侧出液 `QS03` 与投料桶 `SV03~SV05`、`CS03` 改 `DN50`；`5206` 不画无设备 `LT01-5216A~B`、`QS01-5216A~B` 改为 `5303A~B` 进液阀 `QS02-5303A~B`、`QS08` 改 `DN40`、`QS10` 改 `DN50`、`DS03` 改 `DN150`。
3. **703 制图硬规范与导出链**：
   - 图号 `KLS.PI`，9 页横向 `580 mm` 合并为单文件原生 `AC1027` `.dwg`（ZWCAD 2026 `SAVEAS 2013`）；工艺管宽恒定 `0.50 mm`；管端流向文字距邻管 `>= 15 mm`；双反馈统一用零缝隙 `LSO/LSC` 红框（严禁文字写“双反馈”）；泵后流量计置于三通前公共立管。
   - 修改链路：改 `build_kls_*.mjs` → 单页 `pid_linter.mjs --project KLS.PI`（要求 `Errors: 0 | Warnings: 0`）→ `merge_project_pid.mjs` → PowerShell `.NET Encoding.GetEncoding(936)` UTF-8 转 GBK（本机无系统 Python）→ `C:\Program Files\ZWSOFT\ZWCAD 2026\ZWCAD.exe` 导出 → `msedge.exe --headless=new` 截 PNG 肉眼复核。

## 依据

- `D:\项目\2026-昆仑山\HANDOFF_昆仑山PID.md` §1、§3（全局技能：`C:\Users\ws\.gemini\config\skills\pid-703-drafting\SKILL.md`；已验证 P3~P9 逐页 Linter 0 Error / 0 Warning，且已缓存 `C:\work\kls_pid_v5.dxf` 供 WinCC 侧解析）。

## 失效条件

- 业主签发新版 IO 清册（替换 `昆仑山-IO清册20261015.xlsx`）或 ZWCAD 升级路径变更。

## 相关

- [[项目/昆仑山/TIA-V18阀岛直驱与WinCC融合联调]]
