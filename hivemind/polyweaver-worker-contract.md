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

## Cross-Model Reference-Matching Iteration Loop
Split 3D asset production across complementary vendors so builders and critics never share the same blind spots, converging to **`>= 9.0/10`** reference accuracy in minimal iterations:
1. **Builder Pass (`agy:opus`, `codex`, or `agy:neon`):** Author or patch `core/generators/<asset>.py` inside an isolated WSL worktree against the Gate 0 orthographic reference sheet, applying graduated craft/motion rules (e.g., `FB-014`: `smoothness=42, form_regularization=4`, `fk_legs` upright FK overrides, and `walk_front_d3`/`walk_hind_d4` 48-frame knuckle-roll walks).
2. **Deterministic Windows Build & QA `check:`:** Execute Windows `polyweaver.py build` (`--skip-ao` during shape passes), `audit`, and `inspect` directly from the WSL worktree `check:` hook so every candidate produces verified `.glb`/`.fbx`, `*_motion_qa.json`, `*_a1_qa.json`, and ONE 8-panel `qa_sheet.png` before handoff.
3. **Cross-Model Vision Critique (`agy:carbon` / Flash):** Inspect `qa_sheet.png` side-by-side against the Gate 0 reference sheet and emit a ranked, **exact `%` and axis-directional delta list** (e.g., *"reduce brow width -10% X, tuck neck collar -15% inside shoulder bounds, lower cheek ruff flush, drop `form_regularization` to `4`"*), plus a `/10` fidelity score — never vague prose.
4. **Targeted Rebuild & Rule Graduation:** Feed the numbered deltas back to the builder for one batched fix pass and re-run `build`/`audit`/`inspect` until `>= 9.0/10` reference match and `100%` Motion/A1/A2 QA pass (then run one full Cycles AO bake + `certify`). Graduate every recurring root cause into `skills/game-3d-asset-pipeline/FEEDBACK_LOG.md` and `references/stylized-craft-and-shading.md` so subsequent assets start from prior lessons — verified on Mountain Gorilla (`2.5 -> 8.5/10`, `v1->v12`) and Capuchin Tree Monkey (`6.5 -> 8.4/10`, converging in `v1->v2` once `FB-014` rules were in place).
