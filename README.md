<p align="center">
  <img src="assets/logo-animated.svg" alt="PolyWeaver logo: a low-poly woven knot" width="128" />
</p>

# PolyWeaver — Local Blender-First Stylized Low-Poly 3D Modeling, Animation & Unity 6 QA Studio

Made by **Sakib Hasan** · [thesakibhasan.com](https://thesakibhasan.com) · Licence: [PolyForm Strict 1.0.0](./LICENSE) (free for personal and non-commercial use; no commercial use, no modified or derived versions)

[![M8ven Verified](https://m8ven.ai/badge/mcp/sakib2263/polyweaver?variant=verified)](https://m8ven.ai/mcp/sakib2263/polyweaver?s=readme)

**PolyWeaver** is a **100% local, zero-paid-API** Blender 5.2+/5.3 modeling, rigging, grounded-animation, detail-baking, real **Unity 6 headless certification**, and interactive **WebGL Comparison Studio** designed to work seamlessly with **Antigravity**, **Claude Code CLI**, **Claude Desktop**, **Relvark**, **Codex**, **OpenCode**, and **Cursor**.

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
- **External `.fbx` / `.glb` / `.gltf` / `.obj` Support + Zero-Download Auto-Rig (`v3.8.0`):** Drag-and-drop preview inside Studio (`FBXLoader` + `GLTFLoader` + `MeshoptDecoder`), multi-style retopo/baking (`--style-mode lowpoly|stylized|detailed|realistic`), and one-flag **`--auto-rig`** that binds unrigged characters to a 21-bone Unity 6 Humanoid rig + grounded NLA clips (`Idle/Walk/Run/Jump/Wave_Greet`) at `$0`.
- **Optional Local Neural Image-to-3D (`TencentARC/Pixal3D`, `v3.8.0`):** Plug in MIT **`Pixal3D`**, **`trellis.cpp`** (6–10 GB GGUF), or a local/remote Gradio/ComfyUI URL via `polyweaver.local.json` (`polyweaver.py pixal3d` / Studio `Pixal3D` provider / `polyweaver_pixal3d` MCP) with automatic GPU VRAM detection (`--low_vram` on `<=16 GB`), Ollama LLM VRAM handoff, and 4-view orthographic sheet auto-slicing — keeping PolyWeaver's core install tiny (`~5 MB`).
- **Built-In Live Status, Local Run Logs & Per-Project / Per-Model Telemetry:** Track every Blender build, Gate A1 audit, 8-panel QA capture, and Unity 6 certification in local per-project `run_log.jsonl` + `_run_logs.jsonl` files and compare Antigravity, Claude, and Codex head-to-head on exact token counts, USD cost, speed, and quality (`Logs` & `Telemetry` tabs in Studio + Antigravity MCP App).

<details>
<summary><b>View 8-Panel QA Contact Sheet & 3-Way Cross-Agent Benchmark Renders</b></summary>

![PolyWeaver 8-Panel Inspect Sheet](docs/images/inspect_8panel.png)
![3-Way Front Comparison: Gemini v8 vs Claude Opus v1 vs Claude Opus v2](docs/images/compare_3way_front.png)
![3-Way Run Animation Comparison](docs/images/compare_3way_run.png)

</details>

---

## How You Use PolyWeaver

There are three ways to use PolyWeaver. Most people use the first two and never type a command.

### 1. Just ask your AI app

After setup, PolyWeaver is a tool (plugin) inside the AI app you already use. You talk to it like normal; the AI builds, checks and shows the model on your PC.

| App | How it shows up | What you do |
|---|---|---|
| **Claude desktop app** | PolyWeaver tools appear in your chats | Ask in any chat, for example *"Make a cute baby dragon for my dice game and show it to me."* Claude builds it in Blender, checks it, and opens PolyWeaver Studio so you can look at it. |
| **ChatGPT desktop app** | PolyWeaver appears under the app's MCP servers (it shares its settings with Codex) | Ask the same way. If the app asks you to allow the tool the first time, allow it. |
| **Antigravity** | A **PolyWeaver 3D Studio** plugin, with Studio built into the side pane and the left sidebar | Ask the agent, or open **PolyWeaver Studio** from the side pane's **+** menu and work in it directly. |
| **Claude Code, Codex, Cursor, Gemini CLI** | PolyWeaver tools plus PolyWeaver skills | Ask in your session. These apps can also write brand-new model recipes for things that don't exist yet. |
| **ChatGPT on the web** | No tools (it can't run programs on your PC) | Use the ChatGPT Project pack instead; see [ChatGPT on the web](#chatgpt-on-the-web-no-local-tools). |

Things you can ask:

- *"Build the pirate sample and open Studio."*
- *"Make a small round slime monster, low detail for mobile."*
- *"Show me all my PolyWeaver models."*
- *"Make a red version of dice_dragon."*
- *"Fix this model for Unity: D:/models/robot.fbx"*
- *"Check my dragon in Unity 6."*

Setup connects the apps for you. To connect one by hand, see [Connect PolyWeaver to Your AI App](#connect-polyweaver-to-your-ai-app).

### 2. Use PolyWeaver Studio (the app, no AI chat needed)

Studio is PolyWeaver's own app window. Open it by double-clicking **`Launch PolyWeaver Studio.cmd`** (Windows), by asking your AI *"open PolyWeaver Studio"*, or from the Antigravity side pane.

| Part of Studio | What it does |
|---|---|
| **3D Viewport** | Pick a model from the list at the top to see it in 3D. Rotate it, and play its animations (Idle, Walk, Run, Jump, Wave) from the menu at the bottom. Compare 2 to 4 models side by side with **2-Way / 3-Way / 4-Way**. |
| **+ Create** | Describe the model you want, paste up to 4 reference pictures (Ctrl+V), then click **Generate**. Studio hands the job to an AI tool on your PC (Claude Code, Codex, Gemini CLI and others) and opens the finished model by itself. Only using a chat app? Click **Copy Agent Handoff**, paste it into Claude, ChatGPT or Antigravity, and Studio opens the model as soon as it's ready. |
| **Part Colors** | Change the colour of each part (body, belly, horns...) and see it live. |
| **Style Recipe** | Change the look (faceted, smooth, hand-painted...) and detail level, then click **Rebuild in Blender**. |
| **Certify in Unity 6** | Checks the model in real Unity and shows the result and Unity pictures (needs Unity 6). |
| **Import / Fix External Mesh** | Drop in any `.glb`, `.gltf` or `.fbx` (for example from another AI 3D tool) to fix its size, grounding and textures for games. |
| **Folders** | Add other folders on your PC so Studio shows those models too. |

Your models are saved as files you can open anywhere; see [Where Your Models Are Saved](#where-your-models-are-saved).

### 3. Use the terminal (advanced)

Every action also works as a command, for scripts and power users. See the [Core CLI Reference](#core-cli-reference).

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
3. Asks which AI apps you use (Claude, Codex, Cursor, Antigravity, ChatGPT) and **connects PolyWeaver to them**. Your old app settings are backed up first (`.bak` files). Prefer to connect by hand, or using another app? See [Connect PolyWeaver to Your AI App](#connect-polyweaver-to-your-ai-app).

When everything is ready it says **READY**.

### Step 4 — Make your first model

Pick the way you like (see [How You Use PolyWeaver](#how-you-use-polyweaver)):

- **In your AI app:** restart the app after setup (fully quit Claude and reopen it), then ask:
  > *"Check my PolyWeaver environment, build the pirate_captain sample (lite tier) and open PolyWeaver Studio."*
- **In PolyWeaver Studio:** double-click **`Launch PolyWeaver Studio.cmd`** (Windows) and pick a sample model from the list at the top. To make a new one, go to **+ Create**, describe it and click **Generate**.
- **In a terminal**, opened inside the `polyweaver` folder (Windows: click File Explorer's address bar, type `cmd`, press Enter; macOS: right-click the folder → **Services → New Terminal at Folder**, see [macOS Notes](#macos-notes)):
  ```
  python polyweaver.py build pirate_captain --tier lite --skip-ao
  python polyweaver.py studio
  ```
  On macOS/Linux type `python3`. The build ends with **`Saved to:`** and the list of files it made.

### Step 5 — Find your files

Models are saved in the **`library`** folder inside `polyweaver` (see [Where Your Models Are Saved](#where-your-models-are-saved)). Open the `.fbx` in Unity, the `.glb` in Three.js or any 3D viewer, and the `.blend` in Blender.

### Updating PolyWeaver

- **Automatic notice in Studio:** When a newer release is published on GitHub, PolyWeaver Studio shows an **`↑ vX.Y.Z`** button in the top bar with a 1-click **Update Now** option (set `POLYWEAVER_NO_UPDATE_CHECK=1` if you want Studio completely offline).
- **One command from terminal:** Run `python polyweaver.py update` (or `python polyweaver.py update --check` to check without installing). It downloads the official release ZIP from GitHub and updates runtime files in-place while keeping your `library/` models, `polyweaver.local.json`, and `node_modules/` untouched.
- **Manual update:** Download the newest `polyweaver-v….zip` from [Releases](https://github.com/Sakib2263/polyweaver/releases/latest) and extract it over your folder, then re-run `Setup PolyWeaver` if new skills or MCP tools were added.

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

## Connect PolyWeaver to Your AI App

PolyWeaver plugs into the AI app you already use as a **tool server** (an "MCP server"). Once connected, you just ask your AI in plain words, for example *"build a cute dragon and open PolyWeaver Studio"*, and it runs Blender, the checks and Studio on your PC for you.

You don't need to change anything about your AI app itself. Pick **one** way to connect:

| Way | Best for | What you do |
|---|---|---|
| **A. Setup does it (easiest)** | Everyone | Run setup (Step 3) and pick your apps from the list. |
| **B. One command** | Claude Code, Codex, Gemini CLI | Paste one line into a terminal (below). |
| **C. Paste a config block** | Claude Desktop, Cursor, VS Code, Windsurf, Cline and any other app with MCP support | Paste a short block into the app's MCP settings (below). |

In every example, replace `<polyweaver>` with the folder where you unzipped PolyWeaver, for example `C:/Users/you/Documents/polyweaver` or `/Users/you/polyweaver`. Use forward slashes `/`, even on Windows. On macOS and Linux write `python3` instead of `python`.

### A. Let setup connect it

```
python setup.py
```

Setup lists the AI apps it found and asks which ones to connect (type the numbers, or `a` for all). It backs up each app's settings first (`.bak` files), then adds PolyWeaver. To connect a single app without the questions:

| App | Command | After that |
|---|---|---|
| Claude Desktop app | `python setup.py --claude-desktop` | Fully quit Claude (also from the system tray) and reopen it |
| Claude Code (terminal) | `python setup.py --claude-cli` | Start a new `claude` session |
| Codex (CLI, IDE extension and ChatGPT desktop app) | `python setup.py --codex` | Start a new Codex session |
| Cursor | `python setup.py --cursor` | Reload the Cursor window |
| Antigravity | `python setup.py --antigravity` | Nothing: it shows up straight away as a plugin, with Studio in the side pane |
| All of the above | `python setup.py --all` | As above for each app |

Want to see what it would change first? Add `--dry-run`.

### B. One command (terminal AI tools)

| App | Command |
|---|---|
| **Claude Code** | `claude mcp add --scope user polyweaver-studio -- python "<polyweaver>/mcp/polyweaver_mcp.py"` |
| **Codex** | `codex mcp add polyweaver-studio -- python "<polyweaver>/mcp/polyweaver_mcp.py"` |
| **Gemini CLI** | `gemini mcp add --scope user polyweaver-studio python "<polyweaver>/mcp/polyweaver_mcp.py"` |

Check it worked: `claude mcp list`, `codex mcp list`, or type `/mcp` inside Claude Code or Gemini CLI. You should see `polyweaver-studio`.

### C. Paste a config block (desktop and editor apps)

Most apps with MCP support use this same block. Add it inside the app's `mcpServers` section (merge it if the file already has other servers):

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

| App | Where the block goes |
|---|---|
| **Claude Desktop app** | Settings → Developer → Edit Config (opens `claude_desktop_config.json`). Save, then fully quit and reopen Claude. |
| **Cursor** | `~/.cursor/mcp.json` (or Cursor Settings → MCP → add a new server). Reload the window. |
| **VS Code (GitHub Copilot)** | Command Palette → "MCP: Add Server", or `.vscode/mcp.json` in your project. VS Code uses `"servers"` instead of `"mcpServers"` there. |
| **Gemini CLI** | `~/.gemini/settings.json` |
| **Windsurf, Cline, Zed and others** | The app's MCP settings file. Use the same block. |
| **Codex (if you prefer editing the file)** | `~/.codex/config.toml`, in TOML instead of JSON: |

```toml
[mcp_servers.polyweaver-studio]
command = "python"
args = ["<polyweaver>/mcp/polyweaver_mcp.py"]
```

### Check that it's connected

Start a new chat and ask:

> *"Check my PolyWeaver environment."*

The AI should call the `polyweaver_env` tool and tell you which tools are installed and where models will be saved. If it says it has no such tool, the app hasn't loaded PolyWeaver yet: fully restart the app, then check the path in your config points at a real `mcp/polyweaver_mcp.py` file.

### What you can ask once it's connected

| Ask | What happens |
|---|---|
| *"Build the pirate_captain sample, lite tier, and open Studio."* | Builds a test model in Blender and opens the 3D viewer |
| *"Make a small cute dragon for my casual game, standard tier."* | The AI writes a new model recipe, builds it and checks it (needs an app that can write files: Claude Code, Codex, Cursor, Antigravity, or Claude Desktop with a file-access connector) |
| *"Import and fix D:/models/robot.fbx for Unity."* | Rescales, grounds and cleans an existing model |
| *"Check dice_dragon_standard in Unity 6."* | Runs the real Unity 6 check (needs Unity installed) |
| *"Make a red version of my dragon."* | Recolours the model's parts into a new file |
| *"List my PolyWeaver models."* | Shows every model with triangle count and check results |

The main tools the AI gets: `polyweaver_env`, `polyweaver_build`, `polyweaver_process`, `polyweaver_audit`, `polyweaver_inspect`, `polyweaver_certify`, `polyweaver_recolor`, `polyweaver_list_assets`, `polyweaver_open_studio` and `polyweaver_telemetry`.

**Better results with skills:** setup also installs two PolyWeaver **skills** (step-by-step instructions for the AI) for Claude Code, Codex, Cursor and Antigravity. They teach the AI how to write good model recipes. Install them on their own with `python install-skills.py --target claude` (or `codex`, `cursor`, `antigravity`, `all`).

### ChatGPT on the web (no local tools)

ChatGPT on the web can't run programs on your PC. Run `python setup.py --chatgpt`, then:
1. Open the new `bundles/chatgpt-project/` folder.
2. Create a ChatGPT Project (or Custom GPT). Paste `00_PASTE_INTO_CHATGPT_INSTRUCTIONS.md` into its instructions and upload the other files.
3. ChatGPT writes the model recipe and the exact commands. You run them in a terminal and drop the `*_inspect.png` picture back into the chat for review.

If you have the ChatGPT desktop app or Codex, connect it with option B or C instead; then it can run everything itself.

### Claude Desktop extras

For writing brand-new model recipes inside Claude Desktop, also create a Claude Project and upload the files from `bundles/claude-desktop/` (made by `--claude-desktop`) into its Project Knowledge.

### Relvark (multi-agent relay)

```
python setup.py --relvark /path/to/relvark
```

Then make sure your `<relvark>/skills/index.yaml` includes:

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

See [relvark/polyweaver-worker-contract.md](./relvark/polyweaver-worker-contract.md) for relay job cards and the check files each build writes (`*_a1_qa.json`, `*_motion_qa.json`, `*_unity_qa.json`).

### Without any AI app

Everything also works on its own from a terminal. See the [Core CLI Reference](#core-cli-reference) below, or open Studio with `python polyweaver.py studio`. On Windows you can double-click **`Launch PolyWeaver Studio.cmd`**.

**Token tip for Claude Code:** `--effort medium` plus building from the shared PolyWeaver modules, using `--skip-ao` while shaping, and checking with one `inspect` picture cut a Claude Opus test from 2.01M tokens / 37 turns to 717.6k tokens / 13 turns.

---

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

## Optional: Local Neural Image-to-3D (`TencentARC/Pixal3D`) & Auto-Rig (`v3.8.0+`)

PolyWeaver stays lightweight (`~5 MB`, zero PyTorch bloat) while letting you optionally plug in MIT **[TencentARC/Pixal3D](https://github.com/TencentARC/Pixal3D)** (or `trellis.cpp` / a Gradio or ComfyUI URL) for `$0` local neural Image-to-3D across **low-poly, stylized, detailed, and realistic** styles — automatically piped through Blender 5.3 retopo, baking, optional **`--auto-rig`** (21-bone Unity 6 Humanoid + grounded `Idle/Walk/Run/Jump/Wave_Greet`), and Gate A1 QA.

1. Check your GPU VRAM & detected backends:
   ```bash
   python polyweaver.py pixal3d --check
   ```
2. Point `polyweaver.local.json` at **one** optional backend:
   ```json
   {
     "pixal3dDir": "/path/to/Pixal3D",
     "pixal3dPython": "/path/to/Pixal3D/.venv/Scripts/python.exe"
   }
   ```
   *(Or set `"pixal3dCppBin": "trellis-cli"` for 6–10 GB GGUF, or `"pixal3dUrl": "http://127.0.0.1:7860"` for a local/remote server. On `<=16 GB` GPUs like RTX 3060 12 GB, PolyWeaver automatically enables `--low_vram`, `--resolution 1024`, `ATTN_BACKEND=sdpa`, and unloads Ollama local LLMs before inference.)*
3. Run from CLI, MCP (`polyweaver_pixal3d`), or Studio **+ Create** (`Pixal3D Local Neural Image-to-3D`):
   ```bash
   # Single concept image -> realistic PBR + LOD1/LOD2
   python polyweaver.py pixal3d --image concept.png --name hero_prop --class prop --tier hero --style-mode realistic

   # 4-view orthographic sheet -> auto-sliced multi-view + 21-bone Unity 6 Humanoid auto-rig + animations!
   python polyweaver.py pixal3d --sheet-4view master_4view.png --name knight --class character --tier standard --style-mode stylized --auto-rig

   # Already have ANY unrigged .glb/.fbx character? Auto-rig + animate locally at $0:
   python polyweaver.py process raw_character.glb --name knight --class character --tier standard --style-mode stylized --auto-rig --bake
   ```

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
