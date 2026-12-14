# Restoration, Background Extension & Compositing Specification

Detailed technical rules for Steps 2–6 of [../AGENTS.md](../AGENTS.md).

---

## 1. Source Inventory, Inspection & Curation

Recursively discover image files (`PNG`, `JPEG`, `WebP`, `TIFF`) in `source-pics/` (or fallback input directory).

For every source image:
- Record filename, dimensions, format, file size, colour mode, and SHA-256 hash.
- Inspect actual image content—not just filenames or sharpness metrics.
- Identify visible subject(s), shot class (wide, medium, close-up, profile, multi-person), lighting direction, colour palette, and room/scene context.
- Assess compression blocking, ringing/halos, banding, noise, and existing video-transfer denoising or upscaling.
- Detect player OSD, timestamps, filenames, channel marks, and static/intermittent watermarks.
- Build a contact sheet (in scratch) for rapid visual review.

### Deduplication & Burst Selection
- Detect exact and near-duplicates via perceptual/image hashes and visual comparison.
- Group adjacent burst frames from the same shot and keep the sharpest, best-composed, most expressive frame.
- Do not drop frames merely because timestamps are close—retain meaningfully different expressions, gestures, subjects, or framing.
- Do not impose an arbitrary frame cap (earlier `18`-frame count was specific to one batch, not a universal ceiling). If a batch is unusually large, curate for quality and variety and document every exclusion in `wallpaper-output/SOURCE_SELECTION.md`.

---

## 2. Watermark & Screenshot-Overlay Cleanup

Watermark cleanup is strictly batch-specific. **Never reuse watermark masks, coordinates, or opacity coefficients from another film.**

### Detection
1. Inspect a contact sheet and representative full-resolution frames.
2. If visual inspection confirms **no watermarks, OSD, or capture overlays**, skip cleanup cleanly, record `"watermark_cleanup": "none_needed"` in `manifest.json`, and proceed to Section 3.
3. Distinguish capture overlays from genuine film content (scene signage, credits, subtitles, film typography). Never remove genuine cinematic content without explicit user instruction.

### Static Repeated Marks
- When a semi-transparent mark is pixel-locked across multiple frames, estimate its matte, opacity, and colour/luma blend from the full matching frame stack (e.g., YCbCr-decoupled robust/IRLS fitting when alignment holds).
- Validate the fitted matte across light, dark, and textured frames before applying to selected sources.
- Treat temporal pixel copying from neighbouring frames with extreme caution—camera zoom, subject motion, and fabric movement easily create ghosts.

### Intermittent or Single-Frame Marks
- Apply localized, conservative, non-generative cleanup (e.g., harmonic diffusion or texture-matched local unblending) only where the underlying texture is smooth and predictable.
- Protect nearby hair strands, facial features, lamps, jewellery, and clothing edges.
- Prefer a faint honest residual over a conspicuous invented patch, and never claim perfect removal if traces remain at `1:1` zoom.

Save every cleaned source as a lossless PNG in `wallpaper-output/cleaned_sources/` and record operations, regions, and known residuals in `manifest.json`.

---

## 3. Gentle Restoration & Conditioning

Old film captures may already be denoised or upscaled by the video transfer—aggressive filtering harms authenticity.
- Use mild deblocking/debanding in flat areas and gentle ringing suppression only where visibly needed.
- Preserve natural film grain, skin texture, and fine fabric detail.
- Never apply GFPGAN, CodeFormer, synthetic pore generation, heavy bilateral smoothing, or oversharpening.
- Do not install heavy neural restoration packages unless genuinely required and approved by the user.

---

## 4. Portrait Canvas (`9:16`), Aspect Ratios & Guides

Target output: **`1440 × 2560`**, **`9:16`**, **sRGB RGB PNG**.

