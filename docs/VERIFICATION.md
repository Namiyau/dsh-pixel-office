# Pixel Office × DSH 0.3.0-rc.2 兼容性、小窗口适配与闲置子智能体隐藏报告

## 当前结论

当前版本为 **dsh-pixel-office 0.1.3**，已安装并热应用到当前桌面客户端（`application: applied`，未重启或关闭客户端）。累计包含三项改动：

1. DSH 0.3.0-rc.2 原生数据适配（Agent Teams / 普通子智能体 / 旁支会话）。
2. 固定像素房间的小窗口自动等比适配：舞台小于 760×488 房间核心时，完整核心缩小居中显示，所有工位、角色和老板办公室均可见、可点击；宽屏保持原固定像素 2× 行为。
3. **闲置子智能体隐藏（0.1.2 新增，0.1.3 完善）**：队友/普通子智能体超过 **24 小时**没有活动就隐藏，不再占用办公室工位；仍在运行的一律保留。

- 独立仓库（`adapt/dsh-0.3.0-rc.2` 分支）：`D:\swf临时\pixel-office-dsh-0.3.0-rc.2`
- 基线：`76a5b2f`（origin/main）
- 提交（upstream/main...HEAD，5 个）：
  - `98b7b2b` — DSH 0.3 兼容适配
  - `92f0b4f553167056acec99748f6441fcc5fbcb3c` — 房间小窗口自动适配
  - `bc87f53774c5f7cecd173a5f3bd48df76c257763` — 24 小时闲置子智能体隐藏
  - `e33bbaf1831b4d3126487f8ed31226bcefb7d24d` — 办公室页面打开时每分钟刷新一次闲置可见性
  - 发布提交（当前 HEAD）— README、MIT 归属声明与发布元数据
- 当前桌面 profile 依赖：`dsh-pixel-office: file:D:/swf临时/pixel-office-deliverables/dsh-pixel-office-0.1.3.tgz`
- 当前插件行：`include:pixel-office` / `dsh-pixel-office` → `enabled: true`、`fiberPhase: active`

## 交付物

| 文件 | 用途 |
| --- | --- |
| `dsh-pixel-office-0.1.3.tgz` | 当前可安装插件包；SHA-256 `6E27D9FBBA0B48F0B3E7C22AC7D9B5E6FE3F281EE42B451A13E4178F4ED4E27A`；校验文件 `dsh-pixel-office-0.1.3.tgz.sha256` |
| `dsh-pixel-office-0.1.2.tgz` | 首次包含闲置隐藏功能的包（历史） |
| `dsh-pixel-office-0.1.1.tgz` | 房间适配版（历史） |
| `dsh-pixel-office-0.1.0.tgz` | 首个 DSH 0.3 兼容包（历史） |
| `dsh-pixel-office-dsh-0.3.0-rc.2.patch` | `upstream/main...HEAD` 完整 Git Diff（五个提交） |
| `acceptance-result.json` | 0.1.3 真实隔离 Web UI 验收结果：**24 PASS / 0 FAIL** |
| `pixel-office-team-room.png` | 1440×900 下 3 个队友 + lead 全部可见的实时房间截图 |
| `pixel-office-team-room-2-teammates.png` | 1440×900 下 2 个队友 + lead 的房间截图 |
| `pixel-office-ordinary-room.png` | 普通子智能体房间（小舞台适配） |
| `pixel-office-workspace-floor.png` | 工作区楼层平面（未改动） |
| `兼容性验证报告.md` | 本报告 |

安装方式（DSH 原生插件管理器会写 profile）：

```powershell
dsh plugin --profile desktop add "D:\swf临时\pixel-office-deliverables\dsh-pixel-office-0.1.3.tgz"
```

## 闲置子智能体隐藏（0.1.2 / 0.1.3）

### 规则

- 适用范围：办公室里的**队友（teammate）和普通子智能体（subagent）**；顶层 lead / 主会话不受影响。
- 活跃度取值：
  - 有子会话记录时用其 `updatedAt`（最近活动时间），再与 catalog 条目的 `createdAt` 取较大值；
  - catalog 条目没有对应子会话时回退到条目 `createdAt`；
  - `running === true` 一律保留，即使最后活动时间已超过 24 小时；
  - 无法取得任何时间（`lastUsed <= 0`）时保留，避免误隐藏。
