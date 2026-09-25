# Dubgefahren

**Dubgefahren** is a free VST3 instrument for Windows that puts **16 dub sirens** under your fingers.
Each pad is its own fully editable siren — classic square-LFO wails, lasers, risers, drops, UFO bleeps —
and all of them run through a shared dub effects chain: drive, a morphing filter, a tape delay that
can self-oscillate, and a spring reverb.

It is built for live performance: trigger sirens from a 16-pad controller (MIDI notes 36–51), shape
the one you just hit with a handful of performance controls, and ride the delay feedback into
oblivion.

## Features

- 16 siren slots, one voice each, up to 16 sirens at once
- Per slot: waveform, pitch, pitch LFO (5 shapes incl. sample & hold, free or tempo-synced), pitch sweep, envelope, volume, pan, FX send
- Trigger modes per slot: **Gate**, **Latch**, **One-Shot**
- Four **choke groups** with click-free 5 ms fades
- **Performance controls** that act on the last played slot or on all slots
- Dub FX chain: drive → filter (LP/BP/HP morph) → tape delay (tempo sync, wow, feedback up to 110 %) → spring reverb → limiter
- 308 automatable parameters — map everything from your DAW
- Kits: save and load all 16 sirens as `.dgkit` files; 16-siren factory kit built in
- Scalable UI (75–200 %)

## Pages

- [[Installation]]
- [[Quick Start]]
- [[User Interface]]
- [[Slot Parameters]]
- [[Trigger Modes and Choke]]
- [[Performance Controls]]
- [[Effects]]
- [[Factory Kit]]
- [[Kits and Configuration]]
- [[MIDI and Host Integration]]
- [[Building from Source]]
- [[Troubleshooting]]

## Requirements

- Windows 10/11, 64-bit
- A VST3 host (DAW)

## License

Dubgefahren is free software under the **GNU Affero General Public License v3.0**.
It is built with [JUCE](https://juce.com) (AGPLv3) and the Steinberg VST3 SDK (MIT).
VST is a registered trademark of Steinberg Media Technologies GmbH.
