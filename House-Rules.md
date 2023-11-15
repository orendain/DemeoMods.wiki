![House Rules](https://github.com/orendain/DemeoMods/wiki/images/house-rules-logo-wide.png)\
_Set your own challenges and be the Dungeon Master of your own game. Make your own rules and challenge your friends._

## About HouseRules 
So what does HouseRules do? Well it applies customizations to many settings, values, and toggles used within the existing Demeo code allowing a player to setup their own variation of a standard Demeo game. The name is inspired by the common habit of making up rules for games when playing at home or with friends that aren't actually in the game your playing. The HouseRules framework allows the definition of modular gameplay modifications (or
"rules") and the ability to group them to create custom game-modes (or "rulesets"). 

<details>
  <summary>Developer Details ℹ️ </summary>

>See the [HouseRules.Core readme](https://github.com/orendain/DemeoMods/blob/main/README.md) for information about the HouseRules framework.
</details>

### How it works
Once the mod is installed you will be shown a list of HouseRules within the game environment. You will select the ruleset you wish to use and then create a Private or Skirmish mode game. The Private multiplayer games are playable by __*ALL*__ Demeo players regardless of the platform or device. 

This is possible because while the mod does require a PC VR client on either the Oculus or Steam platform for installation __ONLY__ the player hosting the game has to be running the mod. All other players simply connect to the game and will receive the selected ruleset from the host. So any other client or device supported via cross play can join a HouseRule modified game!

We hope to add mod loading within local devices (i.e. Quest headset) possibly in the future. The non-VR client, Demeo PC Edition, should be fully supported once it comes inline with the current VR client to become cross play compatible.

## Installation

> **Note: Only PC VR client versions, Oculus or Steam, of Demeo are currently supported.**\
> E.g. You can host this mod with a Quest2 or Quest3 only when it's linked to a PC.
>
> If you're using **`Oculus VR`** and **`Virtual Desktop`** make sure to **right-click** the Virtual Desktop Streamer, go to **Settings** and set OpenXR Runtime to **VDXR** (only need to do this once) or your game may not load or it will load in SteamVR and slow it down (plus throw a TON of errors in the console screen).
>
> __Only the player hosting the game has to have the mod installed, all other players can simply join to participate in a modified game regardless of client or device.__

1. Install **`EITHER`** **version 5.4.22** of [BepInEx](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22) by unzipping it into your Demeo game directory **`OR`** install **version 0.5.7** of [MelonLoader](https://github.com/LavaGang/MelonLoader.Installer/releases/latest/download/MelonLoader.Installer.exe) by running the installer, selecting your Demeo directory and then click INSTALL. **NO NEED TO INSTALL BOTH!**
🚨 **For MelonLoader you must un-check the 'Latest' box then select v0.5.7 from the drop-down list** 🚨

2. Visit the [releases page](https://github.com/orendain/DemeoMods/releases) for the current release version of HouseRules or get the [very latest build](https://github.com/orendain/DemeoMods/actions/workflows/build.yml) here.

3. Unzip the HouseRules ZIP file to your Demeo game install directory, otherwise refer to the manual installation notes below.

<details>
  <summary>View common game install directory locations ℹ️ </summary>

>Steam Default locations:
>```
>VR Edition
>C:\Program Files\Steam\steamapps\common\Demeo\
>
>PC Edition
>C:\Program Files\Steam\steamapps\common\Demeo - PC Edition\
>```

>Oculus Default locations:
>```
> VR Edition
>C:\Program Files\Oculus\Software\Software\resolution-games-demeo\Demeo VR\
>
> PC Edition
>C:\Program Files\Oculus\Software\Software\resolution-games-demeo\Demeo PC Edition\
>```
</details>

<details>
  <summary>Manual install of the DLL files instructions 📄</summary>

> ⚠️ All of the mod files must be placed in their proper directory otherwise the mod will not work properly. ⚠️
>
>The files all go in the directories mirrored by the ZIP file, so the HouseRules files must be placed in the `\Mods\` folder created by MelonLoader:
> ```
>HouseRules_Core.dll
>HouseRules_Essentials.dll
>HouseRules_Configuration.dll
>```
>
> While the file `Newtonsoft.JSON.dll` goes into the `\UserLibs` folder.
>
> 🚨 If you do not see a `\Mods` or `\UserLibs` folder(s) you will need to make sure [MelonLoader](https://github.com/orendain/DemeoMods/wiki#installation) is installed properly.
</details>

4. Start Demeo. If the mod loaded correctly you will see the HouseRules UI panel on the right side of the main menu in the VR environment.

🚨🛑 __IMPORTANT__ - During gameplay client machines will update their board state internally - They are sent frequent updates from the host to resynchronize the board states. Some rules may cause temporary inconsistencies with clients seeing a different board view to the host. These inconsistencies are generally short lived and do not adversely affect gameplay.🛑🚨

### Troubleshooting Installation

<details>
  <summary>How to verify the BepInEx is installed ℹ️ </summary>

> You will see the BepInEx UI panel to the left of the main menu in the VR environment. You can also check manually for the following directory and file listed within your Demeo game install directory:
>```
>\BepInEx
>winhttp.dll
>```
>
> 🚨 If any of these directories are missing then BepInEx will not work properly. Please close Demeo and re-install [BepInEx](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.22).
</details>

<details>
  <summary>How to verify the MelonLoader is installed ℹ️ </summary>

> You will see the MelonLoader UI panel to the left of the main menu in the VR environment. You can also check manually for the following directory and file listed within your Demeo game install directory:
>```
>\MelonLoader
>\Mods
>\UserData
>\UserLibs
>version.dll
>```
>
> 🚨 If any of these directories are missing then MelonLoader will not work properly. Please close Demeo and re-install [MelonLoader](https://github.com/LavaGang/MelonLoader.Installer/releases/latest/download/MelonLoader.Installer.exe).
</details>

<details>
  <summary>How to verify HouseRules mod is installed properly ℹ️ </summary>

>If you do not see the HouseRules UI panel to the right of the Main Menu you can make sure it is installed properly by locating the `MelonPreferences.cfg` file within the `\UserData\` directory within the Demeo install directory. It should contain the following text:
>```
>[HouseRules]
>defaultRuleset = ""
>loadRulesetsFromConfig = true
>```
>
> 🚨 If the file does not exist or the text is not in the file then the HouseRules mod has not been properly configured. You may also need to verify the files have been located in the proper folders for the mod. Please see the details under Step 4 titled 'Manual install of the DLL files instructions 📄' for the file and folder locations.
</details>

## Rules and Rulesets
The mod comes equipped with play-tested rules and rulesets for players to use in creating custom Private or Skirmish games within Demeo. A player can also use the rules contained within HouseRules to create their own custom rulesets by creating a JSON configuration file of their very own.

<details>
  <summary>Developer Details ℹ️ </summary>

>See the [HouseRules_Essentials readme](https://github.com/orendain/DemeoMods/blob/main/HouseRules_Essentials/README.md) for a list of all predefined rules and rulesets.
</details>

### Rules 
As rules are created we will update the list below. These are all the play tested rules contained within the mod present for the players use. If you would like to learn about the JSON configuration and in-depth details of each rule [visit the ReadMe file for HouseRules Essentials](https://github.com/orendain/DemeoMods/blob/main/HouseRules.Essentials/README.md) to do so.

Rules below work in both Private Multiplayer and Skirmish game modes:
- __AbilityActionCostAdjustedRule__: Adjusts the casting costs for player abilitites
- __AbilityAoeAdjustedRule__: Adjusts the Area of Effect range(s) for abilities
- __AbilityBackstabAdjustedRule__: Adjusts abilities to allow them to gain backstab
- __AbilityDamageAdjustedRule__: Ability damage is adjusted
- __AbilityHealOverriddenRule__: Overrides the amount of healing of an Ability
- __AbilityStealthDamageOverriddenRule__: Overrides the amount of stealth damage for abilities
- __BackstabConfigOverriddenRule__: Overrides which ♟️BoardPiece's can backstab
- __CardAdditionOverriddenRule__: Overrides the lists of cards which players receive from chests & mana
- __CardClassRestrictionOverriddenRule__: Overrides Character Class assignments for cards
- __CardEnergyFromAttackMultipliedRule__: Card energy from attack is multiplied
- __CardEnergyFromRecyclingMultipliedRule__: Card energy from recycling is multiplied
- __CardSellValueMultipliedRule__: Card sell values are multiplied
- __CourageShantyAddsHPRule__: In addition to normal effects, Courage Shanty also adds health
- __EnemyAttackScaledRule__: Enemy ⚔️attack⚔️ damage is scaled
- __EnemyCooldownOverriddenRule:__ Overrides enemy cooldown turns for specified abilities
- __EnemyDoorOpeningDisabledRule__: Enemy 🚪door🚪 opening ability disabled
- __EnemyHealthScaledRule__: Enemy health is scaled
- __EnemyRespawnDisabledRule__: Enemy respawns are disabled
- __FreeAbilityOnCritRule:__ A Critical Hit rewards you with a free ability
- __GoldPickedUpMultipliedRule__: 💰Gold💰 picked up is multiplied
- __LampTypesOverriddenRule__: Overrides which lamps are allowed to spawn and on which floors
- __LevelExitLockedUntilAllEnemiesDefeatedRule__: The 🔒exit🔑 from each level will not open if any enemies remain.
- __LevelPropertiesModifiedRule__: Modifies the level properties (EX: number of chests, fountains, and amount of gold) that can spawn on each level
- __LevelSequenceOverriddenRule__: Overrides the map level sequence with custom settings
- __MonsterDeckOverriddenRule__: Overrides which enemies can spawn in groups
- __PartyElectricityDamageOverriddenRule__: Overrides electrical damage so it can't harm party members
- __PetsFocusHunterMarkRule__: Pets focus on hunter marked enemies
- __PieceAbilityListOverriddenRule__: The list of abilities that a ♟️BoardPiece can use is overridden.
- __PieceBehavioursListOverriddenRule__: The list of behaviours that a ♟️BoardPiece behaves is overridden
- __PieceConfigAdjustedRule__: Allows customization of any numeric field for any ♟️BoardPiece
- __PieceImmunityListAdjustedRule__: Allows the list of immunities for any ♟️BoardPiece to be overridden
- __PiecePieceTypeListOverridden__: Allows the list of PieceTypes for a ♟️BoardPiece to be overridden
- __RegainAbilityIfMaxxedOutOverriddenRule__: Overrides using a potion if a player is already at the max for that stat
- __RoundCountLimitedRule__:  Sets a limit for the maximum number of rounds a game may take
- __SpawnCategoryOverriddenRule__: Overrides the list of enemies that are allowed to spawn
- __StartCardsModifiedRule__: Player 🎴 starting cards 🎴 are modified
- __StatModifiersOverriden__: The additiveBonus parameters of StatModifiers are overridden
- __StatusEffectConfigRule__: The parameters of different StatusEffects (🔥Torch, 🤢Poison, 🥶Frozen) can be overridden
- __TileEffectDurationOverriddenRule__: Overrides the amount of time an effect can remain on the ground (EX: gas, acid, web, water)
- __TurnOrderOverriddenRule__: Overrides the original turn order by character class order

🚧 The following rules are _Skirmish-only and DO NOT work properly in multiplayer games._ 🚧
- __CardLimitModifiedRule__: Card limit is modified
- __AbilityRandomPieceListRule__: The randomPieceList for Abilities is adjusted
- __RatNestsSpawnGoldRule__: Rat nests spawn 💰gold💰 

### Rulesets
The mod comes with pre-defined rulesets using the mods curated rules. A ruleset is merely a collection of rules used to alter the game in various ways to create new types of play or to enhance existing play. Below we will list and describe the included default Rulesets with the mod.

#### The Swirl
_"Only poison, fireballs and vortexes. Health and POIs aplenty, but must defeat all enemies to escape."_
- Increased player health to 50
- Increased POIs every level
- Speed and Strength potions have a 3x3 AoE
- Monster respawns disabled
- Cannot exit the map until all monsters are dead
- Card Hand is only [Poison Bomb](https://demeo.fandom.com/wiki/Poison_Bomb), [Fireball](https://demeo.fandom.com/wiki/Fireball), and [Vortex](https://demeo.fandom.com/wiki/Vortex)


#### Beat The Clock 
_"Ultra health. Ultra card recycling. Only 15 rounds to escape..."_
- Increased player health to 200
- Increased Card recycle value
- Each map has increased Points of Interest
- Round Limit: 15, complete the adventure before the last turn or you all die (Host will see Round timer)


#### Hunter's Paradise 
_"Pets, pets, pets! And hunter's mark."_
- Starting hand is altered and the following cards are made to replenish: [Call Companion](https://demeo.fandom.com/wiki/Call_Companion), [Mark Target](https://demeo.fandom.com/wiki/Mark_Target), and [Summon Elemental](https://demeo.fandom.com/wiki/Summon_Elemental)
- [Mark Target](https://demeo.fandom.com/wiki/Mark_Target) is reduced to 2 turns
- Allowed cards are altered in addition to replenish cards you can get: [Bone](https://demeo.fandom.com/wiki/Bone), [Charm](https://demeo.fandom.com/wiki/Charm), [Strength Potion](https://demeo.fandom.com/wiki/Strength_Potion), and [Swiftness Potion](https://demeo.fandom.com/wiki/Swiftness_Potion)
- [Mark Target](https://demeo.fandom.com/wiki/Mark_Target) now causes all summons to target the effected creature
- Healing Fountains and Treasure chests increased on each map

#### Difficulty Easy 
_"Decreased game difficulty for a more casual playstyle."_
- No monster respawns
- Monsters cannot open doors
- Monster damage reduced 40%
- Monster health reduced 20%


#### Difficulty Hard 
_"Increased game difficulty for a greater challenge."_
- Monster damage increased 20%
- Monster health increased 20%
- Card recycle value decreased 20%
- Card mana generation decreased 20%


#### Difficulty Legendary 
_"Increased game difficulty for those who want to be a legend."_
- Monster damage increased 40%
- Monster health increased 40%
- Card recycle value decreased 40%
- Card mana generation decreased 40%


#### No Surprises 
_"No surprises in the dark or coming through doors."_
- No monster respawns
- Monsters cannot open doors

#### Quick and the Dead 
_"A mode with a small hand but fast turnaround time on cards means you need to not hesitate."_
- 🚧 Skirmish-only 🚧
- Card recycle value increased 50%
- Card mana generation increased 50%
- Hand size reduced to 7 cards plus replenishables


#### Hoarders
_"A large hand size but you may not get them fast enough."_
- 🚧 Skirmish-only 🚧
- Card recycle value increased 50%
- Card mana generation value decreased 10%
- Hand size increased to 22 cards plus replenishables


## Creating Custom Rulesets

Please visit the [Creating Custom Rulesets page](https://github.com/orendain/DemeoMods/wiki/Creating-Custom-Rulesets-for-HouseRules) for complete details.
