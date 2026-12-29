# Nocterra | 3D asset library

Open [ALL_3DASSETS.blend](ALL_3DASSETS.blend) in Blender 5.3 to browse the props at their real sizes in metres. The master contains editable copies arranged for viewing. Each individual source is at the origin with its pivot on the bottom plane. Textures are packed into each file.

## Batch 04 · Fieldcraft and tools

![Fifteen small field items](Batch04.png)

Each model is scaled independently for this preview. The herb, flower and crystals use closed opaque surfaces. The memory shard is a crafting item. Gameplay effects, sockets and attachment states are separate tasks.

| ID | Prop | Width × depth × height in mm | Triangles | Source | Mobile export |
| --- | --- | --- | ---: | --- | --- |
| I009 | Medicinal Herb | 121.9 × 109.6 × 158.6 | 264 | [Blender](blend/I009_Medicinal_Herb.blend) | [GLB](glb/I009_Medicinal_Herb.glb) |
| I010 | Night Flower | 112.0 × 112.0 × 123.0 | 262 | [Blender](blend/I010_Night_Flower.blend) | [GLB](glb/I010_Night_Flower.glb) |
| I011 | Loose Memory Shard | 53.7 × 29.1 × 117.0 | 68 | [Blender](blend/I011_Loose_Memory_Shard.blend) | [GLB](glb/I011_Loose_Memory_Shard.glb) |
| I012 | Clear Crystal | 88.6 × 80.0 × 104.0 | 220 | [Blender](blend/I012_Clear_Crystal.blend) | [GLB](glb/I012_Clear_Crystal.glb) |
| I013 | Ore Piece | 122.0 × 100.0 × 82.6 | 276 | [Blender](blend/I013_Ore_Piece.blend) | [GLB](glb/I013_Ore_Piece.glb) |
| I015 | Spare Component | 30.4 × 32.0 × 68.0 | 244 | [Blender](blend/I015_Spare_Component.blend) | [GLB](glb/I015_Spare_Component.glb) |
| I016 | Herbal Medicine | 53.3 × 56.0 × 119.0 | 264 | [Blender](blend/I016_Herbal_Medicine.blend) | [GLB](glb/I016_Herbal_Medicine.glb) |
| I017 | Energy Meal | 94.0 × 94.0 × 93.0 | 292 | [Blender](blend/I017_Energy_Meal.blend) | [GLB](glb/I017_Energy_Meal.glb) |
| I018 | Lantern Lining | 82.0 × 82.0 × 102.0 | 288 | [Blender](blend/I018_Lantern_Lining.blend) | [GLB](glb/I018_Lantern_Lining.glb) |
| I019 | Memory Charm | 70.2 × 13.0 × 119.2 | 244 | [Blender](blend/I019_Memory_Charm.blend) | [GLB](glb/I019_Memory_Charm.glb) |
| I020 | Pack Extension | 250.0 × 147.0 × 188.0 | 272 | [Blender](blend/I020_Pack_Extension.blend) | [GLB](glb/I020_Pack_Extension.glb) |
| I021 | Reality Beacon | 138.0 × 138.0 × 138.0 | 264 | [Blender](blend/I021_Reality_Beacon.blend) | [GLB](glb/I021_Reality_Beacon.glb) |
| I023 | Explorer Map Roll | 65.8 × 72.0 × 273.0 | 240 | [Blender](blend/I023_Explorer_Map_Roll.blend) | [GLB](glb/I023_Explorer_Map_Roll.glb) |
| I024 | Research Pencil | 8.0 × 9.2 × 170.0 | 128 | [Blender](blend/I024_Research_Pencil.blend) | [GLB](glb/I024_Research_Pencil.glb) |
| I025 | Engineer Wrench | 62.2 × 18.0 × 212.0 | 288 | [Blender](blend/I025_Engineer_Wrench.blend) | [GLB](glb/I025_Engineer_Wrench.glb) |

Batch 04 totals **3,614 triangles** with a 300-triangle cap per item.

## Mobile exports

All four batches now use optimized, self-contained GLBs. See [per-model measurements](MOBILE_BUDGET.csv). Batches 01–03 were repacked without changing vertex, index or UV data. Full-resolution sources remain packed in Blender. Use fresh full-size exports for any future repacking.

| All 55 props together | Full exports | Mobile exports |
| --- | ---: | ---: |
| GLB files, decimal MB | 24.23 | 8.62 |
| Godot renderer texture memory, MiB | 186.47 | 76.22 |
| Triangles | 19,834 | 19,834 |
| Draw calls in the unshadowed comparison | 55 | 55 |

