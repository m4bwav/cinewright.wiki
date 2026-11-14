# Works with

cinewright directs the film: logline, shots, bibles, prompts, QC, edit and delivery. Neighbouring plugins own voices, effects, music, 3D and reviews. They pass files on disk (`voices.json`, `sounds.json`, a cue list, a polywright asset folder, an askwright page) and never import each other, so each pairing is optional.

## The soundtrack: voicewright, sfxwright, musicwright

- **voicewright** keeps each character's voice the same across shots. `cinewright-voice` calls it when it is installed, and the voice bible extends cinewright's older format.
- **sfxwright** turns the shot list into a sound list, and cinewright reads `sounds.json` at the edit.
- **musicwright** scores the locked cut: spotting, beat-aligned hits, joined movements, ducking under dialogue. Sound design and dialogue stay in cinewright.

**Example:** a 90-second short. cinewright plans 14 shots and renders them, and the edit locks. voicewright renders the lines from the bible. sfxwright builds the door, footsteps and room bed per shot. musicwright scores the cut to land on the reveal. cinewright mixes and delivers. Each step can run alone, and a missing plugin falls back to cinewright's own notes.

## polywright

For battles, crowds and fight previs, polywright carries the 3D: blockouts, army passes with depth and pose for a video model, and MP4 encodes at an exact frame count (`encode-mp4`). Shot planning stays with cinewright. Use both when a scene has more people or more exact staging than a prompt can hold.

## askwright

Picking a take, or a route for fixing one, is a decision for the person. When askwright is installed it goes on a review page with the takes side by side, so the answer comes back as data rather than a chat thread.

## grindwright

On a long film, grindwright keeps the video and edit lanes open alongside writing, voice and sound, working through renders and cuts while you are away.

## readwright

When a film adapts a book, readwright finds the fight or scene passages (names, weapon words, matches per chapter) and reads only those sections. The book never has to load whole.

## tokenwright

Film sessions run long, with many reads and render logs. tokenwright measures where a session's tokens went and teaches the habits that cut them. Use it when a cinewright session feels slow or expensive.

## fractalwright

[fractalwright](https://github.com/m4bwav/fractalwright): fractalwright renders fractal zooms and stills, and cinewright encodes, cuts and delivers them as finished video.
