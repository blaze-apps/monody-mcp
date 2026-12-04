---
name: checking-kick-and-bass
description: Checks how the kick and the bass share the low end in a monody song, from octave overlap and timing to the bars where they clash. Use for kick and bass, low end or sidechain questions.
license: MIT
---

# Checking kick and bass

Read and measure only. Never change the session during the check, and do not apply a candidate fix.

## 1. Find the two parts

- `monody:get_project` and `monody:get_composition`. The kick: a drum kit pad named or tagged kick (an `instr.sample` device and the `padNote` it answers), a Drum Synth (`instr.drum`) set to a kick, or a track named kick. The bass: the track the brief binds to `bass` or `sub`, else the track whose notes sit lowest. Write down both track ids. If there is more than one candidate, say which you used.
- The sections (`startBeat`, `lengthBeats`) and which of them have both parts playing.
- A device's `params` in get_project list only the settings stored on the device; one not listed is at its default. Before you say a device has no setting for something (a pad's level, a decay), read its schema with `monody:get_reference` `{"topic": "devices", "types": [...]}`.

## 2. Pitch: do they share an octave?

- Kick pitch. A sample: find the pad's source in `project.sources` (by the pad's `refs[].sourceId`) and its `contentHash`; then `monody:search_library` `{"text": "<source name>", "role": "kick"}` and `monody:describe_library_sound` `{"id": ...}`. Use its `bodyPitch` only when its `sha256` equals the hash. A Drum Synth kick: its `tune` param is the MIDI note of the body. Otherwise the kick's pitch is unknown: say so.
- Bass notes: read the bass clips with `monody:get_project` `{"clipIds": [...]}`, a few at a time. Per section: lowest, highest and most played note, as note names and Hz (f = 440 x 2^((pitch - 69) / 12)).
- Overlap: a bass note within 6 semitones of the kick's body pitch sits in the kick's octave. Give the interval between the kick's body and the bass's most played note.
- `bodyPitch` is measured on the sample about 110 to 200 ms after its peak. A pad that shortens or retunes the kick changes what sounds.

## 3. Measure the low end

- `monody:mix_relation` `{"action": "analyze", "kickTrackId": ..., "bassTrackId": ..., "startBeat": ..., "endBeat": ...}` over each section where both play, at most 256 beats a call. It measures both parts below 150 Hz as the project renders them.
- Read the `measurement` block, not only `findings` (findings can be empty while the numbers are not fine): `kickLowDb`, `bassLowDb`, `medianBassToKickDb` (the bass against the kick on each hit; positive means the bass is louder), `medianKickDecayMs`, `medianOverlapMs` (how long the bass rings into a hit), `medianBassOffsetMs` (bass start against the hit; null when no bass note starts near one), `medianSumRatio` and `medianDiffRatio` (both polarities), `hits` and `hitsWithBass`.
- `hits` against the beats in the range tells you the kick pattern (as many hits as beats: four on the floor).
- `perHit[]`: `sample` is the hit's position in samples from `startBeat`, at the project's sample rate. beat = startBeat + sample x bpm / (60 x sampleRate); bar = floor(beat / beats per bar) + 1.

## 4. Decide what clashes

Starting rules. Say which one fired and with which number.
- The kick is buried in its own band: `medianBassToKickDb` above +6 dB, or `kickLowDb` more than 12 dB under `bassLowDb`. Then read the kick's path for the cause: a low cut or high-pass above about its body pitch (8-Band EQ `bN.type` Low Cut 12 or 48, a filter), the pad's level, and the bass fader and level.
- The bass rings into the kick: `medianOverlapMs` of 100 ms or more, or a finding that says so.
- Timing: count from the bass notes how many start on a kick (four on the floor: on a whole beat) and how many between. A bass that starts with the kick and shares its octave needs the duck or shorter notes most.
- Polarity: report both sums; never call one polarity right.
- The bars: list the bars where a hit's `bassToKickDb` is above +6 dB or its `overlapMs` is 100 ms or more, as ranges.

## 5. Report

1. One line: the kick (track, pad, pitch) and the bass (track, register), and the bars measured.
2. Pitch: the kick's body note and Hz, the bass's range and most played note per section, the interval, and whether they share an octave.
3. A table per section: Bars | Bass vs kick (dB) | Kick decay (ms) | Overlap (ms) | Bass start vs hit | Rule that fired.
4. The bars where they clash, as ranges.
5. Causes found in the settings (device, param, value) and one thing to try first for each. A setting is a cause only when a number from this check points to it; say so when it is a guess. Then the tool's candidate fixes with their measured before and after; do not apply them.
6. What you could not read.

You measured the render below 150 Hz; you did not hear it. Whether the kick and the bass sit right is the producer's call.
