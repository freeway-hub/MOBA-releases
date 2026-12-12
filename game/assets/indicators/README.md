# Targeting Indicator Textures

Original stylized white/grayscale mask textures (RGBA8 PNGs with real alpha) for League-style
ground targeting previews, danger telegraphs, recall channels, and the fountain platform.
All textures are tinted in `src/render/shaders/decal.wgsl` and loaded through the shared
`VfxTexture` array in `src/assets/vfx.rs`.

## Asset List

| File | Resolution | Layout | How It Was Made |
|---|---|---|---|
| `ring_runes.png` | 1024×1024 | Radial (transparent center) | Procedurally synthesized in Python/NumPy: concentric framing rings with 8 symmetrical diamond nodes, 4 cardinal spikes, and 24 original abstract geometric rune glyphs (used by fountain and recall ring). |
| `danger_pattern.png` | 1024×1024 | Radial warning pattern | Procedurally synthesized in Python/NumPy: domain-warped radial arcane fracture veins, 16 sharp inward perimeter hazard chevrons, and a bold outer warning ring. |
| `channel_runes.png` | 1024×1024 | Radial recall circle | Procedurally synthesized in Python/NumPy: serene 6-fold lotus arcs, 12 balanced crescent-and-orb perimeter nodes, and gentle radial mist shimmer. |
| `skillshot_head.png` | 1024×1024 | Forward-pointing claw arrowhead | Procedurally synthesized in Python/NumPy using bilaterally symmetric variable-width cubic Bezier strokes and multi-radius Gaussian bloom: three nested swept claw arcs tapering to sharp tips, with core-vs-halo brightness encoded in RGB and alpha. |
| `skillshot_line.png` | 256×512 | Vertical core beam strip | Procedurally synthesized in Python/NumPy: crisp white-hot central filament with double-layered soft glow halo, gentle lengthwise ramp from champion's feet toward max range, and smooth edge falloff. |
| `area_rune_seal.png` | 1024×1024 | Radial hollow magic rune seal | Procedurally synthesized in Python/NumPy: thin glowing double outer ring with 6 delicate symmetrical perimeter runes, 3 tapered spokes (120° apart) with hub filigree and outer collar wings meeting a small center ring, and a completely transparent interior. |
| `range_disc.png` | 1024×1024 | Radial range disc + rim | Procedurally synthesized in Python/NumPy: soft translucent interior fill brightening smoothly into a luminous outer edge gradient, topped with a crisp bright outer rim and soft bloom. |
| `teleport_seal.png` | 1024×1024 | Radial portal rune seal | Procedurally synthesized in Python/NumPy: crisp double outer portal rim with 4 cardinal diamond spires, inward filigree chevrons, 6 scalloped portal arcs, 12 perimeter runes, and concentric inner convergence rings with multi-radius bloom. |
