# Performance Controls

The performance bar holds four global controls meant for live tweaking with knobs or endless
encoders. They don't change the stored slot settings — they are **offsets** on top of them.
In the centre position (or ×1 for Rate) they do nothing.

| Label | Parameter | Range | Neutral | Effect |
|---|---|---|---|---|
| Pitch | Perf Pitch | −24 … +24 semitones | 0 | Transposes the siren. |
| Rate | Perf Rate | ×¼ … ×4 | ×1 | Multiplies the LFO rate (also when synced). |
| Tiefe | Perf Tiefe (depth) | −24 … +24 semitones | 0 | Adds to the LFO depth (never below 0). |
| Sweep | Perf Sweep | −24 … +24 semitones | 0 | Adds to the sweep amount. |

All four are smoothed over ~20 ms, so fast knob moves don't step.

## Target: focus or all ("Ziel": Fokus / Alle)

- **Fokus (focus, default):** the offsets act only on the **focus slot** — the slot you played last
  (or clicked last in the pad grid). Hit a pad with one hand, bend it with the other, like a real
  siren box. Sirens that lose focus keep the offset they had at that moment until they end.
- **Alle (all):** the offsets act on every sounding siren — e.g. to pull all sirens up together
  before a drop.

A newly started siren picks up the current offsets immediately (no glide from zero).

Tip: put *Perf Ziel* on a button so you can flip between focus and all mid-performance.
