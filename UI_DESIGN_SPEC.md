# Hunter UI Design Specification

**Project:** Bloodborne TUI data browser (Blood Lang v0.0.26)
**Platform:** `pkg/tui` retained-mode terminal UI (80x24 clamped, monospace grid)
**Theme:** `tui.Theme.dark(depth)` (dark Victorian atmosphere)

---

## 1. Implementation Overview

The UI is built entirely with `pkg/tui`. There is no external graphics library — the entire interface renders to a monospace terminal grid using ANSI escape codes and box-drawing characters.

**Core components:**

| Component | Role |
|---|---|
| `tui.Runtime<Msg>` | Retained mode runtime holding View, layout, focus, grid, encoder |
| `tui.View<Msg>` | Builder for declared nodes (panels, text, buttons) |
| `tui.RunConfig` | Runtime config (alt_screen, title, mouse, kitty, probes) |
| `tui.run(...)` | Host I/O loop: draw/update/on_key callbacks over `Runtime` |
| `tui.kit.button()` | Focusable button widget; click sends attached `Msg` |
| `tui.FocusState` | Arrow-key focus traversal between buttons |

**Message flow:**

1. User presses `↑`/`↓` → `tui.FocusState` moves focus between buttons automatically
2. User presses `Enter` → focused button's `on_click` sends its `Msg` to `update()`
3. `update()` transitions `AppState` (Dashboard → List → Detail) and returns `tui.Action`
4. `draw()` re-renders the current screen via `tui.View<Msg>`
5. `on_key()` handles `q` → `.Quit`; all other keys pass through to `tui`'s focus system

---

## 2. Color Palette

Colors are terminal-approximated. `pkg/tui` resolves `ui.tokens.Theme` to the terminal's color depth; we anchor to `.Dark` mode via `tui.Theme.dark(depth).mode`. No `ui.tokens` direct dependency (authority conflict) — theme is resolved through `tui.Theme`.

| Name | Role | Usage |
|---|---|---|
| Base | Primary panel background | `pkg/tui` default dark background |
| Raised | Focused/selected surfaces | Focused buttons, selected list items |
| Sunken | Deep background / void | App background |
| Accent | Blood red for titles, highlights | App title text |
| Quiet | Secondary text, dim labels | Help text hints |
| Text | Primary text | Button labels, category names |

---

## 3. Component Library (via `pkg/tui` + `tui.kit`)

### Panel (`v.col(tui.Box {...})`)
All screens wrap content in a `v.col(tui.Box { padding: .all(1) })` container. Padding is 1 cell on all sides.

### Button (`v.button(key, label, msg)`)
Focusable `tui.kit` button. `tui.FocusState` handles `↑`/`↓` focus traversal between all buttons in scope automatically. `Enter` on a focused button invokes its `on_click` handler, sending the attached `Msg` to `update()`.

- **Default:** `tui` default button style
- **Focused:** `tui` focused button style (highlighted background)
- **Label:** Plain text, left-aligned within button width

### Text (`v.text(str, style)`)
Plain text line. Styles: `.{ bold: true }` for titles, `.{ dim: true }` for hints.

---

## 4. Layout System

### Grid
- Base: 80 columns x 24 rows (clamps to terminal bounds via `Runtime.new`)
- `tui.RunConfig { title: "Hunter" }` with `alt_screen: true` (default) for full-screen TUI feel

### Screen templates

**Dashboard:**
```
Hunter - Bloodborne Data Browser

Select a category:

[ Weapons   ] [ Firearms  ]
[ Armor     ] [ Items     ]
[ Blood Gems] [ Caryll Runes]
[ Bosses    ]

Up/Down: navigate  |  Enter: select  |  q: quit
```

**List:**
```
Weapons

> Hunter Pistol
  Saw Cleaver
  Threaded Cane
  ...

Up/Down: navigate  |  Enter: view  |  q: quit
```

**Detail:**
```
Hunter Pistol

Category: Weapons

Up/Down: navigate  |  Enter: back  |  q: quit
```

---

## 5. Interaction Model

| Key | Action | Context |
|---|---|---|
| `↑`/`↓` | Move focus between buttons | All screens |
| `Enter` | Activate focused button | All screens |
| `q` | Quit app | All screens |

`Esc` is not separately handled — `tui.FocusState` routes navigation keys to buttons, and `Enter` activates them. A `Back` button appears on List and Detail screens.

---

## 6. Implementation Notes for Blood Lang / `pkg/tui`

- `package.blood`: `deps: [Dep { name: "tui", source: .Blood, caps: [.Env], allow_ffi: true }, Dep { name: "terminal", source: .Blood, caps: [.Env], allow_ffi: true }]`
- `main()` requires `needs { std.sys.Env }` for `terminal.caps_from_env()` and provides `{ terminal.HostSys, terminal.TermWakeCtlSys, std.os.Libc, std.os.ExitCleanup }`
- `tui.Runtime.new<Msg>(80, 24, theme_mode, terminal.caps_from_env(), config)`
- `tui.run(mut rt, mut state, config, wake, inbox, draw, update, on_key)` where `on_key: (terminal.Event, channel) -> tui.Action`
- `tui.matches_chord(tui.chord('q', 0), ev)` for quit detection
- Focus traversal is automatic via `tui.kit.button()` — no manual `↑`/`↓` handling needed
- No direct `ui.tokens` dependency (authority conflict); resolve theme through `tui.Theme.dark(depth).mode`

---

## 7. Accessibility & Usability

- **Color independence:** All meaning conveyed by position and text labels (no color-only signaling)
- **Keyboard-only:** Full operation via `↑`/`↓`/`Enter`/`q` — no mouse required
- **Reduced motion:** No animations — instant screen transitions
- **Screen reader:** `pkg/tui` `capture_text()` exposes grid as text for headless testing
- **Compact:** Fixed-height rows, no wrapping, text-only content
