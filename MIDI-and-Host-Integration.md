# MIDI and Host Integration

## MIDI input

| Message | Effect |
|---|---|
| Note on for a pad's note (any channel) | Triggers that pad's slot |
| Note off for those notes, or note on with velocity 0 | Note off for that slot (Gate mode) |
| Anything else (other notes, CC, pitch bend, SysEx, …) | Ignored |

Velocity is ignored. The plugin produces no MIDI output.

By default the 16 pads answer to notes **36–51** (pad 1 = note 36, bottom left), which is where most 4×4 pad
controllers and DAW drum-pad layouts start. Some DAWs call note 36 "C1", others "C2".

## Pad mapping, MIDI learn and profiles

Each of the 16 pads has its own MIDI note. By default pad 1 is note 36, pad 2 is 37 and so on, with pad 1 at the
bottom left of the pad grid. Change this in **Settings → MIDI**:

![Settings, MIDI tab](images/settings-midi.png)

**MIDI learn:** click a pad in the grid (it shows *PRESS…*), then press a pad on your controller or a key on
your keyboard. Choose the next pad by hand; there is no auto-advance. Clicking the pad again or pressing Esc
cancels. If the note already belongs to another pad, it moves to the pad you are learning and that pad becomes
unassigned. Every assignment is saved at once.

**Pad 1 at top left:** only changes how the grid is drawn, so it matches your controller (default: bottom left).

**Profiles:** the assignment lives in a profile. *Default* is always there and cannot be renamed or deleted.
*New* creates a profile (a copy of *Default*), *Rename* and *Delete* work on the selected one. A plugin cannot
tell which controller is connected, so you pick the profile yourself. Profiles are plain JSON files in
`%APPDATA%\Dubgefahren\Profiles` (macOS: `~/Library/Application Support/Dubgefahren/Profiles`); *Open profile
folder* shows the folder:

```json
{ "padOrigin": "topLeft", "notes": [32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47] }
```

`null` in `notes` leaves a pad without a note. To share a profile with a colleague who has the same controller,
send them the file and have them drop it into their profile folder; it shows up in the list the next time they
open the tab. The settings are stored per user in `%APPDATA%\Dubgefahren\settings.json` and apply to every
project and instance (they are not part of a project or a kit). Settings written by older versions (*Pad 1
note*, *Pad 1 at top left*) become the *Default* profile on the first start.

**Intech Grid BU16:** it sends its buttons row by row from the top left, starting at note 32. Create a profile
with notes 32–47 and *Pad 1 at top left* (or learn the 16 pads one by one), and the grid matches the controller.

## Controlling parameters

Everything is a regular, automatable VST3 parameter; MIDI learn exists only for the pad notes, not for
parameters. Use your DAW's MIDI mapping or automation for those. The 23 global parameters come first in the
parameter list, so they are easy to find:

| Group | Parameters (as shown in the host) |
|---|---|
| Effects | Drive, Filter Cutoff, Filter Resonance, Filter Type, Delay Time, Delay Feedback, Delay Tone, Delay Wow, Delay Mix, Reverb Decay, Reverb Tone, Reverb Mix, Phaser Rate, Phaser Depth, Phaser Mix, Master |
| Performance | Perf Pitch, Perf Rate, Perf Depth, Perf Sweep, Perf Target, Latch on Stop, Panic |
| Slots | S01 Wave … S16 Loop X-Fade (16 slots × 25 parameters, plus one *Source* per slot that is not automatable) |

In total the plugin exposes 439 parameters.

A practical live layout with a pad controller plus a knob/encoder/button controller:

- **16 pads** → notes 36–51 (or your own mapping)
- **Knobs** → the effect parameters you ride most (delay feedback and mix, filter cutoff, phaser mix, …)
- **Endless encoders** → the four *Perf* controls (their centre is neutral)
- **Buttons** → *Perf Target* (focus/all), *Panic* (momentary: 127 on press, 0 on release), *Latch on Stop*

## Tempo and transport

- Tempo comes from the host and drives the synced LFO rates and all delay times (120 BPM if the host
  sends none).
- When the host transport goes from playing to stopped, the *Latch on Stop* setting is applied once;
  see [[Trigger Modes and Choke]].

## Audio

- Stereo output, no audio input.
- Any sample rate and buffer size; all timing (events, one-shots) is sample-accurate.
- The plugin reports a 10 s tail so hosts don't cut off delay and reverb tails.

## State

The whole state (parameters, slot names, sample references, UI settings) is saved in your project and in host
presets. It is versioned, so projects keep loading with newer plugin versions; parameters a project does not
know yet (for example the phaser) simply start at their defaults.
