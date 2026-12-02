# Ingredients with the ancestral CFG++ sampler

This repeats the [deterministic Euler comparison](../README.md) with `--sampler euler_ancestral_cfg_pp`. Both renders use the same [PNG](../reference.png), [positive prompt](../prompt.txt), seed 7, model and adapter weights. The CLI uses its default negative prompt.

| Output | Code revision | Still reference |
| --- | --- | --- |
| [Main video](./main.mp4) | `6a25c29131bb5a99720f1d3a668b5bd435188a00` | One frame |
| [PR video](./pr254.mp4) | `c742f9d2ae0033fc3a1456837b6e48340670e185` | Repeated over 121 frames |

![Main above, PR below, sampled at frames 0, 30, 60, 90 and 120](./comparison.jpg)

Run from the parent directory with the same model pack and adapter specified there. Set OUTPUT separately for each revision.

```sh
LTX2_VAE_DECODE_BUDGET_GB=2 LTX2_LORA_MODE=unfused \
ltx-2-mlx ic-lora --model "$MODEL" --lora "$LORA" 1.0 \
  --video-conditioning reference.png 1.0 --single-stage --low-ram \
  --sampler euler_ancestral_cfg_pp -H 448 -W 768 --frames 121 --frame-rate 24 \
  --seed 7 -p "$(cat prompt.txt)" -o "$OUTPUT"
```
