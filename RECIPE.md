# Jesomi Buddy

Jesomi Buddy — a desktop-companion mod for the Herdr app. A little Jesomi (제소미) keeps you company in your workspace: rotating idle lines, click to pet, and right-click (or the palette command *Rename Jesomi companion*) to rename.

## Layout

- `mods/jesomi-buddy/main.js` — the mod (no runtime dependencies beyond the Herdr API)
- `mods/jesomi-buddy/mod.json` — place none, 320×184 overlay, palette rename command
- `gpui-kit.d.ts` / `jsconfig.json` are intentionally not tracked (family convention: `.gitignore` excludes them; Herdr supplies type defs in the installed copy)
- `mods/jesomi-buddy/art/*.png` — sprites (sleep, bowtie, muffler, wand, wave, confused) plus `square-pen.svg`, vendored from workspace-chrome so the mod is fully self-contained (zero cross-mod dependencies)

## Verify before shipping

1. `node --check mods/jesomi-buddy/main.js` (syntax gate)
2. `herdr check <installed or repo mod path>` → "check passed"
3. `herdr status` → `errors: []`

## Deploy / update

- This repo is the source of truth for the standalone release. The installed copy lives at `~/.config/herdr-app/mods/jesomi-buddy/` (a real directory) — after editing the repo, `cp` it over to sync; Herdr hot-reloads without a restart.
- `herdr-jesomi-cozy` and `herdr-jesomi-diary` also vendor this mod inside their layout repos. When shipping a change here, update those vendored copies too so all three stay byte-identical.

## Notes

- Variants (`cozy` / `diary` / `winter`) and strip mode are chosen by the mounting layout via props — no config file needed.
- Keep rename persistence behavior in mind when refactoring: names are managed through Herdr's shared store, not this repo.
