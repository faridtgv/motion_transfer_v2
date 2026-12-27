# Motion Transfer v2.0 for MiniMax H3: compact ComfyUI workflow

Give it **a video** (how things move) and **a picture** (what they look like). It returns the picture doing the video's move. It works on people, animals and objects.

This is a tidier version of the workflow by **Alissonerdx**: 42 boxes on the main canvas instead of 254, in five numbered steps plus an optional upscale. The rest is folded inside five boxes that you can open.

| Workflow | What it is | Get it |
|---|---|---|
| **Compact** | Five steps, left to right, plus an optional upscale (step 6), with a live preview | [`motion_transfer_v2_compact.json`](motion_transfer_v2_compact.json) |
| **Original** | The full version by Alissonerdx, with up to 4 pictures and more switches | [Download from the author's page](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/workflows/minimax_h3_motion_transfer_workflow_v2.0.json) |

## How to use it

1. **Clip + picture.** Load your video and your picture.
2. **Who replaces who.** Fill in the text in [brackets]. Be specific: "the performer in the wide black hat", not "the main subject".
3. **Length, size, dial, steps.** Set the length, and match the shape of your clip or its edges are cropped. The steps are in 3e: one number is one step. Leave it at 6 to start, because the speed LoRA is made for that.
4. **Check the prompt.** A small AI writes the full prompt. After the run, read box 4a. If something is wrong, copy the text into 4c, correct it, set 4b to `true` and run again.
5. **Watch it render + result.** The live preview shows the video while it is being made, so you can stop a bad run early. You get the video, plus a side-by-side of clip, picture and result.
6. **Upscale (optional).** Happy with the result? Set 6a to `true` and run again with the same seed. It makes a bigger version and cleans up hair and edges. 6b sets the size, 6d the steps. The first result stays saved.

| Problem | Try |
|---|---|
| The wrong thing is replaced, or something odd appears | Correct the prompt (step 4). Start here. |
| The motion or timing does not follow | Dial 3c up to `1.0` |
| The old shape will not go away | Dial 3c down to `0.6`, and describe the new shape |
| Something you wanted to keep has changed | Give a picture of it. The LoRA copies motion, not looks. |
| You want only the motion, with a new background | Set 2b to `true` and describe the place in step 2 |
| Out of memory | A smaller size in 3b, or a shorter length |
| Out of memory in step 6 only | A smaller size in 6b |

**Two characters:** select the three "Picture 2" boxes and press Ctrl+B to turn them on. Then say in step 2 who each picture replaces.

## What you need

**A recent ComfyUI.** Tested on 0.50.0.

**Custom nodes** (ComfyUI Manager can install them):
[TARA-H3](https://github.com/alisson-anjos/TARA-H3) ·
[KJNodes](https://github.com/kijai/ComfyUI-KJNodes) ·
[VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite) ·
[RMBG](https://github.com/1038lab/ComfyUI-RMBG) ·
[H3 Latent Upscaler](https://github.com/LBH-123-AI/Comfyui_Minimax_h3_latent_Upscaler)

Don't want the upscale? You can delete the group "6 · UPSCALE" and box E. Then you don't need the H3 Latent Upscaler node or the two step 6 files below.

**Models**, about 55 GB in total:

| File | Folder in `ComfyUI/models` | Size |
|---|---|---|
| [minimax_h3_ref2va_pruned_int8_convrot](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/diffusion_models/minimax_h3_ref2va_pruned_int8_convrot.safetensors) | `diffusion_models` | 21.0 GB |
| [qwen3vl_32b_minimax_h3_nvfp4_awq](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) | `text_encoders` | 15.7 GB |
| [qwen3.5_9b_int8_convrot](https://huggingface.co/Comfy-Org/MOSS-Image/blob/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors) (writes the prompt) | `text_encoders` | 9.8 GB |
| [minimax_h3_video_vae_fp16](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/vae/minimax_h3_video_vae_fp16.safetensors) | `vae` | 5.2 GB |
| [minimax_h3_audio_vae_fp32](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/vae/minimax_h3_audio_vae_fp32.safetensors) | `vae` | 0.6 GB |
| [pika_h3_flex_ref2va_v1_bf16](https://huggingface.co/Comfy-Org/MiniMax-H3/blob/main/loras/pika_h3_flex_ref2va_v1_bf16.safetensors) (6-step speed LoRA) | `loras` | 2.0 GB |
| [minimax_h3_motion_transfer_v2.0_ref2va_fro99](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/loras/minimax_h3_motion_transfer_v2.0_ref2va_fro99.safetensors) | `loras` | 0.4 GB |
| [minimax_h3_latent_upscaler_3d_conv_v1_bf16](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/blob/main/minimax_h3_latent_upscaler_3d_conv_v1/minimax_h3_latent_upscaler_3d_conv_v1_bf16.safetensors) (step 6) | `latent_upscale_models` | 0.7 GB |
| [minimax_h3_lms_v1.0_repair_fro99](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/loras/minimax_h3_lms_v1.0_repair_fro99.safetensors) (step 6) | `loras` | 0.1 GB |

If a file sits in a subfolder, pick it again in the "MODEL FILES" group.

On a 24 GB card, about 4 seconds of vertical video at 576 x 1024 took 6 to 9 minutes, without step 6.

## Credits

- Motion Transfer v2.0 LoRA, TARA-H3 and the original workflow: **Alissonerdx** ([model page](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI), [guide](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/docs/motion-transfer-v2.md), [Buy Me a Coffee](https://buymeacoffee.com/nrdx))
- H3 Latent Upscaler: [LBH-123-AI](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler).
- Base model: [MiniMaxAI](https://huggingface.co/MiniMaxAI/MiniMax-H3). ComfyUI files: [Comfy-Org](https://huggingface.co/Comfy-Org/MiniMax-H3).

## Licenses

No model files are included here. The LoRA has its own [license](https://huggingface.co/Alissonerdx/Minimax-H3-ComfyUI/blob/main/LICENSE_MOTION_TRANSFER.md): commercial videos are allowed, hosted services are not, and companies above US $1 million in yearly revenue must credit it. The MiniMax H3 base model has [separate rules](https://huggingface.co/MiniMaxAI/MiniMax-H3), so check those too.
