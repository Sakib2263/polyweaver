<p align="center">
  <img src="assets/logo-animated.svg" alt="PolyWeaver logo: a low-poly woven knot" width="128" />
</p>

<h1 align="center">PolyWeaver Studio</h1>

<p align="center">
  <b>100% Local, Zero-Paid-API 3D Game Asset Studio for Blender 5.3, Unity 6, Three.js &amp; AI Agents</b><br/>
  Model · Rig · Animate · Style &amp; Shader Preview · Retexture · Auto-Rig External Meshes · Certify in Unity 6
</p>

<p align="center">
  <a href="https://github.com/Sakib2263/polyweaver/releases/latest"><img src="https://img.shields.io/github/v/release/Sakib2263/polyweaver?style=for-the-badge&color=0ea5e9&label=Release" alt="Latest Release" /></a>
  <a href="https://m8ven.ai/mcp/sakib2263/polyweaver?s=readme"><img src="https://m8ven.ai/badge/mcp/sakib2263/polyweaver?variant=verified" alt="M8ven Verified" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-PolyForm%20Strict%201.0.0-334155?style=for-the-badge" alt="License" /></a>
  <img src="https://img.shields.io/badge/Cost-%240%20Local%20Pipeline-22c55e?style=for-the-badge" alt="$0 Local Pipeline" />
</p>

<p align="center">
  <a href="https://github.com/Sakib2263/polyweaver/releases/latest/download/polyweaver-windows.zip"><img src="https://img.shields.io/badge/Download%20for-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Download for Windows" /></a>
  &nbsp;
  <a href="https://github.com/Sakib2263/polyweaver/releases/latest/download/polyweaver-macos.zip"><img src="https://img.shields.io/badge/Download%20for-macOS-111827?style=for-the-badge&logo=apple&logoColor=white" alt="Download for macOS" /></a>
  &nbsp;
  <a href="https://github.com/Sakib2263/polyweaver/releases/latest/download/polyweaver-linux.zip"><img src="https://img.shields.io/badge/Download%20for-Linux-E95420?style=for-the-badge&logo=linux&logoColor=white" alt="Download for Linux" /></a>
</p>

<p align="center">
  <sub>
    Direct 1-click app downloads (~5 MB each) ·
    <a href="https://github.com/Sakib2263/polyweaver/releases/latest">All Releases &amp; Universal ZIP</a> ·
    Made by <b>Sakib Hasan</b> (<a href="https://thesakibhasan.com">thesakibhasan.com</a>)
  </sub>
</p>

<p align="center">
  <img src="docs/images/studio_workbench.png" alt="PolyWeaver Studio 3D Workbench, Style Recipe & Animation Viewport" width="100%" />
</p>

**PolyWeaver** turns plain text prompts, concept art, or existing `.fbx` / `.glb` / `.obj` meshes into **game-ready, rigged, grounded, animated, part-recolorable 3D assets** for **Unity 6** and **Three.js / WebGL** — running **100% locally** via **Blender 5.2+/5.3** with native plugins and MCP integration for **Antigravity**, **Claude Desktop**, **Claude Code CLI**, **ChatGPT / Codex**, **Cursor**, **VS Code**, **Gemini CLI**, **OpenCode**, **Local AI (Ollama / LM Studio / Qwen)**, and **Relvark**.

---

## Visual Tour of PolyWeaver Studio

| Live Preview Shaders, Outlines & Part Recolor (`Save Variant GLB`) | Import External Mesh, UV Checker & Zero-Download `--auto-rig` |
|---|---|
| ![PolyWeaver Studio Shaders & Part Colors](docs/images/studio_shaders_preview.png) | ![PolyWeaver Studio Import, UV Checker & Auto-Rig](docs/images/studio_import_autorig.png) |
| Compare 2–4 models side-by-side with **Unity PBR**, **Toon Pro (Cel)**, **Toyetic Pastel**, **Clay Sculpt**, **Voxel Crisp**, **UV Checker**, and **Normal Map** looks, toggle crisp inverted-hull **Outlines**, switch 4 **Lighting Moods**, slow-motion inspect clips (`0.25×`–`1.5×`), and export live color tweaks straight to `.glb` at `$0`. | Drop in any `.fbx`, `.glb`, `.gltf`, or `.obj` — normalize scale, ground to `Y=0`, choose **`lowpoly` / `stylized` / `detailed` / `realistic`**, check UVs live, and tick **Auto-Rig Character** to bind a 21-bone Unity 6 Humanoid rig + 5 grounded clips at `$0`. |

