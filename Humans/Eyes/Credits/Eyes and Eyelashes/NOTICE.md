# Eyeballs with upper and lower eyelashes

The MakeHuman team created the eye meshes, iris and sclera texture, eyelashes, facial skin, and base mesh. Kasper Olesen’s CharacterCreator project provides the assembled character and its processed textures under CC0 1.0 Universal. Attribution is optional. The same dedication applies to the changes and preview in this folder.

[CharacterCreator asset and license notes](https://github.com/kblood/CharacterCreator/blob/852e48f316b90a0937234886630e4fb4cdfd1f78/LICENSE-NOTES.md) · [Asset credits](https://github.com/kblood/CharacterCreator/blob/852e48f316b90a0937234886630e4fb4cdfd1f78/output/asset_licenses.json) · [Original GLB](https://raw.githubusercontent.com/kblood/CharacterCreator/852e48f316b90a0937234886630e4fb4cdfd1f78/output/base_body.glb) · [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)

## Model

Each eyeball has its own rotation pivot at the fitted center of the sclera. Its scleral surface continues around the back using the same material and a joined rim. The front includes the textured iris, pupil, and cornea. The paired lid sections retain their face texture and normal map. Separate upper and lower lash rows use the original strand opacity texture.

Rotate `Eyeball.L` or `Eyeball.R` to change gaze. Each eye’s corresponding `Lids` and `Eyelashes` objects remain fixed. L and R follow the character’s anatomy. The front faces positive Z in glTF, with positive Y upward. The centers are 57.8 millimeters apart. The asset uses meters.

This edition crops the lid area, trims the internal eye socket, separates the two sides, fits the rotation pivots, closes and smooths the rear of the eyeballs, adjusts the iris color and corneal transparency, and removes the character rig and remaining body parts. The preview shows the forward gaze. The globe reference shows one eyeball from the front, side, and back with the lids and lashes hidden.
