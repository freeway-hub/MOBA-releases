# UI Icons

Original full-color painted icons (256×256 RGBA8 PNGs, plus 512×512 `minimap.png`) for all items,
trinkets, abilities, summoner spells, portraits, practice tool actions, and shop UI glyphs. Loaded
in parallel by `src/assets/icons.rs` into a hardware-mipmapped `Rgba8UnormSrgb` `Texture2DArray`
in `src/render/ui.rs`.

## Abilities, Summoner Spells, Portraits & Trinkets

| File | Resolution | How It Was Made |
|---|---|---|
| `arcane_bolt.png` | 256×256 | Generated originally with Nano Banana (painterly sapphire-cyan arcane bolt streaking across a dark navy backdrop), resized to 256×256 RGBA. |
| `arcane_charge.png` | 256×256 | Generated originally with Nano Banana (three swirling royal-violet arcane orbs around a magenta-gold core), cropped from a 2×2 sheet and resized to 256×256 RGBA. |
| `starfall.png` | 256×256 | Generated originally with Nano Banana (golden-and-violet celestial star plunging into a luminous impact), cropped from a 2×2 sheet and resized to 256×256 RGBA. |
| `blink.png` | 256×256 | Generated originally with Nano Banana (golden leaping silhouette with dazzling starlight afterimage), cropped from a 2×2 sheet and resized to 256×256 RGBA. |
| `teleport.png` | 256×256 | Generated originally with Nano Banana (swirling vertical royal-violet arcane portal vortex), cropped from a 2×2 sheet and resized to 256×256 RGBA. |
| `portrait_mage.png` | 256×256 | Generated originally with Nano Banana (hooded arcane mage portrait with glowing violet eyes centered on a dark navy backdrop), cropped from a 2×2 sheet and resized to 256×256 RGBA. |
| `recall.png` | 256×256 | Generated originally with Nano Banana (hooded champion silhouette dissolving upward inside a pure blue-white column of light over floor runes), cropped from a 2×2 sheet and resized to 256×256 RGBA. |
| `wandering_eye.png` | 256×256 | Generated originally with Nano Banana (floating ornate aged-bronze arcane eye with feathered bronze wings and a bright cyan iris), cropped from a 2×2 sheet and resized to 256×256 RGBA. |
| `starbrand.png` | 256×256 | Generated originally with Nano Banana using the mage item reference icons (four-pointed molten-gold star seared into rugged dark violet stone with glowing cracks), resized from 1024×1024 to 256×256 RGBA. |
| `cinderheart.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 fire-kit sheet using the arcane ability icons as style references (floating cracked black volcanic coal heart glowing with molten gold fissures and a rising top flame), cropped and resized to 256×256 RGBA. |
| `twinflame.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 fire-kit sheet using the arcane ability icons as style references (mirrored crimson-orange and molten-gold fire comets curving inward and colliding in a white-hot burst above a dark gap), cropped and resized to 256×256 RGBA. |
| `cinderpath.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 fire-kit sheet using the arcane ability icons as style references (isometric burning trail of fiery footprints looping across cracked volcanic charcoal around an erupting central fire pillar), cropped and resized to 256×256 RGBA. |
| `crown_of_cinders.png` | 256×256 | Generated originally with Nano Banana at 1024×1024 using `cinderheart`, `twinflame`, and `starfall` as style references (royal crown sculpted purely of inward-curling flames around a blinding white-gold core above a glowing ring of volcanic coals), resized to 256×256 RGBA. |
| `moontide.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 water-kit sheet using the arcane ability icons as style references (bright full pale moon framed by a towering curling turquoise ocean wave about to break), cropped and resized to 256×256 RGBA. |
| `moontide_low.png` | 256×256 | Generated originally with Nano Banana at 1024×1024 using `moontide.png`, `starfall.png`, and `starbrand.png` as references (darker calm low-tide counterpart with a thin pale crescent moon, receded foam shoreline, and one large translucent protective water bubble in front), resized to 256×256 RGBA. |
| `skipstone.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 water-kit sheet using the arcane ability icons as style references (spinning turquoise water disc with a white foam spiral skimming forward over dark water with growing splashes trailing behind), cropped and resized to 256×256 RGBA. |
| `turning_tide.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 water-kit sheet using the arcane ability icons as style references (dark teal and pale aqua opposing currents curling in a whirl into a breaking foamy wave crest), cropped and resized to 256×256 RGBA. |
| `drowned_moon.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 water-kit sheet using the arcane ability icons as style references (enormous rolling clear-water moon with pale foam craters enclosing the backlit dark silhouette of a floating warrior), cropped and resized to 256×256 RGBA. |
| `tremor.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 earth-kit sheet using `starfall`, `twinflame`, `skipstone`, and `drowned_moon` as style references (heavy brown-ochre stone fist slamming into cracked earth with rising sunlit dust), cropped and resized to 256×256 RGBA. |
| `faultline.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 earth-kit sheet using `starfall`, `twinflame`, `skipstone`, and `drowned_moon` as style references (straight dark jagged fissure receding into distance with sharp sandstone spikes bursting upward along it), cropped and resized to 256×256 RGBA. |
| `rampart.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 earth-kit sheet using `starfall`, `twinflame`, `skipstone`, and `drowned_moon` as style references (massive wall of rough sandstone blocks rising out of cracked ground with falling chips and dust), cropped and resized to 256×256 RGBA. |
| `stone_prison.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 earth-kit sheet using `starfall`, `twinflame`, `skipstone`, and `drowned_moon` as style references (armored warrior frozen in cracked grey stone standing inside a shattered ground ring with pale dust), cropped and resized to 256×256 RGBA. |
| `crosswind.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 wind-kit sheet using `starfall`, `twinflame`, `skipstone`, and `drowned_moon` as style references (two crossing pale-mint and white gusts curling around each other while sweeping leaves away), cropped and resized to 256×256 RGBA. |
| `gale_blade.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 wind-kit sheet using `starfall`, `twinflame`, `skipstone`, and `drowned_moon` as style references (spinning razor crescent blade of white and pale-mint air with a curved return trail), cropped and resized to 256×256 RGBA. |
| `gust.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 wind-kit sheet using `starfall`, `twinflame`, `skipstone`, and `drowned_moon` as style references (wide rushing fan of pale-mint and white air streaks bursting from an open palm with dust and leaves), cropped and resized to 256×256 RGBA. |
| `tempest.png` | 256×256 | Generated originally with Nano Banana in a 1024×1024 2×2 wind-kit sheet using `starfall`, `twinflame`, `skipstone`, and `drowned_moon` as style references (tall whirling funnel of pale-mint wind with spiralling leaves and debris under dark slate storm clouds), cropped and resized to 256×256 RGBA. |

