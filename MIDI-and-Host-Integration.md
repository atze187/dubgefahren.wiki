# MIDI and Host Integration

## MIDI input

| Message | Effect |
|---|---|
| Note on 36–51 (any channel) | Triggers slot 1–16 |
| Note off 36–51, or note on with velocity 0 | Note off for that slot (Gate mode) |
| Anything else (other notes, CC, pitch bend, SysEx, …) | Ignored |

Velocity is ignored. The plugin produces no MIDI output.

Most 4×4 pad controllers and DAW drum-pad layouts start at note 36, so the pads map 1:1 —
pad 1 bottom left. Some DAWs call note 36 "C1", others "C2".

## Controlling parameters

Everything is a regular, automatable VST3 parameter — there is no internal MIDI learn.
Use your DAW's MIDI mapping or automation instead. The 20 global parameters come first in the
parameter list, so they are easy to find:

| Group | Parameters (as shown in the host) |
|---|---|
| Effects | Drive, Filter Cutoff, Filter Resonanz, Filter Typ, Delay Zeit, Delay Feedback, Delay Tone, Delay Wow, Delay Mix, Hall Decay, Hall Tone, Hall Mix, Master |
| Performance | Perf Pitch, Perf Rate, Perf Tiefe, Perf Sweep, Perf Ziel, Latch bei Stopp, Panic |
| Slots | S01 Welle … S16 FX-Send (16 × 18) |

A practical live layout with a pad controller plus a knob/encoder/button controller:

- **16 pads** → notes 36–51
- **Knobs** → the 13 effect parameters
- **Endless encoders** → the four *Perf* controls (their centre is neutral)
- **Buttons** → *Perf Ziel* (focus/all), *Panic* (momentary: 127 on press, 0 on release), *Latch bei Stopp*

## Tempo and transport

- Tempo comes from the host and drives the synced LFO rates and all delay times (120 BPM if the host
  sends none).
- When the host transport goes from playing to stopped, the *Latch bei Stopp* setting is applied once
  — see [[Trigger Modes and Choke]].

## Audio

- Stereo output, no audio input.
- Any sample rate and buffer size; all timing (events, one-shots) is sample-accurate.
- The plugin reports a 10 s tail so hosts don't cut off delay and reverb tails.

## State

The whole state — parameters, slot names, UI settings — is saved in your project and in host
presets. It is versioned, so projects keep loading with newer plugin versions.
