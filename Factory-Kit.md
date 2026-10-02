# Factory Kit

The factory kit is built into the plugin and loaded by default. Reload it any time from the kit menu
(*Kit ▾ → Load Factory Kit*), or reset a single slot via right-click → *Reset to Factory Default*.
All 16 slots of the factory kit are sirens.

The note column shows the default mapping (pad 1 = note 36); the **MIDI ▾** menu can change it, see
[[MIDI and Host Integration]].

| Pad | Note | Name | Mode | Choke | Character |
|---|---|---|---|---|---|
| 1 | 36 | Classic | Gate | – | Square wave, square LFO at 4 Hz, a fifth deep: the archetypal dub siren |
| 2 | 37 | Wail | Latch | – | Slow triangle LFO (0.5 Hz) over an octave |
| 3 | 38 | Trill | Gate | – | Fast square LFO (12 Hz), small depth |
| 4 | 39 | Laser | One-Shot | 1 | Saw, 3-octave sweep falling in 0.25 s |
| 5 | 40 | Riser | One-Shot | 1 | Saw rising two octaves over 4 s |
| 6 | 41 | Faller | One-Shot | 1 | Saw falling two octaves over 4 s |
| 7 | 42 | Alarm | Latch | – | Square LFO at 2 Hz, a fifth deep |
| 8 | 43 | UFO | Latch | – | Sine, sample & hold at 8 Hz over two octaves |
| 9 | 44 | Bleep | One-Shot | 1 | Short high sine blip |
| 10 | 45 | Zap | One-Shot | 1 | Very short saw zap, 4-octave sweep in 80 ms |
| 11 | 46 | Siren Up | Gate | – | Saw-up LFO: rising siren |
| 12 | 47 | Siren Down | Gate | – | Saw-down LFO: falling siren |
| 13 | 48 | Deep Wobble | Latch | – | Low triangle wave (80 Hz) with slow wobble |
| 14 | 49 | Chirp | Gate | – | High, fast saw-up LFO |
| 15 | 50 | Horn | Gate | – | Saw with a short pitch scoop, no LFO |
| 16 | 51 | Drop | One-Shot | 1 | Sine falling four octaves over 3 s |

The one-shot effects share choke group 1, so a new one replaces the previous one.
