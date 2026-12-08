---
name: workstation-toolchain
description: Toolchain, installed fonts, setup scripts and Cursor Cloud rules for this design workstation. Use when running ffmpeg/ImageMagick/sox/Pillow, picking Arabic or Latin fonts, serving or QA-ing HTML, saving artifacts, or editing the environment setup.
---

# Workstation toolchain

Install: `scripts/setup-creative-env.sh`. Verify: `scripts/check-creative-env.sh`.

| Tool | Use |
| --- | --- |
| `ffmpeg` / `ffprobe` | Video encode, cut, overlay, frames, audio mux |
| ImageMagick (`convert`, `identify`) | Still processing, compositing, format convert |
| `sox` | Audio trim, rate, mix |
| `rsvg-convert` | SVG → PNG |
| `gifsicle`, `optipng`, `pngquant` | GIF/PNG optimization |
| `potrace` | Bitmap → SVG |
| `mediainfo` | Inspect streams |
| Python 3 + `requirements-creative.txt` | Pillow, raqm Arabic, SVG raster, numpy |
| Node.js | Interactive / GSAP / Three.js project tooling |
| Chrome | Visual QA of HTML and local servers |

## Fonts

- IBM Plex Sans / Sans Arabic / Serif — `/usr/share/fonts/truetype/ibm-plex/`
- Amiri — `/usr/share/fonts/opentype/fonts-hosny-amiri/`
- Scheherazade — `/usr/share/fonts/truetype/scheherazade/`
- Noto Naskh Arabic, Noto Sans Arabic, Noto Kufi Arabic — `/usr/share/fonts/truetype/noto/`

## Arabic in Pillow

Pillow reports `raqm=True`. Pass `language="ar"` and `direction="rtl"` to `ImageDraw.text`. If raqm is unavailable, fall back to `arabic-reshaper` + `python-bidi`.

## Cursor Cloud

- Durable installs go in `scripts/setup-creative-env.sh` (`install` step). No forever-running server in `install`.
- Preview: `python3 -m http.server 8080` from the project folder, in a terminal. Never open creative pages as `file://`.
- Save walkthrough screenshots and recordings under `/opt/cursor/artifacts/`.
- Higgsfield `sandbox_exec` is a remote media sandbox, not this VM. Prefer local `ffmpeg` / ImageMagick.
- ImageMagick 6 may refuse PDF/PS in `policy.xml`. Do not weaken policy silently; convert another way or document the limit.
- Past creative folders in this repo are examples, not the default task.

## Repo map

| Path | What it is |
| --- | --- |
| `.cursor/environment.json` | Cloud install: multimedia toolchain |
| `scripts/setup-creative-env.sh` | Idempotent apt + pip install |
| `scripts/check-creative-env.sh` | Smoke test for the workstation |
| `requirements-creative.txt` | Python creative libraries |
| `mohammed-abdo-arena-map/` | Past client piece (only open if the brief is that map) |
