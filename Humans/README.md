# Human models

## Detailed anatomy collection

### Hands

#### Hands for Remotion and Three.js

* [Studio right hand](Hands/Studio%20Right%20Hand%204K.glb) and [studio left hand](Hands/Studio%20Left%20Hand%204K.glb) each contain the 4K skin textures, a 25 joint finger rig, and a three second animation named `Relaxed index gesture`. Place the chosen GLB in a Remotion project's `public` directory, load it through `staticFile()`, and drive its animation time from the current frame divided by the frame rate. [Material and credits](Hands/Credits/Studio%20Right%20Hand%204K/NOTICE.md)
* [Scanned left hand](Hands/Scanned%20Left%20Hand%20Rig.glb) and [mirrored right hand](Hands/Scanned%20Right%20Hand%20Rig.glb) retain 800,000 triangles. Each includes a rig and a gentle finger flex. The surface was scanned and the fair skin color was authored. [Surface closeup](Hands/Scanned%20hand%20detail.jpg) · [Transparent 4K still](Hands/Scanned%20hand%204K%20transparent.png) · [Scan credit and modifications](Hands/Credits/Scanned%20Left%20Hand%20Rig/NOTICE.md)

![Four hand models rendered in Three.js](Hands/Hand%20comparison.jpg)

* [Artec fair left hand](Hands/Artec%20Fair%20Left%20Hand.glb). For closeups of nail edges and palm creases. This fixed pose keeps the 800,000 triangles of the original scan and adds a light skin material. [Closeup](Hands/Scanned%20hand%20detail.jpg) · [Credit and changes](Hands/Credits/Artec%20Fair%20Left%20Hand/NOTICE.md)
* [Fair right hand](Hands/Fair%20Right%20Hand.glb) and [fair left hand](Hands/Fair%20Left%20Hand.glb). Lightweight finger rigs with 1024 pixel skin maps. [Credit and changes](Hands/Credits/Fair%20Right%20Hand/NOTICE.md)
* [Elena rigged right hand](Hands/Elena%20Rigged%20Right%20Hand.glb). For animation closeups. It has modeled nails, textured knuckles, 22 working joints, and an opening and closing animation. Credit Elena FF and distribute adaptations under CC BY SA 4.0. [Credit and changes](Hands/Credits/Elena%20Rigged%20Right%20Hand/NOTICE.md)
* [Godot textured right hand](Hands/Godot%20Textured%20Right%20Hand.glb). A lighter rig with 26 joints, darker skin on the back, a lighter palm, and color, normal, and roughness maps. CC0. [Credit and changes](Hands/Credits/Godot%20Textured%20Right%20Hand/NOTICE.md)
* [Artec open left hand](Hands/Artec%20Open%20Left%20Hand.glb). An 800,000 triangle scan with palm creases and fingertip surface detail. It has a neutral material and a fixed pose. Credit Artec 3D. [Credit and changes](Hands/Credits/Artec%20Open%20Left%20Hand/NOTICE.md)
* [Artec right fist](Hands/Artec%20Right%20Fist.glb). A fixed, closed right hand with photographed skin. The texture is packed at its original pixel density. Credit Artec 3D. [Credit and changes](Hands/Credits/Artec%20Right%20Fist/NOTICE.md)

### Faces and hair

* [Smiling face scan](Faces%20and%20Hair/Smiling%20Face%20Scan.glb). A 467,917 triangle scan of a smiling face with closed eyes, visible teeth, and captured skin color. The scan extends from the forehead through the chin. [Credit and changes](Faces%20and%20Hair/Credits/Smiling%20Face%20Scan/NOTICE.md)
* [Platinum bob](Faces%20and%20Hair/Platinum%20Bob.glb) and [long dark braid](Faces%20and%20Hair/Long%20Dark%20Braid.glb). Each hairstyle is a separate mesh with a 2048 pixel hair texture, fitted to the MakeHuman base head. [Bob credit](Faces%20and%20Hair/Credits/Platinum%20Bob/NOTICE.md) · [Braid credit](Faces%20and%20Hair/Credits/Long%20Dark%20Braid/NOTICE.md)
* [Lee Perry Smith face](Faces%20and%20Hair/Lee%20Perry%20Smith%20Face.glb). A static scanned bust with closed eyes, photographic skin, a normal map, and a specular map. [Credit and license](Faces%20and%20Hair/Credits/Lee%20Perry%20Smith%20Face/NOTICE.md)

### Eyes and eyelashes

[Eyes and eyelashes](Eyes/Eyes%20and%20Eyelashes.glb). Two textured eyeballs, matching lids, and upper and lower lashes. Each globe has its own rotation pivot, so the gaze can change while the lashes stay attached to the lids. The model faces positive Z. CC0. [Credit and changes](Eyes/Credits/Eyes%20and%20Eyelashes/NOTICE.md)

