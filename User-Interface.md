# User Interface

This page explains each area of the plugin window. The labels shown on the controls are listed in
[[Slot Parameters]], [[Effects]] and [[Performance Controls]].

![Edit view](images/edit-view.png)

The *Edit* view above shows everything; the *Live* button switches to the compact view with the pads, the
effects and the performance controls:

![Live view](images/live-view.png)

The interface is a flat control panel in a monospace font with upper-case labels (the system monospace font,
so the exact look differs slightly between Windows and macOS). Every parameter is a **segment slider**: a bar
of small segments that fills as the value rises, with the value in an amber LCD field next to it. Bipolar
values (pan, tune) fill from the centre. Parameters with a fixed set of choices are flat drop-down menus,
switches are small check boxes.

## Header

| Control | Meaning |
|---|---|
| **CPU** | Load meter of the plugin, shown as a small LCD field. |
| **Editor follows focus** | When on, the slot editor jumps to the slot you last played. Turn it off to keep editing one slot while you play others. Saved with your project. |
| **Kit ▾** | Kit menu: *Load Factory Kit*, *New Empty Kit* or any `.dgkit` file in your kit folder. |
| **Settings** | Opens the settings window: pad profiles, MIDI learn, pad grid orientation and the kit folder (see [Settings window](#settings-window) and [[MIDI and Host Integration]]). |
| **Import / Export** | Load a kit from any file / save the current 16 slots to a file (samples are copied along when exporting to a new kit). |
| **Advanced ► / ▼** | Edit view only: shows or hides the Advanced strip (Drive, Delay details, Phaser, Reverb). |
| **Edit / Live** | Switches between the full Edit view and the compact Live view. The choice is saved with the project. |
| **PANIC** | Stops all sounds immediately (5 ms fade), including latched ones. Effect tails ring out. |

## Pad grid

The 16 pads are laid out like a 4×4 pad controller. By default **pad 1 (note 36) is bottom left** and pad 16
top right; *Settings → MIDI* can put pad 1 at the top left instead (for example for the Intech Grid BU16).

Pads are flat tiles: the pad number sits in the top left corner, the name (up to two lines) in the middle, and a
colour bar runs along the bottom edge.

- A pad fills completely with its colour while its sound plays.
- A **latched** pad shows a light dot with a dark ring in its top right corner.
- The **focus** slot (the one the performance controls act on) has a blue frame.
- The slot currently shown in the editor has a light frame.
- An **empty** pad is dark, without colour bar; click it to choose a sound source (*Synth* or a sample).
- A pad whose sample file is missing shows an orange name and a warning mark.

**Left-click and hold** a pad to select it and hear it (it plays like Gate mode for as long as you hold,
whatever its trigger mode). **Right-click** a pad for:

- *Copy*: copy the slot's sound, name and colour
- *Paste*: paste into this slot
- *Reset to Factory Default*: reset this slot to its factory siren
- *Rename*: rename the slot (max. 32 characters)
- *Clear Slot*: make the slot empty (its colour goes back to green)
- *Colour*: give the pad one of eight colours (see below)

### Pad colours

Pads with a sound source can be coloured to mark groups of sounds — a group is simply several pads with the
same colour. Choose from **Green** (default), **Turquoise**, **Blue**, **Violet**, **Pink**, **Red**, **Orange** and
**Yellow** via right-click → *Colour*; the current colour is ticked. Empty pads cannot be coloured.

- At rest the colour shows as a bar along the bottom of the pad; while the pad plays, the whole tile fills
  with its colour, and the text switches to a dark shade of the same colour.
- The waveform of a sample slot is drawn in the slot colour.
- *Copy*/*Paste* carries the colour; *Clear Slot* and *Reset to Factory Default* set it back to green;
  replacing a sample keeps it.
- Colours are saved in the project and in kits. They are not host parameters, so they cannot be automated.

## Slot editor

Shows all parameters of the selected slot. For a Synth slot they are grouped in four rows (OSC/AMP, LFO,
SWEEP/TRIG, MIX); for a Sample slot the editor shows a waveform strip with the markers S, L and E and the rows
SAMPLE/AMP, LOOP/TRIG and MIX. An empty slot shows a hint to click the pad.
Drag a slider sideways to change it. Dragging is relative, so a click does not make the value jump; the mouse
wheel and fine-adjust modifiers work as before, and a double-click resets the value to its default.
See [[Slot Parameters]] and [[Samples]].

![Edit view with a sample slot and the Advanced strip](images/edit-view-sample-advanced.png)

## Effects bar and performance bar

See [[Effects]] and [[Performance Controls]].

## Scaling

Drag the bottom-right corner to resize the window between 75 % and 200 %. The aspect ratio is fixed;
the size is saved with your project. The Edit view is 1200 × 656 at 100 % (1200 × 776 with the Advanced strip
open), the Live view 880 × 460. The sliders made the Edit view slightly taller than before, so a size saved by
an older version opens a little bigger.

## Settings window

The **Settings** button opens a window with two tabs. It is modal: audio and MIDI keep playing, but the
plugin window waits until you close it. Everything takes effect immediately and is stored per user.

- **MIDI**: pick a pad profile, assign pad notes by MIDI learn, flip the pad grid. See [[MIDI and Host Integration]].
- **Kits**: change, open or reset the kit folder. See [[Kits and Configuration]].

![Settings, MIDI tab](images/settings-midi.png)
