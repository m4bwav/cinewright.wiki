## 0.3.0 (2026-11-05)

Gemini Omni card moved to `gemini-omni-1.2-flash` (the 1.1 ID works only by reroute from 2026-12-03). New Viggle Remake card. compile strips ellipses from H3 lines. cinewright-voice calls voicewright when installed. New rules for scene setups, fights and chases, on-screen text, exposure and crowds.

Full notes: [release 0.3.0](https://github.com/m4bwav/cinewright/releases/tag/v0.3.0).

## 0.2.0 (2026-10-24)

Two new craft skills, `cinewright-sets` (sets and locations: wall strings per view, blocking marks, light lines, blockout plates, 3D models through polywright) and `cinewright-voice` (measure a voice, build reference clips, check for drift).

- `compile`: `--join`, card beats compiled as a timed timeline, sequence shots keep featured props, character references keyed by costume or wound stage.
- `qc`: `measure`, `judge` and `agree`, a flicker measure, random review sides.
- Pre-production: prop sheets and states, animatic, shot matching, blockout control. Fight plans (`cine_fight.py`) choreograph a fight before its cards.
- Craft from seven film-book tracks: cutting and continuity, visual structure, framing and camera, battles and crowds.

Full notes: [release 0.2.0](https://github.com/m4bwav/cinewright/releases/tag/v0.2.0).

## 0.1.0 (2026-10-07)

First release: the core plugin (director, shots, continuity, genvideo, qc) and the craft plugin.

## Upgrading

Update the plugins in your host (`/plugin` in Claude Code; reinstall the skill or ZIP elsewhere). Project files (bibles, cards) from 0.1.0 still validate: new bible fields such as `voices.json` and `props.json` are optional. Run `cards validate` and `continuity diff` after upgrading, since 0.2.0 adds warnings the old version did not give.
