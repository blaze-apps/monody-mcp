---
name: checking-loudness
description: Checks a monody song's loudness before export, from integrated LUFS and true peak against a delivery target to what sets the level and what to change. Use before exporting, mastering or uploading.
license: MIT
---

# Checking loudness before export

Read and measure only. Do not run `master_to_target` or change the master bus in this check: say what it would take.

## 1. The target

- Use the target the producer names: their LUFS and true-peak numbers, or a platform's published figures if they give them.
- Otherwise use monody's preset closest to where the song goes, and say you chose it: `streaming` (-14 LUFS, -1 dBTP), `apple` (-16, -1), `club` (-9, -0.5). Any other pair is `{"target": "custom", "lufs": ..., "truePeak": ...}`. These are monody's starting targets, not a platform's rules.

## 2. Read

- `monody:get_project`: the master bus is `project.master` (`chain`; no `master` key means it is empty). Note any limiter, maximizer or trim already there and its ceiling; a device with origin `master` was put there by `master_to_target`, which replaces only its own devices. Note each track's `volumeDb` and the last device of its chain.
- `monody:get_composition` for the sections and their beats.

## 3. Measure

- `monody:analyze_mix` with the target: integrated LUFS, short-term max, loudness range (LRA), true peak, PLR, each track's peak and share, each section's LUFS, and the findings.
- `monody:analyze_range` `{"fromBeat": ..., "toBeat": ..., "prerollBars": 2, "tailSeconds": 0}` for the loudest section and for the first section: their mix LUFS and momentary max.
- The true peak that counts is `analyze_mix`'s: the whole song rendered from its start, as an export is. `analyze_range` starts its render cold a few bars early, so effects that remember (reverbs, delays, modulation) can make its peaks differ from the song's. Quote a section's peak only beside the song's, never in its place.

## 4. Work out what to change

- Gap = target LUFS - integrated LUFS. Positive: the song needs that much gain. Negative: it needs that much trim.
- Limiting needed = true peak + gap - ceiling, when positive: how many dB of peaks a limiter must hold down to reach the target. Give it as a number.
- True peak above the ceiling already: a fix whatever the loudness.
- A track whose peak is above 0 dBFS: it clips before the master. Fix it on the track.
- A track with 50 % or more of the share: the limiter will mostly react to that track. Say the mix may want a look first (a mix check).
- A limiter already on the master with a ceiling above the target's true peak, or a second limiter after it: name it.
- A first section much quieter than the loudest one is normal in an intro; report the difference, do not call it a fault.

What to change, in order: track fixes (clipping, a dominant track), then `monody:master_to_target` with the target as one undoable step (read its measured result before trusting it), then export.

## 5. Report

1. The target and why it was chosen.
2. A table: Measure | Now | Target | Gap, for integrated LUFS, true peak, short-term max, LRA and PLR.
3. What sets the level: the loudest section with its bars, the track with the largest share, the highest peaks.
4. What to change, in order, each with its number.
5. What you did not check.

Do not say what a platform does with a song's level (turns it down, turns it up) unless the producer gave you its published rule.

Loudness numbers describe the render; you did not listen. Whether the song should be that loud is the producer's call.
