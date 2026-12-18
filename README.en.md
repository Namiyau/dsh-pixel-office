<p align="center">
  <img src="icon.svg" alt="Pixel Office icon" width="112">
</p>

<h1 align="center">dsh-pixel-office</h1>

<p align="center"><b>Turn your DeepSeek Harness sessions into a fixed-pixel office you can watch and click through.</b><br>
A fixed-pixel office tower · DSH 0.3.0-rc.2 adaptation maintained by Namiyau</p>

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README.ja.md">日本語</a> ·
  <b>English</b>
</p>

<p align="center">
  <img alt="version" src="https://img.shields.io/badge/version-0.1.3-5b7cfa?style=flat-square">
  <img alt="DSH" src="https://img.shields.io/badge/DSH-0.3.0--rc.2-6b7280?style=flat-square">
  <img alt="Web UI acceptance" src="https://img.shields.io/badge/Web%20UI%20acceptance-24%20passed-2fbf8f?style=flat-square">
  <img alt="MIT" src="https://img.shields.io/badge/license-MIT-2fbf8f?style=flat-square">
</p>

<p align="center">
  <a href="https://github.com/Namiyau/dsh-pixel-office/releases/latest">Download latest release</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="docs/VERIFICATION.md">Verification report</a> ·
  <a href="https://github.com/Thunderunruly/agent-office">Original project</a> ·
  <a href="https://github.com/Namiyau/dsh-pixel-office/issues">Issues</a>
</p>

---

## In plain words

`dsh-pixel-office` adds a fixed-pixel office tower to DeepSeek Harness:

- **One tower = all workspaces**
- **One floor = one workspace**
- **One office = one top-level session**
- **A lit office means work is in progress**

Click a floor, click an office, then click a pixel character to open that character's native session. It is not a screenshot or a separate chat client — it reads session metadata that DSH already exposes to Client plugins and turns ongoing work into a place you can observe and walk into.

