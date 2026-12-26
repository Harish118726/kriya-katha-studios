# Kriya Katha Studios

Official brand hub, STRATA design system, GitHub Pages site, YouTube OAuth privacy policy, and **portable installable Agent Skill** for **Kriya Katha Studios** (`@kriyakathastudios`) and its three story desks:

- **Kriya Katha Studios (`@kriyakathastudios`)** — Parent studio hub
- **Kriya Mythos (`@kriyamythos`)** — World mythology, ancient epics & cosmology
- **Kriya Charitra (`@kriyacharitra`)** — Global history, landscapes, trade routes & deep time
- **Kriya Vidhi (`@kriyavidhi`)** — Cutaway visual explainers on engineering & how things work

> *"Stories written in earth, time, and starlight."*

---

## Install the Portable Brand Skill

Install `skills/kriya-katha-brand` anywhere you create videos, graphics, web pages, decks, or scripts so the **STRATA palette, logos, overlays, copy rules, and animated outros** are automatically built in.

### Using `npx skills` (Claude Code, Cursor, Codex, Gemini CLI, etc.)
```bash
npx skills add https://github.com/Harish118726/kriya-katha-studios --skill kriya-katha-brand
```

### Antigravity / Local Workspace
```bash
git clone --depth 1 https://github.com/Harish118726/kriya-katha-studios.git /tmp/kks
mkdir -p .agents/skills
cp -r /tmp/kks/skills/kriya-katha-brand .agents/skills/
```

### Global Machine Install (`~/.gemini/config/skills/` or `~/.claude/skills/`)
```bash
# Antigravity (global)
mkdir -p ~/.gemini/config/skills && cp -r /tmp/kks/skills/kriya-katha-brand ~/.gemini/config/skills/

# Claude Code (global)
mkdir -p ~/.claude/skills && cp -r /tmp/kks/skills/kriya-katha-brand ~/.claude/skills/
```

Once installed, the skill provides:
- `SKILL.md` — Brand integration instructions & compliance rules
- `references/brand-tokens.json` — Machine-readable colors, fonts, handles & safe zones
- `references/channel-matrix.md` — Verified YouTube Abouts, IG bios, intro post & pinned comment copy
- `references/layout-and-motion.md` — Exact pixel coordinates for YouTube banners, thumbnails, Reels covers, lower-thirds & end screens
- `resources/` — **98 production files** across all 4 channels: logos (`PNG` + transparent `RGBA` + watermarks + `SVG`s), YouTube banners & mockups, Reels/Shorts & thumbnail frames, intro post cards, 6 highlight covers, parent & spoke lower-thirds, divider, 2.6s opening intro stings, 16:9 & 9:16 channel outros, and web OG/favicon assets
- `scripts/inject_brand.py` — Zero-dependency CLI helper to inject channel assets/tokens into any project or prepend/append official STRATA intro stings & outros via `ffmpeg`

```bash
# Copy parent or spoke brand assets + CSS/JSON tokens into any project
python3 skills/kriya-katha-brand/scripts/inject_brand.py inject --channel parent --dest ./brand
python3 skills/kriya-katha-brand/scripts/inject_brand.py inject --channel mythos --dest ./public/brand

# Print CSS custom properties
python3 skills/kriya-katha-brand/scripts/inject_brand.py tokens

# Prepend the 2.6s opening STRATA sting & append a channel-matched outro (requires ffmpeg)
python3 skills/kriya-katha-brand/scripts/inject_brand.py intro --input raw.mp4 --aspect 9x16 --output with_intro.mp4
python3 skills/kriya-katha-brand/scripts/inject_brand.py outro --input with_intro.mp4 --aspect 9x16 --channel mythos --output final.mp4
```

---

## Repository Layout

```text
.
├── .nojekyll
├── index.html                        # GitHub Pages studio hub + uploader notice
├── privacy.html                      # Google OAuth / YouTube API privacy policy
├── logo.png                          # Parent STRATA emblem (512×512 RGBA)
├── og-image.png                      # Social Open Graph share card (1200×630)
├── apple-touch-icon.png              # Web touch icon (180×180)
├── favicon-32x32.png                 # Browser favicon (32×32)
├── README.md
└── skills/
    └── kriya-katha-brand/            # Self-contained portable skill + brand kit
        ├── SKILL.md
        ├── references/
        ├── resources/
        │   ├── banners/              # All 4 channels: 2560×1440 BG, mockups, SVGs
        │   ├── highlights/           # 6 normalized 1080×1080 covers + SVGs
        │   ├── logos/                # All 4 channels: solid, RGBA, watermarks, SVGs
        │   ├── outros/               # 2.6s intro stings + 4-channel 16:9 / 9:16 outros
        │   ├── overlays/             # Parent & spoke lower-thirds + divider (RGBA + SVG)
        │   ├── templates/            # All 4 channels: Reels, thumbs, intro posts + SVGs
        │   └── web/                  # OG card, touch icon, favicon
        └── scripts/
            └── inject_brand.py
```

## STRATA Palette

| Role | Color | Hex |
|---|---|---|
| Base Canvas | Space Obsidian | `#0D1117` |
| Light Ink | Warm Chalk | `#EFECE4` |
| Earth & Mythos | Terracotta Strata | `#C84B31` |
| Water & History | Mineral Teal | `#2E5E66` *(shadow `#1D3C42`)* |
| Time & Cosmos | Muted Brass | `#C89D54` |