- 阈值：`OFFICE_SUBAGENT_IDLE_MS = 24 * 60 * 60 * 1000`（固定 24 小时）；`now - lastUsed < 24h` 显示，达到 24 小时隐藏。
- 隐藏发生在选择工位之前，因此腾出的开放工位可以显示其他较新的子智能体；`teamSize`、`totals.members` 也不再把隐藏者计算在内。
- 办公室页面打开期间，`clockTick` 每分钟更新一次 `useOfficeModel` 的 revision，即使没有新的 session snapshot，也会在跨过 24 小时边界后自动隐藏。
- 代码位置：`src/model.js` 的 `OFFICE_SUBAGENT_IDLE_MS`、`officeSubagentVisible()`、`officeFloorOf()`、`useOfficeModel()`；`src/ui.js` 把 `clockTick` 传入 `useOfficeModel(ctx, clockTick)`。

### 离线验证

`node scripts/verify.mjs` 新增的“stale subagent pruning”测试夹具覆盖：

- 队友 `stale-idle`（2 天未活动、未运行）→ 隐藏；
- 队友 `stale-running`（2 天未活动但 `running: true`）→ 保留；
- 队友 `fresh`（23 小时前活动）→ 保留；
- catalog 中只有记录、没有子会话的 `team-ghost`（2 天前 createdAt）→ 隐藏；
- 普通子智能体 `plain-old`（2 天未活动）→ 隐藏，`plain-recent`（1 小时前活动）→ 保留；
- 结果：`teamSize` 3（lead + 2 个可见队友）、`totals.members` 3，且隐藏 id 不在 workers 中。

另用真实隔离环境生成的 DSH 原生 snapshot 做“老化”测试：把 Team 的 `reviewer` 和普通子智能体 `ordinary-helper` 改为 2 天未活动且非运行，把 `tester` 保持为最近活动，重新建模后：

- `reviewer`、`ordinary-helper` 被隐藏；
- 最近活动的 `tester` 保留；
- `totals.members` 从原值降为 1，房间 teamSize 同步下降。

## 小窗口自动适配（0.1.1）

### 问题根因

`src/render.js` 原先把画布逻辑尺寸固定为“舞台设备像素 ÷ 2”，并把房间按 760×488 的固定核心居中绘制。在 1440×900 视口中，侧栏占 280px 后舞台约 1160×804 CSS px，逻辑宽只有 580px，小于 760px 核心；`art-room.js` 会把左边第一列工位和标签放到负坐标，`po-stage` 的 `overflow:hidden` 将其裁掉。

### 最小修复（`src/render.js`，+23/-12）

- `officeComputeViewport(stageWidth, stageHeight, devicePixelRatio, sceneKind)` 新增 `sceneKind` 参数：
  - 仅当 `sceneKind === 'room'` 且按固定像素算出的逻辑宽或高小于房间核心（760×488）时，把逻辑画布设为完整的 760×488；
  - 用 `scale = min(stageWidth/760, stageHeight/488)` 等比缩小并居中；
  - 其余情况（city / building / 足够大的 room）沿用原逻辑与 2 设备像素/美术像素固定倍率。
- renderer 的 `measure()` 把当前场景 kind 传入视口计算；`setScene()` 在场景 kind 切换时重新测量，进入房间立即获得 760×488 逻辑画布，返回楼层/大楼时恢复舞台填满。
- 标签层 `onLayout` 与指针命中 `toLogical` 复用同一个 `transform.scale / offsetX / offsetY`，文字、hover、点击自动跟随缩放；无需改 Canvas 场景或美术。
- 宽屏行为保持不变：实测 2000×1200 下房间画布为 860×552、`scale=2`。

### 小窗口实测

- 1440×900 下舞台 1160×804，房间画布 `canvas.width=760`、`canvas.height=488`，CSS 渲染 1160×744.83 并居中；全部标签 rect 位于舞台内。
- 1100×650 下画布仍为 760×488，CSS 820×526.52，全部标签在舞台内。
- 2000×1200 下恢复 860×552、2× 固定像素。
- 在 1440×900 且 Team 有 3 个队友（`live-helper`、`tester`、`reviewer`）时，三人和 `lead` 均完整显示；点击原先被裁到画面外的**最左列 `live-helper`**，成功打开其原生会话，选中记录包含正确的 `subagentAddress`。
- 普通子智能体房间同样以完整核心适配。

## DSH 0.3.0-rc.2 兼容适配（0.1.1 仍包含）

- `agentTeam` 现为 `{ enabled, tasks }`（无 `members`）；队友是 lead 的 `subagentCatalog` 中的本地 continuable 子会话。`src/model.js` 在 `enabled: true` 时从 catalog 重建 roster/名称，同时保留旧 `members` 分支。
- 普通子智能体保持 `subagent` 角色，并从 catalog 读取原生名称；Team 根下的本地子会话映射为 `teammate`。
- `SessionOrigin` 现包含 `subagent` / `side` / `rewind`；`side` 子会话有 `parentId` 且出现在 `workspace.sessionIds`。现在只把 `origin === 'subagent'` 子会话算员工，楼层只收顶层会话。
- `engines.dsh`：`>=0.2.1-rc.3 <0.3.0-0 || >=0.3.0-rc.2 <0.4.0-0`。只把上界改成 `<0.4.0-0` 仍会因 semver prerelease 规则拒绝 `0.3.0-rc.2`；新范围已用 DSH 自带 semver 及真实无豁免安装验证。

