# herdr-jesomi-buddy

![Jesomi Buddy sidebar strip mode](preview.png)

Jesomi Buddy — a desktop-companion mod for the Herdr app. A little Jesomi (제소미) keeps you company in your workspace: rotating idle lines, click to pet, and right-click (or the palette command *Rename Jesomi companion*) to rename.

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

- **Click** — pet Jesomi (focuses the linked agent when the mount passes a target)
- **Right-click** or palette command *Rename Jesomi companion* — rename (opens the 320×184 overlay from `mod.json`)
- The card, strip and rail variants render inside layout mounts; the overlay itself is only used for renaming

## Install

Copy `mods/jesomi-buddy/` into your Herdr mods directory (`~/.config/herdr-app/mods/`). Herdr hot-reloads installed mods without a restart. Verify with:

```sh
herdr check ~/.config/herdr-app/mods/jesomi-buddy
```
