# Effects

All sirens share one effects chain:

```
 sirens ─┬─ dry share (1 − FX send) ──► drive ► filter ────────────────────────────┐
         └─ send share (FX send) ─────► drive ► filter ► + delay ► + reverb ───────┴─► master ► limiter ► out
```

The **FX send** of each slot decides how much of it reaches delay and reverb; the rest bypasses them.
Drive and filter act on everything. Delay feeds the reverb, like a classic dub mixing desk.

## Drive

| Label | Parameter | Range | Default |
|---|---|---|---|
| Drive | Drive | 0 – 1 | 0 |

Soft tanh saturation. 0 is fully clean; higher values compress and add harmonics.

## Filter

| Label | Parameter | Range | Default | Notes |
|---|---|---|---|---|
| Cutoff | Filter Cutoff | 20 Hz – 20 kHz | 20 kHz | Smoothed, so sweeping is zipper-free. |
| Reso | Filter Resonanz | 0 – 1 | 0.1 | Stable up to the maximum (Q ≈ 20). |
| LP·BP·HP | Filter Typ | 0 – 1 | 0 | Morphs continuously: 0 = low-pass, 0.5 = band-pass, 1 = high-pass. |

## Tape delay

| Label | Parameter | Range | Default | Notes |
|---|---|---|---|---|
| Zeit | Delay Zeit (time) | 1/16T, 1/16, 1/16D, 1/8T, 1/8, 1/8D, 1/4T, 1/4, 1/4D, 1/2T, 1/2, 1/2D, 1/1 | 1/8D | Always tempo-synced to the host (T = triplet, D = dotted). |
| Feedback | Delay Feedback | 0 – 110 % | 45 % | Above 100 % the delay self-oscillates; a soft clipper in the loop keeps it bounded. |
| Tone | Delay Tone | 0 – 1 | 0.5 | Low-pass inside the feedback loop (500 Hz – 12 kHz): each repeat gets darker. |
| Wow | Delay Wow | 0 – 1 | 0.2 | Tape wow & flutter (pitch wobble of the repeats). |
| Mix | Delay Mix | 0 – 1 | 0.35 | Level of the echoes added to the send signal. |

Changing the delay time glides like a tape machine (~250 ms), producing the classic pitch-bent
"dub throw". Maximum delay time is ~10 s.

## Spring reverb ("HALL")

| Label | Parameter | Range | Default | Notes |
|---|---|---|---|---|
| Decay | Hall Decay | 0 – 1 | 0.5 | Tail length. |
| Tone | Hall Tone | 0 – 1 | 0.5 | Brightness of the tail. |
| Mix | Hall Mix | 0 – 1 | 0.25 | Level of the reverb added to the send signal. |

A chain of short all-pass filters gives the characteristic "boing" dispersion of a spring tank.

## Master

| Label | Parameter | Range | Default |
|---|---|---|---|
| Master | Master | −60 … +6 dB | 0 dB |

−60 dB = muted. A peak limiter at the output keeps the signal below −0.3 dBFS, so even runaway
feedback never clips your DAW's channel.

Master, delay mix, reverb mix, drive and filter type are smoothed (~20 ms) for live use.
