---
name: kriya-katha-brand
description: >-
  Automatically applies the official Kriya Katha Studios STRATA brand identity
  (logos, Earth-to-Space palette, typography, overlays, social templates, copy
  guardrails, and 16:9 / 9:16 animated video outros) whenever creating videos,
  shorts, thumbnails, banners, posts, web pages, decks, scripts, or marketing
  content for Kriya Katha Studios (@kriyakathastudios), Kriya Mythos
  (@kriyamythos), Kriya Charitra (@kriyacharitra), or Kriya Vidhi
  (@kriyavidhi).
---

# Kriya Katha Studios — STRATA Brand Skill

Self-contained brand system carrying **all 98 production assets** across all
four channels, design tokens, verified copy, layout coordinates, and a
zero-dependency injection helper. Whenever you create **any** visual, video,
web, or written deliverable for Kriya Katha Studios or its sub-channels, apply
this system automatically.

## 1. Identify the Channel First

| Key | Channel | Handle | Ring Accent | Focus |
|---|---|---|---|---|
| `parent` | Kriya Katha Studios | `@kriyakathastudios` | Warm Chalk `#EFECE4` | Umbrella hub, manifestos, essays, press |
| `mythos` | Kriya Mythos | `@kriyamythos` | Terracotta `#C84B31` | World mythology, ancient epics & cosmology |
| `charitra` | Kriya Charitra | `@kriyacharitra` | Mineral Teal `#2E5E66` | Global history, landscapes, trade routes |
| `vidhi` | Kriya Vidhi | `@kriyavidhi` | Muted Brass `#C89D54` | Engineering, cutaway systems & craft |

## 2. Locked STRATA Visual Identity

- **Core Metaphor:** Geological strata, sunlit mountain ridges, orbital arcs, and eclipsed celestial discs — blending *earth, time, landscape, history, storytelling, and cosmos*.
- **Palette (strict flat colors — no neon, no cyberpunk glows, no gradients, no 3D CGI sheen):**
  - Space Obsidian (base canvas): `#0D1117`
  - Warm Chalk (light ink / primary text): `#EFECE4`
  - Terracotta Strata (Earth & Mythos): `#C84B31`
  - Mineral Teal (Water & History / Charitra): `#2E5E66` *(deep shadow `#1D3C42`)*
  - Muted Brass (Time, Cosmos & Vidhi): `#C89D54`
- **Typography:**
  - Display / titles / wordmark: `Libre Baskerville` (fallback `Newsreader`, `Georgia`, `serif`)
  - UI / kickers / metadata: `Inter` or `Space Grotesk` (fallback `sans-serif`), uppercase, tracked `+0.18em` to `+0.36em`
- **Tagline:** *"Stories written in earth, time, and starlight."*
- **Hard Bans:** Zero lamps, zero tribal/folk marigold/chevron borders, zero neon/cyberpunk aesthetics, zero soft airbrushed gradients, zero garbled AI text baked into imagery. Keep generated artwork text-free and overlay crisp typography cleanly in post/HTML/SVG.

## 3. Inject Assets Automatically

Run [inject_brand.py](./scripts/inject_brand.py) to pull exact tokens, logos, banners, thumbnails, covers, lower-thirds, intros, and outros into any target project:

```bash
# Inject complete channel brand kit (parent | mythos | charitra | vidhi)
python3 scripts/inject_brand.py inject --channel <key> --dest <target_dir>

# Print CSS custom properties (:root) for web / HyperFrames / Remotion / HTML
python3 scripts/inject_brand.py tokens

# List every bundled asset path
python3 scripts/inject_brand.py list

# Prepend the 2.6s opening STRATA sting to any video (requires ffmpeg)
python3 scripts/inject_brand.py intro --input <video.mp4> --aspect <16x9|9x16> --output <with_intro.mp4>

# Append the channel-specific STRATA outro to any video (requires ffmpeg)
python3 scripts/inject_brand.py outro --input <video.mp4> --aspect <16x9|9x16> --channel <key> --output <final.mp4>
```

## 4. Bundled Assets (`./resources/`)

- `logos/` — All 4 channels: solid `1080×1080` avatars, `1080×1080` & `512×512` transparent RGBA cutouts, `150×150` YouTube corner watermarks, editable SVGs, and 4-channel lineup preview.
- `banners/` — `2560×1440` text-free YouTube banner BGs, composed mockups, editable SVGs for **all 4 channels**, plus parent safe-zone guide.
- `templates/` — `1080×1920` Reels/Shorts covers (+ SVGs), `1280×720` YouTube thumbnail frames (+ SVGs), and `1080×1080` intro post graphics for **all 4 channels**, plus `4:5` crop guide.
- `highlights/` — 6 normalized `1080×1080` circular highlight covers (+ SVGs) and grid preview.
- `overlays/` — Transparent RGBA lower-thirds (parent light/dark + Mythos, Charitra, Vidhi spoke plates), chapter divider (`920×64`), and editable SVGs.
- `outros/` — Opening intro stings (`16:9` & `9:16`, `2.6s`) + official channel outros (`16:9` `8.0s` & `9:16` `4.0s`) for **all 4 channels**, with original royalty-free stereo audio, plus End-Screen guide.
- `web/` — `og-image-1200x630.png`, `apple-touch-icon.png` (`180×180`), `favicon-32x32.png`.

## 5. Integration Checklist

When generating any deliverable for Kriya Katha Studios:
1. **Color & Type:** Load exact tokens from [brand-tokens.json](./references/brand-tokens.json); never drift from `#0D1117`, `#EFECE4`, `#C84B31`, `#2E5E66`, `#C89D54`.
2. **Logos & Watermarks:** Always use the bundled transparent RGBA PNG or SVG for the active channel — never regenerate logos with an AI image generator.
3. **Video Content:** Place lower-thirds (`light` on dark footage, `dark` on bright footage) and corner watermark (`150×150`, Entire Video); append `kks_strata_outro_16x9.mp4` or `kks_strata_outro_9x16.mp4` using `scripts/inject_brand.py outro`. Follow exact coordinates in [layout-and-motion.md](./references/layout-and-motion.md).
4. **Copy & Compliance:** Follow [channel-matrix.md](./references/channel-matrix.md):
   - Grounded, international editorial voice (zero hype words like "unleash", "revolutionary", "AI magic").
   - Public-domain / verified primary sources only, rewritten originally; respectful cultural representation.
   - Disclose AI-assisted visuals/audio accurately on YouTube Studio and Meta uploads.
   - Contact email: `kriyakathastudios@gmail.com`.

## 6. Verification

After injecting assets or building content, confirm:
1. Referenced logo/asset files exist in the target project and load cleanly (zero broken paths).
2. Background, accent, and typography contrast match STRATA tokens verbatim.
3. Text overlays stay inside platform safe zones (YouTube banner `1546×423`, Reels `4:5` center crop `y: 285→1635`, YT thumbnail bottom-right timestamp clear).
4. Video exports end cleanly with the matching `16:9` or `9:16` STRATA outro and synced audio.
