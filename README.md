# Corne iPad ZMK Config

Matthew's iPad-focused wireless Corne layout, based on the existing `mattsivak/corne-wireless-zmk-config` but kept in a separate repo so the desktop/laptop layouts stay safe.

## Design goals

- Keep the Corne base layer close to Matthew's ZSA Voyager muscle memory:
  - QWERTY base
  - home-row mods on `A/S/D/F` and `J/K/L/;`
  - left-side `Meh`/`Hyper`-style outer keys
  - `Ctrl+F` reachable for tmux prefix use
- Make iPadOS feel native:
  - real ZMK `GLOBE` key on the iPad layer
  - one-tap macros for Home, App Switcher, previous/next app, Quick Note, Control Center, Notification Center, App Library, Slide Over, and tile left/right
  - shortcuts are placed as a mnemonic overlay, not as a totally different layout
- Support Matthew's laptop workflow while using the iPad as a terminal/SSH device:
  - tmux prefix `C-f`
  - `F` on the iPad layer sends the tmux prefix; after that, press the same tmux binding key as on the laptop (`s`, `w`, `e`, `u`, `q`, etc.)
- Keep Bluetooth management explicit for iPad/Mac/phone profiles.

## Layer overview

| Layer | Name | Purpose |
|---:|---|---|
| 0 | Base | Voyager-like Corne typing layer |
| 1 | Num | numbers and basic arrows |
| 2 | Sym | function keys; right-hand block is intentionally clean except F7-F12 |
| 3 | Nav | arrows, media, word/line navigation; Shift + volume keys = brightness |
| 4 | BT | Bluetooth profile select/clear/disconnect |
| 5 | iPad | iPadOS Globe shortcuts and tmux helpers |

## Important thumb behavior

The rightmost thumb key on the base layer is now:

```dts
&mo 5
```

Hold it to access the iPad layer.

The leftmost thumb remains Bluetooth management:

```dts
&mo 4
```

## iPad layer philosophy

This layer is deliberately **not** a new keyboard. Hold the rightmost thumb key and press familiar keys:

| iPad layer key | Action | Why it is here |
|---|---|---|
| `Globe` position | direct Globe key | iPad-native modifier |
| `Q` | Quick Note | iPadOS shortcut is `Globe+Q` |
| `A` | App Library | iPadOS shortcut is `Shift+Globe+A` |
| `S` | Siri | iPadOS shortcut is `Globe+S` |
| `H` | Home | iPadOS shortcut is `Globe+H` |
| `J/K/L` area | previous app / app switcher / next app | keeps the same navigation hand feel as tmux/yabai |
| `N` | Notification Center | iPadOS shortcut is `Globe+N` |
| `Z/X/C/V/A` | undo/cut/copy/paste/select-all | standard Command editing muscle memory |
| `F` | tmux prefix `C-f` | matches Matthew's laptop `.tmux.conf` |
| `,` / `.` | word left / word right | text editing on iPad |
| `;` / `/` area | tile left / tile right / Control Center | less frequent iPad system actions |

## iPad layer highlights

- `GLOBE` key is available directly.
- `H/J/K/L`-area keeps the same spatial feel as yabai/tmux without replacing the base layer.
- tmux stays close to the laptop setup: use the `F` key on this layer for prefix `C-f`, then normal tmux bindings.

## Notes

ZMK has a `GLOBE` keycode for Apple Globe / AC Next Keyboard Layout Select. This is different from the QMK/Voyager situation, where Caps Lock remapping is often needed.

This repo intentionally does not change the ZSA Voyager main layer. The Voyager can later have sublayers adjusted to mirror this iPad layer if desired.
