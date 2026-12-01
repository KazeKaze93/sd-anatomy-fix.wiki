# Getting Started

## How it works

Image models get anatomy wrong in predictable ways, and regenerating the area usually gives a different mistake rather than a correct hand. Anatomy Fix has no detectors (no YOLO, no MediaPipe). You outline the problem and choose a tool; the tool draws a rough draft into the mask (five tapered fingers where you drew five strokes, an iris where you placed it, a copy of the good earring where the bad one is). Then the loaded checkpoint runs an inpaint pass over the mask at moderate denoise and turns the draft into part of the picture.

Every fix follows the same four steps:

1. **Mask.** Outline the area.
2. **Draft.** The tool you picked draws into it. The editor shows a live preview of the draft before the model runs.
3. **Model pass.** An img2img inpaint over the mask with the loaded checkpoint.
4. **Variants.** Several results per run, ranked as a hint; you pick the best.

Behind step 3, a place that was erased first gets a background pass at high strength, with a prompt that names only what lies behind it. The drawn parts then get their own pass at their own strength (with the guide, when there is one). Each pixel has a strength value: how strongly the model may repaint it.

The default tool is Bones. See [[Tools]] for all tools and presets.

## A1111 / Forge / reForge

1. Generate or load an image so it shows in the gallery.
2. Open the editor with the hand icon under **Generate** or the ✋ button under the gallery.
3. Outline the area and mark the fix with a tool.
4. Run the pass and pick a variant.
5. **To gallery** puts the chosen variant back into the gallery. **Save** saves it the way the WebUI saves its own images.

The pass uses the loaded checkpoint. Turn on **Soft edges** (under Model pass, where the host supports soft inpainting) to have each pixel repainted as strongly as the Strength view shows, so drawn parts fade into the picture instead of ending at the edge of a patch.

## ComfyUI: Anatomy Fix node

1. Add **Anatomy Fix** (image/postprocessing) after VAE Decode.
2. Connect the image, the checkpoint's model, CLIP and VAE, the prompt the picture was made with, and, for a Guide, a ControlNet.
3. Queue the workflow once, so the node has the image.
4. Click **Open editor** on the node, mark what to fix and close the editor. The editor keeps everything in the node.
5. Queue the workflow again. The node runs the passes and returns the variants (best first), the draft, and the mask of the worked area.

Turn on **differential_diffusion** on the node to have each pixel repainted as strongly as the strength map says, so drawn parts fade into the picture at their edges.

## ComfyUI: Anatomy Fix Draft node

Use **Anatomy Fix Draft** instead when you want to run the pass with your own inpaint model or detailer. It opens the same editor (Run is off there) and runs no pass. It returns:

- the draft;
- the mask;
- the strength map, which works as the mask of a Differential Diffusion pass at a denoise of 1.0.

## Tips

- Name what lies behind a masked area in the prompt; erased places are filled from it.
- Name the eye color in the prompt when fixing eyes, or the pass may change it.
- Variants are a hint, not a judge: look at them yourself.
- Results are not guaranteed. The tool raises the odds of a good result; it is not a deterministic edit. See [[Known Limitations]].
