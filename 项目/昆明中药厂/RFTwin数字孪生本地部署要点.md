---
type: 经验
project: 昆明中药厂
date: 2026-12-08
status: 有效
source:
  - D:\项目\2025-昆明中药厂\2026\10.备份数据\RFTwin-本地部署说明.md
tags: [数字孪生, RFTwin, FastAPI, ThreeJS, 昆明中药厂]
---

# RFTwin 数字孪生本地启动与已知坑点速查

## 场景

在 `D:\项目\2025-昆明中药厂\2026\10.备份数据\RFTwin` 启动或排障 3D 数字孪生演示系统（FastAPI 后端 + React Three Fiber 前端）时。

## 结论

1. **标准启动命令与连通判据**：

```bat
cd /d D:\项目\2025-昆明中药厂\2026\10.备份数据\RFTwin
.venv\Scripts\activate
npm run dev:all
```

- 也可双击 `start_robot_factory.bat`（前提先激活 `.venv` 或将其加入 PATH）。
- 验收判据：`http://localhost:8000/api/health` 返回 `200`（`run_id: LIVE-001` 且 `seq` 递增）；前端页面顶部徽标显示 **`LIVE`** 表示后端与 `ws://localhost:8000/ws` 已连通（显示 **`LOCAL DEMO`** 则表示后端未启动，正在播放本地回放快照）。
2. **四个高频避坑点**：
   - **后端入口模块**：手动跑 `uvicorn` 必须指定 `apps.factory_backend.main:app`，**不是** `backend.app:app`。
   - **Hyper-V 保留端口冲突（`WinError 10013`）**：`dev:all` 会按 `8000 → 8010 → 8080 → 8800 → 18000` 自动探测可用端口，前端 Vite 自动代理 `/api` 与 `/ws` 到 `TWIN_PORT`；如需指定端口，先执行 `set TWIN_PORT=8010`。前端 5173 被占用时会自动换到 5174。
   - **`/openapi.json` 返回 500 属已知无害兼容问题**：由 Pydantic `ForwardRef` 与 FastAPI 文档生成冲突引发，仅影响 `/docs` Swagger 页，**不影响 REST API 与 WebSocket 正常收发**；查接口清单直接看 `apps/factory_backend/main.py`。
   - **演示脚本入口**：完整演示链路（C-03 故障注入 → What-if 分支 → AMR 避障 → 派工审计 → 能耗视图）按仓库 `docs/DEMO.md` 执行。

## 依据

- `RFTwin-本地部署说明.md` 实测（`.venv` Python `3.13.14`，FastAPI `0.141.1` / Uvicorn `0.46.0` / Pydantic `2.13.5` / ONNXRuntime `1.25.1`，157 个 pytest 用例）。

## 失效条件

- 上游仓库重构后端包路径或升级 FastAPI/Pydantic 修复 `ForwardRef` 文档生成问题后。

## 相关

- [[项目/昆明中药厂/MES局域网部署与边车启动排障]]
- [[项目/金诃藏药/3D漫游交互与单侧剖面避坑]]
