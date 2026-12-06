Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `cine.py` starts.** The Python is older than 3.9. Install a newer one.

## ffmpeg

- **`ffmpeg not found on PATH. qc and takes lastframe need it`** (or the same for `ffprobe`). Install ffmpeg, which brings ffprobe: [Install ffmpeg](Install-Ffmpeg). If you just installed it, open a new terminal or restart the agent.

## Ollama

- **`qc judge` fails with `URLError` and `Connection refused`.** Ollama is not running, or runs elsewhere. Start it, or set `CINE_VLM_HOST`. See [Install Ollama](Install-Ollama).
- **`model ... not found`.** Pull the model first: `ollama pull gemma4:26b`, or pass `--model`.

## The plugin

- **The craft skills give odd prompts or none.** Install the core `cinewright` plugin first; the craft skills compile through its model cards ([Getting started](Getting-Started#install)).
