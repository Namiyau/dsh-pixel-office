<p align="center">
  <img src="icon.svg" alt="Pixel Office icon" width="112">
</p>

<h1 align="center">dsh-pixel-office</h1>

<p align="center"><b>把 DeepSeek Harness 的会话，变成一栋可以看、可以点的像素办公室。</b><br>
固定像素的办公室大楼 · 面向 DSH 0.3.0-rc.2 的适配维护版</p>

<p align="center">
  <b>简体中文</b> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-0.1.3-5b7cfa?style=flat-square">
  <img alt="DSH" src="https://img.shields.io/badge/DSH-0.3.0--rc.2-6b7280?style=flat-square">
  <img alt="Web UI acceptance" src="https://img.shields.io/badge/Web%20UI%20acceptance-24%20passed-2fbf8f?style=flat-square">
  <img alt="MIT" src="https://img.shields.io/badge/license-MIT-2fbf8f?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/Namiyau/dsh-pixel-office/releases/latest">下载最新发布</a> ·
  <a href="CHANGELOG.md">更新日志</a> ·
  <a href="docs/VERIFICATION.md">验证报告</a> ·
  <a href="https://github.com/Thunderunruly/agent-office">原项目</a> ·
  <a href="https://github.com/Namiyau/dsh-pixel-office/issues">问题反馈</a>
</p>

---

## 先说人话

`dsh-pixel-office` 给 DeepSeek Harness 加了一间固定像素的办公室：

- **一整栋楼 = 所有工作区**；
- **一层楼 = 一个工作区**；
- **一间办公室 = 一个顶层会话**；
- 灯亮着，就代表里面正在干活。

从大楼点进楼层，再点进房间；点一下像素小人，就能打开对应的原生会话。它不是截图，也不是另一个聊天窗口——它读取 DSH 已经暴露的会话元数据，把正在进行的事变成一间可以观察、可以走进去的办公室。

