# The Six Approved Artistic Directions

All six editions are produced deterministically from the **same cleaned source + same raw Nano Banana background** with identical crop, placement, and protected subject pixels.

---

## Adaptive Treatment & Film-Palette Fidelity

- **Do not apply one fixed preset strength across all frames.** Measure each scene's exposure, shadow/highlight distribution, dominant hues, face brightness, practical-light presence, and shot class, and adapt filter parameters per scene (saving all parameters in `wallpaper-output/filter_parameters.json`).
- **Respect the new film's authentic colour DNA.** Never force colour cues from a previous movie (e.g., teal curtains or oxblood leather) onto a film with different production design. Translate the six lighting and tonal philosophies below faithfully to the source film's real world.

---

## 01. Nocturne Silver-Teal (`01_nocturne_silver_teal/`)
*Cool nocturnal OLED baseline — broad, reliable lock-screen versatility.*
- Deep, cool midnight-toned ambient shadows with shadow detail retained.
- Restrained cool silver/neutral highlights; natural warm skin tones preserved.
- Minimal localized bloom; zero global glow over faces or light clothing.
- Calm, deep dark negative space ideal for lock-screen clocks.
- Fine purely monochromatic grain (`0.0` chroma noise).
- Avoid muddy olive shadows and crushed blacks.

## 02. Tungsten Chiaroscuro (`02_tungsten_chiaroscuro/`)
*Directional practical-light cinematography — strongest dramatic companion to Nocturne.*
- Lighting falloff motivated strictly by genuine practical light sources or directional key/rim light already in the frame (never invent lamps or fake light sources).
- Deep asymmetrical shadows darkening unimportant flanking walls/margins.
- Warm amber-tungsten highlights where supported by the scene; deep dark cool/neutral environmental separation.
- Natural warm skin tones and neutral-warm light clothing (never mustard-yellow).
- Subtle warm/red-orange halation strictly confined to real light sources or bright backlit rims.
- Fine restrained monochromatic grain (`0.0` chroma noise).

## 03. Dreamy Ether (`03_dreamy_ether/`)
*Restrained optical dreaminess — shines on luminous, backlit, and poetic frames.*
- Gentle non-face atmospheric diffusion and soft nocturnal depth.
- Soft localized highlight bloom and delicate warm halation strictly around genuine light sources and backlit hair rims.
- Muted cool/deep shadows with natural warm skin tones.
- Keep eyes, facial contours, and fabric folds crisp—never bloom faces or bright clothing globally.
- Fine organic monochromatic grain; avoid haze that washes out OLED black depth.

## 04. Vintage Chrome (`04_vintage_chrome/`)
*Controlled vintage analogue colour print.*
- Restrained warm tungsten midtones paired with cool slate-cyan shadows and natural filmic highlight roll-off.
- Natural skin tones and neutral-warm white/ivory tones (avoid mustard-yellow casts, olive curtains, or heavy colour noise).
- Predominantly monochromatic 35mm grain (`0.0` chroma noise on faces).
- Very subtle lateral chromatic aberration **strictly on outer peripheral margins** (`0` across faces and central subject).

## 05. Silver Gelatin Noir (`05_silver_gelatin_noir/`)
*True fine-art monochrome darkroom print.*
- Convert via a considered luminance / panchromatic channel mix (not simple desaturation) to separate skin, hair, light garments, furniture, practical lamps, and dark background cleanly.
- **Strictly pure monochrome:** verify programmatically that `R == G == B` across every pixel (`0` colour tint).
- Rich silver-grey midtones, luminous highlights, and deep un-crushed blacks.
- Fine monochromatic silver-halide grain without oversharpening.

## 06. Kodachrome Revival (`06_kodachrome_revival/`)
*Rich, tactile subtractive vintage colour slide.*
- Crisp natural acutance and distinctive vintage colour separation—deep blue-green/Prussian shadows and rich crimson/red/amber accents where naturally present in the source.
- Warm, luminous, natural skin tones and authentic fabric colour.
- Restrained analogue contrast and fine monochromatic grain.
- Avoid orange skin, neon oversaturation, artificial HDR, or generic modern teal-orange blockbuster grading.
