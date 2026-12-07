# Smiling face scan

Face Scan By Thunk3d Archer S by Diana Liu, credited in the original file as Thunk3D scanner. The creator identifies the instrument as the Thunk3D Archer S handheld scanner. [Original model](https://sketchfab.com/3d-models/face-scan-by-thunk3d-archer-s-0c722080ac954ddcb10d033dca04d21f) · [Creator](https://sketchfab.com/Diana123456)

The original and this adaptation are available under Creative Commons Attribution 4.0 International. Credit the creator, link to the license, and describe changes when redistributing. The original model was obtained through the Allen Institute for AI Objaverse archive. [License](https://creativecommons.org/licenses/by/4.0/) · [Archived model](https://huggingface.co/datasets/allenai/objaverse/resolve/main/glbs/000-089/0c722080ac954ddcb10d033dca04d21f.glb)

## What the scan captures

The facial surface extends from the forehead to the chin. It captures a smile with closed eyes, visible teeth, and several small gaps around the mouth. The temples have some scan noise. The sides and back of the head, scalp, and ears are outside the scan. The source does not identify the subject or specify their gender. Color comes from samples stored on the mesh. The expression is fixed.

## Changes and scale

The source draw calls were joined and duplicate geometry was cleaned. Geometry was reduced to 467,917 triangles and 236,298 exported vertices. Captured RGB was interpreted as sRGB and converted to linear glTF vertex color. A rough surface material was added.

The face is centered on its bounding box, upright on positive Y, with the nose facing positive Z. Source units were interpreted as millimeters. This produces an estimated width of 138.4 mm, height of 174.6 mm, and depth of 87.2 mm. The creator provides no independent measurement of the subject.
