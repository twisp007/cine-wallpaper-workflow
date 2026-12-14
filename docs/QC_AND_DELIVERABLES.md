# Quality Control, Curation & Deliverables Specification

Canonical output structure, verification requirements, and metadata schemas for Steps 8–9 of [../AGENTS.md](../AGENTS.md).

---

## 1. Canonical `wallpaper-output/` Layout

Produce `6 × N` final wallpapers directly into this flat canonical structure (never place scripts, guides, temporary files, or reports inside style folders):

```text
wallpaper-output/
├── 01_nocturne_silver_teal/            (N PNGs, 1440×2560)
├── 02_tungsten_chiaroscuro/            (N PNGs, 1440×2560)
├── 03_dreamy_ether/                    (N PNGs, 1440×2560)
├── 04_vintage_chrome/                  (N PNGs, 1440×2560)
├── 05_silver_gelatin_noir/             (N PNGs, 1440×2560)
├── 06_kodachrome_revival/              (N PNGs, 1440×2560)
├── cleaned_sources/                    (N lossless PNGs)
├── backgrounds/                        (N raw Nano Banana background JPEGs)
├── comparison/
│   ├── contact-sheet-nocturne.png
│   ├── contact-sheet-tungsten.png
│   ├── contact-sheet-dreamy-ether.png
│   ├── contact-sheet-vintage-chrome.png
│   ├── contact-sheet-silver-gelatin.png
│   ├── contact-sheet-kodachrome.png
│   ├── all-styles-comparison.png
│   ├── master-six-style-contact-sheet.png
│   ├── best-of-N-contact-sheet.png
│   └── per_source/                     (N six-style + 1:1 native face crop sheets)
├── SOURCE_SELECTION.md
├── manifest.json
├── filter_parameters.json
├── BEST_OF_N.md                        (named with actual N, e.g. BEST_OF_18.md)
├── FINAL_REPORT.md
└── README.md
```

- Use descriptive filenames including frame identifier/timestamp and style (e.g. `06_00-03-06.200_nocturne-silver-teal.png`).
- **Keep all `6 × N` wallpapers in `01_`–`06_`.** Do not delete editions or split them into `permanent-library/` vs `archive/` folders unless the user explicitly asks for that layout; record recommendations cleanly in `manifest.json` and `FINAL_REPORT.md`.

---

## 2. Quality Control & Visual Review

### Programmatic Verification (Required)
- Exact dimensions & format: `1440 × 2560` RGB PNG (`9:16`, sRGB) for all `6 × N` outputs.
- Exact pure monochrome: `max(|R-G|, |G-B|) == 0` for all `N` files in `05_silver_gelatin_noir/`.
- Face-region pixel delta: verify near-zero alteration (`<= 1/255` outside documented watermark-overlap exceptions) on cleaned sources.
- SHA-256 checksums: recorded and verified for all originals in `source-pics/`, cleaned sources, raw backgrounds, and final PNGs.
- Path integrity: every file referenced in `BEST_OF_N.md` and `manifest.json` resolves cleanly.

### Visual Inspection (Required)
- Generate `comparison/per_source/` sheets placing all 6 editions side by side **alongside `1:1` native face verification crop strips** (covering every person in multi-person scenes), plus per-style and master contact sheets.
- Visually inspect every per-source sheet via image vision (`read_file`) checking:
  - Identity, gaze, expression, hair, clothing, and multi-person preservation.
  - Zero malformed anatomy, duplicated furniture, or invented objects.
  - Seamless top/bottom extension transitions and natural lighting continuity.
  - Watermark removal quality (documenting any `1:1` micro-residuals honestly).
  - Calm dark clock zone, clean bottom edge, properly masked bloom/grain/CA, and distinctness across all six styles.

### Scoring & Best-of-N Curation
Score every individual wallpaper out of `10` using these weights (as guidance supporting visual judgement):

| Category | Weight |
| :--- | :---: |
| Overall artistic appeal | `25%` |
| Cinematic authenticity | `20%` |
| Colour and tonal quality | `15%` |
| Subject presentation | `15%` |
| Film texture and photographic character | `10%` |
| Mobile wallpaper composition | `15%` |

Classify each wallpaper as `KEEP`, `OPTIONAL`, `REDUNDANT`, or `REJECT` (fix any `REJECT` defect before completing). Choose the single strongest winner per source for `BEST_OF_N.md` and `comparison/best-of-N-contact-sheet.png`, and recommend the strongest complete collections vs. individual exceptions in `FINAL_REPORT.md`.

---

## 3. `manifest.json` Schema

Record one entry per selected source (`sources[]`) and one entry per final wallpaper (`outputs[]`), covering:
- Original source path (`source-pics/...`), filename, dimensions, format, file size, SHA-256, and curation/burst rationale.
- Cleaned source path, cleanup operations, watermark model/method, and known residuals.
- Background guide reference, raw background path, empirically verified generator backend & native dimensions, exact source placement coordinates (`x0, y0, x1, y1`), alignment transform, seam QC, and extension upscaling method.
- Style name, adaptive filter parameters (also saved in `filter_parameters.json`), final output path, dimensions, format, size, SHA-256, face-protection check result, visual QC status, category + weighted scores, recommendation (`KEEP`/`OPTIONAL`/`REDUNDANT`), `curation_tier`, and `best_of_N` flag.

---

## 4. `FINAL_REPORT.md` & Completion Checklist

`FINAL_REPORT.md` must summarize:
1. Sources discovered, distinct, selected, excluded, and rationale.
2. Nano Banana calls attempted/succeeded/failed, quota windows, and verified backend + native dimensions.
3. Final wallpaper counts per style and total.
4. Watermark cleanup approach and honest limitations/residuals.
5. Face/subject preservation verification results.
6. Extension upscaling and mastering method (explicitly distinguishing Lanczos+CAS from neural super-resolution).
7. QC findings, fixes applied, six-style comparison, recommended core vs. alternates, and Best-of-N summary.
8. Exact output directory and any quota/technical blockers.

### Pre-Completion Hygiene Checklist
- All originals in `source-pics/` are 100% untouched (verified count + SHA-256).
- Project root contains only `.gitignore`, `AGENTS.md`, `docs/`, `source-pics/`, and `wallpaper-output/` (plus `.git/`).
- Every style folder (`01_`–`06_`) has exactly `N` PNGs and zero stray files.
- All `BEST_OF_N.md` and `manifest.json` paths resolve and pass SHA-256 checks.
