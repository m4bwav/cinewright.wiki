## Does it render video?

No. `cine.py` writes prompts and parameter files and never calls a model. A render is a separate step you start, and `compile` prints an estimated cost first: "a render needs the user's go".

## Does it send anything over the network?

No. `cine.py` makes no network calls. `qc judge` talks to a local Ollama server you run yourself.

## Which video model should I use?

Any of the [nine with a card](Video-Models). The cards are written so the same shot cards compile to each; changing models means compiling again with another `--model`, not rewriting the film.

## Why did continuity refuse my shot?

Most often the camera crossed the line between two characters, which flips left and right for the viewer. Move the camera back to the first side, add a neutral shot between, or mark the card with `crosses_axis` and a `cross_reason` if the cross is meant ([The pipeline](The-Pipeline#continuity-before-render)).

## Do I need ffmpeg?

Only for `qc`, `takes lastframe` and `voice`, which read rendered clips.

## Can I use only some skills?

Yes. `gh skill install` takes single skills, and claude.ai takes one ZIP per skill. The craft skills need the core plugin's model cards to compile.

## Where do I report a problem?

In the [issues](https://github.com/m4bwav/cinewright/issues).
