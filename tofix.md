# Liquidator 3D v1.5 CON review

Static review of the installed files. Gameplay effects still need verification in EDuke32.
Line numbers refer to LIQUID.CON unless another file is named.

## Origin of the findings

Of the first 15 items, 13 share the same suspect logic or missing definitions
with the original PRO scripts. **Inherited** describes the code. The symptoms
may differ between DOS and EDuke32. Item 08 concerns the EDuke32 rotation
extension. Item 11 concerns a missing file whose original availability is unknown.

## High priority

- [ ] 01. **Inherited** — Blue potion loses its 200 HP cap (2852-2874, TREE.CON 54 and 296, SOUND.CON 4 and 10)
  BLUEHEALTH changes from tile 100 to FORPITCHER3 (1162) before addphealth 100.
  EDuke32 reserves double health for tile 100. The pickup checks for HP below 200
  but can disappear at 100 HP without healing. Keep tile 100 for the health grant
  or implement the cap explicitly. Test at 50, 100, 150 and 200 HP.

- [ ] 02. **Inherited** — Damage changes the kill counter before death
  SKELETON (2002, 2008), PUDDLE (3426, 3435), BAT (3606, 3610),
  BATSTAYPUT (3644, 3650), FORWIZZ (4178, 4181) and HANGMAN (4474, 4480)
  award kills on hits and can award another on death. SHARK (101-103) subtracts
  kills on hits and again on death. Check which actors should count, then update
  the counter once per eligible death. Compare single-hit and multi-hit kills.

- [ ] 03. **Inherited** — Electrical puddles can leave invisible APPLE effects (696-702, 3420)
  While movement is zero, action ANEWFLASHAP1 resets the animation every tick.
  The counter cannot reach 3 to start FLASHDOUN and proceed to cleanup.
  Initialize the action once. Check sprite counts near electrical puddles in
  LEV20.MAP and LEV21.MAP after the effects should have expired.

- [ ] 04. **Inherited** — Fatal RPG hits can leave SHADOW active (3906-3929, 3939-3953, 3990-3996)
  checkmononhit resets ASHADOWNONGO before checking ifactioncount 8. The RPG
  branch awards a kill but cannot pass that check in the same call. Enter the
  dying AI on death and handle delayed removal on subsequent ticks. Test direct
  RPG hits and splash damage separately, including the SHADOW10 movement path.

## Medium priority

- [ ] 05. **Inherited** — Reload sounds play repeatedly (1943, 1949, 4119, 4125)
  Both sound BONES03 commands sit outside the timed blocks in the SKELETON and
  FORWIZZ shooting states. Move each sound inside its cocking block so it plays
  only at counts 24 and 59.

- [ ] 06. **Inherited** — SHARK attack timeout is unreachable (76-98)
  Once ifcount 2 succeeds, the else branches requiring counts 32 and 48 cannot
  run. Check the timeout independently. Test with an unreachable player.

- [ ] 07. **Inherited** — LBALLE horizontal dodge is overwritten (1781-1785)
  AILBALLEDODGEUP immediately replaces AILBALLEDODGE even near a low ceiling.
  Make the choices mutually exclusive and test both ceiling heights.

- [ ] 08. **EDuke32 port** — Key rotation may affect projectiles (ROTATION.CON 7-24, LIQUID.CON 3469-3509)
  EDUKE.CON includes ROTATION.CON. The original already reused REDKEY, but only the port adds rotation.
  GORGUL1, GORGUL2 and HANGMAN reuse REDKEY for projectiles and axes. The spawn
  event marks all REDKEY sprites for rotation. Filter by origin or collectible
  state. Check all three key colors and both projectile types with voxels enabled.

- [ ] 09. **Inherited** — Item respawn may leave pickups hidden (37-48, 498-509, SOUND.CON 37)
  Pickup states set RESPAWN_ACTOR_FLAG and cstat 32768 and spawn a marker.
  No corresponding scripted restoration using RESPAWNITEMTIME was found.
  Test with item respawn enabled and verify engine behavior before adding a timer.

