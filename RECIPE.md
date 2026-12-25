# Jesomi Buddy

A little Jesomi (제소미) who keeps you company in your Herdr workspace: she sits in the sidebar as a card (or a compact strip, or a rail tile) whose sprite, status line and pulsing dot mirror your agents live — confused when one needs help, waving when one finishes, strolling while one works, napping when everything is idle. Click her to pet her (idle) or jump to the agent that needs you (blocked/done/working); rename her from the hover pencil, her right-click menu, or the Command Palette.

![Jesomi Buddy sidebar card](preview.png)

## What you see

- **Card form (default mount):** a rounded-10 card in the sidebar — a 36px circle tinted with `withAlpha(t.accent, "22")` holding the 32px mood sprite, the companion name (11.5px semibold, truncated), a 6px status dot (mood-coloured; it pulses for `blocked`/`working`), a small sub-count (`2 working`, `1 idle`, `cozy standby`), and a status line (11px, mood colour) under the name. Hovering washes the card (`t.hover`) and reveals a 16px pencil icon (`art/square-pen.svg`) beside the name. `props: {bare: true}` drops the card's own background/border so a layout's frosted panel shows through.
- **Strip form (`props.strip`):** one centered hearth row — 38px sprite circle, name, dot, status line — for panel bars.
- **Rail form (sidebar narrower than 160px, read from the layout's `sidebar` node):** a 26px rounded tinted tile with the 22px sprite and a corner status dot; the tooltip carries name + status.
- **Rename dialog (`props.rename` / overlay, 320×184):** "Rename companion" header with an `Esc` hint, a Name `Input` (focused on open, current name pre-selected), the note "Leave empty to reset to Jesomi.", and `Cancel` / `Save` buttons.
- **Idle look per variant** (chosen by the mounting layout's `props.variant`): `cozy` (default) → `sleep.png` with "Cozy nap time 💤" / "Wagging tail 🐾" / "Ready whenever ✨"; `diary` → `bowtie.png` with "Ready to help 🎀" / "You've got this! 🐾" / "Snack break soon? ✨"; `winter` → `muffler.png` with "Watching the snow ❄️" / "Cozy by the window ⛄" / "Warm cocoa break? ☕".

## How it behaves

- **Mood priority: `blocked` > `done` > `working` > idle.** The first non-empty group wins — a `done` agent masks a `working` one (the celebration takes precedence), and the status line carries the group count: `N needs you` / `N done` / `N working` / `N idle` (or `cozy standby` / `snow standby` in winter when no agents exist). Sprites: `blocked` → `confused.png` ("Needs your help!"), `done` → `wave.png` ("All done! ✨"), `working` → `walk.png` ("Casting code magic... ✨"), idle → the variant sprite. The three active moods animate between two frames (`confused-2.png` / `wave-2.png` / `walk-2.png`) every 450 ms via `cx.timer.every`; idle stays on a single frame.
- **Dot colours** are theme tokens — `t.blocked`, `t.done`, `t.working`, `t.accent` for idle — so the widget follows light and dark themes. `blocked`/`working` pulse with a native `.loop("opacity", {from: 0.4, to: 1, period: 1200})`: no timer, no battery cost. The whole widget has zero timers; it re-renders whenever Herdr's live agent data changes.
- **Click:** with agents present it walks a priority queue (blocked, then done, then working) and runs `agent.focus {terminal}` on the next one, wrapping; the sub-line appends the position (`1/3 needs you`). Idle it pets her — cycling the three idle lines (`pet % 3`). Tooltips say which: "Click to focus agent · Right-click to rename" vs "Click to pet <name> · Right-click to rename".
- **Right-click** (card, strip, rail — propagation stopped) or the **hover pencil** opens the rename dialog; the palette entry *Rename Jesomi companion* (`mod.open` for `jesomi-buddy`) opens the same dialog.
- **Rename:** the dialog's `InputState` is created in `init` (never in render), pre-filled with the current name and selected. Enter or `Save` commits `setShared("jesomi.name", trimmed)` — empty or exactly "Jesomi" stores `null`, which every reader treats as the default name. The name lives in Herdr's shared store, so it survives restarts and shows up in every mounted copy immediately (the store write re-renders all). `Esc`/`Cancel` closes without saving; `close()` releases the `InputState`.
- **Narrow detection:** the render reads `layout()` for the node with id `sidebar` and its `size.px` — under 160px the rail form takes over (the sidebar's own fold threshold), default width 268 when the node or size is absent.

## Built from

- `mods/jesomi-buddy/mod.json` — `place: "none"`, `overlay: {width: 320, height: 184}` (the rename-dialog size), palette entry "Rename Jesomi companion" (`mod.open {"name":"jesomi-buddy"}`, search words `jesomi buddy pet puppy companion rename name`).
- `mods/jesomi-buddy/main.js` — `class JesomiBuddy extends View` using `gpui-kit` (`View`, `div`, `image`, `svg`), `gpui-base` (`h_flex`, `v_flex`, `InputState`, `Input`) and `herdr` (`agents`, `checking`, `closeOverlay`, `layout`, `openOverlay`, `props`, `run`, `setShared`, `shared`, `theme`). No cross-mod dependencies: the artwork is vendored, and `withAlpha` (normalises 7- and 9-character hex) plus `findNode` are local helpers.
- `mods/jesomi-buddy/art/` — `sleep.png`, `bowtie.png`, `muffler.png`, `walk.png` + `walk-2.png`, `wave.png` + `wave-2.png`, `confused.png` + `confused-2.png` (sprites; the `-2` files are the second animation frame of their mood) and `square-pen.svg` (vendored from `workspace-chrome` so the pencil icon never depends on a shipped mod).
- Mount points (in the `herdr-jesomi-cozy` / `herdr-jesomi-diary` layout packs and any personal layout): a `sidebar` column block for the card form (`props: {variant: "diary"}` etc.), a panel row for `props: {strip: true}`, or `props: {bare: true}` inside a frosted card.

## Watch out

- **Variants come from props, not config.** `cozy` / `diary` / `winter` are decided by the mounting layout (`props.variant`); there is no settings file, and an unknown variant falls back to the cozy lines/sprite.
- **The rename dialog's 320×184 appears twice** — `mod.json`'s overlay spec and `openRename`'s `openOverlay` call. Change both together.
- **Double right-click quickly stacks two rename dialogs** (no key dedup) — harmless, but don't add a third entry point without thinking about it.
- **The name persists through Herdr's shared store** (`jesomi.name`), not this repo — keep renames there so they survive app updates and show in every copy.
- **Keep it timer-free.** The pulse is a native `.loop`; a polling timer for agent state would redraw the whole window every tick for nothing — `agents()` is live data and re-renders the mod on its own.
- **Three repos vendor this mod byte-identically:** this repo is the source of truth; `herdr-jesomi-cozy` and `herdr-jesomi-diary` ship a copy inside their layout packs, and the installed copy lives at `~/.config/herdr-app/mods/jesomi-buddy/`. After editing here, sync all three (`cp` over; Herdr hot-reloads) — a fix applied only upstream leaves the packs stale.
- `checking()` guards the overlay's focus dance (`input.focus()` + a 200ms `cx.timer.after`); `init`'s rename branch otherwise creates state only.

## Done when

1. `node --check mods/jesomi-buddy/main.js` and `herdr-app check ~/.config/herdr-app/mods/jesomi-buddy` both pass (`herdr-app status` reports no errors).
2. The sidebar card shows the idle sprite with a rotating line; clicking cycles all three lines.
3. Starting an agent flips the widget live: `working` → walk sprite, "Casting code magic... ✨", pulsing working dot; `blocked` → confused sprite, "Needs your help!", pulsing blocked dot; clicking focuses that agent's terminal. A `done` agent shows the wave sprite and "All done! ✨".
4. Right-click (and the hover pencil, and the palette entry) open the 320×184 rename dialog; saving a name persists it across an app restart, shows in every mounted copy, and an empty name resets to "Jesomi".
5. Folding the sidebar under 160px swaps the card for the rail tile; a `strip` mount renders the hearth row; `variant: "diary"` / `"winter"` swap sprite and idle lines.
6. The vendored copies in `herdr-jesomi-cozy` and `herdr-jesomi-diary` are byte-identical to this repo's `mods/jesomi-buddy/` (and the installed copy matches).