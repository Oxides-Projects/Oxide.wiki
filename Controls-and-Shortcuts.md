# 4. Controls and Shortcuts

Oxide supports multiple input sources and configurable shortcut bindings.

## CHIP-8 keypad mapping

The CHIP-8 virtual keypad contains 16 keys.

Oxide lets you map them to:

- keyboard keys
- mouse buttons

Bindings are configured from:

`Settings -> Controls`

## Gamepad support

Oxide supports gamepad input through `gilrs`.

Gamepad state is polled and merged into the final keypad state consumed by the CPU.

## Input merge model

The CPU does not read raw keyboard input directly.

Instead, Oxide builds a merged keypad view from:

- keyboard state
- mouse button bindings
- gamepad state
- debug terminal virtual keypad state

This gives the emulator a single normalized keypad state.

## Global shortcuts

Shortcuts are configured from:

`Settings -> Shortcuts`

Common actions include:

- load game
- pause / resume
- reset
- stop
- fullscreen
- save state slots
- load state slots

## Default shortcut examples

Defaults currently include:

- `O`: load game
- `P`: pause / resume
- `R`: reset
- `Esc`: stop
- `F11`: fullscreen
- `F1-F3`: save state
- `F5-F7`: load state

## Binding workflow

For keypad bindings:

1. Open the Controls tab
2. Click a CHIP-8 key cell
3. Press a keyboard key or mouse button
4. The temporary binding is updated
5. Apply or cancel through the settings footer

This uses the same deferred settings model as the rest of the app.