## Missing resources and definitions

- [ ] 10. **Inherited** — Seven sound IDs lack definesound entries in SOUND.CON
  TREE.CON defines these names, but the installed scripts provide no sound files
  for their IDs. Check for engine or external definitions before assigning samples.
  All 285 explicitly defined sound files were present.
  - HERO_GETWEAPON1 (206), HERO_GETWEAPON2 (107), HERO_GETWEAPON3 (78),
    HERO_GETWEAPON4 (221), HERO_GETWEAPON6 (264) cover every randgetweapsnds
    branch at 490-496.
  - WIZ1_ATTACK1 (98) is used at 2230.
  - COMM_DYING (139) is used at 3613 and 3653.

- [ ] 11. **Inherited reference, missing asset origin unknown** — Missing music track (SOUND.CON 370)
  music 0 references mid/VICTORIA.MID, which is absent from the installation.
  SOUND.PRO line 302 also requests VICTORIA.MID.
  Confirm the intended track and package it or correct the reference.

## Additional observations

- [ ] 12. **Inherited** — AIRTANK has duplicate pickup handling (537-539)
  The unconditional state getcode precedes a second getcode or quikget call.
  Retain one pickup path and test with respawn enabled and disabled.

- [ ] 13. **Inherited** — PUDDLE recognition sound cannot pass its timing check (3403-3404, 3415-3416)
  Both paths start ALUZA10 immediately before testing ifactioncount 1.
  Play MEMA_RECOG on entry or check the first frame on a later tick.

- [ ] 14. **Inherited** — SHADOW movement recovery follows an unconditional break (3984-3988)
  The ifnotmoving check cannot execute after cstat 418 break. Verify the intended
  branch structure and the similar recovery logic at 3991-3995.

- [ ] 15. **Inherited** — SANDMAN end-of-game check follows killit (2556-2557)
  The palette 26 endofgame command follows actor removal. Verify whether that
  palette is still intended to end a level and can reach this state. If so,
  handle the ending before removal.

## Port differences to verify

These are compatibility and fidelity checks. The crystal and artwork changes
are consistent with the changelog. Verify their effects before reverting them.

- [ ] 16. **Port change — Ammo limits (SOUND.PRO 30–32, 69 and SOUND.CON 29–32, 71)**
  Both gamestartup calls contain 26 arguments. Only positions 21–23 change. SOUND.PRO lines 30–32 and 69 give ALEX, and, AIGO values of 0, 0, 0. SOUND.CON lines 29–32 and 71 give Devastator, tripbomb and freezer limits of 99, 5, 100. No corresponding explicit addweapon or addammo grants were found in LIQUID.CON. Test cheats and engine grants. Use zeros for strict parity if the target engine permits it. TRIPBOMBLASERMODE is declared but not passed.

- [ ] 17. **DOS compatibility — Menu directives (SOUND.CON 330–346)**
  The supplied DUKE3D.EXE advertises /x for selecting LIQUID.CON instead of GAME.CON. That alone is insufficient. SOUND.CON lines 330–346 introduce definevolumename and defineskillname, absent from its keyword table. Keep those declarations in a modern-port include if DOS support is needed. Test a DOS-specific copy with compatible assets and check the expanded quotes and resource paths too. The two Desktop folders lack the full game data.

- [ ] 18. **Inherited malformed operand — Burning effect (GAME.PRO 122, LIQUID.CON 121)**
  The source literally says 3AYER. That is not a defined label. The port selects tile 3 (TOUCHPLATE), consistent with reading the numeric prefix. APLAYER is tile 1405. The original intent is uncertain. Do not substitute APLAYER without checking which actor should produce the smaller flame.

