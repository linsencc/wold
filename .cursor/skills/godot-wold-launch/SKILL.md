---
name: godot-wold-launch
description: >-
  Runs or opens the Wold Godot 4 street demo on Windows using the WinGet Godot
  binary and fixed project path. Use when the user asks to start the game,
  launch Godot, run the demo, open the editor for godot_street_demo, or after
  editing files under godot_street_demo when a restart is needed to verify.
---

# Wold Godot — launch and restart

## Run the game (exported-style: runs main scene)

Execute in PowerShell from any cwd:

```powershell
$godot = "C:/Users/xiewr/AppData/Local/Microsoft/WinGet/Packages/GodotEngine.GodotEngine_Microsoft.Winget.Source_8wekyb3d8bbwe/Godot_v4.6.2-stable_win64.exe"
$proj  = "c:/Users/xiewr/Documents/Wold/godot_street_demo"
Start-Process -FilePath $godot -ArgumentList "--path", $proj
```

- **Project**: `godot_street_demo` (main scene set in `project.godot`).
- **Binary**: WinGet package folder; if Godot was upgraded, locate `Godot_v*-stable_win64.exe` under `...\GodotEngine.GodotEngine_Microsoft.Winget.Source_8wekyb3d8bbwe\` and update `$godot`.

## Open the editor (edit scenes/scripts)

Same `$godot` and `$proj`, add `-e` before `--path`:

```powershell
Start-Process -FilePath $godot -ArgumentList "-e", "--path", $proj
```

## Quick load check (headless, no window)

```powershell
& $godot --headless --path $proj --quit-after 1
```

## After editing the Godot project

Changes under `godot_street_demo/` (`.gd`, `.tscn`, `assets/`, `project.godot`) are **not** applied to an already running game window. **Start a new run** (or close the old window first) so the user sees the update. Prefer running the first PowerShell block again when the user asks to verify.

## Related repo docs

- Cursor rule: `.cursor/rules/godot-street-demo-workflow.mdc` (same commands; rule is always-on context).
- Asset sync to Godot: `python scripts/sync_map_library_to_godot.py` from repo root when updating `assets/map_library/`.
