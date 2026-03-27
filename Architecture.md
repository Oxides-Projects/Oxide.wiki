# 9. Architecture

This chapter gives a project-level overview of how Oxide is organized.

## Main modules

Important modules include:

- `src/main.rs`: entry point, splash bootstrap, main window setup, single-instance guard
- `src/app.rs`: root application state and frame loop
- `src/cpu.rs`: CHIP-8 core execution logic
- `src/display.rs`: framebuffer state
- `src/keypad.rs`: keypad abstraction
- `src/audio.rs`: rodio-based buzzer backend
- `src/gamepad.rs`: controller polling
- `src/i18n.rs`: UI localization loading
- `src/debug.rs`: debug stdout logging
- `src/types.rs`: enums and config models
- `src/ui/`: all visible UI modules

## Root object: `Oxide`

`Oxide` is the central application struct.

It owns:

- CPU
- Display
- Keypad
- Audio engine
- ROM data/path
- settings state
- splash state
- detached window state
- debug terminal buffers
- save-state metadata and snapshots

## Frame loop

Every frame, `Oxide::update()` coordinates:

- splash rendering when active
- file opening requests
- viewport synchronization
- shortcuts
- input state update
- emulation stepping
- timer ticking
- audio state
- logging
- theme application
- UI rendering

## Detached viewports

Oxide uses:

- root main viewport
- detached settings viewport
- detached debug terminal viewport

## Data flow philosophy

The project is structured around these principles:

- keep emulation logic separated from UI rendering
- keep user settings separate from runtime-only state
- keep save-state persistence separate from settings persistence
- keep debug localization separate from UI localization
- support debugging and ROM testing without polluting the core CPU logic

## Technical docs in the repo

For more detailed information, see:

- `docs/ARCHITECTURE.md`
- `docs/CPU_EMULATION.md`
- `docs/SAVE_STATES.md`
- `docs/UI_SETTINGS.md`
- `docs/DEVELOPMENT.md`
- `docs/DEBUG_LOGGING.md`
