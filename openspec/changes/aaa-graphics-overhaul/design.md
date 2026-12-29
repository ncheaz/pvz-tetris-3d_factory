# Design: AAA Graphics Overhaul — PvZ × Tetris Assets, Elaborate Suburban Diorama & Toned-Down Cinematic Color Grade

## 1. Curated Local Visual Assets (`public/assets/`)

All assets live in `public/assets/` (served locally by Vite at `/assets/...` with zero external URLs or CORS risks):

```text
public/assets/
├── env/
│   └── suburban-horizon.jpg    # 16:9 panoramic painted suburban neighborhood horizon
├── textures/
│   ├── lawn-turf.jpg           # 1:1 seamless mowed suburban lawn (muted olive-sage stripes)
│   ├── potting-soil.jpg        # 1:1 seamless damp dark garden potting soil loam
│   ├── weathered-cedar.jpg     # 1:1 seamless rustic weathered cedar timber planks
│   └── garden-stone.jpg        # 1:1 seamless mossy warm grey-taupe limestone flagstones
├── plants/
│   ├── peashooter.jpg          # Piece I — sculpted botanical emerald ceramic PvZ×Tetris tile
│   ├── wallnut.jpg             # Piece O — sculpted roasted walnut ceramic PvZ×Tetris tile
│   ├── sunflower.jpg           # Piece T — sculpted golden-ochre ceramic PvZ×Tetris tile
│   ├── chomper.jpg             # Piece S — sculpted dusty-plum ceramic PvZ×Tetris tile
│   ├── cherrybomb.jpg          # Piece Z — sculpted deep-crimson ceramic PvZ×Tetris tile
│   ├── snowpea.jpg             # Piece J — sculpted glacier slate-blue ceramic PvZ×Tetris tile
│   ├── torchwood.jpg           # Piece L — sculpted warm ember-amber ceramic PvZ×Tetris tile
│   ├── ice-shroom.jpg          # Seed-packet power-up icon: frosted Ice-Shroom medallion
│   └── jalapeno.jpg            # Seed-packet power-up icon: ember Jalapeno medallion
└── sprites/
    └── zombie-emblem.jpg       # Almanac & threat portrait: classic suburban necktie zombie
```

### 1.1 Unified Asset Registry & Loader (`src/scene/assets.js`)
- Export `ASSET_MANIFEST` (frozen map of relative URLs `/assets/...` for `env`, `textures`, `plants`, `powerUps`, `sprites`).
- Export `getPlantAssetUrl(typeOrId)` and `getZombieAssetUrl()`.
- Export `loadSceneAssets({ onAssetLoaded })`:
  - Uses `THREE.TextureLoader` ONLY when running in a browser DOM (`typeof document !== 'undefined' && typeof Image !== 'undefined'`); returns clean fallback metadata `{ loadedCount: 0, totalCount, textures: {} }` in Node/Vitest without throwing or logging errors!
  - Configures every albedo texture with `texture.colorSpace = THREE.SRGBColorSpace` and `anisotropy = 4` (clamped by renderer max anisotropy).
  - Configures tileable PBR maps (`lawnTurf`, `pottingSoil`, `weatheredCedar`, `gardenStone`) with `WrapS = WrapT = THREE.RepeatWrapping` and appropriate `repeat` factors:
    - `lawnTurf`: `repeat(8, 6)` across the 64x48 backyard ground
    - `pottingSoil`: `repeat(2, 4)` across the recessed 10x20 Tetris well backplate
    - `weatheredCedar`: `repeat(2, 2)` on planter rails & porch deck
    - `gardenStone`: `repeat(5, 5)` on stone foundation, plinth, and cobblestone stepping path
  - Tracks live load counts (`loadedAssetsCount`, `failedAssetsCount`, `totalAssetsCount`) surfaced via `scene.getRendererInfo()`.
  - Also builds lightweight procedural grayscale bump canvases (`createProceduralBumpTexture`) when DOM canvas exists so cedar grain, soil crumbs, stone mortar, and Tetris tile bevels catch crisp directional lighting even before/alongside image decode!

## 2. Toned-Down Cinematic Color Palette (No Heavy Neon Saturation)