> 本仓库是基于原项目 [Thunderunruly/agent-office](https://github.com/Thunderunruly/agent-office) 的独立适配维护版。原项目为 MIT，原始版权与许可声明完整保留；详见[原项目与许可](#原项目许可与声明)。

## 这版能做什么

### 🧩 适配 DSH 0.3.0-rc.2

- 读取 DSH 0.3 的原生 `agentTeam`（`{ enabled, tasks }`）与 `subagentCatalog`，从 catalog 还原队友的名称和角色；
- 区分普通子智能体（`origin: 'subagent'`）与团队成员（`teammate`）；`side` / `rewind` 旁支会话不会进入办公室；
- 主会话坐独立老板办公室，队友和普通子智能体坐开放办公区；
- 兼容旧版 `agentTeam.members` 数据路径，便于旧会话继续显示。

### 🪟 小窗口不再裁切房间

固定房间核心是 760×488 逻辑像素。当舞台比核心更小时，现在会：

- 把整个房间**等比缩小并居中**，完整显示六个工位、老板办公室和所有角色；
- 画布仍保留 760×488 的逻辑分辨率；
- 标签、hover 和点击命中共用同一套缩放变换，所有可见角色都可以点；
- 宽屏仍保持原来的固定像素 2× 行为；大楼和楼层平面的“露出更多/更少”逻辑不变。

### 🫥 闲置子智能体自动隐藏

`subagentCatalog` 会随着会话不断进行积累历史记录。现在：

- 队友或普通子智能体超过 **24 小时**没有活动，就不再占用办公室工位；
- 仍在运行的一律保留，即使它创建已经超过一天；
- 活跃时间取子会话的 `updatedAt`，缺失时回退到 catalog 条目的 `createdAt`；取不到时间时保守保留；
- 只隐藏办公室展示，不删除 DSH 原生会话或 catalog 历史记录；
- 办公室页面一直开着时每分钟重新判断一次，跨过 24 小时边界后自动隐藏。

### 🏢 固定像素的三层办公室

- **大楼（All view）**：每层一个工作区，亮起的办公室是在工作的会话；
- **楼层（Workspace view）**：每个会话一间玻璃办公室，一眼看到团队人数与运行状态；
- **房间（Session room）**：主会话 / lead 在独立办公室，队友与子智能体在开放工位；最多显示 6 个工位，多出的成员显示计数。

### ⚡ 实时、可点击、可导航

- 订阅 `sessions.list` / `workspaces.list` 快照，运行状态、标题、团队人数、待办进度实时更新；
- 点击楼层 → 工作区 → 会话房间；点击角色 → 直接打开对应原生会话；
- `Esc` / 面包屑向上返回；
- 楼层或办公室超过一屏时，用电梯井上的像素箭头、滚轮或方向键翻页。

### 🌗 日夜与主题

- 07:00–19:00 自动白天，其余时间自动夜晚；也可以手动切换「自动 / 白天 / 夜晚」；
- 办公室页面沿用 DSH 原生 `Button`、`SegmentedControl`、`Modal`、`Tooltip`，适配浅色 / 深色主题；
- 只使用一个 `localStorage` 键保存日夜偏好：`dsh.pixel-office.display.v1`。

## 画面

| 大楼：所有工作区 | 工作区楼层：所有办公室 |
| --- | --- |
| ![All view: one office tower, every floor is a workspace](docs/screenshots/city-day.png) | ![Workspace view: fixed-size glass offices, one per session](docs/screenshots/building-day.png) |

| 会话房间：全部成员可见（1440×900） | 夜间模式 |
| --- | --- |
| ![Session room with all teammates visible in a fitted view](docs/screenshots/room-fit-day.png) | ![Night mode with lit windows](docs/screenshots/city-night.png) |

## 安装

**版本声明：插件 0.1.3，已在 DeepSeek Harness `0.3.0-rc.2` 的隔离 Web UI 中完成 24 项验收。** `engines.dsh` 声明范围保留为 `>=0.2.1-rc.3 <0.3.0-0 || >=0.3.0-rc.2 <0.4.0-0`，本版本主要针对 `0.3.0-rc.2` 适配和验证。

### 从 GitHub Release 安装（推荐）

1. 打开 [最新 Release](https://github.com/Namiyau/dsh-pixel-office/releases/latest)，下载 `dsh-pixel-office-0.1.3.tgz` 和对应的 `.sha256` 文件。
2. 在 PowerShell 中校验下载包（可选）：

   ```powershell
   Get-FileHash -Algorithm SHA256 .\dsh-pixel-office-0.1.3.tgz
   ```

3. 通过 DSH 插件管理器安装这个 tarball：

   ```powershell
   dsh plugin --profile desktop add "<下载目录>\dsh-pixel-office-0.1.3.tgz"
   ```

   或者在 DSH 的插件管理界面选择本地包/目录，等价于 `install_bundle <tarball 绝对路径>`。

4. 首次安装后刷新一次 DSH 窗口，让客户端插件进入启动图；之后更新通常可热应用，不需要重启客户端。

### 从源码安装

```powershell
git clone https://github.com/Namiyau/dsh-pixel-office.git
cd dsh-pixel-office
node scripts/build.mjs
dsh plugin --profile desktop add "<仓库绝对路径>"
```

`client.js` 由 `src/` 经 `node scripts/build.mjs` 生成并提交；直接修改 `src/` 后记得重新构建。

> **注意**：本仓库的改动版本通过 GitHub Release / 本仓库源码分发。上游 npm 包 `dsh-pixel-office` 与上游 DSH 插件市场条目由原项目维护，可能安装到不包含本仓库改动的版本；要体验本版本请使用上面的 Release 或源码安装方式。

## 使用

1. 点击左侧栏的「像素办公室」入口；
2. 在大楼视图点击任意楼层进入工作区；
3. 点击任意办公室进入会话房间；
4. 在房间里点击角色，打开该角色的原生会话；
5. 用顶部的「自动 / 白天 / 夜晚」切换光照，或到 设置 → 通用 → **Pixel office display** 调整。

## 工作原理

一个 DSH 插件包，包含 Host 半与 Client 半：

- `index.js` — Host 入口；保持 bundle 形状稳定，当前版本主要承担客户端可视化；
- `client.js` — 浏览器模块：订阅 session/workspace 快照，折叠成 `OfficeModel`（工作区 → 楼层 → 员工），用一块 Canvas 画三种固定像素场景；
- `cordis.patch.yml` — bundle 的插件注册行；
- `src/model.js` — 纯数据模型：会话/工作区/Agent Teams/子智能体归属、24 小时闲置过滤；
- `src/render.js` — 视口、像素缩放、命中测试与场景切换；
- `src/art-*.js` — 大楼、楼层与房间的固定像素绘制；
- `src/ui.js` / `src/app.js` — 页面外壳、导航、标签、帮助与日夜切换。

没有打包依赖，也没有构建系统：`scripts/build.mjs` 把 `src/` 拼成单文件 `client.js`。`scripts/verify.mjs` 在 Node 中跑模型、场景、视口与闲置过滤断言。

## 验证与开发

```powershell
node scripts/build.mjs --check   # 语法 / manifest / 策略检查
node scripts/verify.mjs          # 模型 + 场景 + 视口 + 闲置过滤离线断言
node scripts/build.mjs           # 重新生成 client.js
```

当前发布版本的验证摘要：

- `node scripts/build.mjs --check`：通过（9 sources, manifests valid）；
- `node scripts/verify.mjs`：通过（6 viewports, 4 buildings, 15 sessions, 5 members, zh/en 67 keys）；
- 全新隔离 DSH `0.3.0-rc.2` Web UI 验收：**24 PASS / 0 FAIL**，覆盖原生 Team / 普通子智能体识别、完整房间核心、标签不出舞台、命中目标、点击角色打开原生会话、实时 `running → idle`、无 console/page error；
- 隔离验收使用测试专用确定性 fake LLM provider 驱动原生 DSH Agent loop、subagent runtime、Teams、持久化和 Web 层，没有向在线模型发请求。

完整记录见 [docs/VERIFICATION.md](docs/VERIFICATION.md)。模型与场景接口约定见 [docs/SPEC.md](docs/SPEC.md)，发布流程见 [docs/RELEASING.md](docs/RELEASING.md)。

## 隐私与权限

- 只读取 DSH 已经暴露给 Client 插件的会话元数据：标题、运行状态、更新时间、工作目录、父会话、团队投影、待办/工作投影等；
- 不读取会话日志文件，不写会话日志，不发网络请求，不带遥测；
- 不修改 DSH 本体，不在画布里授权、发送消息或修改会话；
- 唯一本地存储是 `dsh.pixel-office.display.v1`（日夜显示偏好）。

## 已知限制

- 开放办公区最多 6 个工位，多出的可见成员显示计数；隐藏的历史子智能体不占工位；
- 闲置隐藏阈值当前固定为 24 小时，修改需要改 `OFFICE_SUBAGENT_IDLE_MS` 并重新构建；
- 没有 `updatedAt` / `createdAt` 的记录会保守保留；顶层会话 / lead 不按闲置隐藏；
- 小窗口下房间整幅等比缩小，像素画会比 2× 固定像素略小、略软；这是完整显示全部工位的取舍；
- `sessionKanban` 不是 DSH 0.3 默认投影，未接入外部 projection 时白板显示“暂无待办”；
- 本插件是只读可视化，不是审批、授权或消息发送界面；
- 隔离验收使用 fake LLM provider，未向在线模型发请求；真实工作区的具体模型表现取决于 DSH 自身。

## 原项目、许可与声明

本仓库是 **Namiyau** 维护的独立适配版本，基于 **Thunderunruly** 的原项目：

- 原项目：[Thunderunruly/agent-office](https://github.com/Thunderunruly/agent-office)
- 原作者：Thunderunruly
- 原项目许可：**MIT License**
- 原始版权：Copyright (c) 2026 Thunderunruly

本仓库保留原项目 [`LICENSE`](LICENSE) 的完整 MIT 许可与版权声明；原项目归属、修改内容与再分发要求见 [`NOTICE.md`](NOTICE.md)。本仓库新增的适配与修改包括：DSH 0.3.0-rc.2 数据适配、房间小窗口等比适配、24 小时闲置子智能体隐藏、验证材料与 GitHub 发布整理。原始像素美术、场景构图、界面设计与产品名称来自原项目。

> 这是一个独立的社区插件，不是 DeepSeek 官方产品。“DeepSeek”“DeepSeek Harness”“DSH”仅用于说明兼容对象。
