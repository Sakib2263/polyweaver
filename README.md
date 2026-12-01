<p align="center">
  <img src="assets/logo.png" alt="PolyWeaver Logo" width="108" />
</p>

# PolyWeaver — Local Blender-First Stylized Low-Poly 3D Modeling, Animation & Unity 6 QA Studio

Made by **Sakib Hasan** · [thesakibhasan.com](https://thesakibhasan.com) · Licence: [PolyForm Strict 1.0.0](./LICENSE) (free for personal and non-commercial use; no commercial use, no modified or derived versions)

**PolyWeaver** is a **100% local, zero-paid-API** Blender 5.2+/5.3 modeling, rigging, grounded-animation, detail-baking, real **Unity 6 headless certification**, and interactive **WebGL Comparison Studio** designed to work seamlessly with **Antigravity**, **Claude Code CLI**, **Claude Desktop**, **Hivemind**, **Codex**, **OpenCode**, and **Cursor**.

![PolyWeaver Studio v3 Workbench](docs/images/studio_workbench.png)

<details>
<summary><b>View Studio v3 Guided Brief Composer (+ Create) &amp; Token/Cost Telemetry Dashboard</b></summary>

![PolyWeaver Studio v3 — + Create Brief Composer & 5-Stage Pipeline Stepper](docs/images/studio_v3_create.png)
![PolyWeaver Studio v3 — Token, Cost & Quality Telemetry Dashboard](docs/images/studio_v3_telemetry.png)

</details>

---

## Why PolyWeaver?

- **Zero Paid 3D APIs:** Runs 100% locally on your machine using **Blender 5.2+/5.3**, Python 3.10+ stdlib, Node.js 18+, and optional **Unity 6** for headless Mecanim/PlayableGraph certification.
- **Multi-Tier Detail Control (`Lite` | `Std` | `Hero`):** Generate mobile/WebGL crowd-ready `lite` (~1.5k–2.8k tris), gameplay `standard` (~3.4k–4.2k tris), or close-up showcase `hero` (~4.5k–6.5k tris) meshes from the exact same generator & style recipe, with automatic skinned LODs.
- **Sculpted Stylized Craft + Live Part Recoloring:** Shared character-agnostic builders (`core/anatomy_builder.py`, `core/stylized_craft.py`) construct unified mirrored landmark faces, curled hands, alternating-diagonal cloth facets, and stepped-heel boots, then bake ONE multiplicative Cycles detail map (`*_detail.png` = Warm AO × Curvature × Gradient × Facet Shimmer via `Mix(MULTIPLY, Tex, PartColor)`) + RGBA Color-ID mask (`*_mask.png`) so every semantic `mat_*` slot stays **100% recolorable** in Studio, Three.js, and Unity 6.
- **Fluid Zero-Clip Biomechanical Animations (`core/motion_lib.py`):** 23-bone Unity 6 Humanoid rig + shared-torso anti-clip weight solver + per-frame world-space Ground-Contact Solver (`Idle`, `Walk`, `Run`, `Jump`, `Wave_Greet`) verified to **`0.0 mm` underground clip** in real Unity 6 `PlayableGraph`.
- **Single-Image 8-Panel QA Contact Sheet (`polyweaver inspect`):** Captures `Front | Side | Back | Face Front | Face Side | Walk | Run | Wave` in one 1600×900 PNG — cutting AI visual-QA image tokens by **~90%**.
- **External `.fbx` / `.glb` / `.gltf` / `.obj` Support:** Drag-and-drop preview inside Studio (`FBXLoader` + `GLTFLoader` + `MeshoptDecoder`) and one-click Blender 5.3 scale/grounding/decimation/baking fixes (`polyweaver process`).
- **Built-In Live Status, Local Run Logs & Per-Project / Per-Model Telemetry:** Track every Blender build, Gate A1 audit, 8-panel QA capture, and Unity 6 certification in local per-project `run_log.jsonl` + `_run_logs.jsonl` files and compare Antigravity, Claude, and Codex head-to-head on exact token counts, USD cost, speed, and quality (`Logs` & `Telemetry` tabs in Studio + Antigravity MCP App).

<details>
<summary><b>View 8-Panel QA Contact Sheet & 3-Way Cross-Agent Benchmark Renders</b></summary>

![PolyWeaver 8-Panel Inspect Sheet](docs/images/inspect_8panel.png)
![3-Way Front Comparison: Gemini v8 vs Claude Opus v1 vs Claude Opus v2](docs/images/compare_3way_front.png)
![3-Way Run Animation Comparison](docs/images/compare_3way_run.png)

</details>

---

## Start Here: Step-by-Step Setup (No Experience Needed)

Follow these steps in order. It takes about 15–20 minutes, most of it downloads. Everything is free.

### Step 1 — Install the tools PolyWeaver needs

**Shortcut: let setup install them for you.** You only need Python (the Windows setup file offers to install it too). Then run setup (Step 3) and answer **Y** when it asks *"Install Blender, Node.js ... for you now?"*. Or run:

```
python setup.py --install-missing
```

It uses **winget** on Windows 10/11 (built in), **Homebrew** on macOS ([brew.sh](https://brew.sh)) and **snap** on Linux. If that isn't available, it opens the download page for you. Unity 6 is never installed automatically (it's optional and very large).

Prefer to install by hand? Use the table:

| Tool | Needed? | Windows | macOS | Linux |
|---|---|---|---|---|
| **Python 3.10+** | Yes | `Setup PolyWeaver.cmd` offers to install it, or [python.org/downloads](https://www.python.org/downloads/) — in the installer, **tick "Add python.exe to PATH"** | `Setup PolyWeaver.command` offers to install it (with Homebrew), or [python.org/downloads](https://www.python.org/downloads/) | Usually already installed (`python3 --version`) |
| **Blender 5.2 or newer** | Yes (it builds the models) | [blender.org/download](https://www.blender.org/download/) — use the normal installer | [blender.org/download](https://www.blender.org/download/) — drag into **Applications** | `sudo snap install blender --classic` |
| **Node.js 18+ (LTS)** | Yes (for Studio and previews) | [nodejs.org](https://nodejs.org) — LTS installer | [nodejs.org](https://nodejs.org) or `brew install node` | [nodejs.org](https://nodejs.org) (distro versions are often too old) |
| **Chrome or Edge** | Yes (for Studio and previews) | Edge is already installed | [google.com/chrome](https://www.google.com/chrome) | Chrome or Chromium |
| **Unity 6 (6000.x)** | Optional (only for the Unity check) | [Unity Hub](https://unity.com/download), then add Unity 6 inside Hub | Same | Same |

**Windows shortcut:** open **Terminal** (or PowerShell) and paste:

```
winget install Python.Python.3.12
winget install BlenderFoundation.Blender
winget install OpenJS.NodeJS.LTS
```

Install them in the default places. PolyWeaver finds them automatically. **After installing, close any open terminal windows** so the new tools can be found.

### Step 2 — Download PolyWeaver

- Go to the **[Releases page](https://github.com/Sakib2263/polyweaver/releases/latest)** and download **`polyweaver-v…zip`** (under *Assets*). Don't use the green **Code** button; that only has these guides.
- Unzip it somewhere simple, like `Documents\polyweaver`.

### Step 3 — Run setup

- **Windows:** open the `polyweaver` folder and double-click **`Setup PolyWeaver.cmd`**.
- **macOS:** double-click **`Setup PolyWeaver.command`** (if macOS blocks it: right-click → Open). Or run `python3 setup.py` in Terminal.
- **Linux:** run `./setup.sh` in the `polyweaver` folder.

Setup does three things:
1. **Checks your PC.** It shows `[OK]` or `[MISSING]` for each tool. If something is missing it offers to **install it for you** (answer **Y**). If you say no, it prints **NOT READY YET** with the exact step to fix it.
2. Installs Three.js (the 3D preview library) automatically.
3. Asks which AI apps you use (Claude, Codex, Cursor, Antigravity, ChatGPT) and connects PolyWeaver to them. Your old app settings are backed up first (`.bak` files).

When everything is ready it says **READY**.

### Step 4 — Build your first model

**Ask your AI app** (after restarting it, see the table below):

> *"Check my PolyWeaver environment, build the sample pirate_captain model (lite tier, skip AO), and open PolyWeaver Studio."*

**Or use a terminal**, opened inside the `polyweaver` folder:

- **Windows:** open the folder in File Explorer, click the address bar, type `cmd`, press Enter.
- **macOS:** right-click the folder → **Services → New Terminal at Folder** (missing? see [macOS Notes](#macos-notes)).
- **Linux:** right-click inside the folder → **Open in Terminal**.

Then run (on macOS/Linux type `python3` instead of `python`):

```
python polyweaver.py build pirate_captain --tier lite --skip-ao
python polyweaver.py studio
```

The build takes a few seconds and ends with **`Saved to:`** and the list of files it made. `studio` opens PolyWeaver Studio in your browser so you can look at the model. On Windows you can also double-click **`Launch PolyWeaver Studio.cmd`**.

### Step 5 — Find your files

Models are saved in the **`library`** folder inside `polyweaver` (see [Where Your Models Are Saved](#where-your-models-are-saved)). Open the `.fbx` in Unity, the `.glb` in Three.js or any 3D viewer, and the `.blend` in Blender.

### macOS Notes

- **Type `python3`, not `python`**, in every command in this README (macOS has no `python` command).
- **First time you type `python3`**, macOS may ask to install "command line developer tools". Click **Install**, wait, then run the command again. Or install Python from [python.org](https://www.python.org/downloads/).
- **Open Blender once by double-clicking it** before using PolyWeaver, so macOS approves it. If macOS says it "can't be opened", go to **System Settings → Privacy & Security** and click **Open Anyway**.
- **`Setup PolyWeaver.command` won't open?** Right-click it → **Open** → **Open**. If it still won't run, open Terminal in the folder and type `python3 setup.py`.
- **Opening Terminal in a folder:** right-click the folder → **Services → New Terminal at Folder**. If you don't see it, open Terminal, type `cd ` (with a space), drag the folder into the window, and press Enter.
- **Safari isn't supported** for previews. Install [Google Chrome](https://www.google.com/chrome) (Edge or Brave also work).
- **Studio:** run `python3 polyweaver.py studio`. The `.cmd` and `.vbs` launchers are for Windows only.
- **Node.js installed with nvm?** AI apps may not see it. Install Node.js from [nodejs.org](https://nodejs.org) or `brew install node` instead.
- **Blender somewhere other than Applications?** See [Tell PolyWeaver Where a Tool Is](#tell-polyweaver-where-a-tool-is). The path ends in `Blender.app/Contents/MacOS/Blender`.

### If Something Goes Wrong

First run the check again: double-click the setup file, or run `python setup.py --doctor`. It tells you what is missing and how to install it. To install the missing tools for you, run `python setup.py --install-missing`.

| You see | What it means | Fix |
|---|---|---|
| `'python' is not recognized` / `command not found` | Python isn't installed, or wasn't added to PATH | Reinstall Python from python.org and **tick "Add python.exe to PATH"**. On macOS/Linux type `python3`. |
| Microsoft Store opens when you type `python` | Windows' Store shortcut, not real Python | Install Python from python.org (see above), then open a new terminal. |
| `Blender 5.2+/5.3 not found` | Blender isn't installed, or is in an unusual folder | Run `python setup.py --install-missing`, or install Blender with the normal installer. If you put it somewhere else, see [Tell PolyWeaver Where a Tool Is](#tell-polyweaver-where-a-tool-is). |
| `you have 4.x, PolyWeaver needs 5.2 or newer` | Your Blender is too old | Install the newest Blender from blender.org. |
| `Node.js` or `Three.js` missing | Node.js isn't installed | Install Node.js LTS, open a new terminal, run setup again. |
| You just installed something but it still says MISSING | The old terminal window doesn't see new programs | Close all terminal windows and run setup again. |
| The AI app doesn't show PolyWeaver tools | The app hasn't reloaded its settings | Fully quit the app (also from the system tray) and reopen it. |
| `Unity 6 Editor not found` | Only matters for the Unity check | Install Unity Hub, then Unity 6 (6000.x) inside Hub. Everything else works without it. |

#### Tell PolyWeaver Where a Tool Is

PolyWeaver looks for Blender in the usual install folders, Steam, and (on Windows) whatever program opens `.blend` files. If it still says Blender is missing:

1. **Find Blender.** On macOS it is usually `/Applications/Blender.app/Contents/MacOS/Blender`; skip to step 2. On Windows, find `blender.exe`: press the Windows key, type **Blender**, right-click it → **Open file location**. If that shows a shortcut, right-click the shortcut → **Open file location** again. Click the address bar and copy the folder path.
2. **Run the line for your terminal**, using your folder (quotes included), then run your command again in the **same window**:

| Terminal | Type this |
|---|---|
| **PowerShell** (Windows Terminal default, prompt starts with `PS`) | `$env:BLENDER_BIN = "C:\Program Files\Blender Foundation\Blender 5.3\blender.exe"` |
| **Command Prompt** (`cmd`) | `set "BLENDER_BIN=C:\Program Files\Blender Foundation\Blender 5.3\blender.exe"` |
| **macOS** (Terminal) | `export BLENDER_BIN="/Applications/Blender.app/Contents/MacOS/Blender"` |
| **Linux** | `export BLENDER_BIN="/path/to/blender"` |

3. **Make it permanent:**
   - **Windows:** Start menu → search **"Edit environment variables for your account"** → **New** → name `BLENDER_BIN`, value = the full path to `blender.exe` → OK. Then open a new terminal.
   - **macOS / Linux:** add the `export` line to the end of `~/.zshrc` (macOS) or `~/.bashrc` (Linux), then open a new Terminal.

The same works for `UNITY_BIN` (Unity 6) and `CHROME_BIN` (browser). Only type the line itself; don't paste error messages into the terminal.

---

### Pick Your AI App (One-Line Setup Matrix)

Setup asks which apps you use. To set up just one app without the questions, run its line below (on macOS/Linux type `python3` instead of `python`). Preview any change first with `--dry-run` (for example `python setup.py --all --dry-run`).


| AI App / CLI | One-Line Setup Command | What Gets Installed | Restart Needed? |
|---|---|---|---|
| **Antigravity App** | `python setup.py --antigravity` | Native Plugin (`plugin.json` + Rules + Skills + Logo + MCP Server + **Embedded 3D Studio Panel** in Side Pane & Sidebar) | No (instant) |
| **Claude Desktop App** | `python setup.py --claude-desktop` | Auto-wires `polyweaver-studio` MCP server into `claude_desktop_config.json` + exports `bundles/claude-desktop/` Project Pack | Quit & reopen Claude |
| **Claude Code CLI** | `python setup.py --claude-cli` | Installs `~/.claude/skills/` + registers `polyweaver-studio` MCP server in `~/.claude.json` | Start new `claude` session |
| **OpenAI Codex App / CLI** | `python setup.py --codex` | Installs `~/.agents/skills/` + registers `[mcp_servers.polyweaver-studio]` in `~/.codex/config.toml` | Start new Codex session |
| **ChatGPT Projects / GPT** | `python setup.py --chatgpt` | Exports `bundles/chatgpt-project/` (copy-paste instructions + 5 uploadable pipeline docs) | Upload to Project / GPT |
| **Cursor** | `python setup.py --cursor` | Installs `~/.agents/skills/` + registers `polyweaver-studio` MCP server in `~/.cursor/mcp.json` | Reload window |
| **Hivemind** | `python setup.py --hivemind /path/to/hivemind` | Installs skills into `<hivemind>/skills/` for all relay workers | No |
| **Everything at once** | `python setup.py --all` | Configures all desktop & CLI tools above in one shot | Per app above |

> **Windows Desktop Shortcut:** Double-click `Launch PolyWeaver Studio.vbs` (or `Launch PolyWeaver Studio.cmd`) to open Studio immediately as a standalone desktop app window.

---

## Detailed Setup by AI App

Every MCP-capable client shares the **exact same zero-dependency Python MCP server** (`mcp/polyweaver_mcp.py`) exposing 10 local tools: `polyweaver_open_studio`, `polyweaver_env`, `polyweaver_list_assets`, `polyweaver_build`, `polyweaver_process`, `polyweaver_audit`, `polyweaver_inspect`, `polyweaver_certify`, `polyweaver_recolor`, and `polyweaver_telemetry`.

### 1. Antigravity App (Native Plugin + Embedded Studio Panel)
```bash
# Install globally for ALL Antigravity workspaces (~/.gemini/config/plugins/polyweaver):
python setup.py --antigravity

# Or install into a single game repo (<workspace>/.agents/plugins/polyweaver):
python setup.py --antigravity --workspace /path/to/my-unity-game
```
- **No restart needed.** Open **PolyWeaver Studio** right inside Antigravity from the **Side Pane `+` menu** or the **Left Sidebar**, or ask the agent to *"Open PolyWeaver Studio"*.
- Manage or toggle anytime under **Customizations -> Plugins -> PolyWeaver 3D Studio**.
- Prefer skills-only without the MCP server? Run `python install-skills.py --target antigravity`.

### 2. Claude Desktop App
```bash
python setup.py --claude-desktop
```
1. `setup.py` safely backs up and merges `polyweaver-studio` into your OS `claude_desktop_config.json` (Windows `%APPDATA%\Claude\`, macOS `~/Library/Application Support/Claude/`, Linux `~/.config/Claude/`).
2. **Fully quit and reopen Claude Desktop.** You will immediately see all 10 `polyweaver_*` tools ready to run local Blender 5.3 builds, Gate A1 audits, 8-panel QA renders, Unity 6 certification, and PolyWeaver Studio (`open_browser: true`) — **no third-party MCP required**.
3. *(Optional, for writing brand-new custom character generators inside Claude Desktop):* Create a **Claude Project**, upload the 5 markdown files from `bundles/claude-desktop/` into **Project Knowledge**, and enable a filesystem MCP pointing to your `polyweaver/core/generators/` folder.

### 3. Claude Code CLI
```bash
python setup.py --claude-cli
```
- Installs `game-3d-asset-pipeline` (`v2.2.0`) and `unity-3d-reference-sheets` into `~/.claude/skills/` and registers `polyweaver-studio` in `~/.claude.json`.
- **Token-Efficiency Tip for Claude Opus (`claude -p` or interactive):** Use **`--effort medium`** — composing from `core/anatomy_builder.py` + `core/motion_lib.py`, iterating geometry with `--skip-ao`, and inspecting via ONE `polyweaver inspect` contact sheet cut our live Claude Opus benchmark from **2.01M tokens / 37 turns** down to **717.6k tokens / 13 turns / 4.9 min** with full Unity 6 certification (`14P/0W/0F`).

### 4. OpenAI Codex App & Codex CLI
```bash
python setup.py --codex
# Optional: also install workspace skills into a specific Unity/Three.js repo:
python setup.py --codex --workspace /path/to/my-unity-game
```
- Installs skills into `~/.agents/skills/` (discovered automatically by both Codex CLI and the Codex Desktop App) and safely appends `[mcp_servers.polyweaver-studio]` to `~/.codex/config.toml` (backing up your existing `config.toml.bak` first).
- Start a new Codex session and ask it to build, audit, inspect, certify, or open PolyWeaver Studio.

### 5. ChatGPT (Desktop App, Web Projects & Custom GPTs)
- **Want ChatGPT / OpenAI models to execute Blender, Unity 6 & Studio directly on your PC?** Use the **OpenAI Codex App / CLI** setup above (`python setup.py --codex`) — it uses your OpenAI/ChatGPT account with full local MCP + Blender execution.
- **Using ChatGPT Projects or a Custom GPT (no local MCP):**
  ```bash
  python setup.py --chatgpt
  ```
  1. Open `bundles/chatgpt-project/`.
  2. Create a **ChatGPT Project** (or Custom GPT), paste `00_PASTE_INTO_CHATGPT_INSTRUCTIONS.md` into **Instructions**, and upload files `01..05` as **Project Files**.
  3. ChatGPT will generate ready-to-run `core/generators/<asset>.py` scripts + exact local `polyweaver.py` commands, and you simply drop the single `*_inspect.png` 8-panel QA sheet back into chat for visual review.

### 6. Cursor & Other MCP Clients
```bash
python setup.py --cursor
```
- Installs `~/.agents/skills/` and safely merges `polyweaver-studio` into `~/.cursor/mcp.json`.
- **Using another MCP client (Windsurf, Zed, Cline, etc.)?** Point its Stdio MCP config at:
  ```json
  {
    "mcpServers": {
      "polyweaver-studio": {
        "command": "python",
        "args": ["/absolute/path/to/polyweaver/mcp/polyweaver_mcp.py"],
        "env": {
          "POLYWEAVER_ROOT": "/absolute/path/to/polyweaver",
          "POLYWEAVER_LIBRARY": "/absolute/path/to/polyweaver/library"
        }
      }
    }
  }
  ```

### 7. Hivemind (Multi-Agent Relay & Workers)
```bash
python setup.py --hivemind /path/to/hivemind
```
Then ensure your `<hivemind>/skills/index.yaml` includes:

```yaml
  - name: game-3d-asset-pipeline
    path: game-3d-asset-pipeline/SKILL.md
    category: games
    roles: [asset, model-3d, game, visual-qa]
    tags: [3d, unity, threejs, blender, glb, fbx, low-poly, rigging, animation, vfx, reference-sheet, polyweaver]
    extensions: [.glb, .gltf, .fbx, .blend]
    use_when: Text or concept image to low-poly, high-detail, sculpted-anatomy, part-recolorable, zero-clip animated 3D game assets via PolyWeaver (Blender 5.3 + Unity 6 certification + WebGL Studio).
    visibility: shareable
    workers: true
    license: PolyForm-Strict-1.0.0
```
See [hivemind/polyweaver-worker-contract.md](./hivemind/polyweaver-worker-contract.md) for copy-paste relay job cards and machine-readable gate outputs (`*_a1_qa.json`, `*_motion_qa.json`, `*_unity_qa.json`).

### Environment Variables (Optional)

| Variable | Purpose | Default |
|---|---|---|
| `POLYWEAVER_LIBRARY` | Shared 3D asset output folder (`<dir>/<class>/<name>/exports/`) | `<repo>/library` |
| `POLYWEAVER_EXTRA_LIBRARIES` | More folders Studio scans for `.glb` models (read-only), separated by `;` (Windows) or `:` | none |
| `BLENDER_BIN` | Explicit path to `blender` / `blender.exe` | Auto-detected |
| `UNITY_BIN` | Explicit path to Unity 6 `Unity.exe` / `Unity` | Auto-detected |
| `THREE_DIR` | Path to local `three` package if stored outside `node_modules/three` | `<repo>/node_modules/three` |
| `CHROME_BIN` | Path to Chrome or Edge for headless `inspect`/`compare` | Auto-detected |

---

### Where Your Models Are Saved

Every build or import saves into the **main library** (default: the `library` folder inside your PolyWeaver folder):

```
<library>/<class>/<name>/exports/
  <name>_<tier>.glb          model for Three.js / web, with all animations inside
  <name>_<tier>.fbx          model for Unity 6, with all animations inside
  <name>_<tier>.blend        Blender source file you can open and edit
  <name>_<tier>_LOD1.glb ... lower-detail versions (characters)
  textures/                  detail map (*_detail.png) + colour-ID mask (*_mask.png)
  *_build_info.json, *_a1_qa.json, *_unity_qa.json, *_inspect.png   build info and QA reports
```

- `<class>` is `characters`, `animals`, `props`, `environments` or `vfx`. Characters get `Idle`, `Walk`, `Run`, `Jump` and `Wave_Greet` clips inside the `.glb` and `.fbx`.
- After each build the CLI prints `Saved to: <folder>` with the file list. In Studio, the **Folders** panel shows the main library path. `python polyweaver.py env` shows it too (`defaultAssetsLibrary`).
- To save somewhere else, run `python setup.py --library-dir "D:\My 3D Models"` (use your own folder). It saves the choice in `polyweaver.local.json`, and Studio, the command line and your AI apps all use it.

### Asset Folders in Studio (per PC)

Click **Folders** next to **Refresh** in Studio to add or remove folders to scan. Studio lists every `.glb` in them (and their subfolders), grouped by folder in the asset dropdown, so you can compare models from different games side by side. New builds still save to the main library.

The list is saved only on that PC in `polyweaver.local.json` (git-ignored), so every PC can use its own paths:

```json
{
  "library": "D:/Games/_Assets/3d",
  "extraLibraries": ["D:/Games/_Assets/MyGame"]
}
```

`library` (optional) sets the main library for this PC; `POLYWEAVER_LIBRARY` still overrides it.

### Generate with AI from Studio (`+ Create`)

1. Fill in the brief and click **Save Prompt & Recipe Brief** (or **Load Brief** on a saved one).
2. In **Generate with AI**, pick an AI command-line tool found on this PC (Claude Code, Codex, Gemini CLI, Antigravity CLI, OpenCode, or your own command) and the job: **Build the model** or **Reference images only**.
3. Click **Generate**. The first run of each tool shows the exact command and asks you to allow it. Progress streams live, and the finished model opens in the 3D Viewport.

- Every tool's command can be changed per PC with **Edit command** (saved in `polyweaver.local.json`). Use `{instruction}` where the task should go; `{prompt_file}`, `{asset_dir}` and `{polyweaver_root}` are also available.
- The agent's full task (brief, real paths, steps, `PW_STAGE` progress markers) is written to `<asset>/agent_prompt_<job>.md`, and each run's log goes to `<asset>/agent_runs/`.
- **Chat apps without a command line** (Claude desktop app, ChatGPT, Antigravity chat): click **Copy Agent Handoff** to copy the same full task, paste it into the app, and Studio watches the asset folder and opens the model as soon as its `.glb` lands.
- Only commands from the built-in list or this PC's settings are run. Studio only accepts actions from its own page (per-launch token + same-origin check). Optional `agentTimeoutMin` (default 60) in `polyweaver.local.json`.

---

## Core CLI Reference

```bash
# Build 1 tier or all 3 tiers (lite / standard / hero)
python polyweaver.py build pirate_captain --tier standard
python polyweaver.py build pirate_captain --tier all --skip-ao   # fast ~3s geometry iteration

# Import & fix any external .fbx / .glb / .gltf / .obj in Blender 5.3
python polyweaver.py process path/to/model.fbx --name my_hero --class character --tier standard --target-height 1.75 --bake

# Gate A1: Tier budget, semantic mat_* slots & per-frame Motion QA audit
python polyweaver.py audit <asset.glb> --class character --tier standard --save-json

# 1-Image 8-Panel QA Contact Sheet (Front/Side/Back/Face/FaceSide/Walk/Run/Wave)
python polyweaver.py inspect <asset.glb> --out qa_sheet.png

# Gate A2: Real headless Unity 6 certification (Mecanim 15/15 + PlayableGraph BakeMesh + 4 Unity GPU renders)
python polyweaver.py certify <asset.fbx> --class character

# Non-destructive part recoloring on exported GLB
python polyweaver.py recolor <asset.glb> --out variant.glb --set mat_hat_pants=#1c2948 --set mat_accent_bandana=#1f7bc4

# Headless 2-4 model side-by-side comparison PNG
python polyweaver.py compare a.glb b.glb c.glb --labels "A,B,C" --clip Run --time 0.19 --out compare.png

# Interactive PolyWeaver Studio (browser or chromeless desktop app)
python polyweaver.py studio [--app] [--dir <library>] [--port 4180]

# Token, cost, speed & quality telemetry comparison
python polyweaver.py telemetry compare modelA.glb modelB.glb
```

---

## Detail Tiers (`Lite` / `Std` / `Hero`)

| Tier | Typical Character Tris | Use Case |
|---|---|---|
| **`lite`** | `~1,500 – 2,800` | Mobile, WebGL, crowds, RTS/isometric views where draw budget matters most |
| **`standard`** | `~3,400 – 4,200` | Default gameplay quality for Unity & Three.js third-person/action heroes (best visual-to-FPS balance) |
| **`hero`** | `~4,500 – 6,500` | Main protagonists, close-ups, dialogue/inventory views, and cutscenes with richer cloth & facial topology |

---

## Cross-Agent Benchmark (Pirate Captain `standard` Tier)

Verified head-to-head on identical reference plates (`target_hero_closeup.jpg` + `target_4view.jpg`), with Claude strictly forbidden from reading `core/generators/pirate_captain.py`:

| Model / Workflow | Turns | Total Tokens | Cost | Time | Tris | Gate A1 | Real Unity 6 Gate A2 |
|---|---|---|---|---|---|---|---|
| **Antigravity (`gemini-3.1-pro`) v8** | `23` (3 iters) | `~890.2k` *(est)* | `~$0.66` | `1,420s` | `4,040` | `PASS (11P/0W/0F)` | **`Unity-ready (14P/0W/0F)`**, `0.0 mm` |
| **Claude Code CLI (`opus-5-5`) v1** *(from-scratch monolith)* | `37` *(Try #2)* | `2.01M` *(Try #2)* | `$1.76` | `401s` *(+760s Try #1)* | `3,930` | `PASS (11P/0W/0F)` | `Unity-ready` *(vest clipping in Walk/Run)* |
| **Claude Code CLI (`opus-5-5`) v2** *(v2.1 shared modules + `inspect`)* | **`13`** | **`717.6k`** *(exact)* | **`$1.25`** | **`297s`** *(1 shot)* | **`3,644`** | **`PASS (11P/0W/0F)`** | **`Unity-ready (14P/0W/0F)`**, `0.0 mm`, zero clip |

### 3-Model Building Progression Benchmark (**Sweet Lab Levels 1–5**, Blind Head-to-Head)

All three agents received the exact same 5-level `Sweet Lab (Research)` reference chart and PolyWeaver engine cheat sheet, strictly forbidden from reading each other's generators. **Browse & download all 15 `.glb` + 15 `.fbx` models, real Unity 6 renders, and full 3-model comparisons in [`examples/sweet_lab/`](https://github.com/Sakib2263/polyweaver/blob/main/examples/sweet_lab/README.md)!**

![Sweet Lab Levels 1-4 Progression](docs/images/sweet_lab_lvl1_4.png)
![3-Model Sweet Lab Level 5 Comparison: Antigravity vs Claude Opus 5.5 vs OpenAI Codex](docs/images/sweet_lab_3way_lvl5.png)

| Model / Harness | Levels Built | In+Out / Total Tokens | Est. Cost | Time | Lvl 5 Tris | Gate A1 (All 5) | Real Unity 6 Gate A2 (Lvl 5) |
|---|---|---|---|---|---|---|---|
| **Antigravity (`gemini-3.1-pro`)** | `5/5` | `61.5k` / `~301.5k` | **`~$0.36`** | **`285s`** | `5,932` | `0 fails` (`0` open edges) | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |
| **Claude Code CLI (`claude-opus-5-5`)** | `5/5` | `64.1k` / `943.1k` *(exact)* | `$2.23` | `669s` | `5,586` | `0 fails` (`0` open edges) | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |
| **OpenAI Codex CLI (`codex-cli`)** | `5/5` | `98.2k` / `3.18M` *(exact tok)* | `$0.73` | `584s` | `5,760` | `0 fails` (`0` open edges) | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |

---

## Example: Dice Dragon (cute chibi monster)

A round baby dragon made for a casual dice game: big eyes, horns, bat wings, spade tail and 3 colour options. Built with one command and checked in real Unity 6:

```
python polyweaver.py build dice_dragon --tier standard --palette classic   # or ember / mint
```

![Dice Dragon in 3 colours](https://raw.githubusercontent.com/Sakib2263/polyweaver/main/examples/dice_dragon/dice_dragon_colours.png)

`standard` tier: 3,796 triangles, 21 bones, Idle / Walk / Run / Jump / Wave animations, Gate A1 PASS, Unity 6 **Unity-ready (14P / 1W / 0F)**. Download the `.glb` and `.fbx` from [`examples/dice_dragon/`](https://github.com/Sakib2263/polyweaver/tree/main/examples/dice_dragon/).

---

## Unity 6 & Three.js Drop-In Runtime Templates

- **Unity 6 (`templates/unity/`):**
  - `PolyWeaverAutoImporter.cs` — auto-configures `Bake Into Pose (Y): Feet`, `Foot IK`, and clean Humanoid Avatar mapping on import.
  - `PolyWeaverFootIK.cs` — runtime slope & terrain foot-locking IK controller.
  - `PartTintURP.shader` & `PartColorController.cs` — 1-draw-call RGBA Color-ID mask part tinting.

---

## License

PolyWeaver is source-available under the **[PolyForm Strict License 1.0.0](./LICENSE)**.

- **Allowed:** personal, hobby, study, research and other non-commercial use, and use by charities, schools and public research groups.
- **Not allowed:** commercial use, selling or re-distributing the code, or making modified versions or new products based on it.
- Models you make with PolyWeaver for your own non-commercial projects are yours.

For commercial use or any other licence, contact **Sakib Hasan** at [thesakibhasan.com](https://thesakibhasan.com).

Copyright (c) 2026 Sakib Hasan. Third-party tools (Blender, Unity, Three.js and others) keep their own licences.
