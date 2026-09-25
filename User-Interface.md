# User Interface

The interface labels are in German. This page explains each area; the English meaning of every
label is listed in [[Slot Parameters]], [[Effects]] and [[Performance Controls]].

```
┌──────────────────────────────────────────────────────────────────────┐
│ DUBGEFAHREN   [Editor folgt Fokus]  Kit ▾  Import  Export     PANIC  │
├──────────────────────┬───────────────────────────────────────────────┤
│  13   14   15   16   │ Slot 6 · Zap                      Umbenennen  │
│   9   10   11   12   │ OSZ/AMP   Welle  Tonhöhe  Pulsbreite  Attack  Release │
│   5    6    7    8   │ LFO       Form  Rate  Sync  Sync-Rate  Tiefe  │
│   1    2    3    4   │ SWEEP/TRIG Betrag  Zeit  Modus  Länge  Choke  │
│                      │ MIX       Lautstärke  Pan  FX-Send            │
├──────────────────────┴───────────────────────────────────────────────┤
│ DRIVE │ FILTER │ DELAY                │ HALL          │ MASTER       │
├──────────────────────────────────────────────────────────────────────┤
│ PERFORMANCE  Pitch  Rate  Tiefe  Sweep   Ziel   Latch bei Stopp      │
└──────────────────────────────────────────────────────────────────────┘
```

## Header

| Control | Meaning |
|---|---|
| **Editor folgt Fokus** | *Editor follows focus.* When on, the slot editor jumps to the slot you last played. Turn it off to keep editing one slot while you play others. Saved with your project. |
| **Kit ▾** | Kit menu: load the factory kit ("Werks-Kit") or any `.dgkit` file in your kit folder. |
| **Import / Export** | Load a kit from any file / save the current 16 sirens to a file. |
| **PANIC** | Stops all sirens immediately (5 ms fade), including latched ones. Effect tails ring out. |

## Pad grid

The 16 pads are laid out like a 4×4 pad controller: **pad 1 (note 36) is bottom left**, pad 16 top right.

- A pad glows green while its siren plays.
- A blue dot means the siren is **latched**.
- An amber outline marks the **focus** slot (the one the performance controls act on).
- A thicker outline marks the slot currently shown in the editor.

**Left-click and hold** a pad to select it and hear it (it plays like Gate mode for as long as you hold,
whatever its trigger mode). **Right-click** a pad for:

- *Kopieren* — copy the slot's sound and name
- *Einfügen* — paste into this slot
- *Auf Werkseinstellung zurücksetzen* — reset this slot to its factory preset
- *Umbenennen* — rename the slot (max. 32 characters)

## Slot editor

Shows all parameters of the selected slot, grouped in rows (oscillator & amp, LFO, sweep & trigger, mix).
Drag knobs up/down or sideways; double-click resets to the default. See [[Slot Parameters]].

## Effects bar and performance bar

See [[Effects]] and [[Performance Controls]].

## Scaling

Drag the bottom-right corner to resize the window between 75 % and 200 %. The aspect ratio is fixed;
the size is saved with your project.
