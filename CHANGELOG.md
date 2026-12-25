# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

## [14.1.0] - 2026-12-25

- For Foundry 14.371 and the official Pathfinder 1e 12.x release. Brought everything from the V13 line (1.4.10 to 1.4.13) into the Foundry V14 compendium.
- Added the beholderkin: Eye of Flame, Eye of Frost, Eye of Chaos, Spectator, Lesser Spectator, Warped Spectator, Warped Death Kiss, Gauth 1 and 2, Gazer, Gazer Swarm, Gorbel, Gorbel Swarm, Gouger, and Clockwork Beholder, with their portraits and tokens.
- Added Maat Amalgamate (Vessel of the Aten), the Shining Child, Necrocraft (Man-at-Arms), and Necrocraft 1, with their art.
- Added the three Fleshseed Swarms to the Voremind (Large, Huge, and Gargantuan), with the swarm art, their import files, and `tools/build-fleshseed-swarms.mjs`.
- Updated Zombie (Slavering Maw) and Guardian (Swift) to match the Test server, and five items: Octopus (SoM), Crafty Predator (SoM), Dire Creature, Great Scimitar, and Evasion.
- Updated five character sheets that had changed on the V13 line: Huge Fire Elemental, Fiana, Nagao Phenoix, Filius Sephoris, and Siraj Toujou.
- Removed 72 leftover item records from the damaged Astral Sphinx duplicate that 14.0.1 deleted. They belonged to no creature.
- Aurelian Elegy and SlumberingLullaby are back in the author list. The module now recommends Critical Fail Spheres instead of pf1spheres.
- Synced creatures, items, and sheets are stored in V13 form. Critical Fail PF1e Utilities migrates them to Pathfinder v14 when this version first loads.

## [14.0.1] - 2026-10-28

- Brought the V13 line's monster updates (1.4.8 and 1.4.9) into the Foundry V14 compendium.
- Grand Archive: Canopic Sentry, Index Hound, Shelf Librarian, Atrium Keeper, Silence Warden, Scroll Warden, Archivist Shade, Mananite Sentinel, Vault Colossus, Mananite Scarab Swarm, Mnemonic Moth, Living Ink, Lesser Archive Sphinx, Celestial Ibis, Stasis-Woken Scholar, Deathless Notary, Prism Jackal, Sarcophagus Crocodile, Whispering Serpent, Bibliophage, and the contained Story Eater, in their own Grand Archive folders.
- Also added from the Test server: Lamia, Grisgol, Cacto, Cacto Giganto, Robot (Marauding Vault), and Robot (Solar Purifier War Machine MK I and MK II), with their art.
- Updated 19 existing creatures to match the Test server, including the gnoll war band, Dig-Widget, Dread Guard, Iron Lich (Lichpriest), Nimblewright (Elite), Hieracosphinx, Cactus Leshy, Animated Canopic Jar, Starscorched Mutant, Marruspawn Abomination, and the Mummified Green Dragon.
- The Astral Sphinx now uses the id `CfAstralSphinx01`, matching the V13 line. The old `CfAstralSphinx1` copy and a damaged duplicate with no id were removed.
- Added the Voremind from the V13 line, in its own folder: Fleshseed, Broodburster, The Reclaimed, Skitterfiend, Thornspitter, Fleshbulwark (plus a variant with its own art), Colossus of Flesh, Broodmind, and The Thousandfold Mind (CR 1 to 18), with portraits and tokens. Every Voremind creature is a living aberration, not undead.
- Synced creatures are stored in V13 form. Critical Fail PF1e Utilities migrates them to Pathfinder v14 when this version first loads.

## [14.0.0] - 2026-10-20

- Foundry V14 release. The first version number is the Foundry generation.
- Compendium manifest now allows Foundry 14 only.

## [1.4.7] - 2026-10-18

- Added the Astral Sphinx, guardian of the Grand Archive: a CR 23 construct with a 1,000-point astral shield, spell reflection, fire and electricity responses, EMP disruption, and restrained nonlethal attacks. Critical Fail PF1e Utilities 0.4.0 runs those rules and draws the shield over a Boss Bar.
- Monster compendium synced from the Test server first, so creatures added there since 1.4.6 stay in this version.

## [1.4.6] - 2026-10-02

- Shardcasters threaten on 18–20. Single Shot has no penalty. A 3-round burst is a standard action at a flat -3 on every round, and a full attack fires one burst per attack, including haste at full BAB. Burst damage ignores precision damage and Vital Strike. Supercombine does not crit and spends no charges. Stage 3 automatic is a line that spends 30 charges and hits each target with 3 shards.
- Caster guns are touch attacks and still threaten on 19–20. Handheld guns are semi-automatic, and they can fire an automatic line only with a Stage 3 or higher crystal. The Rotary Caster is slow-firing. Field, Siege, and Grand casters use siege-engine load and aim times. Caster guns add the wielder's spellcasting ability to damage and do not use Deadly Aim. Shardcasters keep Deadly Aim and add no ability damage. Both show on the Combat tab.
- Mananite crystals are single items again. Their charge pool is the Charges value, and guns spend charges instead of quantity.
- Graveknight, Graveking Atropus now has Muscular Reflexes instead of Combat Reflexes, matching the test module. That copy had no other new monsters or races.

