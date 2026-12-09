---
name: add-scoop-app
description: >-
  Standardized workflow for adding a new application manifest to this Scoop bucket.
  Use when the user provides a software name, version, or download URL (such as a
  GitHub release asset or installer/archive) and asks to add it to the bucket.
---

# Add Scoop App

Add, verify, and commit a new package manifest in `bucket/<pkg>.json` (lowercase with hyphens) using Scoop's `.\bin\*.ps1` scripts and CLI.

## 1. Create Manifest from Template

Copy a similar manifest in `bucket/` to `bucket/<pkg>.json` and fill in:
- `version`: `"0.0.0"` when `checkver` + `autoupdate` are set (or the exact version without leading `v` if pinning).
- `description`, `homepage`, `license`: App metadata and SPDX license ID.
- `url` / `architecture.64bit.url`: Direct download URL (`#/dl.7z` if unpacking an installer).
- `hash` / `architecture.64bit.hash`: `""` (or 64 zeros `"000...0"` if using `checkhashes.ps1`).
- `checkver` & `autoupdate`: e.g., `"github"` and `$version` URL template.

## 2. Update Version & Hash

```powershell
.\bin\checkver.ps1 -App <pkg> -Update
```

If `checkver` is unavailable or pinning a non-latest version, run `.\bin\checkhashes.ps1 -App <pkg> -Update` instead.

## 3. Inspect Archive & Configure Manifest

For archives, locate Scoop's cache dynamically and list contents with `7z`:

```powershell
$scoopRoot = Split-Path (Split-Path (Split-Path (scoop prefix scoop)))
$cacheDir = @($env:SCOOP_CACHE, (scoop config cache_path 6>$null), (Join-Path $scoopRoot 'cache')) |
    Where-Object { $_ -and (Test-Path $_) } | Select-Object -First 1
Get-ChildItem (Join-Path $cacheDir '*<pkg>*') | ForEach-Object { 7z l $_.FullName }
```

Configure `bucket/<pkg>.json` as needed:
- **`bin` / `shortcuts`**: `"bin": "<exe>"` for CLI; `"shortcuts": [["<exe>", "<Name>"]]` for GUI; both if applicable (`bucket/mpv.net-dw.json`).
- **`extract_dir`**: Set when files are wrapped in a top-level folder; mirror with `$version` in `autoupdate.extract_dir` if versioned (`bucket/mpv.net-dw.json`).
- **`persist` & `pre_install`**: Add `"persist"` for config/data paths. If a persisted file/dir does not exist in the archive, create it in `"pre_install"` (`bucket/hoyo-gacha.json`, `bucket/lceda-step-downloader.json`):
  `if (!(Test-Path "$persist_dir\<name>")) { New-Item -Path "$dir\<name>" -ItemType File|Directory | Out-Null }`

## 4. Format & Local Verify

```powershell
.\bin\formatjson.ps1 -App <pkg>
scoop install .\bucket\<pkg>.json
# For CLI tools, verify the shim runs (e.g. <pkg> --version)
```

## 5. Confirm, Uninstall & Commit

**Ask the user for confirmation** before uninstalling and committing (and whether to push and reinstall from the bucket). Once confirmed:

```powershell
scoop uninstall <pkg>
git add bucket/<pkg>.json
git commit -m "<pkg>: Add version <version>"
```

If the user asks to reinstall after committing, push to the remote repo, run `scoop update`, and install from the registered bucket (not from `.\bucket\<pkg>.json`):

```powershell
git push
scoop update
scoop install <bucket>/<pkg>  # e.g., 0b1000/<pkg>
```
