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

## Pad Quantize

*Pad Quantize* (**Off**, **1/4**, **1/2**, **1 Bar**; default Off) sits next to *Target* and *Latch on Stop*.
With quantize on, a pad you hit does not start at once but at the next grid point of the host transport, so
slightly early or late hits still land in time.

- **Grid:** 1/4, 1/2 and 1 Bar are fractions of a **bar**, using the host's time signature. In 4/4, 1/4 is one
  beat, 1/2 two beats and 1 Bar four beats. The grid is measured from the start of the bar.
- **Hold time is kept:** the release is delayed by the same time as the press, so the pad sounds exactly as
  long as you held it, even if you let go after the grid point. Hit a pad just before the beat and hold it: it
  starts on the beat and plays for your whole hold.
- **On the grid:** a press exactly on a grid point plays at once.
- **Plays immediately** when quantize is Off, when the transport is stopped, or when the host sends no tempo
  or position. Presses that are still waiting when the transport stops are dropped.
- **Mouse clicks on the pads are never quantized**, so you can audition sounds while the song runs.
- **Panic** also cancels waiting presses.
- Pad Quantize is a normal host parameter ("Pad Quantize"), so you can map it to a button or automate it.

Quantize only applies to notes from a MIDI controller or the host, not to the pads you click in the editor.