## [1.4.5] - 2026-10-02

- Refined Caster Guns, Shardcasters, and Mananite Crystals

## [1.4.4] - 2026-10-01

- Added Caster Guns, Shardcasters, and Mananite Crystals

## [1.4.3] - 2026-09-30

- Fixed Spheres Items icons that pointed at Foundry image files which are not in this install. Each one now uses an existing `icons/...` file.
- Added/Updated Homebrew Azure Realms Races

## [1.4.2] - 2026-09-30

- Added the Tech, Tinker, and Occultism sphere talents (base sphere, talents, legendary talents, and drawbacks). Occultism's base sphere grants bonus skill ranks the same way the Guile spheres do.
- Added Spheres Classes: the requested champion, operative, practitioner, and prestige classes, each with its class features linked on the class progression.
- Tinker and Occultism use the official Ultimate Engineering and Diamond Spheres: Erudition & Esoterica covers. Tech uses the existing sphere symbol.

## [1.4.1] - 2026-09-29

- Patch missing things I wanted to include in the last patch
- Added the Spheres Feats compendium: Power, Might, Guile, and Champions feats, including Dual Sphere feats.
- Added the Spheres Items compendium: marvelous items, implements, compounds, weapons, armor, and the other wiki equipment catalogs.
- Guile talent icons now use the official sphere icons.

## [1.4.0] - 2026-09-29

- Added the Spheres of Guile Talents compendium: every skill talent from Artifice through Vocation, as Pathfinder 1e skill talents for use with pf1spheres.
- Base sphere entries carry a bonus skill rank Change (5 per talent spent in the sphere, up to Hit Dice) and count as a talent; Vocation specialty talents and Working Folk grant ranks equal to Hit Dice. Drawbacks stay excluded from talent counts.
- Added more new desert and tomb themed monsters. (Thanks Vamp!)

## [1.3.8] - 2026-09-22

- Added more new desert and tomb themed monsters. (Thanks Vamp!)

## [1.3.7] - 2026-09-11

- Added more new desert and tomb themed monsters. (Thanks Vamp!)

## [1.3.6] - 2026-09-05

- Added more new desert and tomb themed monsters, updated items. (Thanks Vamp!)

## [1.3.5] - 2026-08-29

- Added more new desert and tomb themed monsters, updated items. (Thanks Vamp!)

## [1.3.4] - 2026-08-16

- Added more new desert and tomb themed monsters, updated items. (Thanks Vamp!)

## [1.3.3] - 2026-08-16

- Added more new desert and tomb themed monsters. (Thanks Vamp!)

## [1.3.2] - 2026-07-25

- Added more new monsters and updated statblocks. (Thanks Vamp!)

## [1.3.1] - 2026-07-01

- Added a few new monsters and updated statblocks. (Thanks Vamp!)

## [1.3.0] - 2026-06-16

- Fixed Many many errors still thrown on monsters. (Thanks Vamp!)
- Updated to Foundry V13 and Pathfinder 1e Verison 11.11
- Monsters still here for now.

## [1.2.1] - 2025-06-19

- Fixed the edit item issue on monsters
- Many many errors still thrown on monsters, don't have a solution at this time.
- Migrated to PF version 11.7
- This will be the last update that the monsters and sheets will be included in this pack. Will move the actors to a new module. (this was a lie)

## [1.2.0] - 2025-02-05

- Updated to Foundry V12 and Pathfinder 1e Verison 11.0

## [1.1.11] - 2024-07-15

- HOTFIX: Fixed missing monster images

## [1.1.10] - 2024-07-15

- Added more Monsters (Thanks VampiricDarkDragon!)
- Updated to PF1e 10.4


## [1.1.9] - 2024-04-20

- Added Some Fungal Monster (Thanks VampiricDarkDragon!)


## [1.1.8] - 2024-04-07

- Added/Updated some monsters? (Thanks VampiricDarkDragon!)
- Fixed Azure Realms Sheets
- Renamed Treehorn to Alrune


## [1.1.6] - 2024-02-10

- Added/Updated some monsters. (Thanks VampiricDarkDragon!)


## [1.1.5] - 2023-12-9

- Fixed Duplicated Cards

## [1.1.4] - 2023-12-9

- Added Azure Realms Roll Tables
- Updated Card Decks again to lastest version of Critical Fail PF1e Cards
- Added/Updated some monsters. (Thanks VampiricDarkDragon!)

## [1.1.3] - 2023-10-1

- Updated Card Decks to lastest version of Critical Fail PF1e Cards
- Added/Updated some monsters. (Thanks VampiricDarkDragon!)

## [1.1.2] - 2023-8-17

