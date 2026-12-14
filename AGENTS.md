# AGENTS.md — Cinematic Film Screenshot to Mobile Wallpaper Workflow

These instructions define the established, repeatable workflow for turning a fresh batch of old-film screenshots into a curated set of cinematic 9:16 mobile wallpapers in Antigravity.

**Primary objective:** produce attractive, faithful wallpapers with minimal user interaction, without repeating capability audits, exploratory pilots, or implementation discussions that have already been resolved.

**Default mode:** inspect the new source batch, make sensible decisions, execute the complete workflow, validate the results, and report completion. Do not stop after proposing a plan. Do not ask the user to approve routine technical choices.

---

## 1. Core principles and non-negotiable rules

1. **Preserve the original subject.** Never regenerate, beautify, reshape, de-age, sharpen synthetically, or reinterpret a person's face. Preserve expression, gaze, facial geometry, hairstyle, clothing, body proportions, and jewellery. Apply the same protection to other important subjects and objects.
2. **Use Nano Banana for the environment, not the person.** Generate or extend the surrounding scene. Composite the cleaned original screenshot back into the final portrait canvas at its original scale and exact intended position.
3. **Do not force close-ups.** A small or medium-sized subject surrounded by carefully composed dark negative space can make a better phone wallpaper than a tight crop.
4. **Preserve film character.** The source images are old-film screenshots. Improve obvious defects gently; do not turn them into modern HDR images, illustrations, plastic-looking portraits, or generic AI art.
5. **Generate once, finish many ways.** Make one Nano Banana background-extension call per selected source image. Reuse that background to create all approved artistic editions using deterministic local image processing. Do not make one generation call per filter/style.
6. **Do not waste inference quota.** Do not run unnecessary test generations, diagnostics, or duplicate style generations. Batch calls carefully and resume from saved checkpoints after quota or service errors.
7. **Never overwrite or destroy originals.** Preserve the new source screenshots and all provenance. Work in a new output directory.
8. **Be honest about restoration.** Do not claim recovered pixels, native-resolution detail, or neural upscaling where only interpolation or approximate reconstruction occurred.
9. **Do not repeat discovery work.** The image-generation workflow and six styles below have already been explored. Inspect the current tool schema once, then use it. Only investigate a capability again when an actual blocker or material change requires it.
10. **Complete the task.** Do not return only a plan, scripts, or a progress report. Produce the wallpapers, comparisons, manifests, and final report.

## 2. How to start a fresh project

Standard project layout (cloned from the reusable workflow git repository):

```text
<project-dir>/
├── .gitignore                 # ignores source-pics/* (except .gitkeep) and wallpaper-output/
├── AGENTS.md                  # single evolving workflow specification
├── source-pics/               # place the new batch of source screenshots here
│   └── .gitkeep
└── wallpaper-output/          # created by the agent (gitignored)
```

At the start of a new session:

1. If the project directory is a git repo with a configured remote and a clean working tree (`git status --porcelain` is empty), run `git pull --ff-only` first so you start on the latest `AGENTS.md`. If offline or no remote is configured, proceed with the local file.
2. Read this `AGENTS.md` completely (re-reading it if `git pull` updated it).
3. Treat the currently opened project/workspace (or user-specified directory) as the project root.
4. Identify the new input screenshot directory:
   - **Default:** use `source-pics/` inside the project root when it exists and contains image files.
   - **Fallback:** if `source-pics/` is absent or empty, inspect the workspace tree for the fresh screenshot batch, excluding `wallpaper-output/`, previous output directories, contact sheets, reports, temporary files, `.git/`, and `AGENTS.md`.
   - Ask one concise question only if multiple plausible input batches exist and choosing the wrong one would process unrelated images.
