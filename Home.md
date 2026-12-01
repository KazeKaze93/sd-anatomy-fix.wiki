# Anatomy Fix

Anatomy Fix (`sd-anatomy-fix`) fixes the anatomy and detail mistakes of image models by hand. Instead of detecting and regenerating an area the way ADetailer does, you mark the spot and pick a tool; the tool draws a rough draft into the mask, and the checkpoint you already have loaded blends it in with an inpaint pass. It targets extra, fused or missing fingers and toes, extra or twisted limbs, mismatched eyes, crooked teeth and ears, and paired details such as buttons, straps, earrings and epaulettes.

It is for people who generate images locally and want a controlled way to repair a specific defect rather than rerolling the area. Current version: 0.2.0.

![Fixes, before and after: a misshapen button, teeth](https://raw.githubusercontent.com/KazeKaze93/sd-anatomy-fix/main/docs/images/hero.jpg)

## Supported hosts

- AUTOMATIC1111, Forge and reForge, as an extension.
- ComfyUI, as a node (**Anatomy Fix**) plus a draft-only node (**Anatomy Fix Draft**).

Both load the same repository. It is developed and checked on reForge and ComfyUI with anime pictures; AUTOMATIC1111 and Forge are expected to work but are not tested yet.

## Pages

- [[Installation]]: installing on each host and what appears after a restart.
- [[Getting Started]]: the pipeline and a first fix in each host.
- [[Tools]]: Bones, Erase, Split, Donor, Template, Guide, 3D and Variants.
- [[Known Limitations]]: what works poorly and how to work around it.
- [[Development]]: where the developer documentation lives.

## Links

- [Releases](https://github.com/KazeKaze93/sd-anatomy-fix/releases)
- [Discussions](https://github.com/KazeKaze93/sd-anatomy-fix/discussions)
- [Issues](https://github.com/KazeKaze93/sd-anatomy-fix/issues)
- [Roadmap](https://github.com/KazeKaze93/sd-anatomy-fix/blob/main/ROADMAP.md)
