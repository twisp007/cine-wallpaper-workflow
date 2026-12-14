# Cine Wallpaper Workflow

A reusable, self-improving `AGENTS.md` workflow for turning a batch of film screenshots into a curated set of **`1440 × 2560` (`9:16`) cinematic smartphone wallpapers** in Antigravity—preserving original facial identity and film character while generating atmospheric vertical extensions and six distinct photographic editions.

---

## Quick Start

1. **Clone this repository into a new project folder:**
   ```bash
   git clone git@github.com:twisp007/cine-wallpaper-workflow.git <new-movie-dir>
   ```
2. **Drop your screenshots into `source-pics/`** (`PNG`, `JPEG`, `WebP`, or `TIFF`).
3. **Open `<new-movie-dir>` in a fresh Antigravity session** and run:
   > `Read AGENTS.md and run the workflow.`

The agent will automatically pull the latest instructions, audit and deduplicate `source-pics/`, clean any overlays conservatively, generate one `9:16` environmental extension per selected frame, composite the native subject core back intact, master all six artistic editions into `wallpaper-output/`, run visual + programmatic QC, and curate a `BEST_OF_N.md` selection.

---

## Repository Structure & Media Isolation

```text
<project-dir>/
├── .gitignore                              # default-deny (*): screenshots & outputs can NEVER be tracked
├── AGENTS.md                               # lean master instructions & 10-step execution order
├── README.md                               # this file
├── docs/
│   ├── RESTORATION_AND_COMPOSITING.md      # audit, watermark cleanup, aspect ratios, guides, Nano Banana waves & compositing
│   ├── ARTISTIC_STYLES.md                  # the 6 approved photographic editions & film-palette fidelity
│   ├── QC_AND_DELIVERABLES.md              # wallpaper-output/ layout, 1:1 face QC, scoring, manifest & report specs
│   └── GIT_WORKFLOW.md                     # pull-on-start & media-free doc improvement push protocol
├── source-pics/
│   └── .gitkeep                            # drop fresh screenshots here (all media gitignored)
└── wallpaper-output/                       # generated deliverables (gitignored)
```

- **Strict media isolation:** `.gitignore` uses a default-deny allowlist (`*`), tracking **only** `.gitignore`, `AGENTS.md`, `README.md`, `docs/*.md`, and `source-pics/.gitkeep`. Screenshots in `source-pics/` and generated wallpapers in `wallpaper-output/` can never be staged or pushed to Git.

---

## Core Principles

- **Absolute subject & face preservation:** Never regenerate, beautify, or alter faces (including multi-person shots). Nano Banana extends *only* the surrounding environment; the cleaned original frame is composited back at exact coordinates with narrow environmental boundary feathering (`30–56 px`, never across faces).
- **Generate once, finish six ways:** Exactly **1** Nano Banana `9:16` background-extension call per selected source frame (`N` calls total), reused deterministically across all six editions (`6 × N` final wallpapers).
- **Lock-screen cinematography:** Keep the complete horizontal composition intact where practical—generous dark atmospheric negative space above and below often beats a tight crop.
- **Honest restoration & mastering:** Native subject cores are never upscaled; generated background extensions use deterministic `FFmpeg` Lanczos + restrained `CAS(0.20)` unified with purely monochromatic (`0.0` chroma noise) zone-weighted grain.
- **Rigorous visual & programmatic QC:** Every source gets a six-style comparison sheet with embedded `1:1` native face verification crops, alongside automated `1440 × 2560` RGB PNG, pure monochrome (`R == G == B`), face-delta, and SHA-256 checks.

---

## The Six Artistic Editions

All six editions are generated deterministically into `wallpaper-output/01_...` through `06_...` and adapted to each film's authentic colour palette:

| Folder | Edition | Visual Character |
| :--- | :--- | :--- |
| `01_nocturne_silver_teal/` | **Nocturne Silver-Teal** | Cool nocturnal OLED baseline with velvety dark negative space, restrained silver highlights, and natural warm skin. |
| `02_tungsten_chiaroscuro/` | **Tungsten Chiaroscuro** | Directional practical-light cinema with asymmetrical shadows, warm highlights, and localized light-source halation. |
| `03_dreamy_ether/` | **Dreamy Ether** | Delicate non-face optical diffusion and gentle backlit rim/lamp halation while keeping eyes and fabric crisp. |
| `04_vintage_chrome/` | **Vintage Chrome** | Restrained analogue tungsten midtones, cool slate-cyan shadows, organic 35mm grain, and peripheral-only micro-CA. |
| `05_silver_gelatin_noir/` | **Silver Gelatin Noir** | Pure panchromatic black-and-white (`R == G == B`) darkroom print with rich silver midtones and un-crushed blacks. |
| `06_kodachrome_revival/` | **Kodachrome Revival** | Tactile early-1980s subtractive colour slide richness, crisp natural acutance, and deep cool shadows. |

---

## Self-Improving Workflow Loop

Every cloned movie directory shares the same evolving workflow repo:
- **Start of session:** `git pull --ff-only` brings in the latest `AGENTS.md` and `docs/`.
- **End of session:** Only when a run uncovers a genuine, reusable workflow improvement (never movie-specific presets or images), the agent updates `AGENTS.md` or `docs/*.md`, verifies via `git diff --cached --name-only` that zero media is staged, commits (`agents: ...`), and pushes to `main` so every future session benefits automatically.

See [AGENTS.md](AGENTS.md) and [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md) for the full protocol.
