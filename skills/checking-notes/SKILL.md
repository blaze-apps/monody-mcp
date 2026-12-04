---
name: checking-notes
description: Checks the written notes of a monody song for notes out of key, wrong chords, bass against the chords, doubled or stuck notes and range, with bars. Use for a notes, MIDI or theory check.
license: MIT
---

# Checking the notes of a song

Read only. Never change the session during a check, even if a fix looks obvious. The producer decides what changes.

This check reads the notes as written. It cannot hear the song, and in-key choices (a passing note, a suspension, a chord over a pedal) can be on purpose: report what the notes show and let the producer judge.

## 1. Read the song

- `monody:get_composition`: the key (`brief.key`, root and mode), the meter, the sections (`startBeat`, `lengthBeats`, bars), which track plays which role (`brief.roles`) and each role's register (`phraseRoles`: low and high MIDI notes, and `mono`). If the brief has no key, work the key out from the pitch classes and their weight on strong beats, and say that you inferred it.
- `monody:get_project`: the tracks and their chains. A large project answers with an overview: then read clips with `{"clipIds": [...]}`. One answer carries at most 20,000 characters; if a call is refused as too large, its error lists each clip's size: ask again in smaller groups. Read EVERY MIDI clip of every pitched track; do not assume a clip from its neighbours.
- Skip pitch checks on a drum kit (a track whose first device is `instr.sample` per pad, or `instr.drum`): its notes pick pads.
- Note what changes the notes after they are written: a MIDI effect in the chain (`midi.chord`, `midi.scale`, `midi.arp`, `midi.steps`, `midi.echo`), a clip that is switched off (`active: false`), a looping clip (`loopBeats`: the first pass repeats to the clip's end). Check the written notes and say which of these apply.

Positions: a note's `startBeat` is relative to its clip. Song beat = clip `startBeat` + note `startBeat`. In 4/4, bar = floor(song beat / 4) + 1 and the beat in the bar = song beat - 4 x (bar - 1) + 1. MIDI 60 is C4. Write every position as bar and beat with a decimal, "bar 61, beat 3.5" (beat 3.5 is the "and" of beat 3), never as bar.beat.sixteenth.

## 2. Make the map

For each pitched part, bar by bar: the notes as names with their beat, and the notes still sounding from earlier bars. Then the chord of each bar: read it from the chordal part (the pad, chords or stab role, or the track that plays three or more notes at once) and the bass; name it (F#m, Bm, E/G#...). Note where a progression repeats (a two-bar or eight-bar cycle, a section copied into another).

## 3. Look for problems

Each item is a candidate, not a verdict. Keep the notes and bars that raised it.

Key
- A note outside the key's scale. In a minor key a raised 7th (E# in F# minor) or raised 6th is common, especially on the V chord: list it as such, not as a fault.
- Many notes of one part outside the key in one section while the same part is in key elsewhere: compare that section's phrase with the same phrase in other sections. Notes all shifted by the same interval mean the part was moved; say by how much.

Chords and bass
- A chord whose quality does not fit the key (a major chord where the key has a minor one), or that differs from the same place in the other passes of a repeating progression.
- A bass note on a strong beat, or held for a beat or more, that is not in the chord above it, and especially one a semitone from the chord's root or fifth.
- Between any two parts: two notes a semitone apart (or a minor 9th) sounding together for a beat or more on a strong beat. When both are in key, list it separately as "may be intended".

Notes themselves
- Two notes of the same pitch starting at the same time in the same part (in one clip, or in two overlapping clips): a doubled note.
- Overlapping notes in a part whose role is `mono`.
- A note much longer than the part's other notes that keeps sounding across chord changes: a stuck note.
- A note outside the role's register from `phraseRoles`, or more than an octave away from the rest of its part.

## 4. Report

1. One line: the key and where it came from, the meter, the length in bars, the parts checked.
2. The chord map in a line or two (one chord per bar, grouped by section).
3. A table: Part | Bars (section) | What | Notes (name, beat) | Why it stands out | What to try. "What to try" is one edit (a pitch, a length, a note to delete).
4. "May be intended": in-key clashes and passing notes, briefly.
5. One line per part that showed nothing, so the producer sees it was checked.
6. What you could not check: audio clips, a plug-in or sampler that is tuned or transposed inside, what a MIDI effect plays.

Order the table by certainty: out of key, doubled and stuck notes first, then range, then chord and bass, then clashes. Every bar and note comes from a call in this check: when you list several bars where something happens, check each one against your map before you write it.

If the producer asks for fixes, that is a new request: say what you would change and wait.

You read notes; you did not listen. Do not say the song sounds good or bad.