- Added previous campaign character sheets.
- Added some monsters. (Thanks VampiricDarkDragon!)

## [1.1.1] - 2023-7-25

- Fixed V11 support
- Added some monsters. (Thanks VampiricDarkDragon!)


## [1.1.0] - 2023-7-19

- Added Foundry V11 support. 
- Added some monsters. (Thanks VampiricDarkDragon!)
- Refactored Monster Folders into respective subfolders.
- Migrated all folders to use new built in V11 folders instead of Compedium folders module
- Combined Buffs, classes, family traits, feats, items, races, and templates into 1 DB file seperated by folders.
- Added Ratatosk and Racosa races.


## [1.0.4] - 2023-6-19

- Added some monsters Monsters. (Thanks VampiricDarkDragon!)
- Added lettering for AnVAc races later.

## [1.0.3] - 2023-1-30

- Added some Desert Monsters. (Thanks VampiricDarkDragon!)

##Updated

- Actually added new cards and fixed Inspiration Token Deck having cards pre-pulled.

## [1.0.2] - 2022-9-25

##Updated

- Actually added new cards and fixed Inspiration Token Deck having cards pre-pulled.

## [1.0.1] - 2022-9-15

##Updated

- Slight Adjustment to module.json file. Hopefully removes V10 Warning.

## [1.0.0] - 2022-9-15

##Added

- Added Tin and Bronze Hero Card decks. 
- Added 90% of Custom Azure Realm Races (Thanks PoorWarrior!).
- Added Azure Realm Feats like Lucky and Unlucky.
- Started adding Family Traits (Thanks PoorWarrior!).

##Updated

- Updated the module for Foundry V10
- Fixed up Inspiration Token Deck having cards pre-pulled.
- Updated all monsters to use webp images. (Thanks VampiricDarkDragon!)
- Updated larger compendiums to use Compendium Folders module.

##Removed

- Removed bestiaries from PF System from module as a new official one was made.


## [0.6.5] - 2022-5-02

##Added

- Added deleted bestiaries from PF Syetem to module. 

## [0.6.4] - 2022-2-19

##Updated

- Added more monsters to compedium.
- Fixed issues with cards. Updated Card names to be the name of the card instead of numbers.

## [0.6.3] - 2022-2-06

##Updated

- Added more monsters to compedium.

## [0.6.2] - 2022-1-14

##Removed

- Old character sheet that's not needed anymore.

## [0.6.1] - 2022-1-14

##Removed

- Support for foundry v8.

### Added
- Added hero and inspiration card decks 
- Added RollTables for loot & Shops


### Updated

- Updated to Lastest in Foundry Dump.

## [0.6.0] - 2021-12-26

### Added
- Added many new monsters.
- Added card deck images. (Hero Cards to be added in 0.6.1)
- Support for foundry v9.

## [0.5.0] - 2021-12-11

### Added
- Added several new monsters.
- Added several templates (Thanks VampiricDarkDragon!)
- Added all the Lizardfolk Races & Subraces
- Added new item compedium for equipment (Thanks Again VampiricDarkDragon!) 
- Added several other new races. (Thanks Poor!)

### Updated

- Fixed several racial statblocks. (Thanks Poor and Midnyte!)
- (Breaking) Renamed packs with more consistant scheme.

## [0.4.3] - 2021-11-24

- Fixed most monster images not working. (My Bad)

## [0.4.2] - 2021-11-24

- Added many more monsters and templates (Thanks VampiricDarkDragon!)

## [0.4.1] - 2021-09-20

- Fixed empty compedium issue.


## [0.4.0] - 2021-09-20

### Added

- Added custom sheet for S&F Units.

### Updated

- Fixed links between classes and features.


## [0.3.1] - 2021-08-26

### Added

- Consolidated all class features into one pack.
- Fixed up class features. (Thanks Midnyte and Poor!)


## [0.3.0] - 2021-08-22

### Added

- Added Azure Realms races. Races added: Bunnyfolk, Cerastes, Changling, Crow and Longnose Tengu, Dragon Neko, High Neko, Nekomata, Neko, Drakyn, Half Oni, High Fairy, Moon Fey, Treehorn, and starfinder port of Vesk.
- Added buffs compedium. Starting with buffs for animal focus.
- Added PoorWarrior, Hyamda, and Zavex Capricious to author list.

## [0.2.2] - 2021-08-9

### Added

- Fixed Class Features for Mageknight and Armorist not showing in browser compendium. (Hopefully lol)

## [0.2.1] - 2021-08-9

### Added

- Added Mageknight (Thanks Midnyte!)
- Finished Armorist (Thanks Midnyte!)

## [0.2.0] - 2021-08-6

### Added

- Added Homebrew Monsters (Thanks VampiricDarkDragon!)

## [0.1.1] - 2021-07-6

### Added

- Testing update function. No added features.

## [0.1.0] - 2021-07-6

### Added

- Armorist from Spheres of power.
- Support for FoundryVTT version 0.8.8