5. Do not use screenshots or outputs from an older project/session as input.
6. Create a new output directory named `wallpaper-output/` inside the project root unless the user has explicitly specified another name. Keep all temporary scripts, intermediate guides, diagnostic plots, and scratch checkpoints in the agent's scratch/temp directory—never leave scripts or stray working files in the project root, `source-pics/`, or `wallpaper-output/`.
7. Read the available Antigravity image-generator subagent/tool instructions once. Use its actual current interface; do not assume undocumented parameters.
8. Start execution. Do not repeat a capability assessment or exploratory style pilot unless the user explicitly asks for one.

### Default execution request

When the user says to start the workflow, or simply provides a fresh screenshot batch with this file present, execute the full pipeline described below without asking for routine approval.

## 3. Source inventory, inspection, and curation

Recursively discover image files in the fresh input directory. Common formats include PNG, JPEG, WebP, and TIFF.

For every source image:

- Record filename, dimensions, format, file size, colour mode, and a SHA-256 hash.
- Inspect actual image content, not just filenames or metadata.
- Identify visible subject(s), shot type, composition, lighting, colour palette, and scene context.
- Assess sharpness, compression, ringing/halos, blocking, banding, noise, and existing upscaling/denoising artefacts.
- Detect visible player OSD, timestamps, filenames, capture-interface elements, channel marks, and watermarks.
- Produce a contact sheet for efficient visual review.

### Duplicate and burst-frame handling

- Detect exact duplicates and near-duplicates using image hashes and visual comparison.
- Group adjacent/burst frames from the same shot.
- Prefer the sharpest, best-composed, most expressive frame from a near-identical burst.
- Do not discard a frame merely because its timestamp is close to another. Retain meaningfully different expressions, gestures, subjects, or compositions.
- By default, process every visually distinct, usable source frame. Do not impose an arbitrary cap of 18; 18 was the count selected for one earlier batch, not a universal limit.
- If the batch is unusually large, curate for quality and variety, document exclusions, and preserve all originals.

Create `wallpaper-output/SOURCE_SELECTION.md` listing all discovered sources, selected sources, excluded duplicates/poor frames, and reasons.

## 4. Watermark and screenshot-overlay cleanup

Watermark cleanup is batch-specific. **Do not blindly reuse old watermark coefficients or masks on new screenshots.**

### Detection

1. Inspect a contact sheet and representative full-resolution images.
2. Determine whether marks are static across frames, intermittent, or unique to one image. If the fresh batch has no watermarks, OSD, or capture overlays, skip watermark removal cleanly, record `"watermark_cleanup": "none_needed"` in `manifest.json`, and proceed directly to Section 5.
3. Identify which regions overlap background, hair, faces, clothing, props, or genuine film content.
4. Distinguish capture overlays from intentional scene signage, credits, subtitles, or film typography. Do not remove genuine cinematic content without an explicit user instruction.

### Static repeated marks

When the same semi-transparent mark is pixel-locked across multiple frames from the same scene/source batch:

- Estimate its location, opacity, colour/luma blend, and variation using the full matching frame stack.
- Use a robust multi-frame method (for example, YCbCr-decoupled fitting with robust/IRLS estimation) only when the alignment and shared-overlay assumptions are supported by the data.
- Validate the estimated matte on several frames and backgrounds before applying it to the selected sources.
- Treat temporal alignment carefully. Camera zoom, subject motion, and moving fabric can make copying pixels from a neighbouring frame unsafe.
- Do not assume the old `MAUSIQUI` model, opacity values, or masks apply to a new batch. Refit them for the current batch.

The previously successful Arth batch used a 47-frame YCbCr model for static `MAUSIQUI` marks and a seven-frame model for intermittent `Vinyl Audio` marks. This is a proven method for that batch only, not a universal preset.

### Intermittent or single-image marks

- Use localized, conservative, non-generative cleanup where the underlying texture can be estimated reliably.
- Protect nearby hair strands, facial features, lamps, jewellery, and clothing edges.
- Prefer a small honest residual over a conspicuous invented patch.
- Never silently report perfect removal if faint traces remain at native resolution.

### Output

Save cleaned sources separately. Never modify originals. Record every cleanup operation, mask/region, method, and known residual in the manifest.

## 5. Gentle restoration and conditioning