## Practice Tool Icons

Generated originally with Nano Banana in painterly MOBA style, cropped from 2×2 sheets and resized to 256×256 RGBA:

| File | Action | Theme |
|---|---|---|
| `tool_level_up.png` | Level Up | Bold metallic golden double chevron over a radiant burst of light |
| `tool_gold.png` | Give Gold | Spilling pile of embossed gold coins with warm sparkles |
| `tool_cooldowns.png` | Auto-Refresh Cooldowns | Cyan crystal hourglass encircled by a glowing cyan circular refresh arrow |
| `tool_health.png` | Auto-Refresh Health | Emerald crystal heart encircled by a glowing green circular refresh arrow |
| `tool_mana.png` | Auto-Refresh Mana | Sapphire mana droplet encircled by a glowing blue circular refresh arrow |
| `tool_teleport.png` | Practice Teleport | Golden-white map pin descending into a swirling royal-violet portal vortex |
| `tool_revive.png` | Revive | Generated at 1024×1024 with Nano Banana using the existing practice tool icons as style references (bright golden-white feathered wings opening upwards around a warm burst of light and a small green-gold flame of life), resized to 256×256 RGBA |
| `tool_kill.png` | Kill | Generated at 1024×1024 with Nano Banana using the existing practice tool icons as style references (cracked bone-white front-facing skull with a dark crimson glow behind it over a dark navy vignette), resized to 256×256 RGBA |
| `tool_next_page.png` | More Tools | Generated in a 1024×1024 2×2 sheet with Nano Banana using the practice tool reference icons (gleaming golden arrow pointing right over the curling corner of a turning parchment page), cropped and resized to 256×256 RGBA |
| `tool_previous_page.png` | Back | Generated in a 1024×1024 2×2 sheet with Nano Banana using the practice tool reference icons (horizontal mirror of `tool_next_page`: golden arrow pointing left over a turning page corner), cropped and resized to 256×256 RGBA |
| `tool_add_dummy.png` | Add Target Dummy | Generated in a 1024×1024 2×2 dummy sheet with Nano Banana using the practice tool reference icons (straw training dummy on a wooden post with a bright emerald-green plus beside it), cropped and resized to 256×256 RGBA |
| `tool_remove_dummies.png` | Remove All Dummies | Generated in a 1024×1024 2×2 dummy sheet with Nano Banana using the practice tool reference icons (two straw training dummies fading into dust beneath a bold crimson cross), cropped and resized to 256×256 RGBA |
| `tool_dummy_level_up.png` | Dummy Level Up | Generated in a 1024×1024 2×2 dummy sheet with Nano Banana using the practice tool reference icons (straw training dummy with a bright golden chevron pointing up), cropped and resized to 256×256 RGBA |
| `tool_dummy_level_down.png` | Dummy Level Down | Generated in a 1024×1024 2×2 dummy sheet with Nano Banana using the practice tool reference icons (same straw training dummy with a dull brick-red chevron pointing down), cropped and resized to 256×256 RGBA |
| `tool_immortal.png` | Immortal Dummies | Generated in a 1024×1024 2×2 sheet with Nano Banana using the practice tool reference icons (straw training dummy protected inside a glowing golden shield dome), cropped and resized to 256×256 RGBA |
| `tool_game_speed.png` | Game Speed | Generated in a 1024×1024 2×2 sheet with Nano Banana using the practice tool reference icons (antique golden stopwatch with blurred hands and golden speed motion lines), cropped and resized to 256×256 RGBA |
| `tool_make_day.png` | Make it Day | Generated at 1024×1024 with Nano Banana using `tool_game_speed`, `tool_immortal`, `ui_day`, and `ui_night` as style references (warm golden sun rising over a dark curved horizon encircled by a bold clockwise golden arrow), resized to 256×256 RGBA |
| `tool_make_night.png` | Make it Night | Generated at 1024×1024 with Nano Banana using `tool_game_speed`, `tool_immortal`, `ui_day`, and `ui_night` as style references (pale silver-blue crescent moon with two glowing stars over a curved horizon encircled by a bold downward silver arrow), resized to 256×256 RGBA |
| `ui_day.png` | Match Clock (Day) | Generated at 1024×1024 with Nano Banana using the practice tool reference icons (sculpted warm golden sun with soft glowing rays on dark navy vignette), resized to 256×256 RGBA |
| `ui_night.png` | Match Clock (Night) | Generated at 1024×1024 with Nano Banana using the practice tool reference icons (sculpted pale silver-blue crescent moon with two glowing stars on dark navy vignette), resized to 256×256 RGBA |

