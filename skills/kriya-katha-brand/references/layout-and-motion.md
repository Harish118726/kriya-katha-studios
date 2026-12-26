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

## Official Animated Outros (with Synthesized Stereo Audio)
- **16:9 YouTube End-Screen:** `resources/outros/kks_strata_outro_16x9.mp4` (`1920×1080`, `30fps`, `8.0s`, H.264/AAC)
  - Start YouTube Studio End-Screen elements at `0:02.4` of the outro segment:
    - Left video card (`580×326`): `x: 196 → 776`, `y: 504 → 830`
    - Center Subscribe circle (`212px` dia): `x: 854 → 1066`, `y: 561 → 773`
    - Right video card (`580×326`): `x: 1144 → 1724`, `y: 504 → 830`
- **9:16 Shorts / Reels Outro:** `resources/outros/kks_strata_outro_9x16.mp4` (`1080×1920`, `30fps`, `4.0s`, H.264/AAC)
- **Audio Sting:** Original synthesized D-major-9 open-fifths drone + airy swell + crystalline A4/E5 chime (`1.55s` on 16:9, `1.25s` on 9:16). 100% royalty-free and Content ID safe.

## 2.5-Second Animated Opening Sting Spec (Optional for Future Intros)
Because every emblem SVG is cleanly layered:
1. `0.0s → 0.7s`: 4 geological strata bands rise sequentially from below aperture (`ease-out-expo`).
2. `0.6s → 1.3s`: Warm Chalk mountain ridge draws left-to-right (`stroke-dashoffset`).
3. `1.1s → 1.9s`: Terracotta eclipse rises behind ridge; tilted brass orbital arc sweeps around.
4. `1.8s → 2.5s`: Outer degree-ticked aperture locks in; wordmark fades up.
