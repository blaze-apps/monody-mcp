---
name: checking-mix
description: Checks a mix in monody for level, masking and stereo problems, per track and per section, with the number behind each one. Use for a mix check, a mix review or what is wrong with a mix.
license: MIT
---

# Checking a mix

Read and measure only. Never change the session during a check, even if a fix looks obvious. The producer decides what changes.

## 1. Read the session

- `monody:get_project` for the tempo (`tempoMap`), the sample rate and every track: `volumeDb`, `pan`, its chain (device types and params), sends and routing. The master bus is `project.master` (no `master` key means nothing is on it). A large project answers with an overview: read tracks with `trackIds`. Read the schema of any device you need to interpret with `monody:get_reference` `{"topic": "devices", "types": [...]}`: a param with `choices` holds the index of a choice.
- `monody:get_composition` for the sections (`startBeat`, `lengthBeats`, bars) and the roles the brief binds to tracks (hook, bass, drums...).

## 2. Measure

- `monody:analyze_mix` with the producer's target (default `{"target": "streaming"}`): each track's LUFS, peak and share of the mix, masking pairs with their bars, correlation and low-end correlation, octave bands.
- `monody:analyze_range` for every section: `{"fromBeat": start, "toBeat": start + length, "prerollBars": 2, "tailSeconds": 0}`. It gives each track's LUFS and peak where it plays, and the section's mix LUFS.

## 3. Look for problems

Each item below is a candidate, not a verdict. Keep the number that raised it.

Levels
- A track with 50 % or more of the mix's share, or within 2 LU of its section's mix LUFS: it is carrying the section alone.
- A part the brief calls hook, lead or vocal more than 15 LU under its section's mix: buried.
- A fader at the end of its range: +6 dB is the maximum, -60 dB is off.
- A section where a track has notes but measures near silence: name the cause you can read (fader, bypassed instrument, muted clip).

Masking and EQ
- Every masking pair `analyze_mix` reports, with its bars.
- An octave band more than 6 dB above both neighbours: a build-up. Name the tracks whose main band it is.
- An EQ boost of 6 dB or more (8-Band EQ bell or shelf), and the track and band it lifts.
- A low cut or high-pass above 100 Hz on a part that lives below it (kick, bass, sub): it takes that part's low end.

Stereo
- A track panned past 0.5 either way with nothing panned to the other side: the mix leans. A kick, bass or sub off centre.
- Correlation under 0.5, low-end correlation under 0.9, a Utility (`util.tool`) with `width` above 1 on a low part, `balance` off centre or `invert` on.

## 4. Report

1. One line: target, length in bars and m:ss, number of sections measured.
2. A table: Track | Bars (section) | Problem | Evidence | What to try. Evidence is the measured number and the setting with its value. "What to try" is one setting.
3. One line per track that showed nothing, so the producer sees it was checked.
4. What you could not check: the sound of an instrument, audio inside clips, plug-in internals.

Order the table by the size of the evidence. Every number comes from a call in this check; quote it as the tool gave it.

If the producer asks for fixes, that is a new request: say what you would change and wait.

You read measurements and settings; you did not listen. Do not say a mix sounds good or bad.