### Letterbox / Pillarbox & Resolution Handling
1. Check for baked-in video letterbox or pillarbox black bars and trim hard capture borders cleanly before placement so artificial bars never appear inside the wallpaper.
2. Adapt source scaling without cropping important subjects:
   - **`1440 px` wide (e.g., `1440 × 1080`, `4:3`):** Keep the complete horizontal frame at native `1:1` scale and extend vertically above and below.
   - **Wider than `1440 px` (e.g., `1920 × 1080`, `16:9`):** Lanczos-downscale the full horizontal frame to width `1440` (e.g. `1440 × 810`). Only trim empty outer side margins gently if an ultra-wide (`~2.39:1`) strip would otherwise be too small vertically—never crop the subject.
   - **Narrower than `1440 px` (e.g., `720p` / SD):** Deterministically scale the cleaned source to width `1440` (Lanczos + restrained sharpening only if justified; never generative face upscaling) and record both native and placed dimensions honestly in `manifest.json`.

### Vertical Placement & Lock-Screen Ergonomics
- Starting coordinates: `y=920..2000` (wide/medium `4:3`), `y=940..2020` (close-ups/profiles `4:3`), or `y=960..1770` / `y=1000..1810` (`16:9`), adjusted per shot for headroom, gaze direction, phone clock/status bar (top), and lock-screen notifications/shortcuts (bottom).
- Keep the upper zone calm and dark for clock legibility and the bottom edge uncluttered and naturally shadowed.
- Avoid pasted black rectangles, artificial circular vignettes, invented architecture, extra people, or malformed limbs.

### Pre-Positioned `9:16` Guides
- Store one pre-positioned `9:16` guide per selected source in the agent's **scratch directory** (not inside `wallpaper-output/`).
- Place the cleaned source at exact `y0..y1` and fill upper/lower extension regions with **softly feathered dark edge-continued ambience**—never hard flat-black letterbox rectangles, which bias Nano Banana into preserving black bars.

---

## 5. Nano Banana Background Extension

Use Antigravity's built-in `image-generator` subagent (`generate_image`), checking its live schema once (typically `Prompt`, `ImageName`, `ImagePaths`, `AspectRatio: "9:16"`—never invent unsupported parameters).

- Make **exactly 1 call per selected source**. Supply both the cleaned source and its pre-positioned `9:16` guide as references.
- Prompt for a faithful, neutral-authentic vertical extension of the original room/environment (walls, curtains, foliage, furniture, shadows, atmosphere) with generous dark negative space—explicitly instructing the model **not** to redesign the person or add objects, lamps, text, logos, or extra people.
- Run **parallel waves of 4–6 calls** (adapting downward if provider quota is tight). Copy each returned JPEG immediately into `wallpaper-output/backgrounds/` and update the checkpoint manifest before starting the next wave.
- Retry transient `HTTP 503` at most twice with staggered delays. On **`HTTP 429`**, stop immediately, preserve the resumable checkpoint, and report precisely which sources remain. Never substitute another source's or style's background.
- Record backend/version and actual returned dimensions **only when verified empirically** (an earlier run returned `gemini-nano-banana-3` at `756 × 1344` JPEG; always verify per run).

---

## 6. Alignment, Extension Upscaling & Protected-Core Compositing

Treat every Nano Banana output as a **background plate**, never the final image:

1. **Align geometrically** to the pre-positioned guide (verify scale/translation/MAD—never assume exact alignment).
2. **Upscale extension regions only** to `1440 × 2560`. For `~756 × 1344` inputs, use deterministic **FFmpeg `lanczos+accurate_rnd+full_chroma_int,cas=0.20`** (recheck for ringing on the current batch; never describe interpolation + CAS as neural super-resolution). Never apply this upscale to the protected native source core.
3. **Composite the entire cleaned source back** at exact `x0..x1, y0..y1`.
4. **Feather narrowly and safely:** Feather only `30–56 px` inside top/bottom environmental boundary strips, tightening dynamically whenever a head, hair edge, or hand nears a border. Never feather across faces or key subject edges.
5. **Calm margins & unify texture:** Gently darken overly bright upper-left/upper-right background walls for clock legibility, suppress stray bottom-edge light spills, and blend **purely monochromatic (luminance-only) grain** (`0.0` chroma noise on faces), attenuated over faces (`~0.3–0.5×`) and boosted slightly over enlarged extension zones (`~1.1–1.25×`).
