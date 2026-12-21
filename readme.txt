==========================================================================
Liquidator
==========================================================================

Version:                   2.0
Release Date:              TBA
Original developer:        А.В.Т., Partizan Software
Publisher:                 Акелла / Akella Company
Original release date:     1998


==========================================================================
ABOUT
==========================================================================

  Liquidator is an obscure Russian game illegally made using Build Engine and
published in 1998 by Akella Company, who will later make an infamous Postal 3.
The game includes all-new graphics, sounds, and 3 campaigns with total of 6 maps.
  
  This pack provides modified files and CONs to make it possible to run the
game using modern ports. The game is also translated to English and includes
widescreen compatible HUD sprites.


==========================================================================
THE STORY
==========================================================================

  As you know, after Professor Silverman created the first teleportation
system in 1993, seekers of adventures rushed into the virtual world.
  However, the unexpected happened. The creatures inhabiting lower realms
of the virtual reality responded with a powerful repulse.
  A number of aggressive-minded groups managed to capture teleportation
devices and, according to the latest information, at the moment are
preparing to capture our reality.
  The Liquidator’s mission is to find fuel depots for the teleportation
devices and destroy them.
  For the duration of this mission, the Liquidator, assigned by the
Worldwide Virtual Teleportation Agency, is endowed with unlimited authority.


==========================================================================
HOW TO USE
==========================================================================

BuildGDX (1.06 and later):
- put liquidator.zip into any folder
- run DukeGDX, navigate to NEW GAME -> USER CONTENT
- find liquidator.zip in the file browser

EDuke32:
- drag and drop liquidator.zip on eduke32.exe
- or launch EDuke32 with "/g liquidator.zip" parameter

Raze:
- drag and drop liquidator.zip on raze.exe
- or launch EDuke32 with "-g liquidator.zip" parameter

BuildLauncher:
- put liquidator.zip into Data\Addons\Duke3D\Campaigns folder
- launch from the Duke Nukem 3D Campaigns menu

Optional Russian translation for EDuke32 and Rednukem

In BuildLauncher, enable "Russian translation" in the campaign options.
Leave it unchecked for English. This requires a BuildLauncher version
that supports CON options. The Russian option sets RU.CON as the main
script and loads ru.def after liquid.def. Both language options use the
original voice recordings.

For manual launches, use these commands with the game data available.

  eduke32 -x RU.CON -h liquid.def -mh ru.def
  rednukem -x RU.CON -h liquid.def -mh ru.def

EDuke32 uses the default language (en) for the translation. It covers
gameplay messages, main menus, episode and difficulty names, level titles
and common prompts. Some settings and engine messages remain in English.

Rednukem uses Russian gameplay messages and artwork. Its menus
and level titles remain in English.

The original DOS controls screen may differ from your key bindings.
The message font uses 18 punctuation slots for Cyrillic letters, so some
punctuation in chat or custom messages can appear as Cyrillic.


==========================================================================
LINKS
==========================================================================
   
> GitHub repo:
   https://github.com/fgsfds/Liquidator-3D

> BuildLauncher:
   https://github.com/fgsfds/BuildLauncher

> EDuke32 port:
  https://www.eduke32.com/

> Raze port
   https://github.com/coelckers/Raze/releases

> BuildGDX port:
  https://m210.duke4.net/


==========================================================================
CREDITS
==========================================================================

fgsfds (https://github.com/fgsfds)

Dzierzan (https://twitter.com/Dzierzan23)


==========================================================================
CHANGELOG
==========================================================================

Version 2.0 (TBA)
---------------------------
+ Added Rednukem support using the same game scripts as EDuke32
+ Added an optional Russian translation for EDuke32 and Rednukem
* Translated more signs, graffiti, logos and interface graphics into English
* Fixed the selection highlight in the user map menu in both languages
* Fixed a startup hang after the Liquidator logo in Rednukem
* Hid the Duke Nukem 3D Atomic Edition logo and disabled the Duke demo
* Converted ART files to indexed PNG tiles and moved unused art to a
  separate folder
* Replaced textures and sprites based on Duke Nukem 3D artwork, including
  sharks, gloved hands, fire and explosions
* Rebranded the cola vending machine as Brepsi
* Removed pale outlines from Spectrals and other sprites
* Fixed oversized pickup icons on the native HUD in both ports
* Restored the original DOS sizes for ammo and armor pickups
* Cheats no longer give unused Duke inventory items or ammunition for
  unused weapons. Rednukem can still briefly select an empty weapon
* Fixed oversized fruit pickups and fruit flashing at hidden map triggers
* Skeletons now fire pairs of visible laser bolts that you can dodge
* Fixed item respawning for pickups placed on maps or spawned by map
  triggers. Enemy drops remain single-use
* Fixed scuba gear running its pickup effect twice
* Fixed food and other pickups being collected through walls
* Explosive boxes now give up to five bombs and disappear even when
  you only have room for one more
* The revolver pickup message and sound now play only on collection
* Blue potions now restore 100 health, capped at 200 HP
* Fixed incorrect kill counts when enemies took nonlethal damage
* Enemies now die at exactly 0 HP in both EDuke32 and Rednukem
* Fixed Demons, Green Demons and Spectrals counting as multiple kills
  when hit during their death animations
* Fixed Hangmen sometimes skipping their death animation at certain ranges
* Hangmen now resume pursuit if you move out of reach during a swing
* Fixed Sandman split forms starting at 0 HP. They now have 1 HP
* Sandmen no longer deal contact damage while dying
* Fixed Shadows surviving lethal explosions
* Fixed sharks getting stuck in their attack when unable to reach you
* Fixed LBALLE dodging upward into low ceilings
* Fixed electrical puddle effects and restored their activation sound
* Electrical puddles now shock you only at close range and in clear view
* Fixed melee attacks, exploding ammunition, fire and broken glass
  damaging you through walls
* Red crystals now stay in place after the warning and explode once
  with a smaller blast radius and less damage
* Restored the original Russian voice recordings for both languages
* Restored VICTORIA.MID from the original CD
* Fixed the missing bat alert sound in Night of a Thousand Horrors
* Fixed the missing sound when recovering from low health
* Fixed repeated reload sounds during enemy attacks


Version 1.5 (02.10.2025)
---------------------------
+ Added voxel key
+ Added original high resolution tiles for pickups
* Improved shotgun animation
* Tiles offsets fixes
* More translated textures


Version 1.4 (10.02.2020)
---------------------------
+ English translation for in-game textures
+ Story summary added to the help screen
+ Added correct FM patch
* Fixed bug in GAME.COM that was making the game unfinishable
* Replaced sizeat with sizeto in GAME.CON
* Red Crystal's explosion no longer resets the game
* Altered the chess puzzle at LEV31
* Small key sprite fix by phredreeke
* EDuke32 main menu background
* Menu fonts fixes
* Fixed stray pink pixels on the fuel barrel


Version 1.3 (15.09.2019)
---------------------------
* Main menu music in EDuke32
* Removed explosion intro animation
* Changed Napalm lighting color in Polymer


Version 1.2 (13.09.2019)
---------------------------
+ Shotgun widescreen sprites by Dzierzan


Version 1.1 (13.09.2019)
---------------------------
+ RPG widescreen sprite


Version 1.0 (13.09.2019)
---------------------------
> Initial release