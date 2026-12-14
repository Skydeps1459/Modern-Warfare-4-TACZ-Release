# Modern Warfare 4 — TACZ Gun Pack

**简体中文** | [English](README.en.md)

[![Website](https://img.shields.io/badge/Website-GitHub%20Pages-c7f36b)](https://skydeps1459.github.io/Modern-Warfare-4-TACZ-Release/)
[![Release](https://img.shields.io/badge/Release-1.17.1--Release-3b82f6)](https://github.com/Skydeps1459/Modern-Warfare-4-TACZ-Release/releases/latest)
[![Code: MIT](https://img.shields.io/badge/Code-MIT-c7f36b)](./LICENSE)
[![Gun pack: GPL--3.0 & CC BY--NC--ND 4.0](https://img.shields.io/badge/Gun%20Pack-GPL--3.0%20%26%20CC%20BY--NC--ND%204.0-orange)](./GUNPACK-LICENSE.md)

**Modern Warfare 4** 是面向 **Minecraft Forge 1.20.1** 与 **NeoForge 1.21.1** 的 TACZ（Timeless and Classics Zero）枪包，命名空间为 `mw4`。当前最新版本为 **1.17.1-Release**，包含 **20 把枪械**、配套弹药、战术配件、特长模块（如「巧快手」）与专属换弹/检视状态机。

- **官网与更新日志**：<https://skydeps1459.github.io/Modern-Warfare-4-TACZ-Release/>
- **官方加密包下载**：[GitHub Releases](https://github.com/Skydeps1459/Modern-Warfare-4-TACZ-Release/releases)

> **分发说明**：本公开仓库（`Modern-Warfare-4-TACZ-Release`）仅用于托管官网、更新日志、文档与 **Arcana 加密后的枪包正式发布包**，不包含且不再提供 `assets/`、`data/` 等枪包源文件。Lite 包已冻结，仅维护主包 `Modern Warfare 4`。

---

## 枪械一览（20 把）

| 类别 | 枪械 |
| --- | --- |
| 突击步枪 / 战斗步枪 | M16A1、AK-47、AK-74M、AN-94、HK416D、HK433（半成品缺音效）、M15 MOD 0、URGI、MCX SPEAR LT、SCAR-H、FN FAL、HK G3 |
| 冲锋枪 | ISO45-明日灭绝 |
| 精确射手步枪 | HK G28 |
| 狙击步枪 | AWP、MRAD、M700 |
| 轻机枪 | RPK |
| 手枪 | 沙漠之鹰、HK MK23 |

同时包含 `5.45×39mm`、`5.56×45mm`、`7.62×39mm`、`.308 Winchester`、`.338 Lapua Magnum`、`.50 AE`、`.45 ACP` 等弹药，以及倍镜、扩容弹鼓、战术枪托与「巧快手」等模块配件。

---

## 安装与依赖

### 前置模组
- **TACZ（Timeless and Classics Zero）**：`1.1.4+`（语义基线为 Forge 1.20.1 `1.1.8`）
- **tacz-mesh-loader**：用于加载 `poly_mesh` 高精度枪械与抛壳模型（**必需**）

### 安装步骤
1. 前往 [官网](https://skydeps1459.github.io/Modern-Warfare-4-TACZ-Release/) 或 [Releases](https://github.com/Skydeps1459/Modern-Warfare-4-TACZ-Release/releases) 下载 `Modern Warfare 4-<version>.zip`（内置加密包体 `recursion/taczpack.dat`）。
2. 将压缩包**原样**放入游戏实例的 `.minecraft/tacz/` 目录中，**不要解压**。
3. 启动游戏或执行 `/tacz reload`。若需覆盖更新已加载的枪包，请先**完全退出游戏**再替换。

> 如遇动画或模型加载异常，可参考 [`docs/troubleshooting.md`](./docs/troubleshooting.md) 进行排查。

---

## 下载线路与官网

官网前端与静态 API 由 [`web/`](./web) 驱动，并通过 GitHub Actions 自动构建部署至 GitHub Pages：

- **智能加速主下载**：每日自动测速筛选当前最稳定的 GitHub 加速节点，同时保留 GitHub Release 直链作为备用。
- **国内网盘分流**：提供中国移动云盘、夸克网盘分流入口与实时提取码展示（蓝奏云分流已下线并保留公告）。
- **版本与更新日志**：首页展示最近 3 个枪包正式版本，独立日志页同步完整历史更新说明与校验信息；网页自身更新记录在 `web/website-updates.json`。
- **发布策略**：完整版本与 Hotfix 规范见 [`RELEASE_POLICY.md`](./RELEASE_POLICY.md)。

---

## 仓库结构与本地校验

```text
web/                       官网静态资源、Node.js 后端、枪械展示快照与测试
release-notes/             各版本发布说明与模板
docs/                      故障排查等辅助文档
.github/workflows/         GitHub Pages 构建、镜像测速与 Issue 限制工作流
```

本地启动官网与运行测试（需 Node.js 22+）：

```powershell
node --test web/test/server.test.mjs
node web/server.mjs
```

启动后访问 `http://localhost:3000`。更多环境变量与管理后台说明见 [`web/README.md`](./web/README.md) 与 [`web/admin/README.md`](./web/admin/README.md)。

---

## 开源与授权协议

- **枪包内容**（模型、动画、贴图、音效、数据与加密包体）：遵循 TACZ 项目的 **GPL-3.0** 与 **CC BY-NC-ND 4.0**（署名-非商业性使用-禁止演绎 4.0 国际许可协议），详见 [`GUNPACK-LICENSE.md`](./GUNPACK-LICENSE.md) 与 [`GUNPACK-LICENSE.txt`](./GUNPACK-LICENSE.txt)。
- **网站代码与文档**（`web/`、`docs/`、`release-notes/`）：采用 **MIT** 协议授权，详见 [`LICENSE`](./LICENSE)。
