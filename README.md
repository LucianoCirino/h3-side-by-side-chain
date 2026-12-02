# H3 side by side chain

Character swaps with MiniMax H3: no character LoRAs, no Viggle, no masking the character. Just prompting and latent pinning, chained so it can run as long as you want.

![original vs swap](docs/compare.gif)

*Left: the original game footage. Right: the swap, rendered on one RTX 5070 Ti.*

![what is kept and what is rendered](docs/how_it_works.gif)

*What H3 actually renders: the original video pinned on top, the swap drawn below it while copying it. Only the bottom is kept.*

## How it works

**The canvas and the mask.** The original video goes in the **top strip** of a 1472x1280 canvas. The noise mask is **black (0) on the top strip**, so it's kept exactly as is, and **white (1) on the bottom**, so H3 draws it. The original side doesn't have to be the same size as the rendered side: here it's a 788x444 box, so most of the resolution goes to the new video. At the end, only the bottom is cropped out.

![canvas, mask, final](docs/how_canvas.png)

**The noise.** Sampling starts with the bottom as pure noise, and over the 6 steps it turns into the picture. The top strip stays the original footage at every step, and H3 copies its motion, timing and camera into the bottom.

![the 6 steps](docs/how_noise.png)

**The prompt** describes the **whole frame**: the top strip (the original) and the bottom (the swapped character doing the same thing), with timestamps. Getting the prompt right is most of the work.

**Chaining.** Each piece starts with the **last 22 frames of the piece before**, copied from its real **latent** (Geiru Context), not from decoded video, so there are no colour seams at the joins. Geiru Keystone + Keystone Attention pull every piece toward piece 1's first frame, so a long chain doesn't get darker.

![how the pieces chain](docs/how_chain.png)

## What's happening, step by step

The example is the first 22 s of my **Geiru Theft Auto** video, made with the ENDLESS workflow in 3 runs (192 frames each).

**1. The source**: the original game footage.
[`docs/1_source.mp4`](docs/1_source.mp4)

![source](docs/step1_source.jpg)

**2. Three separate renders, before the cut**: one run each. Every render is the full 1472x1280 canvas: the **original on top**, pinned and untouched, and **H3's render below**, copying the motion and timing from the top. They overlap a little in source time, because each one starts with the last 22 frames of the one before.
[`render 1`](docs/2_piece1_full_canvas.mp4) · [`render 2`](docs/2_piece2_full_canvas.mp4) · [`render 3`](docs/2_piece3_full_canvas.mp4)

![three separate renders](docs/step2_three_renders.gif)

**3. Chained, before the cut**: renders 2 and 3 drop their first 22 frames (copies of the end of the render before), and the three play back to back. Here are both joins, the last frame of one render next to the first kept frame of the next:
[`docs/3_chained_full_canvas.mp4`](docs/3_chained_full_canvas.mp4)

![chained, around the joins](docs/step3_chained_joins.jpg)

**4. The final video**: the bottom cropped out, with the source's sound.
[`docs/4_final_cropped.mp4`](docs/4_final_cropped.mp4)

![final](docs/step4_final.jpg)

## The two workflows

| file | what it is |
|---|---|
| `workflows/H3_side_by_side_ENDLESS.json` | **One piece per run.** Change the prompt (and optional stills) for the next part of the video and run again. The piece number goes up by itself, and each run continues from the saved latent of the one before. As long as you like. |
| `workflows/H3_side_by_side_DEMO_3pieces.json` | The same row **three times**, chained in one graph. One click renders a 22.9 s GTA example and joins it. |

Both are folded into labelled subgraphs, with notes on every section. The settings you change sit on the main canvas.

`example_outputs/demo_3pieces_joined.mp4` is the demo's output, with the workflow embedded (drag it into ComfyUI).

**ENDLESS:** settings on the left, then one row of labelled subgraphs: MODELS → CANVAS → PROMPT → GEIRU CHAIN → SAMPLE → SAVE.

![endless workflow](docs/workflow_endless.png)

**3-PIECE DEMO:** the same row three times, each one continuing from the row above, then JOIN.

![demo workflow](docs/workflow_demo.png)

## Install

**Node packs** (ComfyUI core does the rest):
- [Video Helper Suite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite)
- [KJNodes](https://github.com/kijai/ComfyUI-KJNodes) (low VRAM + Sage attention patches)
- [Geiru Context Suite](https://github.com/roycho87/geiru_context_suite) by roycho, **up to date** (needs [PR #10](https://github.com/roycho87/geiru_context_suite/pull/10), merged 2026-12-01: without it, the original side is redrawn from piece 2 on).

**Models** (names as in my setup; pick your own copies in the loaders):
- `minimax_h3_fl2va_pruned_int8_convrot` (diffusion model; Ref2VA works for this too)
- `pika_h3_flex_fl2va_comfy_bf16` (Pika flex FL2VA turbo LoRA, strength 1.0; other turbos should work)
- `qwen3vl_32b_minimax_h3_int8_convrot` (text encoder)
- `minimax_h3_video_vae_int8_convrot` and `minimax_h3_audio_vae_fp32`

**Example inputs:** copy the files in `example_inputs/` straight into `ComfyUI/input/` (not a subfolder: stock ComfyUI's loaders only list files at the top of `input/`).

## Using the ENDLESS workflow

1. **PIECE NUMBER** = 1, then run. Piece 1 is rendered, and its latent is saved to `output/<CHAIN FOLDER>/clip_00001.safetensors`.
2. Change the **PROMPT** (and **PICTURE 2** if you use it) for the next part of the source, then run again. The piece number goes up by itself.
3. Repeat. Each piece video is saved to `output/video/h3_side_by_side/`, already trimmed (the 22 shared frames are cut) and with the source's sound. Join them in order.

- **FRAMES PER PIECE** must be 17n + 5 (192 = 8 s), and the same for every piece of a chain. Where each piece starts in the source is worked out from it.
- **Re-roll a piece:** set the piece number back to it (counter on *fixed*) and change the seed or prompt. Its latent is overwritten, so later pieces continue from the new one.
- **PICTURE 2 is optional:** high-quality stills of the background from that part of the source. I mostly use them when the original side is much smaller than the rendered side, so H3 still sees the background in full detail. Otherwise leave it out (delete the node and its link).

## Settings that matter

- **lcm, 6 steps**, manual sigmas `1.0, 0.973, 0.923, 0.8, 0.571, 0.333, 0`, no CFG.
- **16 GB:** KJ Chunk FeedForward + Low VRAM Attention with **head_chunks 14**. Geiru Keystone Attention follows that number; at the default 4, its blend ran out of memory on a 209-frame piece. Tested on Linux with the 16 GB card driving no monitors (they're on a second GPU), so it had nearly all 16 GB. If your card also runs your desktop, keep 14, and if you still run out, make the pieces shorter (e.g. 141 frames).
- **Speed:** KJ Mem Eff Sage on the dense steps + ComfyUI's Block Sparse Attention on the middle steps. About **3x** plain attention on a 5070 Ti (needs a recent sageattention, RTX 40/50).

## Measured on one RTX 5070 Ti (16 GB)

- Demo, 3 pieces (192 + 209 + 192 frames at 1472x1280): **44 min** for all of it, model loading included.
- Endless: **10–16 min per piece** (each run loads the models and encodes its prompt again).
