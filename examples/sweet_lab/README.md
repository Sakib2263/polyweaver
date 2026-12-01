# Sweet Lab (Research) — 5-Level 3-Model Benchmark Showcase

This folder contains the complete, downloadable **15-model benchmark pack** (**Levels 1 → 5** built independently by **Antigravity (Gemini)**, **Claude Code CLI (Opus 5.5)**, and **OpenAI Codex CLI**) — including all **15 `.glb`** files, **15 `.fbx`** files, **Unity 6 certification reports**, **side-by-side renders**, and the exact **Blender 5.3 generators** that produced them.

---

## Target Reference Sheet (Identical Input to All 3 Models)

All three AI harnesses received the exact same cropped 5-level **Sweet Lab (Research)** reference chart and PolyWeaver engine API cheat sheet, strictly forbidden from reading each other's generator scripts:

![Sweet Lab Levels 1-5 Target Reference](ref/sweet_lab_lvl1_5_ref.png)

---

## Head-to-Head 3-Model Visual Comparison

### Level 5 — Master Astrolabe Sweet Lab (Antigravity vs Claude Opus 5.5 vs OpenAI Codex)
![3-Way Level 5 Comparison](images/compare_3way_lvl5.png)

### Level 3 — Elixir Vat Pavilion (Antigravity vs Claude Opus 5.5 vs OpenAI Codex)
![3-Way Level 3 Comparison](images/compare_3way_lvl3.png)

---

## Performance, Token Cost & Unity 6 QA Comparison

| Model / Harness | Levels Built | Generator Size | In+Out / Total Tokens | Est. Cost | Build Time | Lvl 5 Tris | Gate A1 (All 5) | Real Unity 6 Gate A2 (Lvl 5) |
|---|---|---|---|---|---|---|---|---|
| **Antigravity (`gemini-3.1-pro`)** | `5/5` | `845` lines | `61.5k` / `~301.5k` | **`~$0.36`** | **`285s`** | `5,932` | `0 fails`, `0` open edges | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |
| **Claude Code CLI (`claude-opus-5-5`)** | `5/5` | `780` lines | `64.1k` / `943.1k` *(exact)* | `$2.23` | `669s` | `5,586` | `0 fails`, `0` open edges | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |
| **OpenAI Codex CLI (`codex-cli`)** | `5/5` | `228` lines | `98.2k` / `3.18M` *(exact tok)* | `$0.73` | `584s` | `5,760` | `0 fails`, `0` open edges | **`Unity-ready (9P/0W/0F)`**, `0.0 mm` |

---

## Real Headless Unity 6 Camera Renders (Level 5 — Zero Pink Shaders, `0.0 mm` Grounding)

| Antigravity (Gemini) | Claude Opus 5.5 | OpenAI Codex CLI |
|---|---|---|
| ![Antigravity Unity 6 Render](images/antigravity_lvl5_unity6.png) | ![Claude Unity 6 Render](images/claude_lvl5_unity6.png) | ![Codex Unity 6 Render](images/codex_lvl5_unity6.png) |

---

## Individual 5-Level Progressions & Downloadable Files

### 1. Antigravity (Gemini) — [`antigravity_gemini/`](./antigravity_gemini/) · Generator: [`sweet_lab.py`](../../core/generators/sweet_lab.py)
- **Strengths:** Best compact mobile-game silhouette & chunkiness (`2.0m → 3.0m` footprint), saturated candy-fantasy palette, bold golden orbital rings, open spellbook on front steps, fastest (`285s`), lowest cost (`~$0.36`).
- **Files:** `sweet_lab_lvl1..5.glb` & `.fbx`, `sweet_lab_lvl5_unity_qa.json`.

![Antigravity Levels 1-4](images/antigravity_lvl1_4.png)
<details>
<summary>View Antigravity Level 5 — 8-Panel QA Contact Sheet</summary>

![Antigravity Level 5 8-Panel QA](images/antigravity_lvl5_8panel.png)
</details>

---

### 2. Claude Code CLI (`claude-opus-5-5`) — [`claude_opus/`](./claude_opus/) · Generator: [`sweet_lab_claude.py`](../../core/generators/sweet_lab_claude.py)
- **Strengths:** Crisp arched stained-glass purple windows on all 4 facades, front lawn stepping stones, striped pink/white study awning, clean conical L4 turret, 0 open edges across all 5 levels.
- **Optimization Notes:** Drifted to `2×` scale (`7.86m` wide -> thinner rings/eaves) and spent most of its `$2.23` budget writing 780 lines of raw BMesh boilerplate from scratch (`64k` output tokens + `56k` cache write). Using shared building primitives + Claude Sonnet cuts cost by **70–85%** while keeping identical geometric precision.
- **Files:** `sweet_lab_claude_lvl1..5.glb` & `.fbx`, `sweet_lab_claude_lvl5_unity_qa.json`.

![Claude Levels 1-4](images/claude_lvl1_4.png)
<details>
<summary>View Claude Level 5 — 8-Panel QA Contact Sheet</summary>

![Claude Level 5 8-Panel QA](images/claude_lvl5_8panel.png)
</details>

---

### 3. OpenAI Codex CLI (`codex-cli`) — [`openai_codex/`](./openai_codex/) · Generator: [`sweet_lab_codex.py`](../../core/generators/sweet_lab_codex.py)
- **Strengths:** Clean `228`-line generator, 100% Unity 6 ready (`9P/0W/0F`, `0.0 mm` grounding, `0` open edges), `3×` cheaper than Claude Opus (`$0.73`).
- **Optimization Notes:** Kept a flat slab roof on Levels 3–5 instead of the pitched pink gable portico, used paler pastel colors, and ran `42` separate shell commands (`3.08M` cache reads). Chaining build/audit/inspect into 1 command per pass and using shared building primitives solves both visual fidelity and token efficiency.
- **Files:** `sweet_lab_codex_lvl1..5.glb` & `.fbx`, `sweet_lab_codex_lvl5_unity_qa.json`.

![Codex Levels 1-4](images/codex_lvl1_4.png)
<details>
<summary>View Codex Level 5 — 8-Panel QA Contact Sheet</summary>

![Codex Level 5 8-Panel QA](images/codex_lvl5_8panel.png)
</details>

---

## Try Them Locally in PolyWeaver Studio

```bash
# Launch PolyWeaver Studio directly on this example folder:
python polyweaver.py studio --dir examples/sweet_lab
```
