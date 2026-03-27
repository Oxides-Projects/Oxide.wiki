# 11. Troubleshooting

This chapter lists common issues and where to start investigating them.

## ROM does not load

Check:

- file extension is supported (`.ch8`, `.rom`, `.bin`)
- the ROM file is valid
- you are loading from the expected path

Use the Debug Terminal to confirm runtime status and logs.

## No sound

Check:

- sound is enabled in Settings
- volume is above `0`
- the platform audio output is available
- `sound_timer` is actually being triggered by the ROM

The Debug Terminal and stdout debug logs can also reveal audio init failures.

## Save state not found

Check:

- a ROM is loaded
- the ROM hash/name corresponds to the existing `savestates/` directory
- the slot has already been saved

Oxide keeps save states per ROM, not globally.

## Theme looks inconsistent

If the issue appears only under Kiwano:

- check top bar menus
- check popup states
- compare settings viewport behavior vs main window behavior

Theme issues are often visual-state mismatches between hovered/open/selected widget states.

## Encoding / mojibake issues

Check:

- files are UTF-8 encoded
- terminal/editor is UTF-8 capable
- PowerShell 7 is used on Windows when possible

The repository already includes encoding guardrails, but local environment still matters.

## Debug terminal does not appear

Check:

- `Debug -> Debug settings` / terminal toggle state
- focus and viewport state
- whether the terminal was closed manually

## Fullscreen or window behavior seems odd

Check:

- current `video_scale`
- fullscreen vs maximized state
- whether the app is in splash mode or normal mode

The root viewport is actively synchronized during runtime, so temporary window adjustments can be expected.