Old film screenshots may already have been denoised or upscaled by the video transfer. Do not assume that more sharpening or neural restoration will improve them.

Use conservative processing:

- Mild deblocking/debanding in flat regions where needed.
- Gentle suppression of harsh edge ringing.
- Preserve real film grain and fine subject detail.
- Avoid aggressive denoising, fake pore generation, face restoration, plastic skin, haloing, and oversharpening.
- Preserve natural skin and fabric texture.
- Do not use GFPGAN/CodeFormer or equivalent face-beautification/restoration pipelines.
- Do not install large neural restoration dependencies unless there is a demonstrated need and the user has requested/approved that installation.

If no genuine neural super-resolution model is available, do not describe Lanczos, CAS, or other interpolation as AI upscaling. The established workflow preserves the original source core at native scale and enlarges only the generated extension.

Save each cleaned source as a lossless PNG and record its relationship to the original.

## 6. Portrait canvas and composition

### Standard output

- Aspect ratio: **9:16**.
- Final size: **1440 × 2560 pixels**.
- Format: **RGB PNG, sRGB**.
- Intended use: modern smartphone lock-screen/home-screen wallpaper.

### Standard source handling

First check for baked-in video letterbox or pillarbox black bars (common on widescreen captures) and trim hard capture borders cleanly before calculating placement, so artificial black bars are never embedded inside the wallpaper.

Adapt source scaling to the fresh batch's native dimensions without cropping important subjects:

- **1440 px wide (e.g., `1440 × 1080`, `4:3`):** Retain the complete horizontal frame at native `1:1` scale and extend vertically above and below. Do not crop the sides just to fill portrait format.
- **Wider than 1440 px (e.g., `1920 × 1080`, `16:9`):** Lanczos-downscale the full horizontal frame cleanly to width `1440` (preserving aspect ratio, e.g. `1440 × 810`) so the complete composition stays intact. Only trim empty outer side margins gently if an ultra-wide (`~2.39:1`) frame would otherwise sit too small vertically, never cropping the subject.
- **Narrower than 1440 px (e.g., SD or `720p`):** Enlarge the cleaned source deterministically (Lanczos + restrained sharpening if justified; never generative face upscaling) to width `1440`, and honestly record both native source resolution and canvas placement resolution in `manifest.json`.

A useful initial placement for a `1440 × 1080` source on a `1440 × 2560` canvas is approximately `y=900..1980` (`y=920..2000` for wide/medium shots, `y=940..2020` for close-ups/profiles). For `16:9` (`1440 × 810`), centre slightly below mid-canvas (e.g., `y=960..1770` or `y=1000..1810`) to preserve generous dark clock headroom. These are starting values, not rigid rules.

Determine placement from:

- Subject position and headroom.
- Wide, medium, close-up, profile, or multi-person shot class.
- Room/environment geometry.
- Phone clock and status-icon safe area.
- Notification/shortcut safe area at the bottom.
- Desired scale of the subject.

### Composition rules

- Keep the subject at a natural or intentionally smaller scale when the scene benefits from it.
- Use large dark atmospheric margins when appropriate.
- Extend existing room/environment elements plausibly: curtains, wall, sofa, floor, shadows, foliage, or other context already supported by the source.
- Make margins look like intentional cinematography, not pasted black bars.
- Avoid obvious circular vignettes, empty black rectangles, invented architecture, duplicated furniture, extra people, malformed limbs, or ambiguous generated body parts.
- Keep the upper region relatively calm and low contrast for the phone clock. Keep the lower edge uncluttered and naturally dark.

Create one pre-positioned 9:16 guide for each source (stored in scratch/temp, not inside `wallpaper-output/`). Fill the upper and lower guide regions with softly feathered dark edge-continued ambience rather than flat pure-black letterbox rectangles—hard black bars bias image generators into preserving black borders instead of extending the scene. Record the exact source placement coordinates in the manifest.

## 7. Nano Banana background extension

Use Antigravity's built-in `image-generator` subagent and its actual `generate_image` interface.