## 修改清单（upstream/main...HEAD：16 个文件，+1006 / -467）

| 文件 | 累计变化 |
| --- | --- |
| `src/model.js` | DSH 0.3 适配 + 闲置过滤 + 分钟刷新接口（+71/-10） |
| `src/render.js` | 房间小窗口自动等比适配（+23/-12） |
| `src/ui.js` | 把 `clockTick` 传入模型 hook（+2/-2） |
| `scripts/verify.mjs` | DSH 0.3 原生形状 + 房间 fit + 闲置过滤断言（+209） |
| `client.js` | 原构建脚本重新生成（+96/-24） |
| `package.json` | version 0.1.3；新仓库 URL、维护者、NOTICE 文件（+14/-7） |
| `CHANGELOG.md` | 0.1.1 / 0.1.2 / 0.1.3 与公开发布条目（+14） |
| `NOTICE.md`、`README.md`、`README.en.md` | MIT 归属声明与中英文 README（+392/-76） |
| `docs/VERIFICATION.md`、`docs/RELEASING.md`、`docs/screenshots/room-fit-day.png` | 验证记录、发布流程、新房间截图 |
| `docs/SPEC.md` | 固定像素规范中的房间小舞台例外（+8/-4） |
| `README.zh-CN.md`、`scripts/submit-market.mjs` | 由中文主 README 取代；移除指向原项目账号的上游市场提交脚本（-282） |

未修改 `index.js`、`src/app.js`、`src/art-*.js`、`cordis.patch.yml`，未引入依赖、后台服务或网络接口。

## 验证记录

- `node scripts/build.mjs` → `wrote client.js (380737 bytes, 8843 lines)`
- `node scripts/build.mjs --check` → `build check ok: 9 sources, manifests valid`
- `node scripts/verify.mjs` → `verify ok: 6 viewports, 4 buildings, 15 sessions, 5 members, zh/en 67 keys`
- 最终 0.1.3 `.tgz` 在全新隔离 DSH profile 中无版本豁免安装成功。
- 真实隔离 DSH 0.3.0-rc.2 Web UI 验收：**24/24 PASS**，覆盖原生 Team/普通子代理角色与名称、完整房间核心、标签不出舞台、命中目标完整、点击队友/普通子代理打开原生会话、实时新增队友与 `running → idle`、无 page/console error。
- 当前桌面客户端：`plugin_manager install_bundle` 返回 `application: applied`，版本 0.1.3，插件行 active；**未重启或关闭当前客户端**。
- 最终 `.tgz` 中只包含运行时必需文件（`client.js`、`index.js`、`cordis.patch.yml`、locale、icon、screenshots.json、README/LICENSE 等），无测试探针、fake provider 或临时工具。

## 仍存在的限制

1. **阈值不可配置**：当前固定为 24 小时，修改需改 `OFFICE_SUBAGENT_IDLE_MS` 并重新打包；没有新增设置页项。
2. **未知时间保守保留**：没有 `updatedAt`、`createdAt` 或无法解析时间的条目不会隐藏，避免误隐藏刚创建的 agent；顶层会话/lead 永远不按闲置隐藏。
3. **分钟级刷新**：页面保持打开时最多延迟约 1 分钟隐藏；重新打开页面或收到新 snapshot 时会立即按当前时间重算。
4. **模型提供方**：隔离验收使用测试专用确定性 fake LLM provider 驱动原生 DSH Agent loop、subagent runtime、Agent Teams、持久化和 Web 层，没有向在线模型发请求；插件只消费客户端 metadata，不依赖具体提供方。
5. **小窗口画质**：房间适配是整体等比缩小，逻辑分辨率仍完整 760×488，但浏览器在非整数 CSS 缩放时会做像素重采样，画质比 2× 固定像素略软/略小；宽屏不受影响。
6. **`sessionKanban`**：不是 DSH 0.3 默认投影；`currentWork` / 待办进度在无外部 projection 生产者时为空，白板显示“暂无待办”。本次未新增 projection 生产者、后台请求或依赖。
7. 既有边界：开放办公区最多 6 个工位，多出的成员显示计数；插件只读，不在画布内授权或发送消息。
