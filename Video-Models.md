`cinewright-genvideo` ships one model card per video model. A card's `## Compile` block drives `compile`: prompt order, length limits, durations, aspect ratios, and a list price for the cost estimate. Each card has a `last_checked` date, and `compile` prints it so you know how fresh the limits and prices are.

The cards of 0.6.43:

| Card | Model |
|---|---|
| `veo-3-1.md` | Google Veo 3.1 |
| `kling-4.md` | Kling 4.0 |
| `kling-3.md` | Kling 3.0 |
| `happywan.md` | HappyWan (hosted; the open Wan is still 2.2) |
| `muse-video-2.md` | Muse Video 2 |
| `pixverse-v7.md` | PixVerse V7 |
| `runway-gen-4-5.md` | Runway Gen-4.5 |
| `luma-ray-3-2.md` | Luma Ray3.2 |
| `seedance-2-5.md` | Seedance 2.5 and 2.6 |
| `gemini-omni.md` | Gemini Omni 1.2 Flash |
| `minimax-h3.md` | MiniMax H3 (open weights; the weights and their output are barred in the USA, the EU, the UK and South Korea without a permit) |
| `ltx-2.md` | LTX-2.5 (open weights) |
| `sana-video-2-5.md` | SANA-Video 2.5 (open weights; text only, no start picture) |
| `wan-2-2.md` | Wan 2.2 (open weights) |
| `viggle-remake.md` | Viggle Remake (repair and motion remake; a LoRA on MiniMax H3, so `compile` does not write its prompt) |

Pick a model with `--model`, for example `--model veo` or `--model minimax-h3`. A model with no card is refused ([Commands](Commands#compile)).

Model cards change faster than anything else in the plugin. Maintainers refresh them with the `cinewright-curate` skill; between releases the repository's `main` branch may carry newer cards than the release ZIPs.