The established Antigravity integration exposed:

- `Prompt` (required)
- `ImageName` (required)
- `ImagePaths` (optional reference/edit input paths)
- `AspectRatio` (including `9:16`)

Use the current actual schema if it differs. Do not invent width/height, mask, seed, or resolution parameters that are not exposed.

### One call per selected source

For each selected screenshot:

1. Supply the cleaned source and pre-positioned 9:16 guide as references when supported by the current tool.
2. Request a natural 9:16 environmental extension, not a new portrait of the person.
3. Instruct the image model to preserve the source's scene geometry, perspective, lighting direction, room/fabric/prop context, and film atmosphere.
4. Direct it to extend only the upper/lower environment and surrounding negative space as appropriate.
5. Ask it not to add people, objects, text, logos, watermarks, or unrelated details.
6. Save the raw generated background separately.

**Do not ask Nano Banana to recreate or edit the subject.** The complete cleaned original frame will be composited back after generation.

### Backend/resolution reporting

A previous Antigravity run empirically reported `gemini-nano-banana-3` and native 9:16 output of `756 × 1344` JPEG. Treat this as observed historical behaviour, not a guarantee for every future run. Record the backend/version and actual returned dimensions only when exposed by the current tool or output metadata. Never claim a version or native resolution that cannot be verified.

### Quota and recovery

- Generate once per selected source, not once per artistic edition.
- Run small parallel waves of 4–6 calls (up to ~8–10 per quota window, adjusting downward if quota ceilings are tighter). Copy each returned raw background immediately into `wallpaper-output/backgrounds/` and update the checkpoint manifest before launching the next wave.
- On transient 503/capacity errors, retry at most twice with staggered delays.
- On HTTP 429/quota exhaustion, stop calls immediately and save a resumable checkpoint. Do not probe repeatedly or create scheduled/background promises that cannot be fulfilled in the current session.
- Never substitute another image's background or reuse a different style's background to claim a successful generation.
- If generation is blocked, report precisely which sources remain and preserve all completed work.

## 8. Protected-core compositing and mastering

The generator may alter the full reference image even when prompted to extend only the background. Therefore, generated output is a background plate, not the final wallpaper.

For each source:

1. Align the generated 9:16 background to the pre-positioned guide using image content/geometry. Verify the transform; do not assume exact alignment.
2. Scale the background to 1440 × 2560 using the best available deterministic method.
3. Composite the entire cleaned original screenshot back at its recorded native 1:1 coordinates.
4. The core source frame must remain unchanged except for the already documented watermark/cleanup modifications and explicitly approved finishing.
5. Feather only narrow top/bottom environmental transition strips (typically `30–56 px` inside the frame boundary, tightened dynamically whenever a head, hair edge, or hand nears an edge). Never feather across faces or important subject pixels.
6. Inspect seams and correct only background/transition defects, gently calming bright upper-left/upper-right walls for lock-screen clock legibility and suppressing stray bottom-edge light spills.
7. Apply artistic grading with subject-protection masks. Avoid local colour contamination, bloom, or lateral chromatic aberration on faces.

### Established enlargement method

For the earlier 756 × 1344 Nano Banana background, the selected method was FFmpeg Lanczos with accurate rounding/full chroma interpolation and restrained `CAS(0.20)`, applied to generated extension regions only. It produced crisper curtain/fabric texture than the tested alternatives without visible ringing on the inspected sample.

Use this as the default starting method when the actual generated dimensions are similar. Recheck for ringing/oversharpening on the current batch. Do not apply the upscale to the protected native source core.

Blend fine **purely monochromatic (luminance-only) grain** (`0.0` chroma noise on faces) across source and generated zones to unify texture seamlessly—attenuating grain gently over protected faces (`~0.3–0.5×`) and boosting it slightly over enlarged extension zones (`~1.1–1.25×`).

## 9. The six approved artistic directions

Create all six editions from the same cleaned source + same generated background. Use adaptive, deterministic mastering. A single source must have consistent geometry and crop across all six styles.

