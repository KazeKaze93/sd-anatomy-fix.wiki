# Known Limitations

Anatomy Fix raises the odds of a good result; it is not a deterministic edit. It has been checked on reForge and ComfyUI with anime pictures. Realistic pictures are not tested yet.

## Eyes

- **Donor with Mirror works front-facing only.** In three-quarter and profile views the far eye is narrower and smaller; use the eye Template there.
- **The eye Template is a plain drawn eye.** At the default strength (0.5) the pass turns it into an eye in the picture's style and keeps its shape, iris position and gaze; at lower strengths more of the plain drawing stays. Set the lids and the iris size to match the healthy eye, and name the eye color in the prompt. Where a healthy eye exists and the face is seen from the front, Donor with Mirror gives a closer match.

## Limbs

Limbs are the riskiest part. A redrawn arm came out in every variant, but the erased strip where the old arm lay is filled from the background prompt, and next to the body it can turn into a hedge or a wall.

- Mask only the arm.
- Name what is behind it in the prompt.
- Pick among the variants yourself: there is no tip count for limbs.
- When the limb is a sleeve, pick its color: the sample next to the stroke is often skin or background.

## Small areas and details

- **Areas of tens of pixels fix poorly** with any approach.
- **Small details need room around them.** A button or an earring is shown to the model in a square of at least 320 pixels of the picture, so it sees the coat or ear around it. In a tighter square the model paints what the prompt names (a face, skin) into the patch.
- **Outline donor fragments tightly**: what lies around the fragment inside the outline comes along.
- **Ranking paired details is a weak hint.** The copy and its fragment sit on different backgrounds and likeness is judged in gray, so a copy in a slightly different color can rank first.

## Erase on busy backgrounds

The fill takes the colors around the erased place, not its texture. Over sky or a plain wall it works; over a pattern (for example a blossoming tree) it leaves a flat smear, and at higher strength the model may draw a petal or a finger back into it. Over a pattern, redraw the group of fingers with Bones in a tight mask instead of erasing one finger.

## Guide

- On the A1111 family it needs Forge or reForge for now (their built-in ControlNet). With AUTOMATIC1111 and its ControlNet extension the Guide is shown as not available.
- At the default strength 0.5 a guide changes little; it helps at higher strength (0.75).
- A ControlNet model takes about 2.5 GB of VRAM more.

## 3D hand and foot

- One set of proportions: fingers are shorter and spread less than in many drawn hands. The model is placed by a line and posed, not fitted to the old hand.
- Paint only the bad hand with the mask and name what lies behind it: the masked place the model does not cover goes to a background pass. Near a person that pass can still draw a second head or a shape behind the hand, even with people in its negative prompt. Keep that place small and pick among the variants.
- Bent-finger poses held only partly at strength 0.75; the open hand came through best.

## Editor shows an old version after an update

Do a hard refresh in the browser (Ctrl+F5).
