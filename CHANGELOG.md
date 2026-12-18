# Changelog

## [0.1.3] - 2026-12-18

- Re-evaluate idle-worker visibility once a minute while the office page stays open, so a worker disappears at the 24-hour boundary even without a new session snapshot.
- First public GitHub release of the Namiyau-maintained DSH 0.3 adaptation; the original MIT license and Thunderunruly copyright notice are retained, and README/release metadata are updated for the new repository.

## [0.1.2] - 2026-12-18

- Hide idle subagent/teammate workers after 24 hours without activity, using the child Session's `updatedAt` (falling back to the catalog entry's `createdAt`); running workers are always kept.

## [0.1.1] - 2026-12-18

- Adapt the read-only office model to DSH 0.3.0-rc.2: derive an enabled Agent Team's roster and staff names from native `subagentCatalog`, keep ordinary subagents distinct from teammates, and ignore non-subagent workspace children such as side conversations.
- Auto-fit the full 760×488 session-room core into smaller stages (uniform scale with matching label and hit-test transforms) so every teammate and the lead stay visible and clickable without changing the tower or floor-plan fixed-pixel behavior.

## [0.1.0] - 2026-11-06

First public release.

- One fixed-pixel office tower in the DSH Web UI: every workspace is a floor and every
  session is a glass office on that floor.
- Three views — tower (all workspaces), workspace floor plan (all sessions of a
  workspace), and session room (lead + teammates + subagents) — with breadcrumbs and
  `Esc` navigation.
- Live `sessions.list` / `workspaces.list` subscriptions: running state, titles, team
  size, todo progress and recent work update in place.
- Agent Teams roster via the `agentTeam` projection with a session-graph fallback, and a
  generic staff model ready for Super-agent workers.
- Fixed-pixel world with device-pixel-locked art: resizing the window reveals more or
  less of the office; pixel pager on the elevator shaft for floors that do not fit.
- Day/night with automatic local-time switching plus a manual override in the page and
  in Settings → General.
- Host-native page chrome (real `Button` / `SegmentedControl` / `Modal` / `Tooltip` when
  the host exports them, self-contained fallbacks otherwise).
- No network access, no telemetry, one `localStorage` preference key.
