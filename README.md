# Hunter

A terminal UI (TUI) Bloodborne data browser written in Blood Lang (v0.0.26). Browse weapons, firearms, armor, items, blood gems, Caryll runes, and bosses with arrow-key navigation.

## Features

- TUI interface built with `pkg/tui` (retained-mode terminal UI)
- Arrow keys (`↑`/`↓`) navigate between categories and items
- `Enter` selects a category or item
- `q` quits
- Gothic-inspired dark aesthetic with weathered parchment and tarnished metal textures

## Build

```powershell
# Set up the Windows SDK / MSVC environment (required for native linking via pkg/tui → pkg/ui)
$env:LIB = "C:\Program Files (x86)\Windows Kits\10\Lib\10.0.18362.0\um\x64;C:\Program Files (x86)\Windows Kits\10\Lib\10.0.18362.0\ucrt\x64;C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.44.35207\lib\x64"
$env:INCLUDE = "C:\Program Files (x86)\Windows Kits\10\Include\10.0.18362.0\ucrt;C:\Program Files (x86)\Windows Kits\10\Include\10.0.18362.0\shared;C:\Program Files (x86)\Windows Kits\10\Include\10.0.18362.0\um;C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Tools\MSVC\14.44.35207\include"
$env:PATH = "C:\Users\James\.blood\bin;C:\Program Files\LLVM\bin;" + $env:PATH

blood check
blood test
blood build hunter.main -o hunter.exe
```

## Run

```powershell
.\hunter.exe
```

Use `↑`/`↓` to navigate, `Enter` to select, `q` to quit.

## Project structure

```
hunter/
  package.blood      # Package manifest (tui, terminal deps)
  main.blood         # TUI entry point, state machine, views, input
  src/data.blood     # Bloodborne data models & sample data
  hunter.exe         # Built binary
```

## License

See `LICENSE` (included from the Blood Lang distribution).
