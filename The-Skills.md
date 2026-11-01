Sixteen skills in three plugins. Each skill's `SKILL.md` is a short router to one-entry-per-file references, and each ships its own copy of `scripts/cine.py`.

## cinewright (core, for everyone)

| Skill | Owns |
|---|---|
| `cinewright` | the director: takes a film request and routes it through the other skills |
| `cinewright-shots` | shot list and coverage |
| `cinewright-continuity` | the script supervisor: axis, eyelines, screen direction, wardrobe, props, light, checked card by card |
| `cinewright-genvideo` | the prompt compiler and the model cards for [nine video models](Video-Models) |
| `cinewright-qc` | take review with ffmpeg: contact sheets, spec, loudness, machine checks, rubrics |

## cinewright-craft (deeper craft)

| Skill | Owns |
|---|---|
| `cinewright-script` | logline, beats, dialogue |
| `cinewright-design` | turnarounds, props, costume, colour |
| `cinewright-sets` | set plans, wall strings per view, blocking marks, blockout plates (0.2.0) |
| `cinewright-movement` | weight, fights (fight plans), battles, hard subjects |
| `cinewright-camera` | lens, light, format |
| `cinewright-history` | film-history style cards |
| `cinewright-edit` | cutting, pacing, animatics |
| `cinewright-finish` | grade, crop, VFX, delivery |
| `cinewright-sound` | layers, mix, loudness |
| `cinewright-voice` | character voices that match from shot to shot (0.2.0) |

## cinewright-dev (maintainers)

| Skill | Owns |
|---|---|
| `cinewright-curate` | add, verify and retire knowledge-base entries; refresh model cards. Works in a clone of the repository. |

Every skill is evergreen: it carries `RESEARCH.md`, `CHANGELOG.md`, `LEARNINGS.md`, `TESTS.md` and `evergreen.json`, so its claims are re-checked on a schedule and lessons from real films are written back.
