# Kits and Configuration

## What gets saved where

| What | Where | Contains |
|---|---|---|
| **Project state** | Inside your DAW project/preset, automatically | All 308 parameters, slot names, UI scale, "Editor folgt Fokus" |
| **Kit file** (`.dgkit`) | Anywhere you like; the kit folder by default | The 16 slots (names + slot parameters) — **no effects** |

Because kits don't contain effect settings, loading a kit swaps your sirens but keeps your current
delay, reverb and filter setup.

## Kit menu, import, export

- **Kit ▾ → Werks-Kit laden** — load the built-in [[Factory Kit]].
- **Kit ▾ → *name*** — every `.dgkit` file in the kit folder is listed; click to load.
- **Import** — pick a `.dgkit` file anywhere on disk.
- **Export** — save the current 16 sirens as a `.dgkit` file (default: the kit folder).

Invalid or foreign files are rejected with an error message; your current sirens stay untouched.

## Kit folder

Default: `Documents\Dubgefahren\Kits` (created automatically).

To use another folder, edit the config file inside the installed plugin:

`C:\Program Files\Common Files\VST3\Dubgefahren.vst3\Contents\Resources\Dubgefahren.config.json`

```json
{ "kitFolder": "D:\\Music\\Dubgefahren\\Kits" }
```

- Open your editor **as administrator** — the file lives under *Program Files*.
- Backslashes must be doubled in JSON.
- Environment variables are expanded, e.g. `"%USERPROFILE%\\Music\\Dubgefahren"`.
- The file is read once when the plugin loads; restart your DAW (or reload the plugin) after editing.
- If the file is missing, empty or invalid, or the folder doesn't exist, the default folder is used.
  For an invalid config the plugin shows a notice when you open the kit menu, import or export.
- `build.ps1 install` never overwrites an existing config.

## The `.dgkit` format

Plain JSON, easy to diff or generate:

```json
{
  "format": "dubgefahren-kit",
  "version": 1,
  "slots": [
    { "name": "Classic",
      "params": { "wave": 3, "pw": 0.5, "pitch": 600, "lfoShape": 0, "lfoRate": 4,
                  "lfoSync": 0, "lfoSyncDiv": 4, "lfoDepth": 7, "sweepAmt": 0, "sweepTime": 0.5,
                  "attack": 0.005, "release": 0.4, "trigMode": 0, "oneShot": 1, "choke": 0,
                  "vol": -9, "pan": 0, "send": 0.4 } }
    // … exactly 16 slots
  ]
}
```

- Choice parameters are stored as indices (e.g. `wave`: 0 sine, 1 triangle, 2 saw, 3 square;
  `trigMode`: 0 gate, 1 latch, 2 one-shot; `choke`: 0 none, 1–4).
- Missing keys fall back to defaults, unknown keys are ignored, out-of-range values are clamped.
- Files from a newer format version, with ≠ 16 slots, or larger than 1 MB are rejected.
- Names are UTF-8 (umlauts are fine), max. 32 characters.
