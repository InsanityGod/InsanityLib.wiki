## Attributes
### [AutoPatcher]
Can be applied to assembly for automatic patching / disposal.

Properties:
* `HarmonyId` (Required in constructor): The identifier to register your harmony patches under

_Note: You can specify patches to only be executed when other mods are present by specifying a modID in a `[HarmonyPatchCategory]` attribute._

## Examples
`[assembly: AutoPatcher("insanitylib")]`