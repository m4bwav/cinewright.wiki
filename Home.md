cinewright is film craft for AI video. It makes an agent plan a film like a crew and check it like a script supervisor, so shots generated separately keep the same people, wardrobe, props, eyelines, screen direction and light. Each shot is a generator-neutral shot card; a compiler turns a card plus the project's bibles into one video model's prompt.

It is sixteen agent skills in three plugins, plus one command-line tool, `cine.py` (Python 3.9+, standard library only). It never renders and makes no network calls: writing a prompt never starts a paid render.

The smallest real example is the worked example in the repository. A planted mistake in its third shot (the camera crosses the line between two people) is caught before anything is rendered:

```sh
python scripts/cine.py continuity diff examples/three-shot --with examples/three-shot/planted/1C.json
```

```text
ERROR 1C EYELINE: Tomas looks frame-left at Maren; from side B the eyeline must be frame-right
continuity diff: 3 cards, 2 errors, 0 warnings
```

(Abridged: the full output, with the AXIS error before it, is on [Commands](Commands#continuity).)

## Pages

- [Getting started](Getting-Started): install on Claude Code, Copilot CLI, `gh skill` or claude.ai, and the first commands.
- [The skills](The-Skills): what each of the sixteen skills owns, by plugin.
- [The pipeline](The-Pipeline): brief to script, shot cards, bibles, continuity, compiled prompts and take review.
- [Commands](Commands): every `cine.py` command group, with real output.
- [Command list](Command-List): every command of `cine.py` 0.6.43 with its options, from the tool's own help.
- [Video models](Video-Models): the nine model cards the compiler targets.
- [FAQ](FAQ): rendering, costs, which model, privacy, other hosts.
- [Works with](Works-With): the plugins it pairs with and why.
- [Versions and upgrading](Versions-and-Upgrading): the releases and what changed.
- [Development](Development): tests, the knowledge base, budgets, how a release is made.

Elsewhere: the [README](https://github.com/m4bwav/cinewright#readme), the [releases](https://github.com/m4bwav/cinewright/releases) and the [issues](https://github.com/m4bwav/cinewright/issues). The current release is 0.2.0 (2026-10-24).
