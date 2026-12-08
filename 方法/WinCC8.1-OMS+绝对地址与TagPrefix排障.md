---
type: 经验
project: 跨项目方法
date: 2026-12-08
status: 有效
source:
  - D:\AI工作区\Antigravity\西门子 agent\AGENTS.md
  - D:\AI工作区\Antigravity\西门子 agent\docs\wincc_tia_fusion_handoff.md
tags: [WinCC8.1, OMS+, SCADA, 排障, 跨项目]
---

# WinCC Classic 8.1 OMS+ 绝对地址黄金格式、TagPrefix 排雷与 3 步排障

## 场景

用 WinCC Classic 8.1 通过 `OMS+` 连接 S7-1500 / PLCSIM Advanced，遇到连接报错 `0xa201d60001fafdf8`、变量质量码 `qc = 0x4`、画面全感叹号但弹窗可写 PLC，或远端 `ssv01` 桥接心跳超时时。

## 结论

1. **`OMS+` 非安全连接黄金参数**：
   - `MCPTCONNECTION.PARAMETER` 真实格式：`7!:::::S7ONLINE!::IP:SIMATIC-ROOT-HMI:!!!16!0`（**末尾 `!0` 表示非安全连接**，且须清空旧密码哈希防 `0xa201d60001fafdf8`）。
   - 博途侧同步：取消「仅支持 PG/PC 和 HMI 安全通信」，并开启 `PUT/GET`。
2. **`OMS+` 绝对地址黄金格式（防 `qc = 0x4`）**：
   - **严禁**直接写 `%DBx.DBX/DBB/DBW/DBD`，必须使用 WinCC 8.1 原生格式并用 `HMIGO.CommitTag()` 在线刷新秒变 `qc = 0x80`：
     - `Bool`：`0001:CL:%DB{n}.%D{b}.{bit}`
     - `Byte / String`：`0001:CL:%DB{n}.%DB{b}`
     - `Int / Word`：`0001:CL:%DB{n}.%DW{b}`
     - `DInt / Real`：`0001:CL:%DB{n}.%DD{b}`
3. **嵌套画面 `TagPrefix` 排雷与 3 步 10 秒定位**：
   - 现象：弹窗能正常写 PLC，但画面全感叹号、阀门不变绿 → 根因是外层 `HMIPictureWindow` 残留非空 `TagPrefix` 拼接了变量名；挂载独立全名画面/面板时必须显式置 **`TagPrefix = ""`**。
   - 排障三步：① 原生 TCP `102` 测 PLC 连通 → ② 用 **32 位 `SysWOW64` PowerShell** 调 `HMIRuntime` 验变量 `QualityCode`（64 位 PS 无法连 32 位 WinCC COM）→ ③ 查外层 `HMIPictureWindow.TagPrefix`。
4. **SCADA 绘图与 `ssv01` 代理恢复**：
   - 画面硬约束：阀门按 `-15/-16/-21` 公式居中，叠加层放 `Layer 8`；放空（倒 U 鹅颈）与压空一律银灰（`media="air"`），排污一律深灰极简短直管；参数面板 1:1 复刻 `A003` 竖版侧边栏（`450×720` 子面板 + `450×750` 3×`150×30` 页签容器）。
   - `ssv01` 交互式代理心跳超时恢复（在远端执行）：

```powershell
Start-ScheduledTask -TaskName 'WinCC_AdminWorker_Bootstrap'
```

## 依据

- 昆仑山 `test_kls.mcp`（`CONNECTIONID = 129`，3,416 外部变量 + `TQG_5304A.pdl`）在 `ssv01` (`192.168.1.91`) 与 PLCSIM Advanced (`192.168.0.1`) 实机联调验证（`AGENTS.md` §7、`docs\wincc_tia_fusion_handoff.md` §3）。

## 失效条件

- WinCC 升级到 Unified 架构或启用强制 TLS 证书安全通信时（需改用证书通道，不再适用末尾 `!0` 参数）。

## 相关

- [[项目/昆仑山/TIA-V18阀岛直驱与WinCC融合联调]]
- [[项目/昆仑山/决策-WinCC外部变量去DB前缀与专用流量计子画面]]
- [[项目/西门子自控自动化/TIA与WinCC一体化工程总纲与红线]]
