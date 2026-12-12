# VFX Textures

Original stylized VFX textures created for the MOBA prototype's arcane mage effects.
All textures are RGBA8 PNGs in `assets/vfx/` and loaded in the deterministic order defined by
`VfxTexture` in `src/assets/vfx.rs`.

## Asset List

| File | Resolution | Blend Mode | Layout | How It Was Made |
|---|---|---|---|---|
| `soft_glow.png` | 1024×1024 | Additive (black = transparent) | Single sprite | Generated originally with Nano Banana (stylized grayscale radial glow with painterly arcane mist wisps), then post-processed to remove black-floor compression noise and guarantee clean zero borders. |
| `spark.png` | 1024×1024 | Additive (black = transparent) | Single sprite | Generated originally with Nano Banana (sharp 4-point diamond arcane star flare), cleaned to pure black background with soft border mask. |
| `smoke_puff.png` | 1024×1024 | Alpha-blended (real alpha channel) | 4×4 flipbook (16 frames, reading order) | Procedurally synthesized in Python/NumPy using two-stage domain-warped periodic FBM, radial swirl advection, and progressive density erosion to produce a smoothly billowing and dissipating painterly mist puff with directional shading and genuine alpha transparency. |
| `energy_swirl.png` | 1024×1024 | Additive (black = transparent) | 4×4 flipbook (16 frames, reading order, looping) | Generated originally with Nano Banana as a looping 4×4 clockwise-rotating arcane energy vortex sprite sheet, cleaned with per-cell edge fading to prevent UV bleed across frames. |
| `arcane_noise.png` | 512×512 | Additive / mask | Seamless 2D tiling | Procedurally synthesized in Python/NumPy with exact-period multi-octave domain-warped FBM and ridged multifractal energy filaments for mathematically seamless 2D tiling. |
| `trail_strip.png` | 512×128 | Additive (black = transparent) | Seamless U-tiling ribbon | Procedurally synthesized in Python/NumPy with periodic horizontal wave undulations, braided outer tendrils, domain-warped longitudinal energy streaks, and smooth vertical edge falloff for seamless ribbon scrolling along U. |
| `shockwave_ring.png` | 1024×1024 | Additive (black = transparent) | Single sprite / decal | Generated originally with Nano Banana (crisp luminous outer ring with inward painterly swirling wisps), cleaned to pure black background. |
| `rune_circle.png` | 1024×1024 | Additive (black = transparent) | Ground decal | Generated originally with Nano Banana (original symmetrical celestial/arcane geometric rune circle with no real-world text), cleaned to pure black background. |
| `scorch_decal.png` | 1024×1024 | Alpha-blended (real alpha channel) | Ground decal | Generated originally with Nano Banana (top-down radial charred crater and cracks on pure white), then luminance-extracted into a genuine alpha channel with radial edge feathering and dark charcoal crack shading. |
| `meteor_star.png` | 1024×1024 | Additive (black = transparent) | Single sprite | Generated originally with Nano Banana (faceted celestial star-meteor with trailing wisps), cleaned to pure black background. |
| `light_shaft.png` | 1024×1024 | Additive (black = transparent) | Single sprite | Generated originally with Nano Banana (vertical spiraling arcane light pillar), cleaned to pure black background. |
| `rune_glyph.png` | 1024×1024 | Additive (black = transparent) | 2×2 sprite sheet (4 glyphs) | Generated originally with Nano Banana (four distinct symmetrical abstract arcane sigils in a 2×2 grid), cleaned with per-cell border fade. |
| `wandering_eye_totem.png` | 512×512 | Alpha-blended (real alpha channel) | Single sprite | Generated originally with Nano Banana (winged aged-bronze arcane eye with glowing cyan iris), edge-aware background-keyed to clean alpha transparency for 3D world Wandering Eye billboards. |
