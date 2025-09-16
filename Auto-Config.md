## Attributes
### [AutoConfig]
Can be applied on static fields/properties for automatic config collecting, parsing, validation, syncing and documentation in config file.

_Note: config loading happens in the `StartPre` stage_

Properties:
* `Path` (Required in constructor): The path to the config file, relative to config folder.
* `DefaultOnError` (`true` by default): Whether it should create a default config instance if it could not understand/read the config file.
* `CreateIfNotExist` (`true` by default): Whether the config should be automatically created if it does not exist yet.
* `ServerSync` (`false` by default): Whether the config file should be synced from server to client.

[Validation](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/validation?view=aspnetcore-7.0) can be done through [Validator Attributes](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations?view=net-7.0), in the event that this validation fails an attempt will be made to use the default value specified by the `[DefaultValue]` attribute (if successful this will result in a warning, otherwise an exception will be thrown and if `DefaultOnError` is enabled it will use default config instance instead)
### [VersionIdentifier]
Can be applied on fields/properties at the top level of the config to keep track of major config changes and how to handle them.

Properties:
* `ExpectedValue` (Required in constructor): The expected value for an up to date config file.
* `UpgradeMode` ([`EConfigVersionUpgradeMode.MergeIntoNew`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Enums/Auto/Config/EConfigVersionUpgradeMode.cs) by default): What action to take when the config is outdated.

## JSON Patching
Both the "value" and "when" field in JSON patches can be resolved from the AutoConfig using the following scheme:
```
config://RelativePathToConfig/ConfigName/PropertyPath
```
_Note: This only works on configs registered with the [AutoConfig] attribute_

## [ConfigLib](https://mods.vintagestory.at/show/mod/9551) Integration
Similar to [AutoConfigLib](https://mods.vintagestory.at/autoconfiglib), insanitylib automatically creates the ImGUI interface for ConfigLib.
For better config generation you can make use of [Data Annotation](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.dataannotations) attributes and code documentation.

Key differences between this and AutoConfigLib:
1. Config validation (members are validated and result is shown in interface, both on edit and on save)
2. Config Methods (buttons) are to be registered using the [ConfigMethodAttribute] attribute
3. Better integration with InsanityLib features such as [Enum Extension](https://github.com/InsanityGod/InsanityLib/wiki/Enum-Extension-Util)
4. Context menu tools (such as copy and paste)

## Translation Support (W.I.P)
On top of the usage of code documentation and attributes you can make use of the language strings to create translations.

all language keys for this are prefixed with `insanitylib:cfg` followed by:
* `-dsc` (description)
* `-name`
* `-example`
* `-returns`

Followed by the path to the member in the code (`-namespace-type-member`)

## Examples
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