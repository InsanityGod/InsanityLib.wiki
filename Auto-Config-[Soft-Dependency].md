# Attributes
## [AutoConfig]
Can be applied on static fields/properties to simplify config management.

Basic Features: 
- Config collection & parsing.
- Syncing.

Advanced Features (requires InsanityLib present): 
- validation (and auto fixing if possible through attributes such as `[DefaultValue]`).
- Documentation in the config file.

Properties:
* `Path` (Required in constructor): The path to the config file, relative to config folder.
* `ServerSync` (`false` by default): Whether the config file should be synced from server to client.

___Note: [Validation](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/validation?view=aspnetcore-7.0) can be done through [Validator Attributes](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-7.0)___
<br/>
<br/>

## [VersionIdentifier] [Hard Dependency]
Can be applied on fields/properties at the top level of the config to keep track of major config changes and how to handle them.

Properties:
* `ExpectedValue` (Required in constructor): The expected value for an up to date config file.
* `UpgradeMode` ([`EConfigVersionUpgradeMode.MergeIntoNew`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Auto/Config/EConfigVersionUpgradeMode.cs) by default): What action to take when the config is outdated.
<br/>

# Using Config Values from JSON [Hard Dependency]
Config values can be used from JSON using [Path Resolvers](https://github.com/InsanityGod/InsanityLib/wiki/Path-Resolvers-%5BHard-Dependency%5D)
```
config://RelativePathToConfig/ConfigName/PropertyPath
```
<br/>


# [ConfigLib](https://mods.vintagestory.at/show/mod/9551) Integration [Hard Dependency]
Similar to [AutoConfigLib](https://mods.vintagestory.at/autoconfiglib), InsanityLib automatically creates the ImGui interface for ConfigLib.
For better config generation you can make use of [Data Annotation](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations) attributes and code documentation.

___Note: if InsanityLib is not present then configs will show up through AutoConfigLib if present___

# [Integrated Mod Manager](https://mods.vintagestory.at/imm) Integration [Hard Dependency*]
InsanityLib automatically generates or merges with your IMM file runtime, where it fills your Auto Configs into the `Configuration` section.

*The config file can be exported (or generated for non AutoConfigs) using the [following commands](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Util/IMMCommands.cs) and added in the normal location as fallback for when InsanityLib is not present:

`/insanitylib imm export [domain] [pretty? = false]`

Exports the currently loaded IMM files for a given domain.

`/insanitylib imm generate [relativeConfigPath] [appSide] [typeByName] [pretty? = true]`

Generates a IMM config for a specific c# type where:
- `relativeConfigPath`: path relative to ModConfig folder
- `appSide`: `Client` or `Server` (InsanityLib does not support mixing server and client settings in a single AutoConfig)
- `typeByName`: `namespace.classname`

Both these commands will output the file into a `Exports/IMM` folder inside your data folder (exact path will be printed to chat)

_Note: pretty refers to the JSON file, not the actual interface_

## Current Limitations
- For configs that are not synchronized you will only see the client config (this is a limitation due to how InsanityLib defines configs)

# [ConfigKit](https://mods.vintagestory.at/configkit) Integration [Hard Dependency*]
Auto Configs are automatically registered to ConfigKit which is also responsible for the rendering logic (unlike with ConfigLib) since they use the same standard data annotation attributes as this mod it should generally work out of the box.

*Right now it's a hard dependency, I will add compile time logic for optional dependency later

## Current Limitations
- Only Synchronized configs are registered (this is a limitation due to how InsanityLib defines configs)

# Examples
### Config Class
```csharp
public class InsanityLibConfig
{
    [AutoConfig("InsanityLibConfig.json", ServerSync = true, CreateIfNotExist = true, DefaultOnError = true)] 
    public static InsanityLibConfig Instance { get; set; }

    /// <summary>
    /// Wether feature X is enabled or not.
    /// </summary>
    [DefaultValue(true)]
    public bool Enable_Feature_X { get; set; } = true;

    /// <summary>
    /// Chance that feature Y will trigger.
    /// </summary>
    [DefaultValue(0.5f)]
    [Range(0, 1)]
    public float Feature_Y_Chance { get; set; } = 0.5f;

    /// <summary>
    /// Is used to identify the mod in the logs.
    /// </summary>
    [DefaultValue("[insanitylib]")]
    [Required(AllowEmptyStrings = false, ErrorMessage = "The Debug_Identifier has to be configured, otherwise it will crash during startup")]
    public string Debug_Identifier { get; set; } = "[insanitylib]";

    /// <summary>
    /// The version of the config file. <br />
    /// This indicateds the version of the config file and is used for upgrading the config file.
    /// </summary>
    [ReadOnly(true)]
    [VersionIdentifier(1, UpgradeMode = EConfigVersionUpgradeMode.MergeIntoNew)]
    public int ConfigVersion { get; set; } = 1;
}
```
### Console Output
![image](https://github.com/user-attachments/assets/c6235c26-57f0-459b-8dd4-7a11d15c1508)

### JSON File Output
```json5
{
  // Wether feature X is enabled or not.
  // Default: True
  "Enable_Feature_X": true,

  // Chance that feature Y will trigger.
  // Default: 0.5
  // Range: 0 ~ 1
  "Feature_Y_Chance": 0.5,

  // Is used to identify the mod in the logs.
  // Default: [insanitylib]
  // Required: The Debug_Identifier has to be configured, otherwise it will crash during startup
  "Debug_Identifier": "[insanitylib]",

  // The version of the config file.
  // This indicateds the version of the config file and is used for upgrading the config file.
  "ConfigVersion": 1
}
```

### ConfigLib Output
![image](https://github.com/user-attachments/assets/6ee56fb7-fa98-4d0b-b928-89f4a5a7e279)


### JSON Patch
```json5
{
  "file": "game:itemtypes/part/poundercap.json",
  "op": "addmerge",
  "path": "/durabilitybytype",
  "value": "config://WearAndTear/Server/SpecialPartsConfig/PounderCapDurability",
  "condition": {
    "when": "config://WearAndTear/Server/SpecialPartsConfig/Pounder",
    "isValue": "true"
  }
}
```