# Slot Parameters

Every one of the 16 slots has the same 18 parameters. In your DAW they appear as
`S01 Welle`, `S01 Tonhöhe`, … `S16 FX-Send` (parameter IDs `s01_wave` … `s16_send`).

## How a siren is built

```
 oscillator ──► amp envelope ──► volume / pan ──► dry + FX send
     ▲
 pitch = base pitch · 2^((LFO·depth + sweep + perf pitch) / 12)
```

The pitch is the heart of a dub siren: a **base pitch**, pushed up and down by a **pitch LFO**
(the classic "wee-woo"), optionally with a **pitch sweep** at the start of every note
(lasers, risers, drops). The resulting frequency is limited to 10 Hz – 18 kHz.

## Oscillator ("OSZ")

| Label | English | Range | Default | Notes |
|---|---|---|---|---|
| Welle | Waveform | Sinus / Dreieck / Sägezahn / Rechteck (sine / triangle / saw / square) | Square | Saw and square are band-limited (no aliasing on high sirens). |
| Tonhöhe | Pitch | 20 Hz – 5 kHz | 440 Hz | Base pitch; the LFO moves *upwards* from here. |
| Pulsbreite | Pulse width | 5 – 95 % | 50 % | Square wave only. |

## LFO (modulates pitch)

| Label | English | Range | Default | Notes |
|---|---|---|---|---|
| Form | Shape | Rechteck, Dreieck, Sägezahn auf, Sägezahn ab, Sample & Hold | Square | Square = classic two-tone siren; saw up/down = rising/falling siren; S&H = random pitches ("UFO"). |
| Rate | Rate | 0.05 – 40 Hz | 2 Hz | Used when Sync is off. |
| Sync | Tempo sync | off / on | off | Locks the LFO to the host tempo. |
| Sync-Rate | Synced rate | 1/32, 1/16T, 1/16, 1/8T, 1/8, 1/4T, 1/4, 1/2, 1, 2, 4 bars | 1/8 | Length of one LFO cycle; used when Sync is on. |
| Tiefe | Depth | 0 – 48 semitones | 12 | How far above the base pitch the LFO goes. |

The LFO output runs from 0 to 1, so the pitch moves between the base pitch and base + depth.
Every (re)trigger restarts the LFO at the same phase, so a siren always starts the same way;
Sample & Hold picks a new random value on every trigger and every LFO cycle.

## Sweep (pitch envelope)

| Label | English | Range | Default | Notes |
|---|---|---|---|---|
| Betrag | Amount | −48 … +48 semitones | 0 | Positive: starts higher and falls to the base pitch. Negative: starts lower and rises. |
| Zeit | Time | 10 ms – 10 s | 0.5 s | Duration of the sweep (linear in semitones). |

## Amp envelope ("AMP")

| Label | English | Range | Default | Notes |
|---|---|---|---|---|
| Attack | Attack | 0 – 5 s | 5 ms | Minimum 1 ms internally (avoids clicks). |
| Release | Release | 0 – 10 s | 0.3 s | Fade-out after note-off / latch-off / one-shot end. |

## Trigger ("TRIG")

| Label | English | Range | Default | Notes |
|---|---|---|---|---|
| Modus | Mode | Gate / Latch / One-Shot | Gate | See [[Trigger Modes and Choke]]. |
| Länge | Length | 50 ms – 10 s | 1 s | One-Shot duration before the release starts. |
| Choke | Choke group | Keine (none), 1–4 | none | See [[Trigger Modes and Choke]]. |

## Mix

| Label | English | Range | Default | Notes |
|---|---|---|---|---|
| Lautstärke | Volume | −60 … +6 dB | −6 dB | −60 dB = muted. |
| Pan | Pan | L100 … R100 | centre | Equal-power panning. |
| FX-Send | FX send | 0 – 100 % | 30 % | Share of the siren that goes into delay and reverb. The rest bypasses them. Drive and filter always act on the whole signal. |

Volume, pan and FX send are smoothed (~20 ms), so turning them live does not zipper.