The texture counter covers the whole desktop test scene. Godot 4.5 ran its Mobile renderer in Vulkan on a desktop GPU at 1440 × 904. The test shows an allocation reduction under these conditions. Android frame rates and thermal stability still require hardware tests. Use only visible props in a level and reuse identical assets when placing repeats.

## Batch 03 · Village furniture

![Fifteen village furnishings](Batch03.png)

Models are shown at individual scales. The files use real-world dimensions. Use the Modeling workspace for a view of the new furniture. The wardrobe, folding screen and drawer fronts are static. Books are painted onto shelf inserts.

| ID | Prop | Width × depth × height in mm | Triangles | Source | Export |
| --- | --- | --- | ---: | --- | --- |
| B052 | Dining Table | 1580.0 × 848.0 × 759.0 | 420 | [Blender](blend/B052_Dining_Table.blend) | [GLB](glb/B052_Dining_Table.glb) |
| B053 | Sideboard | 1480.0 × 585.5 × 819.0 | 468 | [Blender](blend/B053_Sideboard.blend) | [GLB](glb/B053_Sideboard.glb) |
| B054 | Worn Single Bed | 1989.0 × 915.0 × 907.0 | 460 | [Blender](blend/B054_Worn_Single_Bed.blend) | [GLB](glb/B054_Worn_Single_Bed.glb) |
| B055 | Bedside Drawer | 540.0 × 517.0 × 586.0 | 444 | [Blender](blend/B055_Bedside_Drawer.blend) | [GLB](glb/B055_Bedside_Drawer.glb) |
| B056 | Coat Stand | 493.8 × 494.8 × 1712.0 | 474 | [Blender](blend/B056_Coat_Stand.blend) | [GLB](glb/B056_Coat_Stand.glb) |
| B057 | Wooden Bookcase | 1004.0 × 402.0 × 1875.0 | 408 | [Blender](blend/B057_Wooden_Bookcase.blend) | [GLB](glb/B057_Wooden_Bookcase.glb) |
| B058 | Pantry Shelf | 844.0 × 315.5 × 1248.0 | 468 | [Blender](blend/B058_Pantry_Shelf.blend) | [GLB](glb/B058_Pantry_Shelf.glb) |
| B060 | Double Wardrobe Hide | 1347.0 × 740.0 × 2043.0 | 472 | [Blender](blend/B060_Double_Wardrobe_Hide.blend) | [GLB](glb/B060_Double_Wardrobe_Hide.glb) |
| B061 | Kitchen Sink | 1140.0 × 644.0 × 1127.3 | 484 | [Blender](blend/B061_Kitchen_Sink.blend) | [GLB](glb/B061_Kitchen_Sink.glb) |
| B064 | Curtain and Rod | 2082.0 × 70.0 × 2124.0 | 460 | [Blender](blend/B064_Curtain_and_Rod.blend) | [GLB](glb/B064_Curtain_and_Rod.glb) |
| B077 | Dust Rug | 2316.0 × 1440.0 × 18.0 | 492 | [Blender](blend/B077_Dust_Rug.blend) | [GLB](glb/B077_Dust_Rug.glb) |
| B079 | Public Bench | 1795.0 × 595.6 × 870.0 | 500 | [Blender](blend/B079_Public_Bench.blend) | [GLB](glb/B079_Public_Bench.glb) |
| B081 | Reusable Hiding Screen | 1737.1 × 344.0 × 1847.0 | 420 | [Blender](blend/B081_Reusable_Hiding_Screen.blend) | [GLB](glb/B081_Reusable_Hiding_Screen.glb) |
| B082 | Clinic Cot | 1974.0 × 834.0 × 906.0 | 476 | [Blender](blend/B082_Clinic_Cot.blend) | [GLB](glb/B082_Clinic_Cot.glb) |
| B089 | Pew Bay | 2039.0 × 665.0 × 986.0 | 488 | [Blender](blend/B089_Pew_Bay.blend) | [GLB](glb/B089_Pew_Bay.glb) |

Batch 03 totals **6,934 triangles**. All fifteen models imported into Godot 4.5 in isolation. Collision shapes, authored 200 and 80 triangle LODs and mobile profiling are pending.

## Batch 02 · Ravenmoor interiors

![Fifteen interior props](Batch02.png)

Models are shown at individual scales. The files use real-world dimensions. The mirror has a painted surface and the lamp and candle are unlit. The notes, stencil and book covers are set dressing.

