# Ingredients IC-LoRA still-reference comparison

Both renders used the same illustrated reference sheet, prompt, seed, model files and Mac Studio. The PR branch includes the tested main revision.

| Output | dgrauet/ltx-2-mlx revision | Input to the reference encoder |
| --- | --- | --- |
| [main.mp4](./main.mp4) | `6a25c29131bb5a99720f1d3a668b5bd435188a00` | One pixel frame |
| [pr254.mp4](./pr254.mp4) | `ba1382545d955cbd39fbc6e0421b599f1e6381a2` | The same pixel frame repeated 121 times |

![Both outputs sampled at frames 0, 30, 60, 90 and 120](./comparison.jpg)

To reproduce, install each revision in turn and run the command below from this evidence directory. Set `MODEL` to the local dgrauet/ltx-2.5-mlx-q8 pack and `LORA` to the local Lightricks ltx-2.5-22b-ic-lora-ingredients-0.9.safetensors file. Give each revision its own output path.

```sh
LTX2_VAE_DECODE_BUDGET_GB=2 LTX2_LORA_MODE=unfused \
ltx-2-mlx ic-lora --model "$MODEL" --lora "$LORA" 1.0 \
  --video-conditioning reference.png 1.0 --single-stage --low-ram \
  -H 448 -W 768 --frames 121 --frame-rate 24 --seed 7 \
  -p "$(cat prompt.txt)" -o output.mp4
```
