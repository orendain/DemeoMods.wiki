![House Rules](https://github.com/orendain/DemeoMods/wiki/images/house-rules-logo-wide.png)\
_Set your own challenges and be the Dungeon Master of your own game. Make your own rules and challenge your friends._

## About HouseRules 
The name is inspired by the common habit of making up rules for games when playing at home or with friends that aren't in the actual game rules. So what does HouseRules do? Well it applies customizations to many settings, values, and toggles used within the existing Demeo code allowing a player to setup their own variation of the standard Demeo game.

The mod comes with a vetted set of play-tested rules and rulesets for players to use in creating custom Private or Skirmish games within Demeo. A player can also use the rules contained within HouseRules to create their own custom rulesets by creating a JSON configuration file of their very own.

### Installation
Please see the instructions for [installation required for all Demeo Mods](https://github.com/orendain/DemeoMods/wiki#installation). The mods currently only work on a PC VR version of the client and not on the native headset device, however only the Host has to have the mods installed and create the games. Once the Host creates a modified game all players regardless of platform or device can participate in the modified game.

## Rulesets
The mod comes with pre-defined rulesets using the mods curated rules. A ruleset is merely a collection of rules used to alter the game in various ways to create new types of play or to enhance existing play. Below we will list and describe the included default Rulesets with the mod.

- __The Swirl__ : Only poison, fireballs and vortexes. Health and POIs aplenty, but must defeat all enemies to escape.
- __Beat The Clock__ : Ultra health. Ultra card recycling. Only 15 rounds to escape...
- __Hunter's Paradise__ : Pets, pets, pets! And hunter's mark.
- __Difficulty Easy__ : Decreased game difficulty for a more casual playstyle.
- __Difficulty Hard__ : Increased game difficulty for a greater challenge.
- __Difficulty Legendary__ : Increased game difficulty for those who want to be a legend.
- __No Surprises__ :  No surprises in the dark or coming through doors.
- __Quick and the Dead__ : A mode with a small hand but fast turnaround time on cards means you need to not hesitate.

## Rules 
As rules are created we will update the list below. These are all the play tested rules contained within the mod present for the players use. If you would like to learn about the JSON configuration and in-depth details of each rule [visit the ReadMe file for HouseRules Essentials](https://github.com/orendain/DemeoMods/blob/v1.0.0-houserules/HouseRules_Essentials/README.md) to do so.

Rules below work in both Private Multiplayer and Skirmish game modes:
- __AbilityActionCostAdjustedRule__: Adjusts the casting costs for player abilitites.
- __AbilityAoeAdjustedRule__: Adjusts the Area of Effect range(s) for abilities.
- __AbilityDamageAdjustedRule__: Ability damage is adjusted
- __CardAdditionOverriddenRule__: Overrides the lists of cards which players receive from chests & karma
- __CardEnergyFromAttackMultipliedRule__: Card energy from attack is multiplied
- __CardEnergyFromRecyclingMultipliedRule__: Card energy from recycling is multiplied
- __CardLimitModifiedRule__: Card limit is modified
- __CardSellValueMultipliedRule__: Card sell values are multiplied
- __EnemyAttackScaledRule__: Enemy ⚔️attack⚔️ damage is scaled
- __EnemyDoorOpeningDisabledRule__: Enemy 🚪door🚪 opening ability disabled
- __EnemyHealthScaledRule__: Enemy health is scaled
- __EnemyRespawnDisabledRule__: Enemy respawns are disabled
- __GoldPickedUpMultipliedRule__: 💰Gold💰 picked up is multiplied
- __LevelExitLockedUntilAllEnemiesDefeatedRule__: The 🔒exit🔑 from each level will not open if any enemies remain.
- __PetsFocusHunterMarkRule__: Pets focus on hunter marked enemies
- __PieceBehavioursListOverriddenRule__: The list of behaviours that a ♟️BoardPiece behaves is overridden.
- __PieceConfigAdjustedRule__: Allows customization of any numeric field for any ♟️BoardPiece
- __PieceImmunityListAdjustedRule__: Allows the list of immunities for any ♟️BoardPiece to be overridden
- __PiecePieceTypeListOverridden__: Allows the list of PieceTypes for a ♟️BoardPiece to be overridden.
- __RoundCountLimitedRule__:  Sets a limit for the maximum number of rounds a game may take.
- __StartCardsModifiedRule__: Player 🎴 starting cards 🎴 are modified
- __StatModifiersOverriden__: The additiveBonus parameters of StatModifiers are overridden.
- __StatusEffectConfigRule__: The parameters of different StatusEffects (🔥Torch, 🤢Poison, 🥶Frozen) can be overridden

🚧 The following rules are _Skirmish-only and DO NOT work properly in multiplayer games._ 🚧
- __AbilityRandomPieceListRule__: The randomPieceList for Abilities is adjusted
- __RatNestsSpawnGoldRule__: Rat nests spawn 💰gold💰 

## Creating custom Rulesets
In order to create custom rules you must create a JSON configuration file and then stored within the game directory `<GAME_DIR>/UserData/HouseRules/<rulesetname>.json`.

There is an example [LuckyDip Ruleset](../docs/LuckyDip.json) which uses many different rules for rapid gameplay that provided as a guide to help you get started. You can also use the [Setting Reference](https://github.com/orendain/DemeoMods/blob/v1.0.0-houserules/docs/SettingsReference.md) which contains lists of all different `BehaviourIDs`, `AbilityKeys` and other data types used by the Rules.
