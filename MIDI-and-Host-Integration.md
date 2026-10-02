# MIDI and Host Integration

## MIDI input

| Message | Effect |
|---|---|
| Note on, pad 1 note … pad 1 note + 15 (any channel) | Triggers slot 1–16 |
| Note off for those notes, or note on with velocity 0 | Note off for that slot (Gate mode) |
| Anything else (other notes, CC, pitch bend, SysEx, …) | Ignored |

Velocity is ignored. The plugin produces no MIDI output.

By default the 16 pads answer to notes **36–51** (pad 1 = note 36, bottom left), which is where most 4×4 pad
controllers and DAW drum-pad layouts start. Some DAWs call note 36 "C1", others "C2".

## Pad mapping (MIDI menu)

The **MIDI ▾** menu in the plugin header changes the mapping:

- **Pad 1 note:** the MIDI note of the first pad; the other 15 pads follow on consecutive notes.
- **Pad 1 at top left:** flips the pad grid so that pad 1 is at the top left (default: bottom left).

The setting is stored per user in `%APPDATA%\Dubgefahren\settings.json` and applies to every project and
instance (it is not part of a project or a kit).

**Intech Grid BU16:** it sends its buttons row by row from the top left, starting at note 32. Set *Pad 1 note*
to 32 and enable *Pad 1 at top left*, and the grid matches the controller.

## Controlling parameters

Everything is a regular, automatable VST3 parameter; there is no internal MIDI learn.
Use your DAW's MIDI mapping or automation instead. The 23 global parameters come first in the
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