- [ ] 19. **Documented port change — Red crystal (GAME.PRO 178–179, LIQUID.CON 177–178)**
  The original calls resetplayer at count 18. The port removes that reset and adds a radius 4096 blast with all four damage values set to 1000 at count 16. The v1.4 changelog explicitly records removal of the reset. The blast is a gameplay change that can damage other actors and the player. Check survival and collateral damage. No direct placement of tile 921 or RESPAWN targeting it was found in the seven installed maps. Test by breaking a STALL (571). EDuke32 sector.cpp 2245–2250 spawns TOILETWATER (921), which Liquidator uses for CRYSTALALL. The six campaign maps contain 28 stalls. Keep tiles 921–924 and check whether the spawned sprite enters crystal20.

- [ ] 20. **Port artwork change — Pickup sizes**
  SHIELD, BULLET, SHOTGUNBULLET, BATTERYBULLET, RPGBULLET, HBOMBBULLET, REVOLVER and CRYSTALBULLET have new size targets. The v1.5 changelog mentions high-resolution pickup art. Verify apparent size and blocking against the original art before reverting. The binary table establishes that original size means sizeto, not sizeat.

## Executable and script comparison

Compared Desktop/original with Desktop/ported. The three ported scripts also match the files in E:\MyGames\Liquidator-3D byte for byte. This is a static comparison. Neither DOS executable was run. It establishes script differences and parser vocabulary, without guaranteeing identical behavior on modern source ports.

| Measurement | LIQUID.EXE | DUKE3D.EXE |
|---|---:|---:|
| File size in bytes | 970,583 | 1,179,131 |
| DOS loader signature | PMODE/W v1.20 | DOS/4G |
| Start of aligned main code in file | 0x3F000 | 0x71EA4 |
| Default script | GAME.PRO | GAME.CON |
| Default group | LIQUID.PAK | DUKE3D.GRP |

The LE objects have matching lengths and entry coordinates. After aligning the payloads, 632,291 of 632,345 main code bytes match. The 54 differences are all 0x90 (NOP) in Liquidator versus 0xFA (CLI) in Duke, starting at code offset 0x740C5. The second 221-byte object matches. The 236,890 bytes of fixup page offsets and used relocation records match exactly. Data differs in command names, text, filenames and defaults. The embedded Duke version string says v1.3D. No evidence of a separate implementation of the renamed script commands emerged.

All 98 keyword slots correspond. The 38 renamed commands were translated correctly. The other 60 names are unchanged.

- TREE.PRO and TREE.CON match on all 929 substantive lines after eight BAZUKA → RPG symbol renames and LEVEL → LEVELSND. Numeric IDs are preserved.
- All 285 sound entries match in order, filename and parameters after path and label normalization. All 285 files exist in the installed game. The seven earlier unassigned sound references were inherited. Both scripts request VICTORIA.MID. Its absence from the installed mid folder is a resource issue. The original Desktop folder contains no music collection to compare.
- All seven map slots, filenames and times match. All four music lists match after removing mid/. Quote IDs 0–121 remain and 122–124 were added. Display text was translated and some blank entries filled. This checks identifiers and structure, not every translation.

### Changes covered by items 18–20

After stripping comments and whitespace, translating commands by executable table index, and normalizing include names and consistent symbol renames, 4,303 of 4,314 gameplay lines match. Every remaining difference appears below. Original snippets use the translated names for readability.

| GAME.PRO | LIQUID.CON | Original normalized | Port |
|---:|---:|---|---|
| 122 | 121 | `else { ifspawnedby 3AYER { sizeto 40 40 sizeto 40 40 } }` | `else { ifspawnedby 3 { sizeto 40 40 sizeto 40 40 } }` |
| 178 | 177 | `ifactioncount 16 { soundonce GLASS_HEAVYBREAK spritepal 2 lotsofglass 30 }` | `ifactioncount 16 { soundonce GLASS_HEAVYBREAK spritepal 2 lotsofglass 30 hitradius 4096 1000 1000 1000 1000 }` |
| 179 | 178 | `ifactioncount 18 { resetplayer killit }` | `ifactioncount 18 { killit }` |
| 519 | 518 | `actor SHIELD sizeto 5 4` | `actor SHIELD sizeto 25 20` |
| 544 | 543 | `actor BULLET cstat 257 sizeto 1 1` | `actor BULLET cstat 257 sizeto 10 10` |
| 557 | 556 | `fall sizeto 2 2` | `fall sizeto 15 15` |
| 579 | 578 | `actor BATTERYBULLET cstat 257 sizeto 5 5` | `actor BATTERYBULLET cstat 257 sizeto 15 15` |
| 591 | 590 | `actor RPGBULLET cstat 257 sizeto 4 3` | `actor RPGBULLET cstat 257 sizeto 18 18` |
| 603 | 602 | `actor HBOMBBULLET cstat 257 sizeto 3 3` | `actor HBOMBBULLET cstat 257 sizeto 15 15` |
| 744 | 743 | `actor REVOLVER cstat 257 sizeto 2 2` | `actor REVOLVER cstat 257 sizeto 3 3` |
| 3294 | 3293 | `actor CRYSTALBULLET sizeto 3 3 cstat 257` | `actor CRYSTALBULLET sizeto 15 15 cstat 257` |

