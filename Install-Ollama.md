**Ollama is optional.** cinewright uses it for one command, `qc judge`, which asks a local vision model for a second opinion on a take. Everything else works without it.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
ollama --version
```

If it prints `ollama version is` and a number, skip to [Pull the judge model](#pull-the-judge-model). If it prints `'ollama' is not recognized` or `command not found`, install it below.

## Hardware

`qc judge` uses `gemma4:26b` unless you name another model with `--model` or the `CINE_VLM_MODEL` variable. A model that size wants a graphics card with about 16 GB of memory, or plenty of system memory and patience on a CPU. Not tested here with `gemma4:26b`; the size guide is from the [Ollama model library](https://ollama.com/library), read 2026-12-06. A smaller vision model works too, with less reliable verdicts: check it against your own with `qc agree` before trusting it.

## Windows

1. Go to the official download page, <https://ollama.com/download/windows>, and click **Download for Windows**.
2. Run `OllamaSetup.exe` and click **Install**. Ollama starts in the system tray when it finishes.
3. Close the terminal and open a new one.

Or with winget:

```sh
winget install --id Ollama.Ollama --exact
```

## macOS

Not tested on macOS; written from <https://ollama.com/download/mac>, read 2026-12-06.

1. Download the app from that page, open the `.zip`, and drag **Ollama** into Applications.
2. Open it once; it adds the `ollama` command.

## Linux

Not tested on Linux. The official guide at <https://github.com/ollama/ollama/blob/main/docs/linux.md> offers a manual install from a release archive; read it and follow its "Manual install" steps.

## Pull the judge model

```sh
ollama pull gemma4:26b
```

This downloads several gigabytes once. Then check the server answers:

```sh
curl http://localhost:11434/api/version
```

## Check the install

```sh
ollama --version
```

```text
ollama version is 0.40.19
```

That is from Windows 11 on 2026-12-06; `curl http://localhost:11434/api/version` printed `{"version":"0.40.19"}`.

## If something goes wrong

- `qc judge` fails with `URLError` and `Connection refused`: Ollama is not running. Start the Ollama app, or run `ollama serve` in its own terminal.
- `model "gemma4:26b" not found`: run `ollama pull gemma4:26b`, or pass `--model` with a model you have (`ollama list` shows them).
- Ollama on another machine: set `CINE_VLM_HOST` to its address, such as `http://192.168.1.20:11434`.
- More in [Troubleshooting](Troubleshooting).
