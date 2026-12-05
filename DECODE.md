# drc-Azarhar

A fork of [Azahar](https://github.com/azahar-emu/azahar) with a built-in single-screen
layout (DekodeUI) for **Digimon World Re:Digitize Decode**, English fan-translated build.

## Status

- **Milestone 1:** the DekodeUI v0.5 layout is built in (v0.6 went black after the notice screen; see `src/decode/decode_layer.h`). No `code.ips` mod is needed.
  - It turns on only for Decode (title ID `00040000000AFC00`), and only when the game code
    matches the English-patched build (code.bin md5 `55832ef7c8a3baa31c7924913851e62a`).
  - Any other build of the game runs unchanged, and the log says why.
- **Next:** move the layout into C++ hooks, remove the blue bottom-screen backgrounds at the
  GPU level, then a seamless layout and button controls in place of touch.

## Using it

1. Remove the old DekodeUI `code.ips` from `load/mods/00040000000AFC00/exefs/`.
2. Set **View → Screen Layout → Single Screen**.
3. L+R switches between the single-screen layout and the normal two screens.

Builds: the **Actions** tab, latest `citra-build` run. Windows is the `msvc` artifact,
Steam Deck/Linux is the `appimage` artifact.
