This util makes it possible to register other values onto an existing enum.
This also supports parsing them as strings in the json, so once registered you can use them for content mods.

_Note: Enums with the flag attribute are not currently supported_

## Examples
```csharp
public enum EnumExtraDamageTypes
{
    Bleed,
    Magic
}
```

```csharp
public override void Start(ICoreAPI api)
{
    //Lets register some custom damage types (this only has to be done once)
    EnumExtensionUtil.RegisterEnumExtension<EnumDamageType, EnumExtraDamageTypes>();

    //Lets store EnumExtraDamageTypes.Bleed inside an EnumDamageType variable
    EnumDamageType bleed1 = EnumExtraDamageTypes.Bleed.FromExtensionEnum<EnumExtraDamageTypes, EnumDamageType>();
    Console.WriteLine($"Bleed Value stored inside EnumDamageType, str: '{bleed1}' num: '{(int)bleed1}'");

    //Lets retrieve the EnumExtraDamageTypes.Bleed we stored inside an EnumDamageType variable
    EnumExtraDamageTypes bleed2 = bleed1.ToExtensionEnum<EnumDamageType, EnumExtraDamageTypes>();
    Console.WriteLine($"Bleed Value stored inside EnumExtraDamageTypes, str: '{bleed2}' num: '{(int)bleed2}'");
}
```
![image](https://github.com/user-attachments/assets/b390df71-3966-4e9c-bddd-6c6265fc3b9f)

_Note: the highest value of EnumDamageType is 14, after which the extended enum values are registered._