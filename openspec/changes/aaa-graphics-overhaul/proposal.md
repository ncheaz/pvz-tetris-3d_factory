# Proposal: AAA Graphics Overhaul — Sculpted PvZ × Tetris Assets, Elaborate Realistic Suburban Backyard & Toned-Down Cinematic Color Grade

## Summary

Upgrade **Lawnfall: Plants vs. Zombies 3D Tetris** from flat stylized primitives to an **AAA studio-crafted visual presentation** inspired by *Plants vs. Zombies: Garden Warfare* Suburbia, *Pikmin 4* backyard diorama lighting, and *Tetris Effect* sculpted tactile blocks:

1. **Real High-Resolution Local Art Assets (`public/assets/`):** Load bespoke, cohesive local art assets via `THREE.TextureLoader` (for 3D meshes) and `<img>` / CSS backgrounds (for HUD Seed Packets, Plant Guide, Start Screen, and Crazy Dave's Almanac) with automatic procedural fallback in Node/Vitest environments and zero external URL dependencies:
   - Sculpted matte-ceramic beveled **PvZ × Tetris Plant Tile Textures** (`peashooter.jpg`, `wallnut.jpg`, `sunflower.jpg`, `chomper.jpg`, `cherrybomb.jpg`, `snowpea.jpg`, `torchwood.jpg`) plus power-up & zombie emblems (`ice-shroom.jpg`, `jalapeno.jpg`, `zombie-emblem.jpg`).
   - Seamless photorealistic **PBR Surface Textures** (`lawn-turf.jpg`, `potting-soil.jpg`, `weathered-cedar.jpg`, `garden-stone.jpg`) paired with procedural bump/roughness maps so light rakes realistically across grass blades, dark soil crumbs, timber grain, and mossy flagstones.
   - Elaborate painted **Suburban Neighborhood Panorama Horizon** (`suburban-horizon.jpg`) mapped onto a curved 3D backdrop cyclorama behind the backyard fence, seamlessly blending into atmospheric depth fog.
2. **Toned-Down, Cinematic Color Grading & Physically-Based Lighting (`src/scene/`):**
   - Replace neon primaries (harsh lime grass, electric cyan sky, oversaturated UI greens/yellows) with a cohesive, natural filmic palette (~30% lower saturation, warmer ivory daylight, earthy olive-sage lawn, antique cedar & limestone).
   - Enable Three.js `PMREMGenerator` + `RoomEnvironment` Image-Based Lighting (`scene.environment`) for genuine PBR specular reflections across sculpted ceramic blocks, metallic Buckethead helmets, terracotta planters, house glass windows, and red enameled lawnmowers.
   - Add a subtle cool rim directional light + refined `ACESFilmicToneMapping` exposure (`0.96`) and cohesive Day / Sunset / Foggy Night grading (including glowing warm house windows at Sunset and Night!).
3. **True Sculpted 3D Geometry & Elaborate Suburban Backyard Diorama (`src/scene/environment.js`, `src/scene/entities.js`):**
   - Upgrade Tetris blocks from flat boxes to **true chamfered `RoundedBoxGeometry`** (`MeshPhysicalMaterial` with subtle `clearcoat`, `bumpMap`, and sculpted PvZ × Tetris tile textures) seated in a recessed mossy-stone & weathered-cedar garden planter with recessed Tetris cell sockets, wrought-iron corner brackets, and trailing 3D ivy vines.
   - Transform the backyard background into a rich, multi-layered 3D suburban garden diorama: pitched shingled house roof with brick chimney, stone foundation, glowing mullioned windows, white porch railings, terracotta potted flowers, cobblestone stepping-stone path, lush 3D oak & cypress trees with layered foliage canopies, trimmed boxwood hedges, brick flowerbeds, rustic wooden garden shed on the far right, weathered picket fence, garden watering can, drifting sunlit pollen motes, and enhanced multi-part 3D Peashooters, Sunflowers, and Zombies!
4. **Refined AAA Matte-Parchment, Antique-Walnut & Brushed-Brass HUD (`src/ui/`, `src/styles/`):**
   - Tone down heavy HUD color saturation into warm heirloom parchment, antique walnut wood, muted botanical greens, and brushed brass borders.
   - Render the real PvZ × Tetris plant artwork directly inside the Seed-Packet Power-Up cards, Plant Guide legend, Start Screen badge, and Crazy Dave's Almanac portraits!

## Scope

- `src/scene/assets.js` (new) — Unified local asset manifest, `THREE.TextureLoader` loader with SRGB color space, procedural bump/roughness derivation, and clean Node/headless fallback
- `src/scene/environment.js` (new) — Elaborate 3D suburban backyard diorama builder (curved panoramic horizon cyclorama, detailed colonial house with chimney/roof/glowing windows/porch railings, 3D oak/cypress trees, boxwood hedges, cobblestone stepping-stone path, brick garden beds, backyard garden shed, terracotta pots, sunlit pollen motes, atmospheric lighting + `RoomEnvironment` PMREM IBL)
- `src/scene/textures.js`, `src/scene/entities.js`, `src/scene/lawnScene.js`, `src/scene/dayNightCycle.js`, `src/scene/particles.js` — Toned-down cinematic palettes, `RoundedBoxGeometry` beveled `MeshPhysicalMaterial` Tetris blocks with real PvZ tile maps, ornate cedar+stone+ivy planter well with recessed cell sockets, enhanced 3D zombies/defenders, and coordinated Day/Sunset/Night window glow & horizon tinting
- `src/modes/modeRegistry.js` — Toned-down cinematic Day/Sunset/Night hex palettes & asset paths on `PLANT_ALMANAC` and `ZOMBIE_ALMANAC`
- `src/engine/constants.js` — Updated toned-down natural plant hex palette values while preserving all gameplay rules and test contracts
- `src/ui/hud.js`, `src/ui/almanacModal.js`, `src/styles/main.css`, `src/styles/almanac.css`, `src/styles/audio.css` — Toned-down antique-walnut & matte-parchment HUD styling + real PvZ plant portrait artwork on Seed Packets, Plant Guide, and Almanac cards (zero `three` imports in `src/ui/**`)
- `tests/aaa-graphics.test.js` (new) + updates to existing scene/mode tests where palette/camera constants evolve

## Non-Goals

- Changing core Tetris mechanics (SRS, T-Spin, scoring, gravity, Hold, lock delay) or PvZ wave combat math.
- Fetching external third-party image URLs at runtime (all assets MUST load locally from `/assets/...`).

## Impacted Feature Map Entries

- Updates `.factory/feature-map/pvz-tetris-gameplay.md` and `.factory/feature-map/pvz-audio-and-almanac.md` to assert AAA visual asset loading (`HTTP 200` on `/assets/...`), IBL/environment telemetry (`rendererInfo.environmentEnabled === true`, `rendererInfo.loadedAssetsCount > 0`), and clean visual framing across Day, Sunset, and Night.
