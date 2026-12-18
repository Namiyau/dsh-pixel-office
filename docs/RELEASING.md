# Releasing this adaptation

This repository is maintained by Namiyau and distributes its adapted builds through **GitHub Releases**. It does not publish to npm and does not submit entries to the upstream DSH plugin market; the package name `dsh-pixel-office` and upstream catalog entry belong to the original project.

## 1. Prepare the tree

```powershell
node scripts/build.mjs
node scripts/build.mjs --check
node scripts/verify.mjs
```

`client.js` is generated from `src/` and committed. Update `CHANGELOG.md`, `package.json` version, and `docs/VERIFICATION.md` when needed.

## 2. Build release assets

```powershell
npm pack --pack-destination ..\pixel-office-deliverables --json
$tgz = '..\pixel-office-deliverables\dsh-pixel-office-0.1.3.tgz'
$hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $tgz).Hash
"$hash  dsh-pixel-office-0.1.3.tgz" | Set-Content -LiteralPath "$tgz.sha256" -Encoding ascii
```

The tarball contains only runtime files (`client.js`, `index.js`, `cordis.patch.yml`, locale, icon, screenshots.json, README/LICENSE etc.) — no tests, probes or temporary credentials.

## 3. Commit and tag

```powershell
git add -A
git commit -m "docs: prepare GitHub release"
git push origin main
git tag -a v0.1.3 -m "v0.1.3"
git push origin v0.1.3
```

Use the version in `package.json` and `CHANGELOG.md` for the tag.

## 4. Create the GitHub Release

```powershell
gh release create v0.1.3 `
  "..\pixel-office-deliverables\dsh-pixel-office-0.1.3.tgz" `
  "..\pixel-office-deliverables\dsh-pixel-office-0.1.3.tgz.sha256" `
  --title "v0.1.3 — DSH 0.3.0-rc.2 适配、小窗口适配与闲置子智能体隐藏" `
  --notes-file ..\pixel-office-adapt-work\release-notes-v0.1.3.md
```

Include compatibility, verification results, installation and attribution in the release notes. Keep the original MIT license and [`NOTICE.md`](../NOTICE.md) intact.

## 5. Verify the release

```powershell
gh release view v0.1.3 --json tagName,name,isDraft,isPrerelease,assets,url
```

Confirm both assets are uploaded, the tag points at the intended commit, and the release is public.
