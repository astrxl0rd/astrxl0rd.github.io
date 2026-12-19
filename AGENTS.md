# AGENTS.md

## What this is

GitHub Pages **user site** for `astrxl0rd`. The repo name `astrxl0rd.github.io` is special: anything committed to `main` is published as-is at https://astrxl0rd.github.io. There is no build step, no package manager, no CI.

Single-page static portfolio: `index.html` + `assets/css/style.css`. No Jekyll — `.nojekyll` disables GitHub Pages' default Jekyll build so files are served verbatim.

## Design

`DESIGN.md` is the source of truth for the visual system (dark olive palette, lime `#D2ED98` accent, Inter Tight / Manrope, sharp corners, flat tonal depth). Its tokens are mirrored as CSS custom properties at the top of `assets/css/style.css`. Change colors/type there, not inline.

## Constraints

- No toolchain is configured (no `package.json`, no bundler). Do not add one unless the task requires it; static HTML/CSS/JS served from the repo root is the intended setup.
- `main` is the deploy branch. A push to `main` goes live immediately, so avoid committing broken or work-in-progress files.
- `index.html` is served at the root; asset URLs are absolute (`/assets/...`). Keep that in mind when adding pages.
- Nothing is gitignored; keep build artifacts and local scratch files out of the repo root since everything there is served publicly.