### Neurons

[Preview the models in Three.js](Neurons/Neuron%20preview.jpg)

* [Human cortical pyramidal neuron](Neurons/Human%20Cortical%20Pyramidal%20Neuron.glb). Electron microscopy surface of H01 specimen 4039221194, a layer 5 neuron from human temporal cortex. The soma is at the origin. Some branches end at the tissue boundary. [Film credit and source](Neurons/Credits/Human%20Cortical%20Pyramidal%20Neuron/NOTICE.md)
* [Human cerebellar Purkinje cell](Neurons/Human%20Cerebellar%20Purkinje%20Cell.glb). Dendritic branches, soma, and recorded axon segment reconstructed from confocal tracing H13 Split 3. Both human reconstructions use physical meters. For a close camera shot, fit the model bounds or scale a parent group. [Film credit and source](Neurons/Credits/Human%20Cerebellar%20Purkinje%20Cell/NOTICE.md)
* [Myelinated neuron](Neurons/Myelinated%20Neuron.glb). Teaching illustration with selectable soma, nucleus, dendrites, axon, terminal arbor, and six myelin segments. Its dimensions are illustrative. [Film credit and source](Neurons/Credits/Myelinated%20Neuron/NOTICE.md)

### Brains

* [RISD brain scan](Brains/RISD%20Brain%20Scan.glb). For close views of a specimen’s outer surface. The mesh has 240,000 triangles and the original 4096 × 4096 color texture. Credit RISD Nature Lab. [Credit and changes](Brains/Credits/RISD%20Brain%20Scan/NOTICE.md)
* [Human Reference Atlas brain](Brains/Human%20Reference%20Atlas%20Brain.glb). For isolating regions. It preserves the original hierarchy of named structures. The atlas creators mirrored 141 anatomical structures to form the two hemispheres. Credit Human Reference Atlas. [Credit and source](Brains/Credits/Human%20Reference%20Atlas%20Brain/NOTICE.md)

## Original collection

![Library models rendered in Three.js](Preview.jpg)

## Right hand

[WebXR Right Hand.glb](WebXR%20Right%20Hand.glb) is a lightweight, plain gray right hand with a wrist and 25 joints in total. Its joints follow WebXR hand tracking conventions. When posing it manually, move and rotate each finger segment. All joint nodes share a parent.

The Immersive Web project distributes this asset under MIT. Include its copyright and permission notice when redistributing it. [Original model](https://github.com/immersive-web/webxr-input-profiles/tree/f4992299601614adbfefd398dc8e281556bb7444/packages/assets/profiles/generic-hand) · [License notice](Credits/WebXR%20Hand%20License.md)

## Arms and hands

[Rigged Arms and Hands.glb](Rigged%20Arms%20and%20Hands.glb) contains both arms from shoulder to fingertips. Each arm and finger can be posed independently. The skin texture is embedded. [Rigged Arms and Hands.blend](Rigged%20Arms%20and%20Hands.blend) includes the original wrist and finger curl controls and packed texture. In Three.js, pose the GLB by rotating the arm and finger joints.

Para released the model under CC0 and credits MakeHuman for the original mesh and texture. [Original model](https://opengameart.org/content/fps-arms-rigged-only) · [License and conversion notes](Credits/Rigged%20Arms%20and%20Hands.txt)

## Head, face, neck, and ponytail

[Rocketbox Head and Ponytail.glb](Rocketbox%20Head%20and%20Ponytail.glb) is a bust extracted from Microsoft's Rocketbox Female Adult 01. It faces positive Z and retains 52 facial expression controls and 14 speech shapes. The ponytail has modeled volume. The hairline shares the head geometry and texture, so replacing the hairstyle requires mesh or texture edits.

Rocketbox created the original avatar. Microsoft distributes the library under MIT. Include its copyright and permission notice when redistributing the model. [Original avatar](https://github.com/microsoft/Microsoft-Rocketbox/tree/0943055db6ec570bcef9f2c8b41c9e5467c808f9/Assets/Avatars/Adults/Female_Adult_01) · [License](Credits/LICENSE.md) · [Attribution and conversion notes](Credits/Rocketbox%20Head%20Notice.txt)

## Blender and Three.js

Import a GLB into Blender to edit it. To bring edits back to the web, choose File → Export → glTF 2.0, select glTF Binary, and load the resulting GLB with Three.js GLTFLoader. [Blender export guide](https://docs.blender.org/manual/en/5.3/addons/scene_gltf2.html) · [Three.js loading guide](https://threejs.org/manual/pages/loading-3d-models.html)