## Unused code and potentially cut features

These are investigation leads. A dormant branch alone does not establish that
the authors planned a feature or that enabling it is safe. The labels below
describe where the code came from. “Inherited” in items 01–15 means present
in the original Liquidator PRO files, which may themselves reuse Duke code.

- **Duke 3D leftover** means a matching stock script or mechanic was found.
- **Mixed** means Liquidator adapted Duke code and added distinctive behavior.
- **Liquidator** marks game-specific evidence. **Uncertain** means the origin
  or intended use could not be established.

The comparison used the original PRO files, all seven maps and the stock
GAME.CON, USER.CON and DEFS.CON from the Steam Duke Nukem 3D GRP. References
to the stock scripts use that edition's line numbers.

### Possible Liquidator features

- [ ] 21. **Liquidator — Earlier lightning effects** (656–665, 699–707)
  Four unselected actions point to two complete lightning sequences in
  `unused/tiles`. The APPLE pair uses 52 + 3668 for tiles 3720–3724. The
  GRAPES pair uses 51 + 3699 for 3750–3758. Each pair has delays of 15 and 10.
  The active APPLE effect uses 1318–1320 instead. Keep the old frames for
  comparison. Their names do not imply that eating fruit triggered lightning.

- [ ] 22. **Mixed — Green Demon mortar attack** (4534–4535, 4598–4612, 4627, 4667–4685)
  The uncalled `ngrdthinkstate` follows Duke's `lizthinkstate` (GAME.CON 4940).
  Where Duke spawns FECES, Liquidator can fire MORTER. The active attack fires
  SPIT. The dormant shot requires palette 0, while the RESPAWN and SANDMAN
  paths set 8 and 1. Calling the state alone would not restore the shot for
  either variant. The original GAME.PRO already contains it at 4599.

- [ ] 23. **Liquidator — DOCTOR attack and alternate movement** (2695–2725, 2784–2811)
  Line 2790 requires distance above 20,000 and below 1,500 at once. The KNEE
  attack cannot fire. GAME.PRO 2791 has the same condition. Palette 3 heals
  50 HP on contact, while 5 and 11 deal damage. Check intended allegiance
  before changing the distance test. Five unselected AI definitions share
  AHOLO10, which would display tile 29 (DOCTOR 42 minus 13), also SMOLSPIDER.
  This may have been an alternate appearance. AIWUP2 is unused, AIWUP21 is live.

- [ ] 24. **Liquidator — Two uncalled Spectral helpers** (1556–1559)
  `specmy10` would play and stop CAPT_ROAM under a strength check.
  `specmy20` would resize a respawned Spectral to 15×15. The live actor already
  sets that size. The helpers provide weak evidence of a distinct variant.

- [ ] 25. **Uncertain — Commented howl** (SOUND.CON 434, SOUND.PRO 366)
  PRED_ROAM3 references `vooo.voc`. The original Russian comment marks the
  sound unused and the sample is absent from `voc`. The line was disabled
  before the port. No matching stock PRED_ROAM3 declaration was found.

### Duke 3D leftovers and adaptations

