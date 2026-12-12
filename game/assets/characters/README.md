# Characters

Player characters, made in [VRoid Studio](https://vroid.com/en/studio) and exported as `.vrm`. The
game reads every `.vrm` in this folder when it starts; without any, players get the mannequin.

## Making one

1. Create a character. Change the **face, hairstyle and outfit** only. Leave the body's height and
   proportions at their defaults, so parts of different files fit together.
2. Use the same skin color in every file; the game recolors skin, hair, eyes and outfit itself.
3. Prefer outfits that stay close to the body. Long skirts, coats and very long hair follow the
   hips or the head stiffly and cut through the legs or the back when running.
4. Export as VRM (0.0 or 1.0). Do **not** merge materials or use a texture atlas: the game tells
   face, hair and outfit apart by their materials. Deleting hidden (transparent) meshes is good.
5. Name the file `<body>_<letter>.vrm` with the next free letter, for example `female_h.vrm` or
   `male_c.vrm`. Players never see file names: choices are called Type A, B, C... in their order.

## What the game does with it

- Each file adds one face, pair of eyes, eyebrows, hairstyle and outfit. Eyes and eyebrows fit
  everyone, hair everyone of the same sex, and faces and outfits the same body.
- Bodies come from the part of the name before the first `_`, and from the proportions: when a model's
  arms, torso or head differ too much from the others, it becomes a body type of its own (Female B...).
- All characters are scaled to the mannequin's height, so nobody is easier or harder to hit or see. The
  first file of a body (by name) sets its proportions; the others are adapted to it automatically.
- The rigging is automatic: nothing has to be done by hand for a new model.
- The animations follow the bones by name (`src/animation/humanoid.rs`); textures are limited to
  1024 pixels. A file that can't be used is skipped, with the reason in the console.
- Online, everyone needs the same files.

## Where these come from

Official VRoid Studio sample models, (c) waived by pixiv Inc. under
[CC0 1.0](http://creativecommons.org/publicdomain/zero/1.0/) (also stated inside each file). Downloaded
unchanged on 2026-12-11 from [madjin/vrm-samples](https://github.com/madjin/vrm-samples/tree/master/vroid/beta):

| File | Original |
|---|---|
| `female_a.vrm` | `HairSample_Female.vrm` |
| `female_b.vrm` | `Sendagaya_Shino.vrm` |
| `female_c.vrm` | `Victoria_Rubin.vrm` |
| `female_d.vrm` | `Vita.vrm` |
| `female_e.vrm` | `Darkness_Shibu.vrm` |
| `female_f.vrm` | `Sendagaya_Shibu.vrm` |
| `female_g.vrm` | `Vivi.vrm` (smaller, so it is Female B) |
| `male_a.vrm` | `HairSample_Male.vrm` |
| `male_b.vrm` | `Sakurada_Fumiriya.vrm` |

Do **not** add VRoid's newer samples (`AvatarSample_A` to `Z`, also called `VRoidPreset`): their
[terms](https://vroid.pixiv.help/hc/en-us/articles/4402394424089) forbid use in character creators.

Other than these, only use models we made ourselves. Presets and items from the VRoid shop have their own licenses.