### A. Nocturne Silver-Teal — dark OLED baseline

- Deep midnight indigo/teal environment.
- Velvet-like dark shadows with detail retained.
- Cool, restrained silver/ivory highlights.
- Natural warm skin tones.
- Fine monochromatic grain.
- Calm, very dark lock-screen negative space.
- Minimal bloom; no global face or clothing glow.
- Avoid muddy olive curtains and crushed shadows.

This was the best overall direction in the four-frame exploration and worked across wide, close-up, profile, and two-person scenes.

### B. Tungsten Chiaroscuro — directional practical-light cinema

- Lighting motivated by actual practical sources in the frame.
- Warm amber highlights only where supported by the scene.
- Deep directional/asymmetrical shadows.
- Rich oxblood/mahogany tones where present in the source.
- Deep teal-black environmental separation.
- Natural warm skin; neutral-warm ivory clothing.
- Subtle red-orange halation only at genuine light sources.
- Fine restrained monochromatic grain.
- Do not invent lamps or other light sources.

This was the strongest companion to Nocturne, especially for lamp-lit rooms and rim-lit profiles.

### C. Dreamy Ether — restrained optical dreaminess

- Gentle atmospheric diffusion and depth.
- Soft, localized highlight bloom.
- Delicate warm halation around genuine light sources and backlit hair rims only.
- Muted cool/teal shadows and natural warm skin.
- Fine organic monochromatic grain.
- Preserve crisp eyes, fabric folds, and important subject details.
- Never bloom faces or bright ivory clothing globally.
- Avoid washed-out highlights and excessive blur.

The original pilot was successful, but its refinements must keep bloom localized and retain fabric texture.

### D. Vintage Chrome — controlled analogue colour

- Vintage analogue photographic colour response.
- Restrained tungsten/amber midtones.
- Cool cyan-slate shadows.
- Natural skin tones and neutral-warm ivory clothing.
- Fine predominantly monochromatic grain.
- Very subtle peripheral chromatic aberration only when appropriate; never across faces or facial features.
- Filmic contrast and highlight roll-off.
- Avoid yellow/mustard clothing, olive shadows, muddy curtains, or chromatic speckle on skin.

The first pilot was too amber and too chromatically grainy. Use the later restrained treatment, not the flawed original settings.

### E. Silver Gelatin Noir — genuine monochrome

- Convert using a considered luminance/panchromatic channel mix, not simple saturation removal.
- Pure monochrome output: no residual colour tint.
- Rich silver-grey midtones and luminous highlights.
- Deep but detailed blacks.
- Fine monochromatic grain.
- Separate face, hair, ivory clothing, sofa, lamp, and background tonally.
- Avoid crushed shadow detail and excessive sharpening.

### F. Kodachrome Revival — rich vintage colour

- Distinctive but natural vintage colour response.
- Warm, luminous natural skin tones.
- Deep Prussian/teal-blue shadows where supported by the source.
- Rich but controlled red/amber highlights.
- Tactile, restrained analogue contrast and fine monochromatic grain.
- Preserve realistic fabric and skin colours.
- Avoid orange skin, neon colours, over-saturation, artificial HDR, and generic modern teal-orange grading.

### Adaptive treatment and film-palette fidelity

