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
