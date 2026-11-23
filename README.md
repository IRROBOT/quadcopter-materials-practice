# How to Change Part Materials

In this CAD exercise, a preassembled camera quadcopter becomes a practice model for material assignment. Set finishes on individual parts and matching groups, then give one bezel face its own surface treatment. The goal is to check the appearance from the same viewing angle and save an editable project and a PNG.

Download [quadcopter-materials.rd](https://api.reactor3d.xyz/tutorials/en/change-part-materials/resources/733568d0-f19e-4378-be71-62b9a59cae47/download). In the application, choose Open project and select the file. The model is an editable starting point.

## 01. Carbon fiber on the canopy

Open the downloaded RD project with Open project. Expand Parts in Browser and select 02 Faceted canopy. In Inspector, enable Parameter Palette if needed. Open Appearance in Part mode and choose Carbon fiber from Preset. Zoom in to check the weave on the canopy.

![Carbon fiber selected in the Appearance panel for the quadcopter canopy](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-a0c5d006-c525-4cab-b1cf-c14072d792b1-1600x900-08eff839b49d.webp)

## 02. Titanium for the motor bells

Select R1 Titanium motor bell and the three rows sharing its name with a Duplicate suffix. Hold Ctrl on Windows or Command on macOS for the additional selections. Confirm the Appearance panel reads Part (4), then apply Titanium.

![Titanium applied to four selected motor bells in Part mode](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-a0d2cede-8f1b-44b5-8beb-6c827a332f99-1600x900-9661913de806.webp)

## 03. Copper for the windings

Select R1 Copper winding loop and its three duplicates. Confirm Part (4) again and apply Copper. Rotate the view so the warmer winding color can be seen through the motor bell openings.

![Copper applied to the four selected motor windings](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-d0462f86-a1cf-429b-ae8c-945f08c47517-1600x900-42820bec534c.webp)

## 04. Orange glossy guard rims

Select G1 Orange guard rim and its three duplicates. Apply Glossy plastic first. Set Color to #FF8A24 and press Enter. A preset can supply a new color, so enter the custom value after choosing it.

![Glossy plastic applied to four guard rims with the original orange color](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-4fb9ebc9-6c36-4b91-892e-8496e8f30ecc-1600x900-1bf3977a48c3.webp)

## 05. Translucent amber position lights

Select A1 Amber position light through A4 Amber position light. Apply Translucent plastic and enter #FFBB40. Leave the preset Opacity at 55%. Check the four covers together in the viewport.

![Translucent plastic applied to four amber position lights with 55 percent opacity](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-36b2c6b5-a938-40f5-a6dd-6ca972087d86-1600x900-0d2ef8c20199.webp)

## 06. Rubber on the two landing soles

Select L1 Rubber sole and L2 Rubber sole together and apply Rubber. Keep the preset's 94% Roughness. Inspect the muted soles next to the shinier parts to verify the intended contrast.

![Rubber preset and 94 percent roughness on both selected landing soles](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-934df462-5386-4627-b83a-f1e2cf672919-1600x900-d2fa60835f47.webp)

## 07. Clear glass for the lens

In Browser, select C1 Sapphire lens glass. Apply Clear glass, set Opacity to 25% in the numeric field, and press Enter. Zoom in and check the lens against the darker optical parts behind it.

![Clear glass preset at 25 percent opacity on the quadcopter camera lens](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-68f5bbb3-19af-46cf-9c17-38f4e96aee8a-1600x900-f48f3ed76431.webp)

## 08. A brushed finish on one face

Select C1 Octagonal lens bezel. In Part mode, apply Anodized aluminum. Switch to Faces and select only the narrow bevel next to the lens. Confirm Faces (1), apply Brushed aluminum, and set Grain direction to 90 degrees. The remaining bezel faces keep the part finish. Restore body appearance returns the bevel to its inherited finish.

![One bezel bevel selected for Brushed aluminum with a 90-degree grain direction](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-5228cdb7-3fc6-4a94-b71d-9171715fa157-1600x900-cfb52edc61b1.webp)

## 09. Preview and save the result

Switch to Part mode and frame the entire quadcopter. Turn off Show model edges if you want a cleaner viewing comparison. Select Preview, then Export image to save a PNG from the current camera angle. Use Save Project to keep the editable assignments in the project.

![Appearance panel showing the quadcopter preview and Export image button](https://assets.reactor3d.xyz/tutorials-page/articles/change-part-materials/image-3a3ebb96-47be-4d80-8f8e-749dfbe239e1-1600x900-9a3eff3c5e61.webp)

## Check the result

When comparing materials, keep the same camera angle and inspect whether each edit applied to the intended part count or face count. This exercise changes the viewport appearance. The RD project preserves editable assignments and the PNG records the view. An STL carries geometry, so choose actual filament and printer settings separately in your slicer.

Original tutorial and screenshots by the Reactor 3D Team. [How to Change Part Materials](https://reactor3d.xyz/en/tutorials/change-part-materials).

AI disclosure: An AI assistant prepared this distribution copy from the published Reactor 3D Team tutorial and its original modeling screenshots.