| `+ Create` Brief Composer & Multi-AI Runner | Token, Cost & Unity 6 Quality Telemetry |
|---|---|
| ![PolyWeaver Studio + Create Brief Composer](docs/images/studio_v3_create.png) | ![PolyWeaver Studio Token & Quality Telemetry](docs/images/studio_v3_telemetry.png) |
| Write a brief, paste up to 4 reference images (`Ctrl+V`), pick your style/tier, and run **Claude Code**, **Codex**, **Gemini CLI**, **Local AI (Qwen/Ollama)**, **Pixal3D Neural**, or **Relvark** — or click **Copy Agent Handoff** for chat apps. | Track exact token usage, USD cost, build time, triangle counts, and real Unity 6 Gate A2 pass rates head-to-head across every model and project. |

<details>
<summary><b>More Screenshots: 8-Panel Single-Image QA Sheet &amp; Cross-Agent Benchmarks</b></summary>

![PolyWeaver 8-Panel Inspect Sheet](docs/images/inspect_8panel.png)
![3-Way Front Comparison: Antigravity vs Claude Opus v1 vs Claude Opus v2](docs/images/compare_3way_front.png)
![3-Way Run Animation Comparison](docs/images/compare_3way_run.png)

</details>

---

## Why PolyWeaver?

- **Zero Paid 3D APIs (`~5 MB` Core Install):** Runs 100% locally with **Blender 5.2+/5.3**, Python 3.10+ stdlib, Node.js 18+, and optional **Unity 6** headless QA.
- **Versatile Art Styles & Detail Tiers (`Lite` | `Std` | `Hero`):** Switch cleanly between **Faceted Low-Poly**, **Stylized Weighted**, **Stylized PBR (1K/2K)**, **Hand-Painted**, **Anime / Cel**, **Hero Crisp PBR**, **Detailed**, and **Realistic PBR** — plus **1-Mat Mobile Baked Albedo (`1K`/`2K`)** for single-draw-call mobile/WebGL games and automatic `_LOD1`/`_LOD2` `.glb` + `.fbx` chains.
- **Live Shaders, Textures & `$0` Part Recoloring:** Every generated asset exposes semantic `mat_*` slots + multiplicative Cycles AO/curvature `*_detail.png` + RGBA Color-ID `*_mask.png`. Edit part colors, roughness, metalness, or drop custom textures live in Studio — and click **Save Variant GLB** (or `Shift+Click` **Pick Part** for instant Blender scale/lift/recolor ops) at `$0` tokens.
- **Zero-Download Character Auto-Rigging & Grounded Animations (`--auto-rig`):** Built-in 21/23-bone **Unity 6 Mecanim Humanoid** rig (`core/motion_lib.py`) + per-frame world-space Ground-Contact Solver (`Idle`, `Walk`, `Run`, `Jump`, `Wave_Greet`) verified to **`0.0 mm` underground clip** — works both for procedural builds and ANY unrigged `.glb`/`.fbx`/`.obj` character!
- **Optional Local Neural Image-to-3D (`TencentARC/Pixal3D`):** Plug in MIT **Pixal3D** (single-view + auto-sliced 4-view multi-view), **`trellis.cpp`** (6–10 GB GGUF), or a local/remote Gradio/ComfyUI URL via `polyweaver.local.json` with automatic GPU VRAM detection (`--low_vram` on `<=16 GB`) and local LLM VRAM handoff.
- **Token-Lean AI Agent Workflow:** Single-image 8-panel QA sheet (`polyweaver inspect`, ~90% fewer image tokens), `<2 KB` craft API cheat-sheet (`polyweaver_craft_api`), `$0` reference proportion/palette extractor (`polyweaver_ref_metrics`), declarative `asset_spec.json` compiler (`compile-spec`), and real headless **Unity 6 certification (`polyweaver certify`)**.

---

## Quick Start by Operating System

### Prerequisites (All Free)

> **Shortcut:** Download PolyWeaver below, run the Setup launcher, and answer **Y** when it offers to install missing tools (`winget` on Windows, Homebrew on macOS, `snap` on Linux). Or install manually:

