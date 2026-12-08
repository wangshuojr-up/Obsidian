---
type: 决策
project: 金诃藏药
date: 2026-12-08
status: 有效
source:
  - D:\项目\2026 金珂藏药\金诃藏药3D漫游\RETRO.md
tags: [架构决策, ThreeJS, 3D漫游, 金诃藏药]
---

# 决策：3D 自控漫游采用静态 JSON 数据管线与槽位 InstancedMesh 合批

## 背景

金诃藏药水提核心区需交付独立离线 Web 3D 自控配置评审系统，覆盖 828 个精确溯源自控点位、368 条管路与三层建筑结构。约束：离线双击即可运行（无后端数据库）、必须清晰辨认阀门/定位器/表头形态、且需频繁依据三方审计意见微调挂点并保证 100% IO 对账。

## 备选方案

| 方案 | 优点 | 代价 | 放弃原因 |
|---|---|---|---|
| 前端直读 CAD/Excel 动态构建 | 少一层构建脚本 | 浏览器端解析重、难以做严格三方 IO/几何门禁、离线慢 | 无法低成本保证 828 点精确对账与启动速度 |
| 前端硬编码坐标 + 逐台建 Mesh | 上手最快 | 828 个多部件仪表产生数千 draw calls 掉帧，微调坐标易漏改 | 性能与可维护性均不达标 |
| **Python 管线输出静态 JSON + `mapping/*.json` + 13 类 `InstancedMesh` 合批** | 数据校验与渲染解耦；draw calls 控在 ~50；离线秒开 | 需维护构建脚本及 `allMaterials` 剖面裁剪表 | —（选定） |

## 选定

采用 **Python 数据管线 + 独立 `tools/mapping/*.json` 挂点表输出静态 JSON**，前端按 13 类精细仪表槽位使用 `InstancedMesh` 合批渲染。

## 理由

- 【事实】`build_dataset.py --check` 一次执行即可同时校验 828 点 IO 合计（DI/DO/AI/AO/阀岛 DO）与 390+ 阀门前后管路连续性（`>=0.14 m`），避免了人工肉眼核对遗漏。
- 【事实】13 类精细多材质仪表经 `InstancedMesh` 合批后，全场景 draw calls 稳定在 ~50，无头 SwiftShader 与普通办公本均可流畅交互。
- 【事实】配合 `web/server.mjs` 静态托管 `web/dist/`，彻底消除离线部署时的环境依赖。

## 后果

- 每次调整点位或管道必须重跑 `build_dataset.py --check` + `npm run build` 才能更新离线产物。
- 新增任意材质必须同步登记到 `allMaterials` 供单侧剖面裁剪，且动态流体动画不能复用 `InstancedMesh`（已单独改为普通 `Mesh` 池）。

## 复审条件

- 若未来接入实时 OPC UA / WinCC 动态数据且点位规模超 5,000 点，需评估是否拆分为增量 WebSocket 推送与 LOD 分级渲染。