| ID | Prop | Width × depth × height in mm | Triangles | Source | Export |
| --- | --- | --- | ---: | --- | --- |
| B063 | Buffet Lamp | 316.0 × 316.0 × 442.0 | 488 | [Blender](blend/B063_Buffet_Lamp.blend) | [GLB](glb/B063_Buffet_Lamp.glb) |
| B067 | Tea Cup | 130.9 × 100.0 × 78.0 | 472 | [Blender](blend/B067_Tea_Cup.blend) | [GLB](glb/B067_Tea_Cup.glb) |
| B068 | Enamel Bowl | 202.9 × 206.0 × 69.0 | 464 | [Blender](blend/B068_Enamel_Bowl.blend) | [GLB](glb/B068_Enamel_Bowl.glb) |
| B091 | Candle Stand | 124.1 × 122.2 × 279.0 | 474 | [Blender](blend/B091_Candle_Stand.blend) | [GLB](glb/B091_Candle_Stand.glb) |
| B062 | Wall Mirror | 460.0 × 67.0 × 668.2 | 404 | [Blender](blend/B062_Wall_Mirror.blend) | [GLB](glb/B062_Wall_Mirror.glb) |
| B065 | Milk Crate | 452.0 × 356.0 × 273.0 | 400 | [Blender](blend/B065_Milk_Crate.blend) | [GLB](glb/B065_Milk_Crate.glb) |
| B072 | Rusty Bucket | 333.8 × 310.0 × 403.0 | 440 | [Blender](blend/B072_Rusty_Bucket.blend) | [GLB](glb/B072_Rusty_Bucket.glb) |
| B059 | Timber Stool | 352.9 × 362.0 × 446.0 | 460 | [Blender](blend/B059_Timber_Stool.blend) | [GLB](glb/B059_Timber_Stool.glb) |
| B078 | Waste Bin | 311.0 × 282.0 × 302.0 | 428 | [Blender](blend/B078_Waste_Bin.blend) | [GLB](glb/B078_Waste_Bin.glb) |
| B085 | Binder Stack | 351.5 × 316.0 × 244.0 | 384 | [Blender](blend/B085_Binder_Stack.blend) | [GLB](glb/B085_Binder_Stack.glb) |
| B051 | Stacking Chair | 460.5 × 483.2 × 843.0 | 484 | [Blender](blend/B051_Stacking_Chair.blend) | [GLB](glb/B051_Stacking_Chair.glb) |
| B075 | Linen Pillow | 658.5 × 438.9 × 167.8 | 392 | [Blender](blend/B075_Linen_Pillow.blend) | [GLB](glb/B075_Linen_Pillow.glb) |
| B076 | Folded Blanket | 597.0 × 464.9 × 248.0 | 484 | [Blender](blend/B076_Folded_Blanket.blend) | [GLB](glb/B076_Folded_Blanket.glb) |
| B080 | Notice Corkboard | 956.0 × 87.5 × 612.0 | 408 | [Blender](blend/B080_Notice_Corkboard.blend) | [GLB](glb/B080_Notice_Corkboard.glb) |
| B090 | Hymn Rack | 620.0 × 148.5 × 321.0 | 468 | [Blender](blend/B090_Hymn_Rack.blend) | [GLB](glb/B090_Hymn_Rack.glb) |

Batch 02 totals **6,650 triangles**. All fifteen models imported into Godot 4.5 in isolation. Collision shapes, authored 200 and 80 triangle LODs and mobile profiling are pending.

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

- The 55 static models total **19,834 triangles**. Each has one mesh, one opaque material and UVs. Blender stores two 512 px textures per prop. GLBs use 128, 256 or 512 px base colour and a 128 px packed roughness and metallic map. Base colour is sRGB. The second map uses green for roughness and blue for metallic. Small surfaces intentionally share UV swatches.
- Original geometry, illustrated labels and procedurally textured surfaces were created for Nocterra. The lettering is baked into the artwork. No external models, texture packs or font files are included.
- Godot 4.5 imported all 55 mobile exports together in isolation. Checks covered bounds, ground pivots, triangle counts, UVs, material surfaces and texture sizes. Mobile frame pacing, additional LODs, interactions, animation and final art approval remain open.
- The library is excluded from automatic Godot scanning to prevent duplicate imports. Copy the required GLB into a runtime folder outside this library when integrating it.
- To revise a prop, edit the individual Blender source, re-export its matching GLB and replace that prop in the master. The copies are independent. Preserve previous collections when adding new batches.