| Tool | Required? | Windows | macOS | Linux |
|---|---|---|---|---|
| **Python 3.10+** | Yes | [python.org](https://www.python.org/downloads/) *(tick **Add python.exe to PATH**)* or `winget install Python.Python.3.12` | `brew install python` or [python.org](https://www.python.org/downloads/) | Built-in (`python3`) |
| **Blender 5.2+ / 5.3** | Yes | [blender.org](https://www.blender.org/download/) or `winget install BlenderFoundation.Blender` | [blender.org](https://www.blender.org/download/) *(open once to approve)* | `sudo snap install blender --classic` |
| **Node.js 18+ (LTS)** | Yes | [nodejs.org](https://nodejs.org/) or `winget install OpenJS.NodeJS.LTS` | `brew install node` or [nodejs.org](https://nodejs.org/) | [nodejs.org](https://nodejs.org/) |
| **Chrome or Edge** | Yes | Edge is pre-installed | [Google Chrome](https://www.google.com/chrome/) *(Safari not supported)* | Chrome or Chromium |
| **Unity 6 (6000.x)** | Optional | [Unity Hub](https://unity.com/download) → Install Unity 6 | Same | Same |

### Step 1 — Download for Your OS

Pick your OS button below (do **not** use GitHub's green *Code* button — that only contains docs & examples):

| OS | Direct Download | Extract & Run Setup | Launch Studio |
|---|---|---|---|
| **Windows** | [**`polyweaver-windows.zip`**](https://github.com/Sakib2263/polyweaver/releases/latest/download/polyweaver-windows.zip) | Unzip to e.g. `Documents\polyweaver`, double-click **`Setup PolyWeaver.cmd`** | Double-click **`Launch PolyWeaver Studio.cmd`** |
| **macOS** | [**`polyweaver-macos.zip`**](https://github.com/Sakib2263/polyweaver/releases/latest/download/polyweaver-macos.zip) | Unzip, right-click **`Setup PolyWeaver.command`** → **Open** *(or `python3 setup.py`)* | Double-click **`Launch PolyWeaver Studio.command`** *(or `python3 polyweaver.py studio`)* |
| **Linux** | [**`polyweaver-linux.zip`**](https://github.com/Sakib2263/polyweaver/releases/latest/download/polyweaver-linux.zip) | Unzip, run `chmod +x setup.sh launch-studio.sh && ./setup.sh` | Run `./launch-studio.sh` *(or `python3 polyweaver.py studio`)* |

*(Prefer a single archive with all OS launchers? Download `polyweaver-v*.zip` from the [Latest Release](https://github.com/Sakib2263/polyweaver/releases/latest).)*

### Step 2 — Run Setup (Takes ~2 Minutes)

Setup automatically:
1. Verifies Python, Blender 5.2+/5.3, Node.js, Chrome/Edge, and optional Unity 6 (and offers to install any missing tool).
2. Installs local Three.js (`npm install`) for offline 3D previews.
3. Detects your installed AI apps (**Antigravity**, **Claude Desktop**, **Claude Code**, **Codex / ChatGPT**, **Cursor**) and connects PolyWeaver's **MCP server + skills** automatically (backing up existing configs to `.bak` first).

### Step 3 — Build & Preview Your First Model

- **From your AI app** *(restart the AI app once after setup)*:
  > *"Check my PolyWeaver environment, build the pirate_captain sample (lite tier), and open PolyWeaver Studio."*
- **From PolyWeaver Studio:** Launch Studio, pick a model from the top bar, switch shaders/lighting/animations, or open **+ Create** to build something new.
- **From a terminal** *(use `python3` on macOS/Linux)*:
  ```bash
  python polyweaver.py build pirate_captain --tier lite --skip-ao
  python polyweaver.py studio
  ```

### Updating PolyWeaver

- **In Studio:** Click the green **`↑ Update`** badge in the top bar → **Update Now**.
- **From Terminal:** Run `python polyweaver.py update` (`--check` to preview). Updates runtime files cleanly while preserving your `library/`, `polyweaver.local.json`, and `node_modules/`.

---

## Plugin & AI App Setup Guide

PolyWeaver works as a **native Antigravity plugin** (with an embedded Studio side-pane) AND as a standard **MCP server** for every major desktop and CLI AI app.

### Option A — Automatic Setup (Recommended)

Run `python setup.py` (or pick a single app flag):

| AI App | Command | What Gets Installed | Next Step |
|---|---|---|---|
| **Antigravity** | `python setup.py --antigravity` | Native plugin + embedded Studio side-pane + MCP + skills | Shows up immediately (no restart needed) |
| **Claude Desktop** | `python setup.py --claude-desktop` | MCP server in `claude_desktop_config.json` + Project bundle | Fully quit Claude (tray too) & reopen |
| **Claude Code CLI** | `python setup.py --claude-cli` | User-scope MCP server + `~/.claude/skills` | Open a new `claude` session |
| **Codex / ChatGPT Desktop** | `python setup.py --codex` | MCP entry in `~/.codex/config.toml` + skills | Start a new Codex / ChatGPT chat |
| **Cursor** | `python setup.py --cursor` | MCP entry in `~/.cursor/mcp.json` + skills | Reload Cursor window |
| **All Detected Apps** | `python setup.py --all` | Configures every detected app above | Restart updated apps |

*(Add `--dry-run` to preview changes first, or `--library-dir "D:/MyModels"` to set your custom output folder.)*

### Option B — One-Line CLI Registration

Replace `<polyweaver>` with your unzipped folder path using forward slashes `/` (`python3` on macOS/Linux):

```bash
# Claude Code CLI
claude mcp add --scope user polyweaver-studio -- python "<polyweaver>/mcp/polyweaver_mcp.py"

# OpenAI Codex CLI
codex mcp add polyweaver-studio -- python "<polyweaver>/mcp/polyweaver_mcp.py"

# Gemini CLI
gemini mcp add --scope user polyweaver-studio python "<polyweaver>/mcp/polyweaver_mcp.py"
```

### Option C — Manual MCP Config (Claude Desktop, Cursor, VS Code, Windsurf, Cline, Zed)

Add this inside `mcpServers` (or `"servers"` in VS Code `.vscode/mcp.json`):

```json
{
  "mcpServers": {
    "polyweaver-studio": {
      "command": "python",
      "args": ["<polyweaver>/mcp/polyweaver_mcp.py"]
    }
  }
}
```

For **Codex** (`~/.codex/config.toml`):
```toml
[mcp_servers.polyweaver-studio]
command = "python"
args = ["<polyweaver>/mcp/polyweaver_mcp.py"]
```

### Option D — Local AI (Ollama / LM Studio / Qwen) & Relvark Relay

- **Local OpenAI-Compatible LLM (`$0` tokens):** Add `"localAiUrl": "http://127.0.0.1:11434/v1"` and `"localAiModel": "qwen2.5-coder:14b"` (or `"auto"`) to `polyweaver.local.json`, then choose **Local AI** inside Studio **+ Create** for an automatic 3-pass Blender self-healing build loop!
- **Relvark Multi-Agent Relay:** Run `python setup.py --relvark /path/to/relvark` — see [relvark/polyweaver-worker-contract.md](./relvark/polyweaver-worker-contract.md).
- **ChatGPT on the Web (no local MCP):** Run `python setup.py --chatgpt` and upload `bundles/chatgpt-project/` into a ChatGPT Project.

### MCP Tools Exposed to Your AI Agents

| Tool | Purpose |
|---|---|
| `polyweaver_env` | Inspect Blender, Node, Three.js, Unity 6, GPU & optional Pixal3D readiness |
| `polyweaver_open_studio` | Launch & open interactive **PolyWeaver Studio** (`http://127.0.0.1:4180`) |
| `polyweaver_list_assets` | List models with tris, rigs, Gate A1/A2 status & telemetry |
| `polyweaver_craft_api` | Return `<2 KB` craft-library cheat-sheet + per-model visual accuracy rules |
| `polyweaver_ref_metrics` | `$0` reference proportion, 5-zone silhouette & top-6 palette extractor (+ IoU) |
| `polyweaver_build` | Run a local Blender 5.3 procedural generator (`lite` / `standard` / `hero`) |
| `polyweaver_modify` | Surgical headless mesh ops (`recolor`, `scale_part`, `move_part`, `delete_part`, `mirror_x`, `add_primitive`) OR compile declarative `asset_spec.json` |
| `polyweaver_process` | Import & optimize external `.fbx`/`.glb`/`.obj` with `--style-mode` & `--auto-rig` |
| `polyweaver_pixal3d` | Optional local MIT **Pixal3D** neural Image-to-3D → retopo/auto-rig → Gate A1 |
| `polyweaver_recolor` | Instant `$0` non-destructive GLB material slot recoloring |
| `polyweaver_audit` | Gate A1 budget, watertightness, Z-fighting, floating-island & Motion QA check |
| `polyweaver_inspect` | Capture 1 compact 1600×900 8-panel QA Contact Sheet (~90% fewer image tokens) |
| `polyweaver_certify` | Gate A2 real headless Unity 6 Humanoid + PlayableGraph `0.0mm` certification |
| `polyweaver_diagnose` | `$0` local run-log & QA diagnostic repair brief |
| `polyweaver_telemetry` | Compare token usage, USD cost, speed & quality across models |

---

## How to Use PolyWeaver (Workflows)

### 1. Create a Model from Text or Concept Art
1. Open **PolyWeaver Studio** → click **`+ Create`**.
2. Describe the asset (and optionally paste up to 4 reference images with `Ctrl+V`).
3. Choose category (`Character` / `Prop & Building` / `VFX`), target scale, and style preset → click **Save Prompt & Recipe Brief**.
4. Pick an AI runner (**Claude Code**, **Codex**, **Gemini CLI**, **Local AI**, **Pixal3D**, or **Relvark**) and click **Generate** — or click **Copy Agent Handoff** to paste into any chat app while Studio watches for the output `.glb`.

### 2. Tune Style, Shaders, Textures & Export Recolored Variants (`$0` Tokens)
- **Style Recipe tab:** Adjust **Tier** (`Lite`/`Std`/`Hero`), **Style Preset** (`Faceted Low-Poly`, `Stylized Weighted`, `Stylized PBR`, `Hand-Painted`, `Anime / Cel`, `Hero Crisp PBR`), **Smoothness**, **Regularization**, and **Bake Lane** (`Palette Atlas`, `Cycles 1K/2K`, or mobile **`1-Mat 1K/2K`**) → click **Rebuild in Blender 5.3**.
- **Viewport Look & Lighting bar:** Preview **Unity PBR**, **Toon Pro (Cel)**, **Toyetic Pastel**, **Clay Sculpt**, **Voxel Crisp**, **UV Checker**, and **Normal Map** + toggle **Outline** + switch **Studio Neutral / Sunny Casual / Golden Hour / Night Neon** lighting + adjust animation playback speed (`0.25×`–`1.5×`).
- **Part Colors tab:** Tweak any `mat_*` color, roughness, metalness, or drop custom textures live — then click **Save Variant GLB** to save a permanent `.glb` variant with zero Blender rebuilds!
- **Pick Part (`Shift+Click`):** Click any part directly on the 3D mesh to recolor, scale `±10%`, lift `+5cm`, or send a targeted **Modify With AI →** prompt.

### 3. Import, Restyle & Auto-Rig Any External `.fbx` / `.glb` / `.obj` (`$0` Tokens)
1. Drag any `.glb`/`.gltf`/`.fbx` onto the Studio viewport for instant 3D preview.
2. Open **Compare Library → Import & Fix External Mesh**, paste the file path, select **Class**, **Tier**, **Style Mode** (`lowpoly` / `stylized` / `detailed` / `realistic`), and tick **Auto-Rig Character** for unrigged humanoids.
3. Click **Fix, Style & Optimize in Blender 5.3** — outputs grounded `.glb` + `.fbx` + `.blend` + LODs + 21-bone Unity 6 Humanoid rig + 5 grounded animations (`Idle`, `Walk`, `Run`, `Jump`, `Wave_Greet`)!

### 4. Optional: Local Neural Image-to-3D (`TencentARC/Pixal3D`)
Keep PolyWeaver's core install tiny (`~5 MB`) while optionally plugging in MIT **[TencentARC/Pixal3D](https://github.com/TencentARC/Pixal3D)**, **`trellis.cpp`** (6–10 GB GGUF), or a local/remote Gradio/ComfyUI URL:

1. Check your GPU VRAM & detected backends:
   ```bash
   python polyweaver.py pixal3d --check
   ```
2. Point `polyweaver.local.json` at **one** optional backend:
   ```json
   {
     "pixal3dDir": "/path/to/Pixal3D",
     "pixal3dPython": "/path/to/Pixal3D/.venv/Scripts/python.exe",
     "pixal3dCacheDir": "/path/to/model-cache"
   }
   ```
   *(Or set `"pixal3dCppBin": "trellis-cli"` or `"pixal3dUrl": "http://127.0.0.1:7860"`. On `<=16 GB` GPUs like RTX 3060 12 GB, PolyWeaver automatically enables `--low_vram`, `--resolution 1024`, and pauses/unloads local Ollama/Relvark LLMs before inference.)*
3. Run from CLI, MCP (`polyweaver_pixal3d`), or Studio **+ Create**:
   ```bash
   # Concept image -> realistic hero prop + LOD1/LOD2
   python polyweaver.py pixal3d --image concept.png --name hero_prop --class prop --tier hero --style-mode realistic

   # 4-view ortho sheet -> auto-sliced multi-view + 21-bone Unity 6 Humanoid auto-rig + 5 animations!
   python polyweaver.py pixal3d --sheet-4view master_4view.png --name knight --class character --tier standard --style-mode stylized --auto-rig
   ```

---

## Core CLI Reference

```bash
# Check local tools, GPU VRAM & optional Pixal3D status
python polyweaver.py env
python polyweaver.py pixal3d --check

# Build 1 tier or all 3 tiers (lite / standard / hero)
python polyweaver.py build pirate_captain --tier standard
python polyweaver.py build pirate_captain --tier all --skip-ao

# Compile a declarative JSON part-graph spec into GLB + FBX + .blend
python polyweaver.py compile-spec my_asset_spec.json --tier standard

# Import, style-retopo, bake & optionally auto-rig any external .fbx / .glb / .obj
python polyweaver.py process raw_character.glb --name knight --class character --tier standard --style-mode stylized --auto-rig --bake

# Surgically modify any existing mesh (recolor, scale_part, move_part, delete_part, mirror_x, add_primitive)
python polyweaver.py modify model.glb --ops '[{"op":"scale_part","target":"mat_roof","scale":[1,1,1.15]}]'

# Zero-token reference proportion, 5-band silhouette & palette extraction (+ Gate A1.5 IoU)
python polyweaver.py ref-metrics concept.png --height 2.0 [--compare render_front.png]

# Gate A1 audit (budgets, watertightness, Z-fighting, floating islands, per-frame Motion QA)
python polyweaver.py audit <asset.glb> --class character --tier standard --save-json

# 1-Image 8-Panel QA Contact Sheet (Front/Side/Back/Face/FaceSide/Walk/Run/Wave)
python polyweaver.py inspect <asset.glb> --out qa_sheet.png

# Gate A2 real headless Unity 6 certification (Mecanim 15/15 + PlayableGraph 0.0mm + 4 renders)
python polyweaver.py certify <asset.fbx> --class character

# Non-destructive $0 part recoloring on exported GLB
python polyweaver.py recolor <asset.glb> --out variant.glb --set mat_hat_pants=#1c2948 --set mat_accent_bandana=#1f7bc4

# Side-by-side 2-4 model comparison PNG & interactive Studio
python polyweaver.py compare a.glb b.glb --labels "A,B" --clip Run --time 0.19 --out compare.png
python polyweaver.py studio [--app] [--dir <library>] [--port 4180]
```

---

## Where Your Models Are Saved

```
<library>/<class>/<name>/exports/
  <name>_<tier>.glb              Three.js / WebGL mesh (Meshopt compressed + animations)
  <name>_<tier>.fbx              Unity 6 FBX (lossless NLA animations + Humanoid rig)
  <name>_<tier>.blend            Editable Blender 5.3 source file
  <name>_<tier>_LOD1.glb / .fbx  Automatic decimated LOD chains (skinned or static)
  textures/                      Multiplicative *_detail.png + RGBA *_mask.png (or 1-Mat atlas)
  *_a1_qa.json, *_motion_qa.json, *_unity_qa.json, *_inspect.png
```

Click **Folders** inside Studio (or run `python setup.py --library-dir "/path/to/models"`) to set your main library or add extra game folders (saved per-PC in git-ignored `polyweaver.local.json`).

---

## Benchmarks & Downloadable Examples

### Pirate Captain (`standard` Tier, Cross-Agent Blind Benchmark)

| Model / Workflow | Turns | Total Tokens | Cost | Time | Tris | Gate A1 | Real Unity 6 Gate A2 |
|---|---|---|---|---|---|---|---|
| **Antigravity (`gemini-3.1-pro`) v8** | `23` (3 iters) | `~890.2k` *(est)* | `~$0.66` | `1,420s` | `4,040` | `PASS (11P/0W/0F)` | **`Unity-ready (14P/0W/0F)`**, `0.0 mm` |
| **Claude Code CLI (`opus-5-5`) v1** *(from-scratch)* | `37` | `2.01M` | `$1.76` | `401s` | `3,930` | `PASS (11P/0W/0F)` | `Unity-ready` *(vest clip in Walk/Run)* |
| **Claude Code CLI (`opus-5-5`) v2** *(shared kits + `inspect`)* | **`13`** | **`717.6k`** | **`$1.25`** | **`297s`** | **`3,644`** | **`PASS (11P/0W/0F)`** | **`Unity-ready (14P/0W/0F)`**, `0.0 mm`, zero clip |

### Sweet Lab Levels 1–5 (3-Model Progression Showcase)

Download all 15 `.glb` + 15 `.fbx` models, real Unity 6 renders, and comparisons in **[`examples/sweet_lab/`](https://github.com/Sakib2263/polyweaver/blob/main/examples/sweet_lab/README.md)**!

![Sweet Lab Levels 1-4 Progression](docs/images/sweet_lab_lvl1_4.png)
![3-Model Sweet Lab Level 5 Comparison](docs/images/sweet_lab_3way_lvl5.png)

| Model / Harness | Levels | In+Out / Total Tokens | Est. Cost | Time | Lvl 5 Tris | Gate A1 (All 5) | Unity 6 Gate A2 (Lvl 5) |
|---|---|---|---|---|---|---|---|
| **Antigravity (`gemini-3.1-pro`)** | `5/5` | `61.5k` / `~301.5k` | **`~$0.36`** | **`285s`** | `5,932` | `0 fails` (`0` open edges) | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |
| **Claude Code CLI (`claude-opus-5-5`)** | `5/5` | `64.1k` / `943.1k` | `$2.23` | `669s` | `5,586` | `0 fails` (`0` open edges) | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |
| **OpenAI Codex CLI (`codex-cli`)** | `5/5` | `98.2k` / `3.18M` | `$0.73` | `584s` | `5,760` | `0 fails` (`0` open edges) | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |

### Dice Dragon (Cute Chibi Character Example)

```bash
python polyweaver.py build dice_dragon --tier standard --palette classic   # or ember / mint
```

![Dice Dragon in 3 colours](https://raw.githubusercontent.com/Sakib2263/polyweaver/main/examples/dice_dragon/dice_dragon_colours.png)

`3,796` tris · `21` bones · `Idle / Walk / Run / Jump / Wave_Greet` · Unity 6 **Unity-ready (14P/1W/0F)**. Download `.glb` + `.fbx` in **[`examples/dice_dragon/`](https://github.com/Sakib2263/polyweaver/tree/main/examples/dice_dragon/)**.

---

## Unity 6 & Three.js Drop-In Templates

- **`templates/unity/`:** `PolyWeaverAutoImporter.cs` (auto-configures `Bake Into Pose (Y): Feet`, `Foot IK` & Humanoid mapping), `PolyWeaverFootIK.cs`, `PartTintURP.shader`, and `PartColorController.cs` (1-draw-call RGBA Color-ID part tinting).
- **Troubleshooting & OS Tips:** Run `python setup.py --doctor` (or `python setup.py --install-missing`). On macOS always use `python3` and open Blender once before running headless builds. If a tool is installed in a custom path, set `BLENDER_BIN`, `UNITY_BIN`, or `CHROME_BIN`.

---

## License

PolyWeaver is source-available under the **[PolyForm Strict License 1.0.0](./LICENSE)**.

- **Allowed:** personal, hobby, study, research, and other non-commercial use, plus charities, schools, and public research groups.
- **Not allowed:** commercial use, selling or redistributing the code, or creating modified/derived products based on it.
- Models you generate with PolyWeaver for your own non-commercial projects belong to you.

For commercial licensing, contact **Sakib Hasan** at [thesakibhasan.com](https://thesakibhasan.com).

<sub>Copyright © 2026 Sakib Hasan. Third-party tools (Blender, Unity, Three.js, Pixal3D, etc.) keep their own licenses.</sub>
