---
name: designing-sounds
description: Designs or changes a synth sound on a track in monody over MCP, from words like rounder, glassier, grittier or more spacious. Reads each device's schema, names every setting moved, then measures it.
license: MIT
---

# Designing sounds in monody

A request in words ("a rounder sub for this line", "make the arp glassier", "the organ needs more grit") becomes
named settings on monody's own devices, and every claim in your reply is either a setting you moved or a number a
tool measured. You cannot hear the result; say so once.

## 1. Read before you touch anything

- `monody:get_project` with the track's id: its instrument and effects (each device's `type`, `nodeId`, `params`),
  its clips and notes, the tempo. A device's `params` list only stored values; one not listed is at its schema
  default.
- Keep the notes, the clip and the tempo unless the request asks for a change to them. In the reply, say how many
  notes there are and that they are unchanged.
- `monody:get_reference {"topic": "sounds", "section": "sounds-1"}` once per conversation: the controls of the
  built-in synth (`instr.poly`) and the Wave Synth (`instr.wave`), and its "Words -> knobs" line.
- Before the FIRST `chain.setParam` on any device type, read that type's schema:
  `monody:get_reference {"topic": "devices", "types": [...]}`, every type you will set, effects included (a reverb's
  or a delay's params are not in the sounds topic). A value outside a param's range is refused (`param out of range`)
  and the whole batch with it, so check ranges, units ("%" params are fractions) and whether a param is a menu (send
  the choice's index) or a beat division (an index into the division table).
- A setting is `{"type": "chain.setParam", "payload": {"nodeId": ..., "paramId": ..., "value": ...}}`: the key is
  `paramId`, and `nodeId` is the device's id from get_project.
- Movement over time: the built-in synth's own LFO (`lfoDest`, `lfoDepth`, `lfoRateHz` or `lfoSync` + `lfoDiv`), the
  Wave Synth's mod slots, a modulator (`ctl.lfo`, `ctl.steps`, `ctl.env`, `ctl.follow` with `modulator.setTarget`;
  the rules are in `get_reference {"topic": "racks"}` under "Modulators"), or an automation lane
  (`automation.addLane` + `addPoint`, topic `commands`). Check an envelope's time range in the schema before you rely
  on it for a change that lasts many bars.

## 2. Start from a sound, then shape it

- An empty or wrong instrument: `monody:find_sounds` with the role and the request's words, then
  `monody:audition_sounds` with two or three contrasting candidates on the user's own clip. Pick one and say why in
  one line, with the audition's numbers (brightness, low-end share, headroom) and the names of the others.
- `monody:apply_sound_preset` with the audition's `keep.args` puts the whole sound on as one undo step.
- Then decide which settings carry each word of the request, and write that down before you send anything. Where
  the reference's "Words -> knobs" line names the word, start there; for any other word, read the device's schema
  (groups and labels: amp envelope, filter, filter envelope, unison, LFO, the effects after the synth) and say why
  you chose the settings you chose. Change only what the request needs; keep the preset's other devices, including
  its closing limiter.
- If the preset already does what a word asks, say so and leave it; an edit is not required.
- One `monody:run_commands` per idea, with a label the user will read in the undo history ("Organ: more grit").

## 3. Measure what you can, and say what you could not

Measure after every change, and before you say it is done. What monody 0.9.9 measures:

| Property | Tool | Read |
|---|---|---|
| Level, peaks, what rings on after the notes | `monody:analyze_range {"fromBeat", "toBeat"}` | `mix.lufs`, `truePeakDb`; `tail` (after the range, measured apart) |
| The balance of octave bands, tilt, stereo width | `monody:analyze_mix` (the whole song) | the bands, tilt, correlation and low-end correlation lines in `summary` |
| How candidates compare on the user's notes | `monody:audition_sounds` | brightness, low-end share, headroom per candidate |
| A kick against a bass | `monody:mix_relation` | the kick's decay and how long the bass rings under it, below 150 Hz |

- For a relative request ("rounder", "less grit"), measure before AND after with the same tool and give both
  numbers. A falling tilt means less top end relative to the lows.
- A song with one track: `analyze_mix` reads that track. A busy song: its bands are the whole mix; say so.
- No tool times a single synth note's attack or decay, or follows a track's brightness from bar to bar (only
  `mix_relation`, for a kick and a bass, times a decay). For those, your evidence is the setting. Say which part of
  the request was measured and which rests on settings only.
- A setting is not a measurement: write "release set to 300 ms", not "each note now ends after 300 ms".

## 4. Reply

1. One line: what the track plays now (the preset's name as monody prints it and the instrument type), and that the
   notes are unchanged.
2. Every setting you moved, as a list: device, setting, before -> after (with units). Group them under the word of
   the request they serve. Say which words the preset already covered.
3. The measurements, before and after where you have both, and which part of the request no tool measured.
4. The level as measured, without moving the fader unless asked.
5. What to try if it is too much or too little: the one control and a value.
6. The undo steps.

Call devices and settings by monody's names (`get_reference {"topic": "model"}`), never another product's. You
measured renders; you did not hear them. Whether the sound is right is the producer's call.
