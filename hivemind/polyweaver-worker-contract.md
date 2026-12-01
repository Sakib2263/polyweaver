# Hivemind Integration Contract — PolyWeaver (`model-3d` / `asset` Tool)

Any Hivemind lead agent or relay worker (`codex`, `opencode`, `agy`, `claude`) building a Unity 6 or Three.js game can invoke **PolyWeaver** deterministically as an external CLI asset studio.

## Standard Paths
- **CLI Root:** `{POLYWEAVER_ROOT}/polyweaver.py`
- **Shared Asset Library (Default Output):** `{POLYWEAVER_LIBRARY}/<class>/<name>/`
- **Asset Catalog:** `{POLYWEAVER_LIBRARY}/INDEX.md`
- **Blender Binary:** `D:\Blender\blender.exe` (auto-detected; override via `BLENDER_BIN`)

## Relay Job Card Pattern (Copy-Paste)
```text
worker: codex
dir: {POLYWEAVER_ROOT}
skills: game-3d-asset-pipeline, unity-3d-reference-sheets
files: core/generators/my_character.py
note: Build rigged low-poly character across lite/standard/hero tiers with grounded motion QA
check: python3 polyweaver.py audit {POLYWEAVER_LIBRARY}/characters/my_character/exports/my_character_standard.glb --class character --tier standard
---
Task: Create generator core/generators/my_character.py from Gate 0 ortho references in {POLYWEAVER_LIBRARY}/characters/my_character/refs_ortho/. Build lite/standard/hero tiers with semantic mat_* slots, Humanoid rig, and grounded Idle/Walk/Run/Jump/Wave animations passing motion_qa.json (0 underground clipping).
```

## Machine-Readable Outputs For Hivemind Gates
Every `polyweaver build` or `polyweaver process` run produces:
1. `exports/<name>_<tier>.glb` (Three.js Meshopt) & `exports/<name>_<tier>.fbx` (Unity 6 Mecanim)
2. `exports/<name>_<tier>_motion_qa.json` — per-frame `min_z_mm`, `loop_seam_delta_mm`, `clearance_ok`, and strict `status: "PASS" | "FAIL"`
3. `exports/<name>_<tier>_a1_qa.json` & `*_unity_qa.json` — Gate A1 (Blender/GLB) & Gate A2 (`Unity-ready 14P/0W/0F`)
4. `exports/textures/<name>_<tier>_detail.png` + `*_mask.png` (multiplicative stylized detail + 1-draw-call Unity URP tint mask)
5. `polyweaver inspect <out.glb>` — 1 single 8-panel QA Contact Sheet (`Front | Side | Back | Face | FaceSide | Walk | Run | Wave`) for token-efficient visual QA!

## Token-Efficient Authoring Rules (All Workers: Claude, Gemini, Codex, OpenCode)
- Always compose character generators from `core/anatomy_builder.py`, `core/stylized_craft.py`, `core/motion_lib.py`, and `core/blender_lib.py` (never rewrite 1,200 lines of skull/rig/walk-cycle boilerplate).
- Run fast geometry iterations with `--skip-ao`, visually audit ONE 8-panel `polyweaver inspect` contact sheet, batch all polish edits in 1 turn, then run ONE final full Cycles detail bake + Gate A1 + Gate A2 certify.