- [ ] 26. **Mixed — Boss death endings** (2204, 2366, 2557, see item 15)
  Stock GAME.CON 6333, 6662 and 6967 ends episodes on palette-0 boss deaths.
  WIZZ, MERCURY and SANDMAN check palette 26 instead. No map sprite uses 26
  and the scripts never explicitly assign it. Each of LEV11, LEV21 and LEV31
  has one AALIQ exit (line 305). This looks like a deliberate replacement.
  Restoring Duke's palette check could end a level on an ordinary enemy death.

- [ ] 27. **Duke 3D leftover — Skeleton loot** (518–529, 637–644, SOUND.CON 98–99, 150)
  The special SKELETON shotgun pickup matches Duke's randomized PIGCOP drop
  handling (GAME.CON 2156–2166). LIQUID.CON never spawns SHOTGUNSPRITE.
  SKEL_SHIELD_AMOUNT1/2 match Duke's 75/50 armor drops (1801–1803).
  SPAWNBULLETODDS matches SPAWNAMMOODDS at 96 (2512–2529). Ordinary map
  pickups remain active. These values alone do not establish a missing feature.

- [ ] 28. **Duke 3D leftover — Hit reactions** (1763, 1853, 1899, 2112, 4078, 4219)
  LBALLE, SKELETON and FORWIZZ test hit AIs that no script selects. Compare
  Duke's AIDRONEHIT and AIPIGHIT (GAME.CON 5262, 5759). Both skeletal hit
  actions point to 2055, also the first skeleton death frame. Keep that tile.

- [ ] 29. **Duke 3D leftover — Shrinking, freezing and screen tilt** (4, 963, 1046–1068, 1081)
  PSHRINKING is tested but never selected. Stock GAME.CON 3273 and 3672 uses
  it as a player-state flag. Numerous enemy shrink AIs also survive. The
  flamethrower now occupies the shrinker slot (801). MERCURY still fires
  FREEZEBLAST (2387–2388, 2404–2405), and SHRINKSPARK tests remain.
  `headhitstate` is called but empty. Stock GAME.CON 1111 leaves its optional
  `wackplayer` screen tilt commented out too.

- [ ] 30. **Duke 3D leftover — Inventory amounts** (SOUND.CON 147–148)
  YELLOWKEY_AMOUNT 2400 and REDKEY_AMOUNT 1600 match Duke's hologram and
  jetpack values and tile IDs 1348 and 57. Liquidator uses palette changes
  and GET_ACCESS through BLUEKEY (3450–3459, 3469, 3511–3512). There is no
  evidence that keys were intended to expire.

- [ ] 31. **Duke 3D leftover — Octabrain and unplaced actors** (303, 567, SOUND.CON 103–104)
  OCTASTRENGTH and OCTASCRATCHINGPLAYER match Duke USER.CON 163–164.
  HANGMAN and DEFISPAWN now occupy the Octabrain slots 1820 and 1821.
  BULLETLOTS and FIREVASE correspond to Duke AMMOLOTS and FIREVASE
  (GAME.CON 1970, 1479). Neither has a direct placement, RESPAWN target
  or explicit CON spawn in the shipped maps and scripts.

- [ ] 32. **Duke 3D leftover — Commented tile names** (TREE.CON 75, 82–97, 116, 289, 304–305, 312)
  REFLECTWATERTILE, SCREENBREAK2–5 and 7–13, DOORTILE22/21/11/12 and
  BARBROKE are stock DEFS.CON symbols already commented out in TREE.PRO.
  Removing a name does not disable numeric map references or computed frames.
  Neither GAME.PRO nor LIQUID.CON contains a commented-out gameplay block.

### Engine references that can look unused

- **Mixed — Red crystal.** Item 19 documents the engine spawn path through
  Duke's STALL and TOILETWATER. Keep the crystal frames active.
- **Liquidator — SANDSOUND.** Sound 236 appears in map sound tags despite
  having no scripted sound call.