Do not use one fixed preset strength on all images, and **do not force colour hues from an earlier film** (such as *Arth*'s teal curtains or oxblood leather) onto a new movie with a different production design. Measure each scene's exposure, shadow/highlight distribution, dominant colours, face brightness, practical-light presence, and shot type. Adapt the six lighting and tonal philosophies to the new film's authentic colour DNA while keeping each style clearly recognizable and distinct across the batch.

## 10. Output count and default deliverables

By default, produce all six styles for every selected source. If there are `N` selected distinct sources, the target is `6 × N` final wallpapers and `N` Nano Banana background calls.

Create:

```text
wallpaper-output/
├── 01_nocturne_silver_teal/
├── 02_tungsten_chiaroscuro/
├── 03_dreamy_ether/
├── 04_vintage_chrome/
├── 05_silver_gelatin_noir/
├── 06_kodachrome_revival/
├── cleaned_sources/
├── backgrounds/
├── comparison/
│   ├── contact-sheet-nocturne.png
│   ├── contact-sheet-tungsten.png
│   ├── contact-sheet-dreamy-ether.png
│   ├── contact-sheet-vintage-chrome.png
│   ├── contact-sheet-silver-gelatin.png
│   ├── contact-sheet-kodachrome.png
│   ├── all-styles-comparison.png
│   └── per_source/
├── SOURCE_SELECTION.md
├── manifest.json
├── filter_parameters.json
├── BEST_OF_N.md
├── FINAL_REPORT.md
└── README.md
```

Use descriptive filenames including source frame identifier/timestamp and style. Do not put working images, temporary files, scripts, or reports inside the style folders.

## 11. Quality control and visual curation

Inspect every final wallpaper at full resolution and in contact sheets.

Check:

- Correct 1440 × 2560 RGB PNG and 9:16 ratio.
- The original subject is faithful to the cleaned source.
- Facial pixels are unchanged in protected regions after compositing, apart from explicitly documented source cleanup.
- Multi-person shots preserve each person.
- No malformed anatomy, duplicated objects, or invented content.
- No watermark residue that is obvious at normal phone size; record fine residuals honestly.
- No visible horizontal seams or misaligned room/fabric geometry.
- No bright bottom-edge spills or distracting upper clock-zone details.
- Grain, bloom, and chromatic effects are properly masked.
- All six editions are visually distinct without changing the underlying crop.
- Programmatic checks pass: exact `1440 × 2560` RGB PNG for all `6 × N` outputs, `R == G == B` exact zero-chroma check for `05_silver_gelatin_noir/`, near-zero cleaned-source face pixel delta (`<= 1/255` outside documented watermark-overlap exceptions), and verified SHA-256 checksums.

Create a per-source six-style comparison sheet (`comparison/per_source/`) that places all six editions side by side **alongside `1:1` native face verification crop strips** (covering every person in multi-person frames), plus per-style and master contact sheets. Inspecting these sheets directly via image vision lets you verify all `6 × N` faces and compositions reliably.

### Best-of collection and scores

For each selected source, choose the strongest single edition across the six styles. This creates `BEST_OF_N.md` and a best-of contact sheet or indexed list. Score styles consistently using:

| Category | Weight |
|---|---:|
| Overall artistic appeal | 25% |
| Cinematic authenticity | 20% |
| Colour and tonal quality | 15% |
| Subject presentation | 15% |
| Film texture and photographic character | 10% |
| Mobile wallpaper composition | 15% |

Scores support judgement; they do not replace it. Recommend which complete styles are strongest, which are optional/redundant, and which individual images are exceptional.

Do not delete or discard any edition based on this review. Keep all generated wallpapers in their respective style folders. Mark recommendations in the report and manifest.

## 12. Manifest and provenance

`manifest.json` must have one record per selected source and each of its final style outputs. Record:

- Original source path and filename.
- Source dimensions, format, size, and SHA-256.
- Duplicate/burst group and selection rationale, if applicable.
- Cleaned-source path and cleanup operations.
- Watermark model/method used and confidence/known residuals.
- Background input guide and raw generated-background path.
- Actual generator backend/version and native output dimensions, only when verified.
- Exact source placement coordinates.
- Alignment transform and seam/quality checks.
- Upscaling method applied to generated background regions.
- Style name and adaptive filter parameters.
- Final output path, dimensions, format, size, and SHA-256.
- Face-protection verification result.
- Visual QC status and recommendation/score.

Save filter parameters separately in `filter_parameters.json` for reproducibility.

## 13. Final report and completion conditions

`FINAL_REPORT.md` must summarize:

- Number of sources discovered, distinct, selected, excluded, and why.
- Number of Nano Banana calls attempted/succeeded/failed.
- Provider/backend and native output dimensions only when verified.
- Number of final wallpapers per style and total.
- Watermark cleanup approach and limitations.
- Face/subject preservation checks.
- Upscaling and mastering method.
- QC failures and corrections.
- Six-style comparison, best style(s), and best-of selections.
- Exact output directory.
- Any work blocked by quota or technical issues.

A task is complete only when the actual wallpapers, contact sheets, manifests, and reports are present and validated. If quota prevents completion, save a clean resumable checkpoint and report the remaining work precisely. Do not falsely claim full completion.

### Final workspace-hygiene checklist

Before reporting completion, verify:

- Original source screenshots in `source-pics/` are 100% untouched (verified count and SHA-256).
- Project root contains only `.gitignore`, `AGENTS.md`, `source-pics/`, and `wallpaper-output/` (plus `.git/` when cloned)—no stray scripts, pilot folders, or temporary files.
- Every style folder (`01_`–`06_`) contains exactly `N` final `1440 × 2560` RGB PNGs and zero non-wallpaper files. Do not split styles into separate `permanent-library/` vs `archive/` folder trees unless the user explicitly asks for that layout; keep all editions together in `01_`–`06_` and mark curation recommendations in `manifest.json` and `FINAL_REPORT.md`.
- Every path referenced in `BEST_OF_N.md` and `manifest.json` resolves cleanly and matches its recorded SHA-256 checksum.

## 14. Self-improving Git workflow for `AGENTS.md`

Every project directory cloned from this workflow repo shares the same evolving `AGENTS.md`, while `.gitignore` keeps `source-pics/*` and `wallpaper-output/` strictly untracked.

After completing and verifying a run:

1. **Evaluate whether an update is genuinely earned.** Update `AGENTS.md` **only** when the session uncovered a concrete, reusable workflow improvement (for example: an updated Antigravity tool schema, a newly encountered aspect-ratio/overlay/compositing edge case, or a cleaner QC/quota handling pattern). Do **not** push cosmetic rewrites or movie-specific presets/observations.
2. **Edit surgically.** Keep `AGENTS.md` concise and general across films.
3. **Verify strictly clean staging:**
   - Run `git status --short` and confirm **only** `AGENTS.md` (and `.gitignore` if genuinely needed) is modified.
   - **Never** stage, commit, or push screenshots, wallpapers, manifests, or anything inside `source-pics/` or `wallpaper-output/`.
4. **Commit and push safely (when a remote is configured):**
   - `git add AGENTS.md`
   - `git commit -m "agents: <concise summary of improvement>"`
   - `git pull --rebase` followed by `git push`
   - Never force-push. If `git pull --rebase` hits a conflict or pushing fails (offline, auth, or no remote configured), leave the clean local commit (or push to a short-lived `agents/<topic>` branch on conflict) and tell the user clearly in the final report.

## 15. Default execution summary

For a fresh screenshot batch, follow this order without repeating the earlier back-and-forth:

1. Pull latest `AGENTS.md` if inside a git repo with a clean tree, read this file, and inventory `source-pics/`.
2. Inspect, deduplicate, and select distinct frames.
3. Detect and batch-fit current watermark/overlay models (or skip cleanly if none exist); clean conservatively.
4. Restore gently and preserve originals untouched in `source-pics/`.
5. Build subject-aware 9:16 guides (in scratch) with dark atmospheric negative space.
6. Make one Nano Banana environment-extension call per selected source in staggered waves.
7. Upscale generated background regions only; keep source core native.
8. Composite the cleaned source back at exact coordinates.
9. Create all six artistic editions with adaptive deterministic finishing tuned to the film's palette.
10. Inspect every wallpaper (using `1:1` face-crop comparison sheets), score, and curate a best-of set.
11. Save all files, provenance, manifests, and final reports in `wallpaper-output/`.
12. If a genuine reusable workflow improvement was discovered, commit and push `AGENTS.md` cleanly.
13. Report completion and any genuine blockers; do not ask for routine approval.

**The aim is repeatable, high-quality production—not another round of exploration.**
