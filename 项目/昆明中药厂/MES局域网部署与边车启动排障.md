---
type: 经验
project: 昆明中药厂
date: 2026-12-08
status: 有效
source:
  - D:\项目\2025-昆明中药厂\2026\10.备份数据\mes系统\.workbuddy\memory\MEMORY.md
  - D:\项目\2025-昆明中药厂\2026\10.备份数据\mes系统\.workbuddy\memory\2026-09-30.md
  - D:\项目\2025-昆明中药厂\2026\10.备份数据\mes系统\README.md
tags: [MES, 局域网部署, workerd, 昆明中药厂]
---

# 昆明中药厂 MES (8787 + 3001 边车) 局域网启动与反复宕机排障

## 场景

局域网访问 `http://192.168.1.171:8787` 打不开、构建 MES 前端，或在无 `pnpm` 的本机重启 `D:\项目\2025-昆明中药厂\2026\10.备份数据\mes系统` 时。

## 结论

1. **双进程架构与启动失败三大根因**：
   - 对外入口：`0.0.0.0:8787`（wrangler / `workerd.exe`），前端将 `/api/production-data/*` 代理到 Express 生产数据边车 `127.0.0.1:3001`。
   - **根因 1（最常重犯）**：服务**不随开机自启**，关掉命令行窗口即停；必须人工双击 `start-mes-lan.cmd` 保持窗口开启。
   - **根因 2（8787 硬依赖 3001 与 `.env.production-data`）**：`scripts/lan-deployment.mjs` 先校验 `.env.production-data` 存在并等 3001 的 SQL 健康检查（10s 预算）通过后才起 8787。缺失该文件会第一步直接 `exit(1)`；首次部署复制 `.env.production-data.example` 为 `.env.production-data`（默认连 `.\SQLEXPRESS` + `ODBC Driver 17` + `.\WinCC`，**切勿提交或外传 `.dev.vars` 与 `.env*`**）。
   - **根因 3（公用网络防火墙）**：`192.168.1.x` 在本机被 Windows 判为「公用网络(Public)」，外机连不上时以管理员运行 `fix-mes-firewall.cmd` 重建针对 `workerd.exe` 的 Public+Private 入站规则。
2. **本机无 `pnpm` 与构建沙箱限制**：
   - 本机仅装 Node v24.19.0（无 `pnpm`），`start-mes-lan.cmd` 会自动回退到 `node scripts\run-framework.mjs build` 与 `node scripts\lan-deployment.mjs`。
   - **禁止在 WorkBuddy 沙箱执行完整构建**：safe-delete 保护拦截单轮 `>50` 文件删除，会卡在 vinext 的 `cleanBuildOutput`；完整构建务必在普通终端执行：

```powershell
Set-Location "D:\项目\2025-昆明中药厂\2026\10.备份数据\mes系统"
# 强制重建并启动（needs-build.mjs 不监听 services/，边车改动不触发前端重建）
$env:MES_FORCE_BUILD = "1"
.\start-mes-lan.cmd
```

3. **编码硬约束**：`.cmd` 脚本内提示语一律用英文（路径含中文，GBK 代码页下中文提示易乱码）；所有 SQL Server / WinCC 查询保持只读。

## 依据

- `2026-09-30.md` 实测：补齐 `.env.production-data` 后，3001 健康接口 3s 返回 `ok:true`（TLG 6 段 / ALG 86 / 报警 3,270 行），`127.0.0.1:8787` 与 `192.168.1.171:8787` 均返回 200；同期发现本机第二网卡 `10.219.137.x` 为 DHCP 变动地址，仅 `192.168.1.171` 稳定。

## 失效条件

- 后续将 MES 注册为 Windows 服务（NSSM / 计划任务）实现自启，或改用独立部署主机时。

## 相关

- [[项目/昆明中药厂/WinCC归档连接器0x8004710A故障诊断]]
- [[项目/昆明中药厂/RFTwin数字孪生本地部署要点]]
