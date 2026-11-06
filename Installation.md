# Installation

## From a release (recommended)

1. Download `Dubgefahren-vX.Y.Z-win64.zip` from the [releases page](https://github.com/atze187/dubgefahren/releases).
2. Unzip it. It contains the folder `Dubgefahren.vst3`, the README and the license.
3. Copy the **whole** `Dubgefahren.vst3` folder to
   `C:\Program Files\Common Files\VST3\`
   (Windows asks for administrator rights).
4. Start your DAW and rescan plugins. Dubgefahren appears as an **instrument** (category *Instrument | Synth*).

The binaries are not code-signed. If Windows SmartScreen warns when you open the zip or the
plugin, choose *More info → Run anyway*, or unblock the zip in its file properties before unzipping.

## macOS (experimental)

The macOS build is a universal VST3 (Apple Silicon and Intel, macOS 11 or newer). It is built and
validated automatically on GitHub Actions, but **it has not been tested on real hardware** and it is
**not notarized**. There is no AU version.

1. Download `Dubgefahren-vX.Y.Z-macos.zip` from the [releases page](https://github.com/atze187/dubgefahren/releases) (not every release has one).
2. Unzip it and copy the **whole** `Dubgefahren.vst3` folder to `~/Library/Audio/Plug-Ins/VST3/`.
3. Remove the quarantine flag, otherwise macOS refuses to load the plugin:
   `xattr -cr ~/Library/Audio/Plug-Ins/VST3/Dubgefahren.vst3`
4. Start your DAW and rescan plugins.

The config file is at `~/Library/Audio/Plug-Ins/VST3/Dubgefahren.vst3/Contents/Resources/Dubgefahren.config.json`
(see [[Kits and Configuration]]). If you try it, feedback is very welcome.

## Linux (experimental)

The Linux build is an x86_64 VST3, built on Ubuntu 22.04 (glibc 2.35 or newer). It is built and validated
automatically on GitHub Actions (tests, Steinberg validator, pluginval), but **it has not been tested in a real DAW**.

1. Download `Dubgefahren-vX.Y.Z-linux-x64.zip` from the [releases page](https://github.com/atze187/dubgefahren/releases) (not every release has one).
2. Unzip it and copy the **whole** `Dubgefahren.vst3` folder to `~/.vst3/`.
3. Start your DAW and rescan plugins.

You need a desktop with X11 (or XWayland), ALSA and fontconfig, and a monospace font such as DejaVu Sans Mono,
because the interface uses the system monospace font. The config file is at
`~/.vst3/Dubgefahren.vst3/Contents/Resources/Dubgefahren.config.json` (see [[Kits and Configuration]]); your
settings and pad profiles live in `~/.config/Dubgefahren`. If you try it, feedback is very welcome.

## From source

See [[Building from Source]]. `build.ps1 install` (run in an administrator PowerShell) copies
the freshly built plugin to the VST3 folder.

## Updating

Replace the `Dubgefahren.vst3` folder with the new one. If you customised
`Contents\Resources\Dubgefahren.config.json` (see [[Kits and Configuration]]), keep a copy of it
first — or install with `build.ps1 install`, which never overwrites an existing config.

Your DAW projects keep all settings: the plugin state carries a version number and newer
versions load older states.

## Uninstalling

Delete `C:\Program Files\Common Files\VST3\Dubgefahren.vst3`.
Your kits stay in `Documents\Dubgefahren\Kits` (or your configured kit folder).
