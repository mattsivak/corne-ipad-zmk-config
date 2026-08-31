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
- Support Matthew's laptop workflow while using the iPad as a terminal/SSH device:
  - tmux prefix `C-f`
  - macros for `C-f s`, `C-f w`, `C-f e`, `C-f u`, and `C-f q`
- Keep Bluetooth management explicit for iPad/Mac/phone profiles.

## Layer overview

| Layer | Name | Purpose |
|---:|---|---|
| 0 | Base | Voyager-like Corne typing layer |
| 1 | Num | numbers and basic arrows |
| 2 | Sym | symbols, brackets, function keys, keypad-ish numbers |
| 3 | Nav | arrows, media, word/line navigation |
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

## iPad layer highlights

- `GLOBE` key is available directly.
- `H/J/K/L`-area keeps the same spatial feel as yabai/tmux:
  - previous app
  - Home
  - App Switcher
  - next app
- tmux helpers match Matthew's laptop `.tmux.conf` prefix `C-f`:
  - `tmux_prefix`
  - `tmux_sessions` = `C-f s`
  - `tmux_tx` = `C-f w`
  - `tmux_worktree` = `C-f e`
  - `tmux_harpoon` = `C-f u`
  - `tmux_claude` = `C-f q`

## Notes

ZMK has a `GLOBE` keycode for Apple Globe / AC Next Keyboard Layout Select. This is different from the QMK/Voyager situation, where Caps Lock remapping is often needed.

This repo intentionally does not change the ZSA Voyager main layer. The Voyager can later have sublayers adjusted to mirror this iPad layer if desired.