### 2.1 Plant Tetromino Palette (`src/engine/constants.js` & `src/scene/textures.js`)
| Piece | Plant | New Toned Hex | New Accent | Asset URL |
| :--- | :--- | :--- | :--- | :--- |
| `I` | Peashooter Vine | `#4f8c56` | `#2c5432` | `/assets/plants/peashooter.jpg` |
| `O` | Wall-Nut Fortress | `#9c724c` | `#593d24` | `/assets/plants/wallnut.jpg` |
| `T` | Sunflower | `#cca343` | `#7a5b18` | `/assets/plants/sunflower.jpg` |
| `S` | Chomper | `#785282` | `#42284a` | `/assets/plants/chomper.jpg` |
| `Z` | Cherry Bomb | `#b34642` | `#66211f` | `/assets/plants/cherrybomb.jpg` |
| `J` | Snow Pea | `#528ba8` | `#294e63` | `/assets/plants/snowpea.jpg` |
| `L` | Torchwood | `#bf743b` | `#6e3c18` | `/assets/plants/torchwood.jpg` |

### 2.2 Toned-Down Atmosphere Phases (`src/modes/modeRegistry.js`)
- **`day`** (Waves 1-2): `skyHex: 0x9ab9cf`, `fogHex: 0xc2d5e0`, `fogNear: 46`, `fogFar: 112`, `sunHex: 0xfff0d4`, `sunIntensity: 1.55`, `hemiSkyHex: 0xd4e4ef`, `hemiGroundHex: 0x455939`, `hemiIntensity: 0.72`, `nightFactor: 0`, `horizonTintHex: 0xffffff`, `windowGlow: 0.05`
- **`sunset`** (Waves 3-4): `skyHex: 0xb87c65`, `fogHex: 0xc48f78`, `fogNear: 40`, `fogFar: 98`, `sunHex: 0xf2b580`, `sunIntensity: 1.15`, `hemiSkyHex: 0xe6bfa0`, `hemiGroundHex: 0x3b2c22`, `hemiIntensity: 0.56`, `nightFactor: 0.45`, `horizonTintHex: 0xe8ad8a`, `windowGlow: 0.65`
- **`night`** (Waves 5-6): `skyHex: 0x1d273b`, `fogHex: 0x222f45`, `fogNear: 30`, `fogFar: 82`, `sunHex: 0x8da6cc`, `sunIntensity: 0.62`, `hemiSkyHex: 0x465a7e`, `hemiGroundHex: 0x1a261d`, `hemiIntensity: 0.44`, `nightFactor: 1.0`, `horizonTintHex: 0x425374`, `windowGlow: 1.35`

## 3. Physically-Based Lighting & IBL (`src/scene/lawnScene.js`, `src/scene/environment.js`)

- **Renderer Tone Mapping**: `THREE.ACESFilmicToneMapping`, `toneMappingExposure = 0.96`, `outputColorSpace = THREE.SRGBColorSpace`, `PCFSoftShadowMap`, `preserveDrawingBuffer: true`.
- **Image-Based Lighting (IBL)**: Initialize `new THREE.PMREMGenerator(renderer)` with `new RoomEnvironment()` (from `three/examples/jsm/environments/RoomEnvironment.js`), set `scene.environment = envRT.texture`, `scene.environmentIntensity = 0.42` (wrapped in safe try/catch so tests/fallback never break, properly disposed on `scene.dispose()`).
- **Three-Point Outdoor Lighting**:
  1. Warm muted directional sun (`shadow.mapSize = 2048x2048`, `shadow.normalBias = 0.03`, `shadow.bias = -0.0004`, positioned `(18, 28, 16)` casting crisp grounded shadows).
  2. Natural sky-to-earth `HemisphereLight`.
  3. Subtle cool backyard rim/fill `DirectionalLight` (`0xa8c4dc`, intensity `0.38`, positioned `(-16, 14, -14)`, no shadow cast) to give beveled Tetris blocks, trees, and zombies sculptural separation!
- **Telemetry**: `getRendererInfo()` adds `environmentEnabled: boolean`, `loadedAssetsCount: number`, `totalAssetsCount: number`, and `graphicsProfile: 'aaa-pbr'`.

## 4. True Sculpted 3D Tetris Blocks & Ornate Planter Well (`src/scene/entities.js`)

