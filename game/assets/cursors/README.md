# Mouse Cursors

Original 48×48 RGBA8 PNG cursors loaded by `src/assets/cursors.rs` with hotspot at exact pixel
`(2, 2)` from the top-left corner so normal and attack cursors share an identical silhouette and
never jump when swapping.

| File | When Shown | How It Was Made |
|---|---|---|
| `cursor.png` | Default pointer | Painted with Nano Banana as a sleek modern stylized MOBA arrowhead (no handle/cuff) with polished champagne-gold beveled edges, dark obsidian-indigo facets, cream-white leading specular highlight, and a small faceted violet crystal in the base V-notch on pure white, then de-matted, tip-aligned to `(2, 2)` at 4× supersampling with a crisp 1px dark outer contour, and Lanczos-downsampled to 48×48 RGBA8. |
| `cursor_attack.png` | Hovering an enemy or aiming an attack | Derived from the exact same aligned high-resolution arrowhead cutout by color-grading the bevels to glowing crimson-scarlet metal, the inner facets to dark ruby-obsidian, and the crystal to a blazing crimson ruby before downsampling to 48×48 RGBA8. |
