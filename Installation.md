# Installation

Anatomy Fix is one repository for both hosts. Its core needs only numpy, OpenCV and Pillow, which both hosts already ship. The editor comes prebuilt in the repository, so no Node.js is needed to install it.

## AUTOMATIC1111 / Forge / reForge

1. In the WebUI, open **Extensions > Install from URL** and enter `https://github.com/KazeKaze93/sd-anatomy-fix`, or clone it into `extensions/`:

   ```
   git clone https://github.com/KazeKaze93/sd-anatomy-fix extensions/sd-anatomy-fix
   ```

2. Restart the WebUI.

After the restart there are two ways to open the editor, both on the image the gallery shows:

- a hand icon in the row of tools under **Generate**;
- a ✋ button under the gallery.

There is no Gradio tab: the editor opens as a page over the WebUI.

### Optional: Guide (ControlNet)

The **Guide** tool uses the ControlNet built into Forge and reForge, with its models in `models/ControlNet`. A union model (xinsir promax) covers depth, skeleton and outline. With AUTOMATIC1111 and its ControlNet extension the Guide is shown as not available. A ControlNet model takes about 2.5 GB of VRAM more.

### Optional: Soft edges

**Soft edges** sits under Model pass where the host has soft inpainting: AUTOMATIC1111 1.8+, Forge, reForge.

## ComfyUI

1. Clone the repository into `custom_nodes/`:

   ```
   git clone https://github.com/KazeKaze93/sd-anatomy-fix
   ```

   (run it inside the `custom_nodes` folder).
2. Restart ComfyUI.

Two nodes become available:

- **Anatomy Fix** (category image/postprocessing): opens the editor and runs the model passes.
- **Anatomy Fix Draft**: opens the same editor and runs no pass, for use with your own inpaint model or detailer.

See [[Getting Started]] for how to wire them.

## After an update

The editor files keep fixed names. If the browser still shows the old editor after an update, do a hard refresh (Ctrl+F5).
