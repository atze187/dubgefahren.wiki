# Performance Controls

The performance bar holds four global controls meant for live tweaking with knobs or endless
encoders. They don't change the stored slot settings: they are **offsets** on top of them.
In the centre position (or ×1 for Rate) they do nothing.

| Label | Parameter | Range | Neutral | Effect |
|---|---|---|---|---|
| Pitch | Perf Pitch | −24 … +24 semitones | 0 | Transposes the sound (sirens and samples). |
| Rate | Perf Rate | ×¼ … ×4 | ×1 | Multiplies the LFO rate (also when synced). Sirens only. |
| Depth | Perf Depth | −24 … +24 semitones | 0 | Adds to the LFO depth (never below 0). Sirens only. |
| Sweep | Perf Sweep | −24 … +24 semitones | 0 | Adds to the sweep amount. Sirens only. |

All four are smoothed over ~20 ms, so fast knob moves don't step.

## Target: Focus or All

- **Focus (default):** the offsets act only on the **focus slot**, the slot you played last
  (or clicked last in the pad grid). Hit a pad with one hand, bend it with the other, like a real
  siren box. Sounds that lose focus keep the offset they had at that moment until they end.
- **All:** the offsets act on every sounding slot, e.g. to pull everything up together
  before a drop.

A newly started sound picks up the current offsets immediately (no glide from zero).

Tip: put *Perf Target* on a button so you can flip between focus and all mid-performance.
