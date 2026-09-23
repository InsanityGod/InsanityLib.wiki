## What are Extended Traits?
Essentially my own format for registering Traits/Abilities to the base game and other mods from JSON.

Currently it has integration with:
- [XLib](https://mods.vintagestory.at/show/mod/44133)
- [Dynamic Traits](https://mods.vintagestory.at/show/mod/52688)

## Defining Extended Traits
[Extended Traits](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Extended/Traits/ExtendedTrait.cs) are defined through JSON in the `assets/domain/extendedtraits` folder.

<img width="224" height="265" alt="image" src="https://github.com/user-attachments/assets/8d0b7f28-e43d-4868-973a-2c6c88119daa" />

## Examples

### ExtendedTraits file

```json5
[
  {
    "code": "engineer",
    "type": "positive",
    "Skill": "mechanics", //beware: InsanityLib will only create the abilities for you not the skill it's registered to.
    "IsSpecialization": true,
    "AppendToClasses": [ "clockmaker", "gearsmith" ],
    "TraitSystems": {
      //For XSkills it is always present (as it doubles as the specialization) for the rest it's only enabled when configured as such
      "Vanilla": "config://WearAndTear/Server/MainConfig/TraitRequirements",
      "DynamicTraits": "config://WearAndTear/Server/MainConfig/TraitRequirements"
    },
    "DynamicTraitCost": 4
  },
  {
    "code": "precise-measurements",
    "type": "positive",
    "Skill": "mechanics",
    "AppendToClasses": [ "clockmaker", "gearsmith" ],
    "DynamicTraitCost": 2,
    "Constraints": [
      {
        //Specialization requirement
        "Type": "Required",
        "TraitSystems": "XLib",
        "Skill": "mechanics",
        "TraitCode": "engineer"
      }
    ],
    "Enabled": "config://WearAndTear/Server/MainConfig/RoughDurabilityEstimate"
  },
  {
    "code": "reinforcer",
    "type": "positive",
    "Skill": "mechanics",
    "DynamicTraitCost": 4,
    "LevelForTrait": 5,
    "MaxLevel": 5,
    "Attributes": {
      "wearandtear:reinforcement-strength": { "Value": 0.1 }
    }
  }
]
```

## Language keys
```json5
{
  // Traits
  "traittitle-engineer": "Engineer",
  "traitdesc-engineer": "Allows for mainting mechanical devices (if enabled in config). Trust me, I'm an engineer!",

  "traittitle-precise-measurements": "Precise Measurements",
  "traitdesc-precise-measurements": "Allows you to see exact percentage of durability remaining",

  "traittitle-reinforcer": "Reinforcer",

  // Stats
  "charattribute-reinforcement-strength": "{0:+0.##%;-0.##%;0%} reinforcement strength",
}
```

_Note: This code comes from the [WearAndTear Repository](https://github.com/InsanityGod/WearAndTear) (full code can be seen there)._