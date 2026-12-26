# Layout Coordinates & Motion Specifications

## YouTube Channel Banner (`2560×1440px`)
- **Base file:** `resources/banners/kks_strata_yt_banner_2560x1440.png`
- **All-device safe zone:** `x: 507 → 2053`, `y: 508 → 931` (`1546×423px`)
- **Reference mockup:** `resources/banners/kks_strata_yt_banner_mockup_2560x1440.png`
- **Lockup inside safe zone:** centered horizontal flex — `284×284` emblem + `64px` gap + stacked wordmark:
  - Kicker: `EARTH · TIME · COSMOS` (`19px` bold sans, `+0.34em`, `#C89D54`, `32×3px` `#C84B31` bar)
  - Title: `KRIYA KATHA` (`94px` Libre Baskerville Bold, `+0.08em`, `#EFECE4`)
  - Sub: `STUDIOS` (`26px` bold sans, `+0.48em`, `#C84B31`)
  - Tagline: *Stories written in earth, time, and starlight.* (`30px` italic serif, `#EFECE4` at `85%`)

## Reels / Shorts Cover (`1080×1920px`)
- **Base file:** `resources/templates/kks_strata_reels_cover_1080x1920.png`
- **Feed `4:5` crop safe zone:** `y: 285 → 1635` (`1080×1350px`)
- Place desk kicker pill (`y ≈ 440`), headline (2–4 words, `y: 620 → 930`), and optional inset frame (`y: 960 → 1440`) above the miniature STRATA stamp (`y ≈ 1525`).

## YouTube Long-Form Thumbnail (`1280×720px`)
- **Base file:** `resources/templates/kks_strata_yt_thumb_1280x720.png`
- **Open title zone (left 57%):** `x: 84 → 700` on `#0D1117`
- **Headline:** 2–4 words max, `Libre Baskerville Bold 96–112px`, `#EFECE4` with one accent word in `#C84B31` or `#C89D54`.
- Keep bottom-right corner (`x > 1100, y > 620`) clear for YouTube's duration pill.

## Lower-Third Overlays (`960×140` RGBA)
- Use `kks_strata_lower_third_light_transparent.png` on dark scenes and `kks_strata_lower_third_dark_transparent.png` on bright footage.
- **1080p placement:** bottom-left at `x: 84, y: 880`.
- **Text offset:** `x: 152` inside the bar (`#0D1117` on light / `#EFECE4` on dark), `28px` semibold primary + optional `18px` source note.
- **Motion:** slide left-to-right `0.3s` ease-out, hold `3.5s`, slide out `0.25s`.

## Official Animated Intros & Outros (Synthesized Stereo Audio)
- **Opening Intro Stings (`2.6s` H.264/AAC, `30fps`):**
  - `resources/outros/kks_strata_intro_16x9.mp4` (`1920×1080`)
  - `resources/outros/kks_strata_intro_9x16.mp4` (`1080×1920`)
- **Channel Outros (`16:9` `8.0s` / `9:16` `4.0s`, H.264/AAC, `30fps`):**
  - Parent: `kks_strata_outro_16x9.mp4`, `kks_strata_outro_9x16.mp4`
  - Mythos: `kks_strata_outro_mythos_16x9.mp4`, `kks_strata_outro_mythos_9x16.mp4`
  - Charitra: `kks_strata_outro_charitra_16x9.mp4`, `kks_strata_outro_charitra_9x16.mp4`
  - Vidhi: `kks_strata_outro_vidhi_16x9.mp4`, `kks_strata_outro_vidhi_9x16.mp4`
- **YouTube Studio End-Screen Coordinates (start at `0:02.4` of any `16:9` outro):**
  - Left video card (`580×326`): `x: 196 → 776`, `y: 504 → 830`
  - Center Subscribe circle (`212px` dia): `x: 854 → 1066`, `y: 561 → 773`
  - Right video card (`580×326`): `x: 1144 → 1724`, `y: 504 → 830`
- **Audio Sting:** Original synthesized D-major-9 open-fifths drone + airy swell + crystalline A4/E5 chime (pitch-tinted per sub-channel: Mythos `0.94×`, Charitra `1.00×`, Vidhi `1.12×`). 100% royalty-free and Content ID safe.
