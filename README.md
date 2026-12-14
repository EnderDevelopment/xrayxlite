# Outline X-Ray Fullbright — Minecraft Bedrock Add-On

Outline X-Ray Fullbright is a Minecraft Bedrock Edition resource pack (add-on) that combines two texture and lighting modifications in one package: a fullbright shader override that zeroes out ambient and directional light shading so caves and the underground are rendered fully lit, and an x-ray terrain remapping that makes common stone-type ground blocks (stone, deepslate, dirt, sand, gravel, netherrack, end stone and more) render as a fully transparent texture. Ores are remapped to solid glow colors, so while mining you see only the world's outlines and the ore veins glowing through the invisible terrain — coal, iron, copper, gold, redstone, lapis, diamond, emerald, quartz and ancient debris each get their own distinct color, including their deepslate and Nether variants.

## Install

1. The pack ships without PNG textures (they cannot be generated automatically), so first create two kinds of 16x16 PNG files in any image editor:
   - `xray_invisible.png` — a 16x16 image that is fully transparent (new image, erase everything, export as PNG). Save it to `XrayFullbright_RP/textures/blocks/xray_invisible.png`.
   - Ten solid-color glow textures, one 16x16 PNG each, saved in the same folder: `glow_dark_gray.png` (coal), `glow_beige.png` (iron), `glow_orange.png` (copper), `glow_yellow.png` (gold), `glow_red.png` (redstone), `glow_blue.png` (lapis), `glow_cyan.png` (diamond), `glow_green.png` (emerald), `glow_white.png` (quartz), `glow_brown.png` (ancient debris).
2. Fill in your own UUIDs in `XrayFullbright_RP/manifest.json` (replace the `uuid-placeholder` values in the header and the resources module).
3. Package the `XrayFullbright_RP` folder as a `.mcaddon` (zip the folder and rename the extension), or copy the folder directly into your `development_resource_packs` directory.
4. Open the `.mcaddon` on your device (Windows, Android, iOS) to import it into Minecraft Bedrock Edition.

## Use

1. Open Minecraft and create or edit a world.
2. In the world settings, go to Resource Packs and activate "Outline X-Ray Fullbright" under Available packs.
3. Start the world. Caves and the underground appear fully lit (fullbright), stone-type terrain is invisible, and ore veins appear as solid colored blocks glowing through the world.
4. To remove the effect, simply deactivate the resource pack in the world settings.

## Notes

- This pack has not been verified in-game: whether your engine version accepts the shader overrides, and how the transparency renders, should be tested manually.
- Fullbright shader packs may be disabled or ignored on some servers and Realms.
- Requires Minecraft Bedrock Edition with minimum engine version 1.26.40.

---

More Minecraft Bedrock add-on projects by EnderDevelopment: https://github.com/EnderDevelopment

Project page: https://dash.enderdevelopment.com/community/69a93c25-6e2c-4124-a3d7-d8b2814f9b0d?utm_source=github&utm_medium=readme&utm_campaign=auto_publish&utm_content=69a93c25-6e2c-4124-a3d7-d8b2814f9b0d