- **Beveled 3D Plant Blocks**:
  - Replace plain `BoxGeometry` with `RoundedBoxGeometry(0.94, 0.94, 0.94, 3, 0.09)` (from `three/examples/jsm/geometries/RoundedBoxGeometry.js`).
  - Material: `THREE.MeshPhysicalMaterial` using the loaded high-res PvZ × Tetris plant tile texture (`map`, `bumpMap`, `bumpScale: 0.035`), `roughness: 0.42`, `metalness: 0.06`, `clearcoat: 0.28`, `clearcoatRoughness: 0.35`, subtle toned `emissiveIntensity: 0.06` (no flat neon sticker planes!).
  - Remove the flat translucent overlay sticker plane (`face`) and overly bright white wireframe box outline — the `RoundedBoxGeometry` + `PMREM` reflections + sculpted tile artwork create a true AAA 3D chamfered block read!
- **Ghost Piece**: Refined subtle frosted silhouette using `RoundedBoxGeometry(0.90, 0.90, 0.90, 2, 0.08)` with muted low-opacity fill (`0.12`) and crisp desaturated edge highlight (`0.55`).
- **Ornate Masonry & Weathered Cedar Planter Well**:
  - Mossy limestone base plinth (`garden-stone.jpg`, `roughness: 0.88`) anchoring the planter onto the lawn.
  - Deep damp potting-soil backplate (`potting-soil.jpg`, `roughness: 0.96`, `bumpScale: 0.05`) darkened slightly (`color: 0x6b5c4f`) so colorful Tetris plant blocks pop effortlessly with maximum gameplay legibility!
  - Recessed Tetris grid lines: understated warm brass-olive hairlines (`color: 0x8f8a6e`, `opacity: 0.14`) plus subtle corner notch ticks at cell intersections.
  - Weathered cedar beams (`weathered-cedar.jpg`, `roughness: 0.82`) with dark wrought-iron corner brackets (`color: 0x2b3036`, `metalness: 0.72`, `roughness: 0.38`) and 3D trailing botanical ivy vines clinging organically to the left and right outer wooden posts!

## 5. Elaborate Realistic 3D Suburban Backyard Diorama (`src/scene/environment.js`)

Build a dedicated `createBackyardEnvironment({ textures, scene })` module returning `{ group, horizonMesh, windowMaterials, clouds, pollenSystem, sunOrb, dispose }`:
1. **Curved 3D Panoramic Horizon Cyclorama**:
   - Wide curved cylindrical backdrop arc (`CylinderGeometry(58, 58, 34, 48, 1, true, Math.PI * 0.58, Math.PI * 0.84)`, `BackSide`) positioned behind the backyard (`z = 2`, centered vertically at `y = 10.5`) mapped with `suburban-horizon.jpg` (`fog: true`, subtle tintable `MeshBasicMaterial({ map, color: 0xffffff })`), seamlessly merging the 3D backyard into distant colonial houses, mature oak trees, rolling hills, and soft cumulus clouds!
2. **Realistic Mowed Lawn & Cobblestone Path**:
   - Wide 68x52 lawn plane mapped with `lawn-turf.jpg` (`repeat 9x7`, `roughness: 0.94`, bump map) tinted gently with natural sage (`0xe6ebd8`) so grass is rich, earthy, and never neon.
   - Subtle muted lawn-lane mower markers on the zombie approach lanes (`opacity: 0.08` natural tone).
   - Curved cobblestone & flagstone garden walkway (`garden-stone.jpg`) leading from the house porch steps toward the garden planter and lawn!
3. **Detailed Colonial Suburban House (Left Side, `x = -11.2`)**:
   - Stone masonry foundation plinth (`garden-stone.jpg`), cream-ivory horizontal clapboard siding (`0xdad4c6`) with layered siding battens, dark slate-brown pitched gable roof (`0x4b3c35`) with roof overhang eaves, red-clay brick chimney (`0x7c4638`) rising above the roofline!
   - Detailed mullioned sash windows (4-pane grids with cream mullions + dark interior glass material stored in `windowMaterials` whose warm amber emissive `0xffc876` lights up smoothly during Sunset & Night waves!).
   - Weathered cedar porch deck with wooden porch steps, white colonial balustrade railings & turned columns, muted brick-red & warm-cream striped fabric awning (`0x8e3b34` / `0xe3dac8`), welcome mat, and two terracotta flowerpots flanking the steps!
