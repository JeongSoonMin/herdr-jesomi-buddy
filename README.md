# herdr-jesomi-buddy

![Jesomi Buddy intro card](preview.png)

*The image above is the intro card — headline, feature pills and a live screenshot — and the preview the Herdr gallery shows.*

Jesomi Buddy — a desktop-companion mod for the Herdr app. A little Jesomi (제소미) keeps you company in your workspace: her sprite, status line and pulsing dot react live to your agents (confused when one needs help, waving when one finishes, strolling while one works, napping when idle), with the active moods animated between two frames, rotating idle lines, click-to-pet, and click-to-cycle through every agent, and right-click (or the palette command *Rename Jesomi companion*) to rename.

## Variants

Selected with the `variant` mount prop:

| variant | sprite | mood |
|---------|--------|------|
| `cozy` (default) | `art/sleep.png` | warm, sleepy standby lines |
| `diary` | `art/bowtie.png` | diary-companion lines |
| `winter` | `art/muffler.png` | snow-watching lines |

All sprites live in `mods/jesomi-buddy/art/`.

## Strip mode

Pass `strip: true` to render a compact horizontal strip — avatar, name, status dot, and one truncated status line — instead of the full overlay card. Suited for sidebar mounts.

## Interaction

- **Click** — pet Jesomi (cycles her idle lines); when agents are `blocked` / `done` / `working` (priority in that order), each click focuses the next agent in that priority queue (blocked, then done, then working), wrapping around — the sub-line shows the position (`1/3 needs you`).
- **Right-click** or palette command *Rename Jesomi companion* — rename (opens the 320×184 overlay from `mod.json`)
- The card, strip and rail variants render inside layout mounts; the overlay itself is only used for renaming

## Install

Copy `mods/jesomi-buddy/` into your Herdr mods directory (`~/.config/herdr-app/mods/`). Herdr hot-reloads installed mods without a restart. Verify with:

```sh
herdr-app check ~/.config/herdr-app/mods/jesomi-buddy
```
