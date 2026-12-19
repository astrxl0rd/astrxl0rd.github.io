# AGENTS.md

## What this is

GitHub Pages **user site** for `astrxl0rd`. The repo name `astrxl0rd.github.io` is special: anything committed to `main` is published as-is at https://astrxl0rd.github.io. There is no build step, no package manager, no CI.

## Constraints

- No toolchain is configured (no `package.json`, no bundler). Do not add one unless the task requires it; static HTML/CSS/JS served from the repo root is the intended setup.
- `main` is the deploy branch. A push to `main` goes live immediately, so avoid committing broken or work-in-progress files.
- Nothing is generated or gitignored yet; keep build artifacts and local scratch files out of the repo root since everything there is served publicly.