## Minimap

| File | Resolution | How It Was Made |
|---|---|---|
| `minimap.png` | 512×512 | Procedurally painted at 1024×1024 and Lanczos-downsampled to 512×512 RGBA in Python/NumPy/Pillow: top-down muted dark mossy woodland arena with weathered sandstone-flagstone perimeter and diagonal paths, central carved round plaza at (50%, 50%), and four neutral carved stone base platforms at exact (20%, 20%), (80%, 20%), (20%, 80%), and (80%, 80%) coordinates (radius 7.5%). |

## Items

### Expanded Mage Items (Nano Banana painterly sheets, 256×256 RGBA8)

| File | Item | Theme |
|---|---|---|
| `glimmering_catalyst.png` | Glimmering Catalyst | Ruby and sapphire crystals fused by liquid golden light in a bronze claw |
| `mirrorglass_pendant.png` | Mirrorglass Pendant | Cracked antique silver mirror pendant reflecting a glowing violet eye |
| `frostbound_scepter.png` | Frostbound Scepter | Jagged pale-blue glacial ice scepter gripped by twisted dark iron |
| `emberheart_censer.png` | Emberheart Censer | Hanging ornate bronze censer with a burning molten ember heart and warm smoke |
| `hourglass_of_stillness.png` | Hourglass of Stillness | Gleaming vertical gold hourglass with luminous sand frozen in a pale halo |
| `everflow_tear.png` | Everflow Tear | Faceted teardrop sapphire on a silver chain enclosing a swirling ocean wave |
| `tidecallers_codex.png` | Tidecaller's Codex | Open antique spellbook rippling with flowing azure water, pearls, and gold trim |
| `phantom_striders.png` | Phantom Striders | Dark leather mage boots dissolving into translucent royal-violet spectral ether |

