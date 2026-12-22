The repository's map is [CODEMAP.md](https://github.com/m4bwav/cinewright/blob/main/CODEMAP.md) and its rules are in [AGENTS.md](https://github.com/m4bwav/cinewright/blob/main/AGENTS.md).

## Commands

<!-- commands: skip (the maintainers' scripts/cine.py, not the tool that ships) -->
```sh
python -m unittest discover -s tests     # tests
python scripts/cine.py kb lint           # schemas, links, copies, manifests
python scripts/cine.py budget            # size budgets (green, yellow, red)
python scripts/cine.py build             # copy shared/ into skills, rebuild indexes
python scripts/cine.py zip cinewright-continuity   # claude.ai upload ZIP in dist/
python scripts/cine.py kb due            # entries past their re-check interval
```

At v0.3.0 the suite runs 140 tests:

```text
Ran 140 tests in 95.859s

OK
```

## Shared files

Vocabulary, schemas and the runtime live in `shared/` and are copied into each skill by `build`, with a `copied from ... sha256:` header. Edit `shared/`, never the copies; `kb lint` fails on drift.

## Size budgets

`budget` measures what an agent loads: `SKILL.md` lines and tokens, description lengths, entry and model card sizes, the runtime, files per plugin, the ZIP. Each measure is green, yellow or red. At v0.2.0 the overall verdict was:

<!-- outputs: skip (last line of a 16-line table, shown alone) -->
```text
budget: YELLOW (tokens are bytes / 4, an estimate)
```

## Evals

`evals/run_evals.py` runs every skill's `evals/evals.json` headless (plan, run, report, regrade). Results stay outside the repository.

## Releases

<!-- commands: skip (the maintainers' scripts/cine.py) -->
A release carries one version across `.claude-plugin/marketplace.json` and the three plugins, a `vX.Y.Z` tag, and one claude.ai ZIP per skill (built with `cine.py zip`) attached to the GitHub release.