> This is an independent adaptation maintained by **Namiyau**, based on [Thunderunruly/agent-office](https://github.com/Thunderunruly/agent-office). The original MIT license and copyright notices are retained. See [Attribution and license](#attribution-and-license).

## What is in this release

### 🧩 DSH 0.3.0-rc.2 compatibility

- Reads DSH 0.3's native `agentTeam` (`{ enabled, tasks }`) and `subagentCatalog`, recovering teammate names and roles from the catalog;
- Distinguishes ordinary subagents (`origin: 'subagent'`) from teammates; `side` / `rewind` side conversations stay out of the office;
- The main session sits in the private office; teammates and ordinary subagents work at open-office desks;
- Keeps the legacy `agentTeam.members` path working for older data.

### 🪟 No more cropped rooms in small windows

The fixed room core is 760×488 logical pixels. When the stage is smaller than the core, the room now:

- scales the **whole room** down uniformly and centers it, showing all six desks, the boss office and every character;
- keeps the complete 760×488 logical canvas resolution;
- applies the same transform to labels, hover and hit testing, so every visible character stays clickable;
- leaves the tower/floor-plan fixed-pixel reveal-more behavior unchanged; large stages keep the original 2× pixel scale.

### 🫥 Idle subagents hide automatically

`subagentCatalog` accumulates historical records as sessions continue. Now:

- a teammate or ordinary subagent idle for **24 hours** stops occupying an office desk;
- running workers are always kept, even if they were created more than a day ago;
- activity uses the child session's `updatedAt`, falling back to the catalog entry's `createdAt`; entries with no usable time are conservatively kept;
- only the office presentation is hidden — DSH sessions and catalog history are not deleted;
- while the office page stays open, visibility is re-evaluated once a minute, so the 24-hour boundary applies without waiting for a new snapshot.

### 🏢 Three fixed-pixel views

- **All view**: every floor is a workspace; lit offices are working sessions;
- **Workspace view**: each session is a glass office showing team size and running state;
- **Session room**: the lead sits in the private office; teammates and subagents sit at open desks; up to six desks are shown, with extra visible members represented by a count.

### ⚡ Live, clickable and navigable

- Subscribes to `sessions.list` / `workspaces.list` snapshots: running state, titles, team size and todo progress update in place;
- Click floor → workspace → session room; click a character → open that native session;
- `Esc` / breadcrumbs walk back up;
- When floors or offices exceed a screen, the pixel pager on the elevator shaft, the wheel or arrow keys flip pages.

### 🌗 Day/night and themes

- Automatic daytime between 07:00–19:00, otherwise night; manual Auto / Day / Night switch available;
- Uses the host's native `Button`, `SegmentedControl`, `Modal` and `Tooltip` where available, so light/dark themes and host skins keep working;
- One `localStorage` key: `dsh.pixel-office.display.v1`.

## Screenshots

| All view — the tower | Workspace floor — the offices |
| --- | --- |
| ![All view: one office tower, every floor is a workspace](docs/screenshots/city-day.png) | ![Workspace view: fixed-size glass offices, one per session](docs/screenshots/building-day.png) |

| Session room — all members visible at 1440×900 | Night mode |
| --- | --- |
| ![Session room with all teammates visible in a fitted view](docs/screenshots/room-fit-day.png) | ![Night mode with lit windows](docs/screenshots/city-night.png) |

## Install

**Version statement: plugin 0.1.3, verified with DeepSeek Harness `0.3.0-rc.2` in an isolated Web UI acceptance run (24 checks passed).** The declared `engines.dsh` range remains `>=0.2.1-rc.3 <0.3.0-0 || >=0.3.0-rc.2 <0.4.0-0`; this release is adapted and verified specifically against `0.3.0-rc.2`.

### From GitHub Release (recommended)

1. Open the [latest release](https://github.com/Namiyau/dsh-pixel-office/releases/latest) and download `dsh-pixel-office-0.1.3.tgz` plus its `.sha256` file.
2. Verify the download (optional):

   ```powershell
   Get-FileHash -Algorithm SHA256 .\dsh-pixel-office-0.1.3.tgz
   ```

3. Install the tarball through DSH's plugin manager:

   ```powershell
   dsh plugin --profile desktop add "<download-dir>\dsh-pixel-office-0.1.3.tgz"
   ```

   Or choose the local package/directory in DSH's plugin manager — equivalent to `install_bundle <absolute-tarball-path>`.

4. Refresh the DSH window once after the first install so the client bundle enters the boot graph. Later updates usually apply hot, without restarting the client.

### From source

```powershell
git clone https://github.com/Namiyau/dsh-pixel-office.git
cd dsh-pixel-office
node scripts/build.mjs
dsh plugin --profile desktop add "<absolute-path-to-repo>"
```

`client.js` is generated from `src/` by `node scripts/build.mjs` and committed; rebuild after editing `src/`.

> **Note**: this repository's adapted builds are distributed through GitHub Releases and this source tree. The upstream npm package `dsh-pixel-office` and upstream DSH plugin-market entry are maintained by the original project and may install a version without these changes. Use the Release/source method above to get this version.

## Usage

1. Click the **Pixel Office** entry in the left sidebar;
2. Click a floor in the tower view to open a workspace;
3. Click an office to open its session room;
4. Click a character in the room to open that character's native session;
5. Use **Auto / Day / Night** at the top, or Settings → General → **Pixel office display**.

## How it works

A DSH plugin bundle with a Host half and a Client half:

- `index.js` — Host entry; keeps the bundle shape stable, while this release focuses on the Client visualization;
- `client.js` — browser module: subscribes to session/workspace snapshots, folds them into an `OfficeModel` (workspace → floor → staff), and paints three fixed-pixel scenes on one canvas;
- `cordis.patch.yml` — bundle patch registering the plugin row;
- `src/model.js` — pure model: session/workspace/Agent Teams/subagent membership and the 24-hour idle filter;
- `src/render.js` — viewport, pixel scaling, hit testing and scene transitions;
- `src/art-*.js` — fixed-pixel painters for tower, floor and room;
- `src/ui.js` / `src/app.js` — page chrome, navigation, labels, help and day/night controls.

There are no bundled dependencies and no build framework: `scripts/build.mjs` concatenates `src/` into the single-file `client.js`. `scripts/verify.mjs` runs model, scene, viewport and idle-filter assertions in Node.

## Verification and development

```powershell
node scripts/build.mjs --check   # syntax / manifest / policy checks
node scripts/verify.mjs          # model + scenes + viewports + idle-filter assertions
node scripts/build.mjs           # regenerate client.js
```

Summary for this release:

- `node scripts/build.mjs --check`: passed (9 sources, manifests valid);
- `node scripts/verify.mjs`: passed (6 viewports, 4 buildings, 15 sessions, 5 members, zh/en 67 keys);
- Fresh isolated DSH `0.3.0-rc.2` Web UI acceptance: **24 PASS / 0 FAIL**, covering native Team/ordinary-subagent identification, full room core, labels staying inside the stage, hit targets, click-through to native sessions, live `running → idle`, and zero console/page errors;
- The isolated acceptance run used a test-only deterministic fake LLM provider to drive the native DSH agent loop, subagent runtime, Teams, persistence and Web layers; no online model requests were made.

Full details: [docs/VERIFICATION.md](docs/VERIFICATION.md). Model/scene contracts: [docs/SPEC.md](docs/SPEC.md). Release process: [docs/RELEASING.md](docs/RELEASING.md).

## Privacy and permissions

- Reads only session metadata DSH already exposes to Client plugins: titles, running state, update time, working directory, parent session, team projection, compact work/todo projection;
- Does not read or write session log files, makes no network requests and carries no telemetry;
- Does not modify DSH itself and cannot grant permissions, send messages or change sessions from the canvas;
- The only local storage key is `dsh.pixel-office.display.v1` (day/night preference).

## Known limitations

- The open office shows up to 6 desks; additional visible members appear as a count. Hidden historical subagents do not take desks;
- The idle threshold is currently fixed at 24 hours; change `OFFICE_SUBAGENT_IDLE_MS` and rebuild to adjust it;
- Entries without `updatedAt` / `createdAt` are conservatively kept; top-level sessions / leads are never hidden for being idle;
- In a small stage the whole room scales down, so the pixel art is slightly smaller/softer than the fixed 2× rendering; this keeps all desks visible;
- `sessionKanban` is not a default DSH 0.3 projection; without an external projection producer the whiteboard shows no todos;
- This is a read-only visualization, not an approval, authorization or messaging surface;
- The isolated acceptance used a fake LLM provider and made no online model requests; real-world model behavior depends on DSH itself.

## Attribution and license

This repository is an independent adaptation maintained by **Namiyau**, based on the original project by **Thunderunruly**:

- Original project: [Thunderunruly/agent-office](https://github.com/Thunderunruly/agent-office)
- Original author: Thunderunruly
- Original license: **MIT License**
- Original copyright: Copyright (c) 2026 Thunderunruly

The complete original MIT license and copyright notice are retained in [`LICENSE`](LICENSE). See [`NOTICE.md`](NOTICE.md) for attribution, modification scope and redistribution requirements. This repository's additions include DSH 0.3.0-rc.2 data adaptation, small-stage room fitting, 24-hour idle subagent hiding, verification material and GitHub release preparation. Original pixel art, scene composition, UI design and product name come from the original project.

> This is an independent community plugin, not an official DeepSeek product. “DeepSeek”, “DeepSeek Harness” and “DSH” are used only to describe compatibility.