### Expanded Arsenal — Components (Nano Banana 2×2 painterly sheets, cropped & resized to 256×256 RGBA8)

Muted atmospheric dark navy vignette backdrops, single worn objects readable at 32 px:

- **Components (20):** `iron_shortblade.png`, `soldiers_pick.png`, `colossus_greatblade.png`, `quickstring.png`, `falcon_bow.png`, `lucky_arrowhead.png`, `leather_jerkin.png`, `ringmail_hauberk.png`, `warded_cloth.png`, `giants_heart.png`, `sealed_cocoon.png`, `leechfang.png`, `serrated_shard.png`, `cracked_warhammer.png`, `rune_etched_hilt.png`, `windrunner_quiver.png`, `hunters_barb.png`, `thornweave_vest.png`, `emberplate_belt.png`, `spellbreaker_mantle.png`.

### Expanded Arsenal — Boots, Marksman, Assassin, Fighter & Tank/Utility (Nano Banana 2×2 painterly sheets, styled from the 6 mage reference icons, cropped & resized to 256×256 RGBA8)

- **Boots (3):** `quickdraw_boots.png`, `warpath_greaves.png`, `spellward_boots.png`.
- **Marksman (7, teal & gold / taut strings / wind):** `zephyr_repeater.png`, `deadeyes_verdict.png`, `stormstring_longbow.png`, `souldrinker_edge.png`, `kingfang.png`, `titanpiercer_ballista.png`, `duelists_metronome.png`.
- **Assassin (4, black steel / violet dusk / thin blades):** `nightstalker_talon.png`, `duskrunner_saber.png`, `reapers_tithe.png`, `widows_kiss.png`.
- **Fighter (5, red leather / heavy chipped metal):** `warstriders_cleaver.png`, `bloodtide_halberd.png`, `sunderers_maul.png`, `last_oath.png`, `runeforged_saber.png`.
- **Tank & Utility (9, stone / bronze / inner glow):** `sunheart_bulwark.png`, `briar_carapace.png`, `everheart_monolith.png`, `sentinels_vow.png`, `stoneward_aegis.png`, `nullstone_shroud.png`, `cometdrive_girdle.png`, `petrified_chrysalis.png`, `wiltbloom_idol.png`.

## Shop & Stat UI Glyphs

- **Shop & Filters (existing 256×256 RGBA8):** `ui_coin.png`, `ui_attack.png`, `ui_search.png`, `ui_filter_all.png`, `ui_filter_ap.png`, `ui_filter_mana.png`, `ui_filter_health.png`, `ui_filter_haste.png`, `ui_filter_mpen.png`, `ui_filter_boots.png`.
- **Stat Glyphs (Nano Banana 2×2 bold white-on-black sheets, cropped, resized to 256×256 RGBA8, with pure black converted to transparency):** `ui_attack_speed.png`, `ui_crit.png`, `ui_lethality.png`, `ui_life_steal.png`, `ui_armor.png`, `ui_magic_resist.png`, `ui_tenacity.png`.

## Lobby & Loading Screen Art

- **Elemental Champion Splash Portraits (Nano Banana 1024×1024 single portraits styled from `portrait_mage.png`, resized to 256×256 RGBA8):** `splash_arcane.png`, `splash_fire.png`, `splash_water.png`, `splash_earth.png`, `splash_wind.png`.
- **Pending Nano Banana Art (using built-in `?` stand-in via `required_icons()` until quota resets):** `mode_standard`, `mode_training`, `mode_coliseum`, `mode_duel`, `mode_coop`, `ui_lock`.