- **Duke 3D hooks — Quotes.** EDuke32 `quotes.h` assigns 80 to the kick and
  103 to screen capture. SECRET MOVE and MEMORIAL PHOTO are weak evidence
  of extra features.

### Dormant declaration inventory

The scan followed state calls from every actor and distinguished selection
from conditional tests. It included branches with impossible conditions.
Numbers in parentheses are LIQUID.CON declaration lines. Each row groups
symbols by evidence. “Uncertain” includes symbols without a verified match.

| Script usage | Origin | Symbols |
|---|---|---|
| Uncalled states (3 total) | Mixed | `ngrdthinkstate` (4598) |
| Uncalled states (3 total) | Liquidator | `specmy10` (1556) · `specmy20` (1557) |
| AI never selected or tested (15 total) | Duke 3D leftover | `AISPECTSHRUNK` (1309) · `AILBALLESHRUNK` (1764) · `AISKELSHOOT` (1893) · `AISKELSHRINK` (1898) · `AIWIZZPALSHRINK` (2165) · `AIMERCURYPALSHRINK` (2295) · `AISANDMANPALSHRINK` (2494) |
| AI never selected or tested (15 total) | Mixed | `AISMSKSHOOT` (4072) · `AISMSKSHRINK` (4077) |
| AI never selected or tested (15 total) | Liquidator | `AIWUP2` (2711) · `AIWUP3` (2715) · `AIWUP31` (2716) · `AIWDOUN3` (2717) · `AIWDOUN31` (2718) · `AIWNORMA3` (2719) |
| AI only tested (5 total) | Duke 3D leftover | `AILBALLEHIT` (1763) · `AISKELHIT` (1899) |
| AI only tested (5 total) | Mixed | `AISHADOWSHRUNK` (3823) · `AISMSKHIT` (4078) · `AINGRDSHRUNK` (4552) |
| Actions never selected or tested (23 total) | Duke 3D leftover | `ASHARKSHRUNK` (55) · `ASPECTSTAYSTAND` (1272) · `ASKELHIT` (1868) |
| Actions never selected or tested (23 total) | Mixed | `ASMSKHIT` (4061) · `ASMSKDEAD` (4062) · `ANGRDTHINK` (4534) · `ANGRDSCREAM` (4535) |
| Actions never selected or tested (23 total) | Liquidator | `AFLASHAPPLE` (656) · `AFLASHAPPL10` (657) · `AFLASHGRAPES` (658) · `AFLASHGRAP10` (659) · `AHOLO10` (2696) |
| Actions never selected or tested (23 total) | Uncertain | `AISP10` (253) · `ASPECTTOIL` (1290) · `ACARP30` (3047) · `ASNADAN6` (3185) · `APOD3` (3309) · `ASMM` (3374) · `AQUEBALL` (3542) · `ADYMFLY` (3550) · `ABL40` (3707) · `ASHADOWDY10` (3803) · `ALIFT7` (4367) |
| Actions only tested (2 total) | Duke 3D leftover | `ADEMLYINGDEAD` (1577) |
| Actions only tested (2 total) | Mixed | `ASHADOWLYINGDEAD` (3804) |
| Moves only tested (2 total) | Duke 3D leftover | `PSHRINKING` (963) · `DONTGETUP` (1298) |
| Moves only declared (14 total) | Duke 3D leftover | `SMOKESHOOTOUT` (222) |
| Moves only declared (14 total) | Uncertain | `SHARFRO` (60) · `SMOKESPI` (223) · `FLASHUP` (665) · `AFFF` (853) · `MERSTOPPED` (2286) · `CARPET2` (3031) · `CARPET4` (3033) · `MASKD10` (3215) · `SMM` (3376) · `STOPNEW` (3553) · `BATWEA` (3558) · `SHR` (3765) · `SHADOW20` (3814) |

## EDuke32 references

- https://wiki.eduke32.com/wiki/Scripting
- https://wiki.eduke32.com/wiki/Addphealth
- https://wiki.eduke32.com/wiki/Action
- https://wiki.eduke32.com/wiki/Ifcount
- https://wiki.eduke32.com/wiki/Else