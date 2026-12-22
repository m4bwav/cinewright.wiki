<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `cine.py` 0.6.43, printed from the tool's own help.

| command | what it does |
|---|---|
| [`kb`](#kb) | knowledge base |
| [`cards`](#cards) | shot cards |
| [`compile`](#compile) | card plus bibles to one model's prompt |
| [`continuity`](#continuity) | script supervisor checks |
| [`qc`](#qc) | check rendered takes (needs ffmpeg) |
| [`takes`](#takes) | take records |
| [`voice`](#voice) | character voices: measure, reference clips, drift checks (needs ffmpeg) |

## kb

Knowledge base

<details><summary>Usage and options</summary>

```text
usage: cine.py kb [-h] {index,search,show} ...

positional arguments:
  {index,search,show}
    index              rewrite references/INDEX.md
    search             find entries by words
    show               print one entry or one section

options:
  -h, --help           show this help message and exit
```

</details>

## cards

Shot cards

<details><summary>Usage and options</summary>

```text
usage: cine.py cards [-h] {new,validate,list,graph,export} ...

positional arguments:
  {new,validate,list,graph,export}
    new                 write a skeleton card filled from the bibles
    validate            check bibles and cards against the schemas
    list                print the shot list in cut order
    graph               the story intensity curve per scene and card, with the visual plan beside
                        it, and its flags
    export              export the shot list

options:
  -h, --help            show this help message and exit
```

</details>

## compile

Card plus bibles to one model's prompt

<details><summary>Usage and options</summary>

```text
usage: cine.py compile [-h] --model MODEL [--card CARD] [--sequence] [--join]
                       [--resolution RESOLUTION] [--style FILE] [--out OUT]
                       project

positional arguments:
  project

options:
  -h, --help            show this help message and exit
  --model MODEL
  --card CARD           card id; repeat; default all
  --sequence            join consecutive cards of a scene into one timestamped generation
  --join                with --sequence: keep cards of different scenes in one generation (an
                        exterior before the interior)
  --resolution RESOLUTION
                        override the style bible's resolution, e.g. a cheap draft size
  --style FILE          compile with this style bible in place of bibles/style.json
  --out OUT
```

</details>

## continuity

Script supervisor checks

<details><summary>Usage and options</summary>

```text
usage: cine.py continuity [-h] {diff} ...

positional arguments:
  {diff}
    diff      check every card against the bibles and the previous card

options:
  -h, --help  show this help message and exit
```

</details>

## qc

Check rendered takes (needs ffmpeg)

<details><summary>Usage and options</summary>

```text
usage: cine.py qc [-h] {sheet,spec,loud,measure,rubric,judge,agree} ...

positional arguments:
  {sheet,spec,loud,measure,rubric,judge,agree}
    sheet               contact sheet of a clip at 1-2 fps
    spec                fps, size, aspect, length and audio against the card
    loud                integrated loudness and true peak (EBU R128 meter)
    measure             machine checks of a take: planned cuts, frozen picture, dead air,
                        clipping, speech where lines are planned, seam jumps
    rubric              write a take's checklist, or read its verdicts back as fixes
    judge               a local vision model's second opinion on a rubric's sheet items (Ollama
                        API)
    agree               how often the judge agrees with your verdicts: kappa and bounds per prompt
                        and check

options:
  -h, --help            show this help message and exit
```

</details>

## takes

Take records

<details><summary>Usage and options</summary>

```text
usage: cine.py takes [-h] {log,lastframe} ...

positional arguments:
  {log,lastframe}
    log            write takes/<card>-<n>.json
    lastframe      extract the last frame for the next card's start

options:
  -h, --help       show this help message and exit
```

</details>

## voice

Character voices: measure, reference clips, drift checks (needs ffmpeg)

<details><summary>Usage and options</summary>

```text
usage: cine.py voice [-h] {measure,fit,captions,ref,check} ...

positional arguments:
  {measure,fit,captions,ref,check}
    measure             pitch, range, pace and speech time of a clip or a span of it
    fit                 speed narration lines into their room before the next cue; flag overlaps
    captions            narration cues to an SRT: long cues cut at a clause mark, timed by
                        character share
    ref                 cut a clean mono reference clip for a cloning engine
    check               check bibles/voices.json, or one line against a character's references

options:
  -h, --help            show this help message and exit
```

</details>

## kb index

Rewrite references/INDEX.md

<details><summary>Usage and options</summary>

```text
usage: cine.py kb index [-h]

options:
  -h, --help  show this help message and exit
```

</details>

## kb search

Find entries by words

<details><summary>Usage and options</summary>

```text
usage: cine.py kb search [-h] [--limit LIMIT] words [words ...]

positional arguments:
  words

options:
  -h, --help     show this help message and exit
  --limit LIMIT
```

</details>

## kb show

Print one entry or one section

<details><summary>Usage and options</summary>

```text
usage: cine.py kb show [-h] [--section SECTION] slug

positional arguments:
  slug

options:
  -h, --help         show this help message and exit
  --section SECTION
```

</details>

## cards new

Write a skeleton card filled from the bibles

<details><summary>Usage and options</summary>

```text
usage: cine.py cards new [-h] --id ID --scene SCENE [--cast CAST] [--order ORDER] project

positional arguments:
  project

options:
  -h, --help     show this help message and exit
  --id ID
  --scene SCENE
  --cast CAST    comma-separated character ids
  --order ORDER
```

</details>

## cards validate

Check bibles and cards against the schemas

<details><summary>Usage and options</summary>

```text
usage: cine.py cards validate [-h] [--style FILE] project

positional arguments:
  project

options:
  -h, --help    show this help message and exit
  --style FILE  check this style bible in place of bibles/style.json
```

</details>

## cards list

Print the shot list in cut order

<details><summary>Usage and options</summary>

```text
usage: cine.py cards list [-h] project

positional arguments:
  project

options:
  -h, --help  show this help message and exit
```

</details>

## cards graph

The story intensity curve per scene and card, with the visual plan beside it, and its flags

<details><summary>Usage and options</summary>

```text
usage: cine.py cards graph [-h] [--csv CSV] project

positional arguments:
  project

options:
  -h, --help  show this help message and exit
  --csv CSV   also write the rows as CSV (for a chart)
```

</details>

## cards export

Export the shot list

<details><summary>Usage and options</summary>

```text
usage: cine.py cards export [-h] [--film-json] [--xfade XFADE] [--sequence] [--model MODEL]
                            [--out OUT]
                            project

positional arguments:
  project

options:
  -h, --help     show this help message and exit
  --film-json    film.json shape for a local long-render pipeline
  --xfade XFADE  seam_audio_xfade seconds
  --sequence     one shot per compile --sequence generation (needs --model)
  --model MODEL  model card for --sequence
  --out OUT
```

</details>

## continuity diff

Check every card against the bibles and the previous card

<details><summary>Usage and options</summary>

```text
usage: cine.py continuity diff [-h] [--json] [--with FILE] [--style FILE] project

positional arguments:
  project

options:
  -h, --help    show this help message and exit
  --json
  --with FILE   check this card in place of the project card with the same id
  --style FILE  check against this style bible in place of bibles/style.json
```

</details>

## qc sheet

Contact sheet of a clip at 1-2 fps

<details><summary>Usage and options</summary>

```text
usage: cine.py qc sheet [-h] [--out OUT] [--fps FPS] [--cols COLS] [--width WIDTH] clip

positional arguments:
  clip

options:
  -h, --help     show this help message and exit
  --out OUT
  --fps FPS
  --cols COLS
  --width WIDTH
```

</details>

## qc spec

Fps, size, aspect, length and audio against the card

<details><summary>Usage and options</summary>

```text
usage: cine.py qc spec [-h] --project PROJECT --card CARD [--params PARAMS] [--json] clip

positional arguments:
  clip

options:
  -h, --help         show this help message and exit
  --project PROJECT
  --card CARD        card id, or a generation label such as 1B+1C
  --params PARAMS    the compiled settings file used for this take
  --json
```

</details>

## qc loud

Integrated loudness and true peak (EBU R128 meter)

<details><summary>Usage and options</summary>

```text
usage: cine.py qc loud [-h] [--preset {atsc-a85,ebu-r128,music-streaming,netflix,web}]
                       [--target TARGET] [--tolerance TOLERANCE] [--true-peak TRUE_PEAK]
                       file

positional arguments:
  file

options:
  -h, --help            show this help message and exit
  --preset {atsc-a85,ebu-r128,music-streaming,netflix,web}
                        delivery target (default web: -18 +/- 2 LUFS, -2 dBTP); the flags below
                        override it
  --target TARGET       integrated LUFS
  --tolerance TOLERANCE
                        LU either side
  --true-peak TRUE_PEAK
                        maximum dBTP
```

</details>

## qc measure

Machine checks of a take: planned cuts, frozen picture, dead air, clipping, speech where lines are planned, seam jumps

<details><summary>Usage and options</summary>

```text
usage: cine.py qc measure [-h] [--project PROJECT] [--card CARD] [--seams SEAMS] [--every EVERY]
                          [--format {take,motion}] [--out OUT] [--json]
                          clip

positional arguments:
  clip

options:
  -h, --help            show this help message and exit
  --project PROJECT
  --card CARD           card id, or a generation label such as 1A+1B+1C (plans the cuts and the
                        lines)
  --seams SEAMS         comma list of seam times in a cut film, in seconds
  --every EVERY         seams every N seconds (a film cut from equal generations)
  --format {take,motion}
                        motion: also fail stillness
  --out OUT             also write the result as JSON here
  --json
```

</details>

## qc rubric

Write a take's checklist, or read its verdicts back as fixes

<details><summary>Usage and options</summary>

```text
usage: cine.py qc rubric [-h] [--card CARD] [--clip CLIP] [--sheet SHEET] [--out OUT]
                         [--read RUBRIC.json]
                         [project]

positional arguments:
  project

options:
  -h, --help          show this help message and exit
  --card CARD
  --clip CLIP
  --sheet SHEET
  --out OUT
  --read RUBRIC.json  read a filled rubric and print the repair plan
```

</details>

## qc judge

A local vision model's second opinion on a rubric's sheet items (Ollama API)

<details><summary>Usage and options</summary>

```text
usage: cine.py qc judge [-h] [--clip CLIP] [--start START] [--end END] [--host HOST]
                        [--model MODEL] [--twice] [--windows WINDOWS]
                        rubric

positional arguments:
  rubric

options:
  -h, --help         show this help message and exit
  --clip CLIP
  --start START      the card's window in a multi-shot take, seconds
  --end END
  --host HOST        default $CINE_VLM_HOST or http://localhost:11434
  --model MODEL      default $CINE_VLM_MODEL or gemma4:26b
  --twice            ask again in reverse order; a verdict that changes is 'split'
  --windows WINDOWS  1-3 grids over equal parts of the take: an action clause passes if any shows
                     it, every other item must hold in all (FVScore); check qc agree before using
                     2+
```

</details>

## qc agree

How often the judge agrees with your verdicts: kappa and bounds per prompt and check

<details><summary>Usage and options</summary>

```text
usage: cine.py qc agree [-h] project

positional arguments:
  project

options:
  -h, --help  show this help message and exit
```

</details>

## takes log

Write takes/&lt;card>-&lt;n>.json

<details><summary>Usage and options</summary>

```text
usage: cine.py takes log [-h] --card CARD --model MODEL
                         --verdict {pending,pass,fail,keep-fix-in-edit,hold} [--file FILE]
                         [--seed SEED] [--fix FIX] [--change CHANGE] [--observed OBSERVED]
                         [--notes NOTES]
                         project

positional arguments:
  project

options:
  -h, --help            show this help message and exit
  --card CARD
  --model MODEL
  --verdict {pending,pass,fail,keep-fix-in-edit,hold}
  --file FILE
  --seed SEED
  --fix FIX             failure code
  --change CHANGE       the one thing changed from the previous take
  --observed OBSERVED   what the last frame shows
  --notes NOTES
```

</details>

## takes lastframe

Extract the last frame for the next card's start

<details><summary>Usage and options</summary>

```text
usage: cine.py takes lastframe [-h] --out OUT [--take TAKE] [--observed OBSERVED] clip

positional arguments:
  clip

options:
  -h, --help           show this help message and exit
  --out OUT
  --take TAKE          take record to update
  --observed OBSERVED  what the frame shows; written to the take record
```

</details>

## voice measure

Pitch, range, pace and speech time of a clip or a span of it

<details><summary>Usage and options</summary>

```text
usage: cine.py voice measure [-h] [--start START] [--end END] [--text TEXT] [--json] file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --start START
  --end END
  --text TEXT    the words said, for pace
  --json
```

</details>

## voice fit

Speed narration lines into their room before the next cue; flag overlaps

<details><summary>Usage and options</summary>

```text
usage: cine.py voice fit [-h] [--runtime RUNTIME] [--max-rate MAX_RATE] [--filter] cues

positional arguments:
  cues                 JSON [{start, file or seconds}]

options:
  -h, --help           show this help message and exit
  --runtime RUNTIME    film length: room for the last cue
  --max-rate MAX_RATE  fastest speed-up
  --filter             print the ffmpeg filter_complex
```

</details>

## voice captions

Narration cues to an SRT: long cues cut at a clause mark, timed by character share

<details><summary>Usage and options</summary>

```text
usage: cine.py voice captions [-h] [--width WIDTH] [--linger LINGER] [--out OUT] cues

positional arguments:
  cues             JSON [{start, end or seconds, text}]

options:
  -h, --help       show this help message and exit
  --width WIDTH    widest caption line in columns (CJK counts 2)
  --linger LINGER  seconds a cue's last piece stays after its narration
  --out OUT        write the SRT here instead of stdout
```

</details>

## voice ref

Cut a clean mono reference clip for a cloning engine

<details><summary>Usage and options</summary>

```text
usage: cine.py voice ref [-h] --out OUT [--start START] [--end END] [--rate RATE] [--text TEXT]
                         file

positional arguments:
  file

options:
  -h, --help     show this help message and exit
  --out OUT
  --start START
  --end END
  --rate RATE    sample rate the engine wants (default 24000)
  --text TEXT    the words said in the clip
```

</details>

## voice check

Check bibles/voices.json, or one line against a character's references

<details><summary>Usage and options</summary>

```text
usage: cine.py voice check [-h] [--character CHARACTER] [--clip CLIP] [--start START] [--end END]
                           [--text TEXT]
                           project

positional arguments:
  project

options:
  -h, --help            show this help message and exit
  --character CHARACTER
  --clip CLIP
  --start START
  --end END
  --text TEXT           the words said, for pace
```

</details>
