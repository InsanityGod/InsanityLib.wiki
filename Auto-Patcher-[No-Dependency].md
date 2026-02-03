InsanityLib will automatically generate methods for doing the patching/unpatching (these are called by `AutoSetup` and `AutoDispose`). 

For finer control you can use the `[HarmonyPatchCategory]` to group patches: if the category name matches a ModID then it will be automatically applied, if not then you can manually decide when to patch this category by implementing the `partial ManualPatches` method.
