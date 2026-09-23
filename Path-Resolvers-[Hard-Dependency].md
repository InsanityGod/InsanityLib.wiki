## Overview
Path Resolvers are for allowing mods to use code values from JSON, supported places are:
- Basic Registry Objects (Items, Blocks, Entities)
- Patches
- Anything loaded using [`GetManyExtended`](https://github.com/InsanityGod/InsanityLib/blob/master/InsanityLib/Extensions/AssetExtensions.cs) method, which is automatically used for classes using the [`[AssetCategory]`](https://github.com/InsanityGod/InsanityLib/wiki/Auto-Asset-Category-%5BNo-Dependency%5D) attribute.

Basic format is: `scheme://path`, where scheme decides the Resolver and Path is used by the Resolver to get the value.

InsanityLib provides the following schemes:
- config (for [AutoConfigs](https://github.com/InsanityGod/InsanityLib/wiki/Auto-Config-%5BSoft-Dependency%5D))
- configlib (for [ConfigLib](https://github.com/maltiez2/vsmod_configlib/wiki) configs)
- worldproperties (for world properties)

## Prefixes
paths can be prefixed with the following symbols to change the result:
- `!` checks if the value is falsy (null, 0, empty string, false)
- `-` turns objects to their negative value (so 10 -> -10)

## Examples

`"config://!WearAndTear/Server/MainConfig/AllowForInfiniteMaintenance"` will turn into `true` if `AllowForInfiniteMaintenance` is set to `false` in the `WearAndTear/Server/MainConfig` AutoConfig.

