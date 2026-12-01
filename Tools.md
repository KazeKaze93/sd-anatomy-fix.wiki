# Tools

The interface is built from general tools with presets, not from modes "for fingers" or "for eyes": the same tool fixes different body parts. The default tool is Bones. Bones and Guide share one set of strokes, so switching between them does not require redrawing. Tools that need ControlNet are disabled when it is missing and say what to install.

| Tool | Presets | Needs |
|---|---|---|
| Bones | finger; toe; two-segment limb with a joint; fan of five (hand, foot) | Nothing |
| Erase | small area; large area | Nothing |
| Split | dividing line | Nothing |
| Donor | copy; copy again; mirror | Nothing |
| Template | eye (with gaze direction); teeth | Nothing |
| Guide | depth; skeleton; outline | ControlNet (built into Forge / reForge; connected to the node in ComfyUI) |
| 3D | hand; foot | Nothing; ControlNet for its guides |
| Variants | tip count; symmetry; likeness | Nothing |

## Bones

You draw bone strokes. The tool draws tapered drafts along them in a color sampled nearby (skin or fabric), with the lighting of the surface and an outline for anime. The count and the positions come from your strokes.

- **Finger**, **toe**: one stroke per digit.
- **Fan of five**: five bones of a hand or a foot from one line.
- **Two-segment limb with a joint**: for redrawing an arm or leg. When the limb is a sleeve, pick its color yourself: the sample next to the stroke is often skin or background.

## Erase

Removes what should not be there.

- **Small area**: fills with the surrounding surface.
- **Large area** (for example an extra limb): a fill is not enough, so the erased place gets a model pass at high denoise.

## Split

For fused parts. Draw a dividing line; the tool draws a crease shadow along it.

## Donor

Takes a good fragment from the same image (a finger, an eye, a button, an earring) and puts it in place of the bad one, matching size and tilt.

- **Copy**: one fragment to one place.
- **Copy again**: one fragment to several places, for a row of buttons.
- **Mirror**: for front-facing eyes and paired details such as ears.

Outline a donor fragment tightly: whatever lies around it inside the outline comes along.

## Template

Drawn from points.

- **Eye**: two corners and the iris circle. Iris, pupil and highlight take their color from the healthy eye. A separate **gaze direction** handle shifts the irises of both eyes together. Set the lids and the iris size to match the healthy eye.
- **Teeth**: an open mouth from its corners and the inner edges of the lips; the upper row (and the lower, when asked) as one white band or as single teeth.

## Guide

The same Bones and Template marks rendered as a guide image for ControlNet. Only the pass over the drawn parts follows it.

- **Depth**: fingers as cylinders.
- **Skeleton**: a hand in the OpenPose style.
- **Outline**: the edges of the drawn parts, with the picture's own edges around them.

On A1111-family hosts this uses the ControlNet built into Forge and reForge, with models in `models/ControlNet`; a union model (xinsir promax) covers all three. It is not available with AUTOMATIC1111 and its ControlNet extension. In ComfyUI, connect a ControlNet to the node. A guide earns its keep at high strength: at the default 0.5 the drawn fingers already hold the shape; at 0.75 a depth guide kept fingers solid where they came out half transparent without one.

## 3D

A hand or a foot built in 3D from a rounded palm (sole) and capsules for the fingers (toes), rasterized by the extension itself (no 3D library).

- Hand poses: open, relaxed, fist, point, peace, thumbs up, grip.
- Foot poses: flat, curled, spread.
- Adjustable: a bend for each finger, spread, turn and tilt.

Place it with a line from the wrist to the middle fingertip. It is drawn as the draft in the skin's color and, with a Guide, as its depth, skeleton or outline. A mannequin is on the roadmap.

## Variants

N results per run, sorted without neural networks. The ranking is a hint, not a judge.

- **Tip count**: skin inside the mask is found by color, the blob is skeletonized, and the number of end points is compared with the number of finger strokes.
- **Symmetry**: one eye is mirrored and compared with the other.
- **Likeness**: a copy is compared with its donor fragment.

Limbs have no ranking, so pick among their variants yourself.