4. **Lush Multi-Layer Backyard Landscaping & Props**:
   - **Weathered Cedar Backyard Fence** (`weathered-cedar.jpg`) running behind the yard (`z = -7.2`) with alternating plank variation, cap rails, and mossy stone base curbing.
   - **3D Layered Oak & Cypress Trees** flanking behind the fence (`x = -17, -14, +11, +16, +21`, `z = -10..-14`): sculpted tapered bark trunks + multi-cluster organic muted-olive/forest foliage spheres (`0x4b633c`, `0x3d5432`, `0x5b7047`) casting natural dappled shadows!
   - **Trimmed Boxwood Hedges & Brick Flowerbed Borders** hugging the fence line and flanking the planter plinth, dotted with muted lavender, marigold, and ivory blossom clusters.
   - **Rustic Wooden Garden Shed / Tool Barn** tucked on the far right background (`x = +19.5, z = -10.5`) with pitched shingle roof, cedar plank walls, and a warm brass porch lantern that glows at dusk/night!
   - **Garden Props**: Galvanized metal watering can, stacked terracotta flowerpots, mossy garden stepping stones, and a soft drifting **sunlit pollen / dust mote** `THREE.Points` layer floating gently in the air!
   - **Enhanced 3D Zombies & Defenders (`src/scene/entities.js`)**:
     - Toned-down realistic muted colors across Peashooter (`0x54874b`), Sunflower (`0xc99c3c`), Lawnmower (`0x9c3832` metallic enamel with `clearcoat: 0.4`), and Zombies (weathered olive-grey skin `0x7e8f71`, tweed brown jacket `0x54483e`, crooked muted burgundy tie `0x7c2d2a`, scuffed safety orange cone `0xb86228`, brushed galvanized metal bucket `0x8c979e` catching IBL reflections!).
5. **Coordinated Day/Sunset/Night Integration (`src/scene/dayNightCycle.js`)**:
   - `scene.getAtmosphereHooks()` now ALSO exposes `horizonMaterial` and `windowMaterials` (all optional/null-safe!).
   - `DayNightCycle` smoothly tints `horizonMaterial.color` (bright natural daylight -> warm coral-amber dusk -> deep moonlit slate night) and ramps `windowMaterials` warm interior glow (`0.05` -> `0.65` -> `1.35`) so the house and garden shed visibly light up from within as Night falls!

## 6. Refined AAA Matte-Parchment & Antique-Walnut HUD (`src/ui/`, `src/styles/`)

- **Zero `three` imports in `src/ui/**`** (strictly honoring `no-ui-to-three` guardrail).
- Tone down heavy CSS saturation in `main.css`, `almanac.css`, and `audio.css`:
  - Replace neon `#7ed957`, `#3f8f24`, `#74c7f7`, `#ffd54f` with warm heirloom parchment (`#efe5cc` / `#dcd0b2`), antique walnut (`#322217` / `#4e3624`), muted botanical sage (`#4c7a45` / `#33572f`), brushed antique brass (`#b89352`), and subdued crimson (`#a43b36`).
- **Real PvZ Artwork in UI (`src/ui/hud.js`, `src/ui/almanacModal.js`)**:
  - Render `<img class="seed-packet-art" src="/assets/plants/cherrybomb.jpg" ...>` (plus `ice-shroom.jpg` and `jalapeno.jpg`) inside the 3 top Seed-Packet Power-Up buttons!
  - Render miniature plant tile thumbnails (`<img class="plant-guide-thumb" src="/assets/plants/...">`) inside the left-sidebar Plant Guide and inside every card in Crazy Dave's Almanac (**Plants** tab uses all 7 plant tiles; **Zombies** tab uses `/assets/sprites/zombie-emblem.jpg` alongside tactical stats)!
  - Render a tasteful botanical crest emblem on the Start Screen (`peashooter.jpg`, `sunflower.jpg`, `wallnut.jpg`, `cherrybomb.jpg` subtle row) while keeping all existing `data-testid` attributes 100% intact!
