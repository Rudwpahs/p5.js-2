# 306 V115 transition audit — 2026-12-01

## Scope
Research only: preserve V115, formation windows 10.12–10.62 and 31.50–36.00, New Face entrance 36.00, Airplane entrance 108.00, final duration 299.4669375 s, approved rap removal and lyric timeline. Do not deploy an unreviewed remix.

## Direct measurement
Decoded conversation file 306_Performance_V115.mp3 with FFmpeg at 48 kHz stereo float32; 14,374,413 frames. Peak -1.92 dBFS. RMS dBFS = 20 log10(sqrt(mean(samples²))); floor -180 dBFS. Measurements:
| Window (s) | RMS dBFS |
|---|---:|
|9.50–10.10|-14.1|
|10.17–10.57|-180 (digital zero)|
|10.67–11.27|-24.7|
|30.80–31.40|-14.8|
|31.55–35.95|-180 (digital zero)|
|36.05–36.65|-27.2|
|107–108|-19.5|
|108–109|-18.7|
|218.875–219.375|-17.7|
|219.375–219.875|-16.3|
|298–299|-17.5|
|299–299.4669375|-21.6 (rounded window)|
The first two breaks are confirmed silence; the other seams have continuous signal energy, which does not prove musical continuity. Rap seam time derives from previous edit records, not an independently recovered beat grid. RMS is not perceived loudness. No human listening test performed.

## Primary evidence
- Vande Veire & De Bie (2018), [From raw audio to a seamless mix](https://doi.org/10.1186/s13636-018-0134-8), sections 1.1 and 4: beat/downbeat alignment, structural cues and EQ-managed crossfades. Genre-specific DnB study, not direct proof for Korean pop.
- Kim et al., [A Computational Analysis of Real-World DJ Mixes](https://mir-aidj.github.io/djmix-analysis/): 86.1% of tempo adjustments below 5%, 94.5% below 10%; only 2.5% of 24,202 tracks transposed; transition-length peaks at phrase multiples.
- Kim, Yang & Nam (2021), [Reverse-Engineering the Transition Regions of Real-World DJ Mixes](https://nime.org/proc/nime2021_87/): sub-band reconstruction better than linear fade and single-band baseline; no universal best curve established.
- [Ableton Live 12 Audio Clips, Tempo, and Warping](https://www.ableton.com/en/manual/live-audio-clips-tempo-and-warping/) (also https://www.ableton.com/en/live-manual/12/audio-clips-tempo-and-warping/): warp markers synchronize transients; pitch-preserving time stretch appropriate to source.
- [Ableton Live 12 Audio Effect Reference](https://www.ableton.com/en/manual/live-audio-effect-reference/), Hybrid Reverb and Delay: time/beat-synced delay, feedback, decay, EQ.
- [Audacity Fade and Crossfade](https://manual.audacityteam.org/man/fade_and_crossfade.html), [Crossfade Clips](https://manual.audacityteam.org/man/crossfade_clips.html): short fades mitigate sample discontinuities; not a substitute for phrase alignment.

## Proposed V116 experimental design (not yet implemented)
A. TIKI→CATCH: use clean last instrumental accent; short filtered tempo-synced echo in first 0.5 s formation gap, no early next-song vocal or downbeat. Compare against dry stop.
B. CATCH→New Face: retain 4.5 s movement window, no sung content. Compare sparse filtered percussion/echo (preferred if background permitted) against strict-silence version with only short edge tails within existing music; use quiet one-bar count-in based on actual incoming beat phase, not arbitrary 138 BPM. New Face starts exactly at 36 s. If silence is essential, keep it; do not fill without approval.
C. New Face→Airplane: retain approved rising motif, investigate actual beat/downbeat and harmonic context, match beat phase locally, remove clashing bass with band-specific gains; short 1–2 bar transition where source material allows, no arbitrary seven-second full-track overlap.
D. Airplane removed rap: same-song seam, search repeated accompaniment at matching downbeat/chord and bass phase, retain exact removed lyrics and 16 s duration; use 20–80 ms phase-aware crossfade initially. Compare source chorus and following phrase. No long reverb over singers.
E. Ending: protect final sung line; consider shifting 5 s savings to instrumental/outro or a phrase-aligned edit only with approval. If exact current end must hold, choose a musically meaningful final hit and controlled tail without moving the song entrances.

## Acceptance
Fixed 299.4669375 s duration, original cue times after 36 s and 108 s unless individually verified, no reintroduced removed rap, no clipping, compare waveform discontinuity, short-term energy and spectral/beat continuity. Export short A/B samples around each seam; listen at performance speaker volume, assess phrase completion, absence of competing vocals, audibility of formation cue and clean ending. Verify decoded file and versioned web asset before deployment. No audio or UI changes in this research commit.
