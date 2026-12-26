# Dehaze for Nuke

Reduce atmospheric haze in a single frame using AOD-Net and Nuke’s local Inference nodes.

**Licence scope** · Ranjith’s Nuke group is MIT licensed. The CAT is shared under the upstream repository’s MIT notice. Coverage of converted weights, including commercial use and redistribution, remains uncertain. Read [the original notice and provenance](LICENSE.txt) before use.

[View before and after on VFXPortal](https://vfxportal.com/tool-dehaze) · [Download v01 with both files](https://github.com/thetopicroomsvfx-debug/Dehaze/raw/refs/heads/main/dist/Dehaze-v01.zip)

| Before | After · Dehaze |
| :---: | :---: |
| ![Red berries and trees in a foggy field](https://vfxportal.com/releases/Dehaze/before.jpg) | ![Dehazed field with stronger contrast in the trees and berries](https://vfxportal.com/releases/Dehaze/after.jpg) |

Original photo courtesy of [Pixabay](https://pixabay.com/). The processed image shows the output of Dehaze. Both previews are for display only.

## Quick start

1. Extract the ZIP to a stable folder accessible to the machines that will render your shot.
2. Drag `Dehaze_lite.nk` into Nuke and connect your scene-linear plate to `De_Haze`.
3. In the Dehaze tab, set **Model File** to the extracted `aodnet_dehaze.cat`. Both Inference nodes use this path.
4. Turn **X2** off for a single pass. Set **Mix** to 1 to see the first pass, then reduce it to taste. X2 blends in a second pass at 50% and is on by default. Disable the group to compare with the original.

## Before using on a shot

The source script was saved in Nuke 17.0v1. The packaged path change has not been tested in Nuke. Both Inference nodes default to CPU. The graph uses local files and requires no model downloads after extraction.

Check your OCIO roles. The group converts from scene_linear to color_picking and back. The model clamps RGB to 0–1, so negative values and highlights can clip. Check the sky, fine edges and shadow detail at full resolution. Review moving footage for flicker.

## Credits

AOD-Net by Li et al. · [PyTorch implementation and checkpoint](https://github.com/MayankSingal/PyTorch-Image-Dehazing) · Original MIT notice © 2018 SMonk.
