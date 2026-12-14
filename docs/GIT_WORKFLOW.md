# Self-Improving Git Workflow (Media-Free Repo Protocol)

This repository is designed to be **cloned or pulled into every new movie project directory**, while keeping all screenshots (`source-pics/*`) and generated assets (`wallpaper-output/`) strictly outside Git history.

---

## 1. How Media Isolation Is Enforced

`.gitignore` uses a **default-deny allowlist (`*`)**:
- Everything in the workspace is ignored by default—including any image format, nested folders inside `source-pics/`, `wallpaper-output/`, temporary files, and caches.
- **Only** `.gitignore`, `AGENTS.md`, `README.md` (if present), `docs/*.md`, and `source-pics/.gitkeep` are allowed to be tracked.

As a second line of defence, agents must **never** run `git add .` or `git add -A`—always stage explicit workflow doc paths (`git add AGENTS.md docs/`).

---

## 2. Starting a Fresh Session (Pull Latest)

Before reading or executing the workflow in a cloned project directory:

1. Check whether the directory is inside a git work tree (`git rev-parse --is-inside-work-tree`) with a configured remote (`git remote`).
2. If the working tree is clean (`git status --porcelain` is empty), run:
   ```bash
   git pull --ff-only
   ```
3. If `AGENTS.md` or any file in `docs/` changed, re-read the updated files before starting work.
4. If offline, unauthenticated, or no remote is configured, continue cleanly using the local files.

---

## 3. Updating & Pushing Improvements (Session End)

After `wallpaper-output/` is completely delivered and verified:

### High Bar for Edits
Update `AGENTS.md` or `docs/*.md` **only** when the session uncovered a concrete, reusable improvement that benefits future movies—such as:
- A changed Antigravity subagent/tool schema or newly verified capability.
- A real edge case in aspect ratio, letterboxing, overlay cleanup, alignment, compositing, or QC.
- A clearer rule that prevents wasted inference quota or visual defects.

**Never commit:**
- Movie-specific colour presets, watermark text, frame counts, or per-batch logs.
- Cosmetic rewrites that do not materially improve execution.
- Any screenshot, wallpaper, manifest, contact sheet, or binary file.

### Safe Commit & Push Sequence
1. Apply a surgical edit to `AGENTS.md` and/or the relevant file in `docs/`.
2. Inspect `git status --short` and confirm **only** workflow markdown files (and `.gitignore` if truly needed) appear.
3. Stage explicitly—never use `git add .` or `git add -A`:
   ```bash
   git add AGENTS.md docs/
   ```
4. Verify the staged list contains **zero media or output files**:
   ```bash
   git diff --cached --name-only
   ```
5. Commit with a concise prefix:
   ```bash
   git commit -m "agents: <concise summary of reusable improvement>"
   ```
6. Rebase and push cleanly (never force-push):
   ```bash
   git pull --rebase && git push
   ```
7. **Fallback if blocked:**
   - If `git pull --rebase` hits a merge conflict (e.g., two parallel movie clones edited the same section), abort or resolve carefully without discarding either improvement—or commit onto a short-lived branch `agents/<topic>` and inform the user.
   - If offline, unauthenticated, or no remote is configured, keep the clean local commit and note in the final summary that it is ready to push.
