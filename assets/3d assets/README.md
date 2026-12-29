# Nocterra | 3D asset library

Open [ALL_3DASSETS.blend](ALL_3DASSETS.blend) in Blender 5.3 to browse the props at their real sizes in metres. The master contains editable copies arranged for viewing. Each individual source is at the origin with its pivot on the bottom plane. Textures are packed into each file.

## Batch 01 · Field equipment and supplies

![Ten field props arranged in two rows](Batch01.png)

The preview scales each object independently for legibility. Dimensions below are width × depth × height in millimetres, rounded to 0.1 mm.

| ID | Prop | Size in mm | Triangles | Source | Export |
| --- | --- | --- | ---: | --- | --- |
| I002 | Hand Flashlight | 60.9 × 64.0 × 180.0 | 288 | [Blender](blend/I002_Hand_Flashlight.blend) | [GLB](glb/I002_Hand_Flashlight.glb) |
| I003 | Dry Cell Battery | 34.0 × 34.0 × 61.0 | 284 | [Blender](blend/I003_Dry_Cell_Battery.blend) | [GLB](glb/I003_Dry_Cell_Battery.glb) |
| I004 | Wild Plum | 60.1 × 49.7 × 61.8 | 292 | [Blender](blend/I004_Wild_Plum.blend) | [GLB](glb/I004_Wild_Plum.glb) |
| I005 | Sealed Water | 66.6 × 70.0 × 210.0 | 296 | [Blender](blend/I005_Sealed_Water.blend) | [GLB](glb/I005_Sealed_Water.glb) |
| I006 | Trail Ration | 92.0 × 30.7 × 144.0 | 128 | [Blender](blend/I006_Trail_Ration.blend) | [GLB](glb/I006_Trail_Ration.glb) |
| I007 | Clean Bandage | 58.7 × 60.0 × 80.0 | 248 | [Blender](blend/I007_Clean_Bandage.blend) | [GLB](glb/I007_Clean_Bandage.glb) |
| I008 | Medical Kit | 260.0 × 91.5 × 211.0 | 268 | [Blender](blend/I008_Medical_Kit.blend) | [GLB](glb/I008_Medical_Kit.glb) |
| I014 | Fabric Roll | 102.0 × 105.0 × 210.0 | 272 | [Blender](blend/I014_Fabric_Roll.blend) | [GLB](glb/I014_Fabric_Roll.glb) |
| I022 | Investigation Journal | 152.5 × 41.5 × 200.5 | 260 | [Blender](blend/I022_Investigation_Journal.blend) | [GLB](glb/I022_Investigation_Journal.glb) |
| I027 | Distraction Tin | 78.0 × 78.0 × 101.0 | 300 | [Blender](blend/I027_Distraction_Tin.blend) | [GLB](glb/I027_Distraction_Tin.glb) |

## Production notes

- The ten static models total **2,636 triangles**. Each has one mesh, one material, a UV map and two embedded 512 × 512 textures. Base colour is sRGB. The second map uses green for roughness and blue for metallic. Small surfaces intentionally share UV swatches.
- Original geometry, illustrated labels and procedurally textured surfaces were created for Nocterra. The lettering is baked into the artwork. No external models, texture packs or font files are included.
- Godot 4.5 imported all ten files in isolation. Checks covered bounds, ground pivots, triangle counts, UVs, material surfaces and texture sizes. Mobile frame pacing, additional LODs, interactions, animation and final art approval remain open.
- The library is excluded from automatic Godot scanning to prevent duplicate imports. Copy the required GLB into a runtime folder outside this library when integrating it.
- To revise a prop, edit the individual Blender source, re-export its matching GLB and replace that prop in the master. The copies are independent. Preserve previous collections when adding new batches.
