# What is a Custom Ruleset
Custom rulesets are text files that contain player created rule configurations that are not part of the default HouseRules mod. The text files contain list of rules and the settings for those rules in a format called JSON. Any text-based rulesets found at startup are listed on the in-game menu.

If you would like to learn more specifics about JSON we recommend visiting [W3 Schools JSON Introduction](https://www.w3schools.com/js/js_json_intro.asp).

# How to create a Custom Ruleset
To create a custom Ruleset for HouseRules you will need to create a JSON file that contains all the necessary information and place it in the `<GAME_DIR>\UserData\HouseRules\` folder as a JSON file `<file name>.json`. You can use Notepad or equivalent text editor to create the file so long as the formatting is correct and file is saved as a `*.json` file.

We will follow a simple guide below to create our first Custom Ruleset.

## Choose your Rules
You will need to use the available rules within HouseRules to create a custom ruleset. You can find a complete listing of available rules within the HouseRules Essentials README under [Rules and Configurations](https://github.com/orendain/DemeoMods/blob/main/HouseRules_Essentials/README.md#rules-and-configurations) which includes a description and documentation of their JSON format for configuration.

You may also want to reference the [Settings Reference](https://github.com/orendain/DemeoMods/blob/main/docs/SettingsReference.md) which contains lists of all different `BehaviourIDs`, `AbilityKeys` and other data types used by the Rules as well to see what options or parameters are available for customization.

For our first custom ruleset we will use three rules: `EnemyRespawnDisabledRule`, `CardEnergyFromAttackMultipliedRule`, and `CardAdditionOverridden`. Again you view the [Rules and Configurations](https://github.com/orendain/DemeoMods/blob/main/HouseRules_Essentials/README.md#rules-and-configurations) under the HouseRules Essentials README but we have included these three below for faster reference:

<details>
  <summary><b>Show EnemyRespawnDisabledRule</b></summary>

  <b>Description</b>: Enemy respawns are disabled
  - Config accepts bool e.g `true`  

  _Example JSON config for EnemyRespawnDisabledRule_

  ```json
  {
    "Rule": "EnemyRespawnDisabledRule",
    "Config": true
  },
  ```
</details>

<details>
  <summary><b>Show CardEnergyFromAttackMultipliedRule</b></summary>

  <b>Description</b>: Card energy from attack is multiplied
  - Multiply how quickly the mana bar fills up when you attack enemies.
  - Config accepts float e.g. `1.3`


  _Example JSON config for CardEnergyFromAttackMultipliedRule_

  ```json
  {
    "Rule": "CardEnergyFromAttackMultipliedRule",
    "Config": 2.0
  },
  ```
</details>

<details>
  <summary>Show <b>CardAdditionOverriddenRule</b></summary>

  <b>Description</b>: Overrides the lists of cards which players receive from chests & karma 
  - The default card allocation mechanism is intercepted changed to use a user-defined list of cards.
  - Config accepts Dictionary of PieceNames and lists of ability strings.. `{ "PieceName1": ["Ability1", "Ability2"], "PieceName2": ["Ability3", "Ability4"] }` 

  ```json
  {
    "Rule": "CardAdditionOverridden",
    "Config": {
      "HeroSorcerer": ["Strength", "Speed", "Bone", "Fireball", "Freeze", "SodiumHydroxide", "Teleport", "GodsFury", "RevealPath"],
      "HeroGuardian": ["Whirlwind", "Charge", "CallCompanion", "Heal"],
    }
  },
  ```
</details>

## Creating your JSON file
Our JSON file will always start out with the same format and components: Name, Description, and Rules.

```json
{
  "Name": "My First Custom Ruleset",
  "Description": "No respawns, more energy, and a crazy Guardian hand",
  "Rules": [  ]
}
```

You can use any Name and Description between the quotation marks, however the mod has a character limit for in-game display so it is recommend to keep these brief. Rules is where will insert the desired rules for our custom rulesets. So let's see how that looks.

## Adding Rules
You will then need to add your Rules with their proper configuration. Within the area between `"Rules": [  ]` shown below:

```json
{
  "Name": "My First Custom Ruleset",
  "Description": "No respawns, more energy, and a crazy Guardian hand",
  "Rules": [
    {
      "Rule": "EnemyRespawnDisabledRule",
      "Config": true
    },
```

Our first rule `EnemyRespawnDisabledRule` has been inserted, it is a bool value using true/false. As we want to disable monster respawns we set it to true to disable respawns. Note that it is in brackets and as another rule follows there is a comma after the last bracket.

```json
    {
     "Rule": "CardEnergyFromAttackMultipliedRule",
      "Config": 1.5
    },
```

Our second rule `CardEnergyFromAttackMultipliedRule` has been inserted, it uses a decimal value that is multiplied against the default value. We have set this to 1.5 which means the default value will be multiplied by 1.5 which will increase the value by 50%. If we wished to decrease the value we would multiple by a value less than 1 say 0.80 this would mean a 20% decrease to the default value.

Again notice that it is in brackets and as another rule follows there is a comma after the last bracket.

```json
    {
     "Rule": "CardAdditionOverridden",
     "Config": {
                   "HeroGuardian": ["Whirlwind", "Charge", "CallCompanion", "Heal"]
      }
    }
```

Our last rule `CardAdditionOverridden` has been inserted, its Config accepts PieceNames and their list of ability strings. In this case we have used `HeroGuardian` as the PieceName with the Abilities `"Whirlwind", "Charge", "CallCompanion", "Heal"` which will modify the cards a Guardian receives when opening chests and the card meters. This is done between the brackets of `"Config": { }` as we are providing the PieceName and multiple ability string values.

As this is the last rule we do not need a comma after the closing rule bracket. The ending brackets are still need to close the `"Rules": [ ]` and the actual JSON content itself with the `}` bracket. The completely assembled code would look like below:

```json
{
  "Name": "My First Custom Ruleset",
  "Description": "No respawns, more energy, and a crazy Guardian hand",
  "Rules": [
    {
      "Rule": "EnemyRespawnDisabledRule",
      "Config": true
    },
    {
      "Rule": "CardEnergyFromAttackMultipliedRule",
      "Config": 1.5
    },
    {
      "Rule": "CardAdditionOverridden",
      "HeroGuardian": ["Whirlwind", "Charge", "CallCompanion", "Heal"]
    }
  ]
}
```

# Example Custom Ruleset
You can view example custom rulesets which can be saved as a JSON file for your use, as a source for creating your own custom ruleset, or for reviewing a source of proper formatting. We would recommend reviewing these and determining what they do as well to gain a better understanding of the rules available.

- [Area Buff](https://github.com/orendain/DemeoMods/blob/main/docs/rulesets/3x3%20Potions%20and%20Buffs.json) - Increase the range of positive effects
- [Better Sorcerer](https://github.com/orendain/DemeoMods/blob/main/docs/rulesets/Better%20Sorcerer.json) - A simple ruleset to #STS
- [LuckyDip](https://github.com/orendain/DemeoMods/blob/main/docs/rulesets/LuckyDip.json) - Lengthy and complex ruleset 

